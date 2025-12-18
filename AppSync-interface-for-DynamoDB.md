In order to expose the DynamoDB table to other apps, this project uses AWS AppSync.
## Schema
The schema for this API is
```graphql
type Camera {
	thingName: ID!
	# status
	online: Boolean!
	recording: Boolean!
	lastSeen: AWSTimestamp
	driftSec: Int
	sntpSynchronized: Boolean
	sdPresent: Boolean
	sdSizeMB: Int
	sdFreeMB: Int
	# info
	firmwareVersion: String
	sensorModel: String
}

type CameraListPage {
	items: [Camera!]!
	nextToken: String
}

type Recording {
	transactionId: ID!
	status: String!
	hres: Int
	vres: Int
	targetFPS: Int
	targetBitrate: Int
	currentFPS: Int
	currentBitrate: Int
	lengthSeconds: Int
	filename: String
	filesize: Int
	updatedAt: AWSTimestamp
	errorCode: String
	errorMessage: String
	failedModule: String
	errorTimestamp: AWSTimestamp
}

type RecordingsList {
	items: [Recording!]!
	nextToken: String
}

type Query {
	# Returns cameras ordered by most-recent lastSeen first (via GSI sort key + descending query)
	listCameraStatuses(limit: Int, nextToken: String): CameraListPage!
	# Get details about a particular camera
	getCamera(thingName: ID!): Camera
	# Returns recordings ordered by most-recently updated first
	listRecordings(limit: Int, nextToken: String): RecordingsList!
}
```
# Resolvers
## The `listCameraStatuses` resolver
```js
import { util } from "@aws-appsync/utils";

export function request(ctx) {
  const args = ctx.args ?? ctx.arguments ?? {};
  const limit = args.limit ?? 50;
  const nextToken = args.nextToken;

  return {
    operation: "Query",
    index: "all-cameras",
    query: {
      expression: "#pk = :pk",
      expressionNames: { "#pk": "GSI3PK" },
      expressionValues: util.dynamodb.toMapValues({ ":pk": "Cameras#ALL" }),
    },
    limit,
    nextToken,
    scanIndexForward: false, // newest first
  };
}

export function response(ctx) {
  const { items = [], nextToken = null } = ctx.result ?? {};
  
  const nowMs = util.time.nowEpochMilliSeconds();

  const mapped = items.map((it) => {
    // Check if source includes thingName
    let thingName = it.thingName;
    // If not, derive it from GSI3SK
    if (!thingName && typeof it.GSI3SK === "string") {
      const i = it.GSI3SK.indexOf("#");
      if (i >= 0) thingName = it.GSI3SK.slice(i + 1);
    }
    // If GSI3K is not a string, obtain it from the table PK
    if (!thingName && typeof it.PK === "string" && it.PK.startsWith("Camera#")) {
      thingName = it.PK.slice("Camera#".length);
    }
    const online = it.lastSeen != null ? (nowMs - it.lastSeen) <= 30_000 : false;
    const sntpSynchronized = it.driftSec < 31;

    return {
      thingName,                    // must be non-null for ID!
      online,
      recording: it.recording ?? false,
      lastSeen: it.lastSeen,
      driftSec: it.driftSec,
      sntpSynchronized,
      sdPresent: it.sdPresent,
      sdSizeMB: it.sdSizeMB,
      sdFreeMB: it.sdFreeMB
    };
  });

  return { items: mapped, nextToken };
}
```
## The `getCamera` resolver
This resolver is a [Pipeline Resolver](https://docs.aws.amazon.com/appsync/latest/devguide/pipeline-resolvers.html)
```js
/**
 * Starts the resolver execution
 * @param {import('@aws-appsync/utils').Context} ctx the context
 * @returns {*} the return value sent to the first AppSync function
 */
export function request(ctx) {
  ctx.stash.thingName = ctx.args.thingName;
  return {};
}


/**
 * Returns the resolver result
 * @param {import('@aws-appsync/utils').Context} ctx the context
 * @returns {*} the return value of the last AppSync function response handler
 */
export function response(ctx) {
  const nowMs = util.time.nowEpochMilliSeconds();
  const argThingName = ctx.stash.thingName;

  const status = ctx.stash.statusItem || null;
  const info = ctx.stash.infoItem || null;

  // If neither exists, return null
  if (!status && !info) return null;

  // Merge with status having precedence over info
  const merged = { ...(info ?? {}), ...(status ?? {}) };
  
  // Derive thingName from PK if needed
  let derivedThingName = merged.thingName;

  if (!derivedThingName) {
    const pk = merged.PK || status?.PK || info?.PK;
    if (typeof pk === "string" && pk.startsWith("Camera#")) {
      derivedThingName = pk.slice("Camera#".length);
    }
  }

  const thingName = derivedThingName ?? argThingName;
  const online = merged.lastSeen != null ? (nowMs - merged.lastSeen) <= 30_000 : false;
  const sntpSynchronized = merged.driftSec < 31;

  return {
    thingName,

    // status fields
    online,
    recording: merged.recording ?? false,
    lastSeen: merged.lastSeen,
    driftSec: merged.driftSec,
    sntpSynchronized,

    sdPresent: merged.sdPresent,
    sdSizeMB: merged.sdSizeMB,
    sdFreeMB: merged.sdFreeMB,

    // info fields
    firmwareVersion: merged.firmwareVersion,
    sensorModel: merged.sensorModel,
  };
}
```
This pipeline calls the functions `getCameraStatus`:
```js
import { util } from "@aws-appsync/utils";

export function request(ctx) {
  const thingName = ctx.stash.thingName;
  return {
    operation: "GetItem",
    key: util.dynamodb.toMapValues({
      PK: `Camera#${thingName}`,
      SK: "status",
    }),
  };
}

export function response(ctx) {
  ctx.stash.statusItem = ctx.result ?? null;
  return ctx.result;
}
```
and `getCameraInfo`:
```js
import { util } from "@aws-appsync/utils";

export function request(ctx) {
  const thingName = ctx.stash.thingName;
  return {
    operation: "GetItem",
    key: util.dynamodb.toMapValues({
      PK: `Camera#${thingName}`,
      SK: "info",
    }),
  };
}

export function response(ctx) {
  ctx.stash.infoItem = ctx.result ?? null;
  return ctx.result;
}
```

## The `listRecordings` resolver is
```js
import { util } from "@aws-appsync/utils";

export function request(ctx) {
  const args = ctx.args ?? ctx.arguments ?? {};
  const limit = args.limit ?? 50;
  const nextToken = args.nextToken;

  return {
    operation: "Query",
    index: "all-recordings",
    query: {
      expression: "#pk = :pk",
      expressionNames: { "#pk": "GSI1PK" },
      expressionValues: util.dynamodb.toMapValues({ ":pk": "Recs#ALL" }),
    },
    limit,
    nextToken,
    scanIndexForward: false, // newest first
  };
}

export function response(ctx) {
  const { items = [], nextToken = null } = ctx.result ?? {};

  const mapped = items.map((it) => ({
    transactionId: it.transactionId,
    status: it.status ?? "UNKNOWN",

    hres: it.hres,
    vres: it.vres,
    
    targetFPS: it.targetFps,
    targetBitrate: it.targetBitrate,

    currentFPS: it.currentFPS,
    currentBitrate: it.currentBitrate,

    lengthSeconds: it.lengthSeconds ?? it.duration ?? it.recordedSeconds ?? it.lengthSec,

    filename: it.filename,
    filesize: it.filesize,

    updatedAt: it.updatedAt,

    errorCode: it.errorCode,
    errorMessage: it.errorMessage,
    failedModule: it.failedModule,
    errorTimestamp: it.errorTimestamp,
  }));

  return { items: mapped, nextToken };
}
```