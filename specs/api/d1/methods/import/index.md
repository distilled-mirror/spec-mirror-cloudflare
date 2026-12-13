---
title: "Import SQL into your D1 Database"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Import SQL into your D1 Database

Path: API Reference › D1

`POST /accounts/{account_id}/d1/database/{database_id}/import`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/d1/database/{database_id}/import`

Generate a temporary URL for uploading an SQL file to, then instruct the D1 to import it
and poll it for status updates. Imports block the D1 for their duration.

Accepted token permissions (at least one required): `D1 Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`d1-import-database.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `database_id` (`d1-import-database.path.database_id`; string, required) — D1 database identifier (UUID).
  - example: `"xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"`

## Request body

_Required._

One of the following:

- `init`
  - `action` (`d1-import-database.1.action`; string, required) — Indicates you have a new SQL file to upload.
    - one of `"init"`
  - `etag` (`d1-import-database.1.etag`; string, required) — Required when action is 'init' or 'ingest'. An md5 hash of the file you're uploading. Used to check if it already exists, and validate its contents before ingesting.
- `ingest`
  - `action` (`d1-import-database.2.action`; string, required) — Indicates you've finished uploading to tell the D1 to start consuming it
    - one of `"ingest"`
  - `etag` (`d1-import-database.2.etag`; string, required) — An md5 hash of the file you're uploading. Used to check if it already exists, and validate its contents before ingesting.
  - `filename` (`d1-import-database.2.filename`; string, required) — The filename you have successfully uploaded.
- `poll`
  - `action` (`d1-import-database.3.action`; string, required) — Indicates you've finished uploading to tell the D1 to start consuming it
    - one of `"poll"`
  - `current_bookmark` (`d1-import-database.3.current_bookmark`; string, required) — This identifies the currently-running import, checking its status.

## Example request

```json
{
  "action": "init",
  "etag": "string"
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/d1/database/$DATABASE_ID/import \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"action":"init","etag":"<etag>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.d1.database.import('xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  action: 'init',
  etag: 'etag',
});

console.log(response.at_bookmark);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.d1.database.import_(
    database_id="xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    action="init",
    etag="etag",
)
print(response.at_bookmark)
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
  response, err := client.D1.Database.Import(
    context.TODO(),
    "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    d1.DatabaseImportParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Body: d1.DatabaseImportParamsBodyInit{
        Action: cloudflare.F(d1.DatabaseImportParamsBodyInitActionInit),
        Etag: cloudflare.F("etag"),
      },
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.AtBookmark)
}

```

## Responses

### 200

Successful action. Import is either ready to start, under way, or finished (succeeded or failed).

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "at_bookmark": "string",
    "error": "string",
    "filename": "string",
    "messages": [
      "string"
    ],
    "result": {
      "final_bookmark": "string",
      "meta": {
        "changed_db": true,
        "changes": 0,
        "duration": 0,
        "last_row_id": 0,
        "rows_read": 0,
        "rows_written": 0,
        "served_by_colo": "LHR",
        "served_by_primary": true,
        "served_by_region": "EEUR",
        "size_after": 0,
        "timings": {
          "sql_duration_ms": 0
        }
      },
      "num_queries": 0
    },
    "status": "complete",
    "success": true,
    "type": "import",
    "upload_url": "string"
  }
}
```

- `errors` (`d1-import-database.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`d1-import-database.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`d1-import-database.response.200.errors.message`; string, required)
- `messages` (`d1-import-database.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`d1-import-database.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`d1-import-database.response.200.messages.message`; string, required)
- `success` (`d1-import-database.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result` (`d1-import-database.response.200.result`; object, required)
  - `at_bookmark` (`d1-import-database.response.200.result.at_bookmark`; string, optional) — The current time-travel bookmark for your D1, used to poll for updates. Will not change for the duration of the import. Only returned if an import process is currently running or recently finished.
  - `error` (`d1-import-database.response.200.result.error`; string, optional) — Only present when status = 'error'. Contains the error message that prevented the import from succeeding.
  - `filename` (`d1-import-database.response.200.result.filename`; string, optional) — Derived from the database ID and etag, to use in avoiding repeated uploads. Only returned when for the 'init' action.
  - `messages` (`d1-import-database.response.200.result.messages`; array of string, optional) — Logs since the last time you polled
  - `result` (`d1-import-database.response.200.result.result`; object, optional) — Only present when status = 'complete'
    - `final_bookmark` (`d1-import-database.response.200.result.result.final_bookmark`; string, optional) — The time-travel bookmark if you need restore your D1 to directly after the import succeeded.
    - `meta` (`d1-import-database.response.200.result.result.meta`; object, optional)
      - `changed_db` (`d1-import-database.response.200.result.result.meta.changed_db`; boolean, optional) — Denotes if the database has been altered in some way, like deleting rows.
      - `changes` (`d1-import-database.response.200.result.result.meta.changes`; number, optional) — Rough indication of how many rows were modified by the query, as provided by SQLite's `sqlite3_total_changes()`.
      - `duration` (`d1-import-database.response.200.result.result.meta.duration`; number, optional) — The duration of the SQL query execution inside the database. Does not include any network communication.
      - `last_row_id` (`d1-import-database.response.200.result.result.meta.last_row_id`; number, optional) — The row ID of the last inserted row in a table with an `INTEGER PRIMARY KEY` as provided by SQLite. Tables created with `WITHOUT ROWID` do not populate this.
      - `rows_read` (`d1-import-database.response.200.result.result.meta.rows_read`; number, optional) — Number of rows read during the SQL query execution, including indices (not all rows are necessarily returned).
      - `rows_written` (`d1-import-database.response.200.result.result.meta.rows_written`; number, optional) — Number of rows written during the SQL query execution, including indices.
      - `served_by_colo` (`d1-import-database.response.200.result.result.meta.served_by_colo`; string, optional) — The three letters airport code of the colo that handled the query.
        - example: `"LHR"`
      - `served_by_primary` (`d1-import-database.response.200.result.result.meta.served_by_primary`; boolean, optional) — Denotes if the query has been handled by the database primary instance.
      - `served_by_region` (`d1-import-database.response.200.result.result.meta.served_by_region`; string, optional) — Region location hint of the database instance that handled the query.
        - one of `"WNAM"`, `"ENAM"`, `"WEUR"`, `"EEUR"`, `"APAC"`, `"OC"` · example: `"EEUR"`
      - `size_after` (`d1-import-database.response.200.result.result.meta.size_after`; number, optional) — Size of the database after the query committed, in bytes.
      - `timings` (`d1-import-database.response.200.result.result.meta.timings`; object, optional) — Various durations for the query.
        - `sql_duration_ms` (`d1-import-database.response.200.result.result.meta.timings.sql_duration_ms`; number, optional) — The duration of the SQL query execution inside the database. Does not include any network communication.
    - `num_queries` (`d1-import-database.response.200.result.result.num_queries`; number, optional) — The total number of queries that were executed during the import.
  - `status` (`d1-import-database.response.200.result.status`; string, optional)
    - one of `"complete"`, `"error"`
  - `success` (`d1-import-database.response.200.result.success`; boolean, optional)
  - `type` (`d1-import-database.response.200.result.type`; string, optional)
    - one of `"import"`
  - `upload_url` (`d1-import-database.response.200.result.upload_url`; string, optional) — The R2 presigned URL to use for uploading. Only returned when for the 'init' action.

### 202

Polled successfully, task is currently running

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "at_bookmark": "string",
    "messages": [
      "string"
    ],
    "status": "active",
    "success": true,
    "type": "import"
  }
}
```

- `errors` (`d1-import-database.response.202.errors`; array of object, required)
  - example: `[]`
  - `code` (`d1-import-database.response.202.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`d1-import-database.response.202.errors.message`; string, required)
- `messages` (`d1-import-database.response.202.messages`; array of object, required)
  - example: `[]`
  - `code` (`d1-import-database.response.202.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`d1-import-database.response.202.messages.message`; string, required)
- `success` (`d1-import-database.response.202.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result` (`d1-import-database.response.202.result`; object, required)
  - `at_bookmark` (`d1-import-database.response.202.result.at_bookmark`; string, optional) — The current bookmark for your D1, used to poll for updates. Will not change for the duration of the import.
  - `messages` (`d1-import-database.response.202.result.messages`; array of string, optional) — Logs since the last time you polled
  - `status` (`d1-import-database.response.202.result.status`; string, optional)
    - one of `"active"`
  - `success` (`d1-import-database.response.202.result.success`; boolean, optional)
  - `type` (`d1-import-database.response.202.result.type`; string, optional)
    - one of `"import"`

### 4XX

Poll failed (API error)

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

- `errors` (`d1-import-database.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`d1-import-database.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`d1-import-database.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`d1-import-database.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/d1/methods/import/index.md
