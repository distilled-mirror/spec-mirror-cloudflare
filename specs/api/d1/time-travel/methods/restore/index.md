---
title: "Restore D1 Database to a bookmark or point in time"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Restore D1 Database to a bookmark or point in time

Path: API Reference › D1 › Time Travel

`POST /accounts/{account_id}/d1/database/{database_id}/time_travel/restore`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/d1/database/{database_id}/time_travel/restore`

Restore a D1 database to a previous point in time either via a bookmark or a timestamp.

Accepted token permissions (at least one required): `D1 Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`d1-time-travel-restore.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `database_id` (`d1-time-travel-restore.path.database_id`; string, required) — D1 database identifier (UUID).
  - example: `"xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"`

## Query parameters

- `bookmark` (`d1-time-travel-restore.query.bookmark`; string, optional) — A bookmark to restore the database to. Required if `timestamp` is not provided.
  - example: `"00000001-00000002-00004e2f-0a83ea2fceebc654de0640c422be4653"`
- `timestamp` (`d1-time-travel-restore.query.timestamp`; string, optional) — An ISO 8601 timestamp to restore the database to. Required if `bookmark` is not provided.
  - format: `date-time` · example: `"2024-01-15T12:00:00Z"`

## Code samples

### cf CLI

```cf
cf d1 time-travel restore <database-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/d1/database/$DATABASE_ID/time_travel/restore \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.d1.database.timeTravel.restore(
  'xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(response.bookmark);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.d1.database.time_travel.restore(
    database_id="xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response.bookmark)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/d1"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.D1.Database.TimeTravel.Restore(
    context.TODO(),
    "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    d1.DatabaseTimeTravelRestoreParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Bookmark)
}

```

## Responses

### 200

Database restored successfully

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "bookmark": "string",
    "message": "Database restored successfully",
    "previous_bookmark": "string"
  }
}
```

- `errors` (`d1-time-travel-restore.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`d1-time-travel-restore.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`d1-time-travel-restore.response.200.errors.message`; string, required)
- `messages` (`d1-time-travel-restore.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`d1-time-travel-restore.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`d1-time-travel-restore.response.200.messages.message`; string, required)
- `success` (`d1-time-travel-restore.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result` (`d1-time-travel-restore.response.200.result`; object, required) — Response from a time travel restore operation.
  - `bookmark` (`d1-time-travel-restore.response.200.result.bookmark`; string, optional) — The new bookmark representing the state of the database after the restore operation.
    - example: `"00000001-00000002-00004e2f-0a83ea2fceebc654de0640c422be4653"`
  - `message` (`d1-time-travel-restore.response.200.result.message`; string, optional) — A message describing the result of the restore operation.
    - example: `"Database restored successfully"`
  - `previous_bookmark` (`d1-time-travel-restore.response.200.result.previous_bookmark`; string, optional) — The bookmark representing the state of the database before the restore operation. Can be used to undo the restore if needed.
    - example: `"00000001-00000002-00004e2f-0a83ea2fceebc654de0640c422be4653"`

### 4XX

Restore operation failed

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`d1-time-travel-restore.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`d1-time-travel-restore.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`d1-time-travel-restore.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`d1-time-travel-restore.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/d1/time-travel/methods/restore/index.md
