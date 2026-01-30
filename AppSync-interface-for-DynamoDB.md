In order to expose the DynamoDB table to other apps, this project uses AWS AppSync.
# CloudFormation template

The AppSync API is created by a nested CloudFormation stack with these inputs:

- `Environment`: `dev`, `test`, or `prod`
- `ParentStackName`
- `DynamoTableName`
- `DynamoTableArn`
- `OtaAdminLambdaArn` (optional; invoked by the admin mutation `createOtaUpdate`)
- `AuthType`: `AWS_IAM` (default) or `API_KEY`

The API name is:

- `${ParentStackName}-camera-db-api-${Environment}`

When `AuthType == API_KEY`, an AppSync API key resource is created.

More information about CloudFormation deployment and nested stacks in
[[CloudFormation deploy|CloudFormation-deploy]].

# Schema

This API defines one query root (`Query`) and one mutation root (`Mutation`).

## Types

### `Camera`
Describes a camera in the database. The fields for this type are:
- Identity
  - `thingName: ID!`
- Status
  - `online: Boolean!`
  - `recording: Boolean!`
  - `uploading: Boolean!`
  - `lastSeen: AWSTimestamp`
  - `driftSec: Int`
  - `sntpSynchronized: Boolean`
  - `sdPresent: Boolean`
  - `sdSizeMB: Int`
  - `sdFreeMB: Int`
- Info
  - `firmwareVersion: String`
  - `sensorModel: String`

### `CameraListPage`
Through this type you can query for a list of `Camera` type objects, paginated
for better performance and lower costs. The cameras are sorted by the last time
their information was updated.

Paginated list container:

- `items: [Camera!]!`
- `nextToken: String`

### `CameraInfo`
This type includes only the "info" fields for a `Camera` object:
- `thingName: ID!`
- `firmwareVersion: String`
- `sensorModel: String`
- `updatedAt: AWSTimestamp`

### `CameraInfoListPage`
Through this type you can query for a list of `CameraInfo` type objects, paginated
for better performance and lower costs.

- `items: [CameraInfo!]!`
- `nextToken: String`

### `Recording`
This type describes a video recording.

- Identity
  - `transactionId: ID!`
  - `thingName: String!`
- Status and metrics
  - `status: String!`
  - `hres: Int`
  - `vres: Int`
  - `targetFPS: Int`
  - `targetBitrate: Int`
  - `currentFPS: Int`
  - `currentBitrate: Int`
  - `lengthSeconds: Int`
- File fields
  - `filename: String`
  - `filesize: Int`
- Timing
  - `updatedAt: AWSTimestamp`
- Error fields
  - `errorCode: String`
  - `errorMessage: String`
  - `failedModule: String`
  - `errorTimestamp: AWSTimestamp`

### `RecordingsList`
A list of all the `Recording` type objects in the database, paginated for
better performance.

- `items: [Recording!]!`
- `nextToken: String`

### `Upload`
This type describes video uploads:

- Identity
  - `thingName: ID!`
  - `uploadId: ID!`
  - `transactionId: ID!`
- Status
  - `status: String!`
  - `partSize: Int`
  - `totalParts: Int`
  - `partsUploaded: Int!`
  - `partsLeft: Int!`
  - `nextPart: Int`
- Timing
  - `startedAt: AWSTimestamp`
  - `updatedAt: AWSTimestamp`
  - `completedAt: AWSTimestamp`
- S3 linkage
  - `s3UploadId: String`
  - `s3Key: String`

#### `UploadListPage`
A list of `Upload` type objects, sorted by update time and paginated for better
performance.

- `items: [Upload!]!`
- `nextToken: String`

### OTA update types
This types are used to create and register OTA Update jobs for the cameras.

- `CreateOtaUpdateInput`
  - `thingNames: [ID!]!`
  - `cameraModel: String!`
  - `firmwareVersion: String!`
  - `waitForOtaCreate: Boolean`
  - `waitSeconds: Int`
  - `pollIntervalSeconds: Int`
- `OtaS3ObjectRef`
  - `bucket: String!`
  - `key: String!`
  - `version: String`
- `CreateOtaUpdatePayload`
  - `otaUpdateId: ID!`
  - `reusedSigned: Boolean!`
  - `unsigned: OtaS3ObjectRef!`
  - `signed: OtaS3ObjectRef!`
  - `targets: [ID!]!`
  - `otaUpdateStatus: String!`
  - `errorInfo: String`

## Operations

### `Query`
This operations retrieve information from the database.

- `getCamera(thingName: ID!): Camera`
- `listCameraStatuses(limit: Int, nextToken: String): CameraListPage!`
- `listCameraInfo(limit: Int, nextToken: String): CameraInfoListPage!`
- `listRecordings(limit: Int, nextToken: String): RecordingsList!`
- `listRecordingsByCamera(thingName: ID!, limit: Int, nextToken: String): RecordingsList!`
- `getUpload(thingName: ID!, uploadId: ID!): Upload`
- `listUploadsByCamera(thingName: ID!, limit: Int, nextToken: String): UploadListPage!`

### `Mutation`
This operations insert information to the database.

- `createOtaUpdate(input: CreateOtaUpdateInput!): CreateOtaUpdatePayload!`

# Data sources

This stack creates two AppSync data sources:

- DynamoDB: `camera_data_source` (table name passed via `DynamoTableName`)
- Lambda: `ota_admin_lambda` (function ARN passed via `OtaAdminLambdaArn`)

The DynamoDB service role allows `dynamodb:GetItem`, `dynamodb:Query`, and `dynamodb:Scan` on the table ARN and its indexes (`${DynamoTableArn}/index/*`).

# Resolvers

All resolvers use the AppSync JavaScript runtime (`APPSYNC_JS`, runtime version `1.0.0`) and `@aws-appsync/utils`.

## `listCameraStatuses`

Functional behavior:

- Runs a DynamoDB `Query` against the `cameras-by-last-seen` index.
- Uses a fixed partition key value of `Cameras#ALL` (stored under attribute `camerasByLastSeenPk`).
- Sort order is descending (`scanIndexForward: false`) so newest cameras (by lastSeen) appear first.
- Pagination:
  - Defaults `limit` to `50` when absent.
  - Passes through `nextToken` from request to DynamoDB and returns it back to the client.

Field derivation:

- Computes `online` as true when `nowMs - lastSeen <= 30_000`, otherwise false.
- Computes `sntpSynchronized` as true when `driftSec < 31`.
- Ensures `thingName` exists by taking it from the item if present, otherwise trying to derive it from:
  - `camerasByLastSeenSk` by taking the substring after the first `#`, or
  - the table PK if it starts with `Camera#`.

It returns a `CameraListPage` with mapped `Camera` items.

## `getCamera` (pipeline)

This is a pipeline resolver that combines a camera’s “info” item and “status” item.

Pipeline steps:

1) Get the “info” item:
   - DynamoDB `GetItem` for `PK = Camera#<thingName>`, `SK = info`
   - Stores the result in `ctx.stash.infoItem`

2) Get the “status” item:
   - DynamoDB `GetItem` for `PK = Camera#<thingName>`, `SK = status`
   - Stores the result in `ctx.stash.statusItem`

Final response behavior:

- If neither item exists, returns `null`.
- Merges the two items with status fields taking precedence over info fields.
- Determines `thingName` from:
  - the merged item if present, else
  - deriving it from a PK value starting with `Camera#`, else
  - falling back to the original argument.
- Computes:
  - `online` from `lastSeen` using the 30-second window (`nowMs - lastSeen <= 30_000`)
  - `sntpSynchronized` from `driftSec < 31`
- Defaults:
  - `recording` to false if missing
  - `uploading` to false if missing

It returns a fully shaped `Camera` object (status + info fields).

## `listCameraInfo`

Functional behavior:

- Runs a DynamoDB `Query` against the `camera-info-by-updated-at` index.
- Uses a fixed partition key value of `CameraInfo#ALL` (stored under attribute `cameraInfoByUpdatedAtPk`).
- Sort order is descending (`scanIndexForward: false`) so most recently updated info appears first.
- Pagination:
  - Defaults `limit` to `50` when absent.
  - Passes through `nextToken` and returns it back to the client.

Mapping behavior:

- Ensures `thingName` exists by taking it from the item if present, otherwise deriving from PK if it starts with `Camera#`.
- Returns only info-related fields (`firmwareVersion`, `sensorModel`, `updatedAt`) in `CameraInfo` items.

## `listRecordings`

Functional behavior:

- Runs a DynamoDB `Query` against the `all-recordings` index.
- Uses a fixed partition key value of `Recs#ALL` (stored under attribute `allRecordingsPk`).
- Sort order is descending (`scanIndexForward: false`) so newest recordings appear first.
- Pagination:
  - Defaults `limit` to `50` when absent.
  - Passes through `nextToken` and returns it back to the client.

Mapping behavior:

- Derives `thingName` from the table PK by stripping the `Camera#` prefix.
- Defaults `status` to `UNKNOWN` if missing.
- Maps `targetFPS` from `targetFps`.
- Computes `lengthSeconds` from the first available of: `lengthSeconds`, `duration`, `recordedSeconds`, `lengthSec`.

It returns `RecordingsList`.

## `listRecordingsByCamera`

Functional behavior:

- Requires `thingName` (throws an error if missing).
- Runs a DynamoDB `Query` on the base table:
  - `PK = Camera#<thingName>`
  - `SK begins_with "Rec#"`
- Sort order is descending (`scanIndexForward: false`).
- Pagination:
  - Defaults `limit` to `50` when absent.
  - Passes through `nextToken` and returns it back to the client.

Mapping behavior:

- Determines `thingName` primarily from the argument, otherwise derives from PK if it starts with `Camera#`.
- Determines `transactionId` from the item’s `transactionId` if present, otherwise derives from the SK by stripping the `Rec#` prefix.
- If either `thingName` or `transactionId` cannot be determined, it raises an error.
- Field normalization supports multiple possible source attribute names, for example:
  - `hres` from `hres` or `hRes`
  - `vres` from `vres` or `vRes`
  - `targetFPS` from `targetFPS`, `targetFps`, or `target_fps`
  - `targetBitrate` from `targetBitrate`, `target_bitrate`, or `target_bitrate`

It returns `RecordingsList`.

## `getUpload` (pipeline)

This resolver returns a single upload record for a given camera and upload id.

Pipeline steps:

1) Get upload metadata:
   - DynamoDB `GetItem` for `PK = Camera#<thingName>`, `SK = Up#<uploadId>`
   - Stores the result in `ctx.stash.meta`

2) Count uploaded parts:
   - DynamoDB `Query` with `PK = Camera#<thingName>` and `SK begins_with Up#<uploadId>#Part#`
   - Uses `select: COUNT`, so the count is the number of uploaded part rows
   - Stores the count in `ctx.stash.partsUploaded`

Final response behavior:

- If there is no metadata item, returns `null`.
- Computes:
  - `status` defaults to `UNKNOWN`
  - `uploaded` from `meta.partsDone` if present, otherwise from the counted parts
  - `partsLeft = max(0, totalParts - uploaded)`
- Returns an `Upload` object including S3 linkage fields (`s3UploadId`, `s3Key`) from the metadata item.

## `listUploadsByCamera` (pipeline)

This resolver returns uploads for a particular camera.

Pipeline step:

1) List upload meta items:
   - DynamoDB `Query` with `PK = Camera#<thingName>` and `SK begins_with Up#`
   - Adds a filter requiring `attribute_exists(s3UploadId)` (so only uploads with an S3 upload id are returned)
   - Sort order is descending
   - Stores the list result for mapping

Final response behavior:

- Maps each returned meta item into an `Upload` object.
- Derives `uploadId` from:
  - `uploadId` if present, otherwise from `SK` by stripping the `Up#` prefix.
- Computes:
  - `totalParts` defaults to `1`
  - `partsUploaded` from `partsDone` if present, otherwise `0`
  - `partsLeft = max(0, totalParts - partsUploaded)`

It returns an `UploadListPage` with `items` and `nextToken`.

## `createOtaUpdate`

This resolver calls the `ota_admin_lambda` data source:

- Validates `input` is present; otherwise throws a `BadRequest` error.
- Invokes the lambda and passes `ctx.args.input` as the invocation payload.
- If the lambda invocation returns an error, it raises an AppSync error using the lambda error type (or `LambdaError`).

It returns the lambda result as `CreateOtaUpdatePayload`.

# Outputs

The AppSync CloudFormation stack exports:

- `ApiId`: the AppSync API ID
- `GraphQLUrl`: the GraphQL endpoint URL
- `ApiKey`: only when `AuthType == API_KEY`
- `ApiNameOut`: `${ParentStackName}-camera-db-api-${Environment}`
- `AppSyncManagerRoleNameOut`: role name for the “AppSync manager” role created by this stack
- `AppSyncManagerRoleArn`: ARN of the “AppSync manager” role

These outputs can be taken by the root stack to expose them to other AWS services.