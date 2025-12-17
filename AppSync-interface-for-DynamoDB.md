In order to expose the DynamoDB table to other apps, this project uses AWS AppSync.
## Schema
The schema for this API is
```graphql
type CameraStatus {
	thingName: ID!
	online: Boolean!
	recording: Boolean!
	lastSeen: AWSTimestamp
	driftSec: Int
	sntpSynchronized: Boolean
	sdPresent: Boolean
	sdSizeMB: Int
	sdFreeMB: Int
}

type CameraStatusConnection {
	items: [CameraStatus!]!
	nextToken: String
}

type Query {
	# Returns cameras ordered by most-recent lastSeen first (via GSI sort key + descending query)
	listCameraStatuses(limit: Int, nextToken: String): CameraStatusConnection!
}
```
And the `listCameraStatuses` resolver is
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