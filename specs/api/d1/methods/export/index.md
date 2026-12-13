---
title: "Export D1 Database as SQL"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Export D1 Database as SQL

Path: API Reference › D1

`POST /accounts/{account_id}/d1/database/{database_id}/export`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/d1/database/{database_id}/export`

Export the SQL contents of a D1 database and return a URL where they can be downloaded. Note: this process may take
some time for larger DBs, during which your D1 will be unavailable to serve queries. To avoid
blocking your DB unnecessarily, an in-progress export must be continually polled or will automatically cancel.

Accepted token permissions (at least one required): `D1 Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`d1-export-database.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `database_id` (`d1-export-database.path.database_id`; string, required) — D1 database identifier (UUID).
  - example: `"xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"`

## Request body

_Required._

- `output_format` (`d1-export-database.output_format`; string, required) — Specifies that you will poll this endpoint until the export completes
  - one of `"polling"`
- `current_bookmark` (`d1-export-database.current_bookmark`; string, optional) — To poll an in-progress export, provide the current bookmark (returned by your first polling response)
- `dump_options` (`d1-export-database.dump_options`; object, optional)
  - `compatibility` (`d1-export-database.dump_options.compatibility`; string, optional) — Dump format. `d1` (the default) gives a dump that D1 can import. `sqlite3_cli_only` matches the output of the `sqlite3 .dump` command, including virtual tables such as FTS5 or R*Tree tables, but cannot be imported back into D1.
    - one of `"d1"`, `"sqlite3_cli_only"` · default: `"d1"`
  - `no_data` (`d1-export-database.dump_options.no_data`; boolean, optional) — Export only the table definitions, not their contents
  - `no_schema` (`d1-export-database.dump_options.no_schema`; boolean, optional) — Export only each table's contents, not its definition
  - `tables` (`d1-export-database.dump_options.tables`; array of string, optional) — Filter the export to just one or more tables. Passing an empty array is the same as not passing anything and means: export all tables.

## Example request

```json
{
  "current_bookmark": "string",
  "dump_options": {
    "compatibility": "d1",
    "no_data": true,
    "no_schema": true,
    "tables": [
      "string"
    ]
  },
  "output_format": "polling"
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/d1/database/$DATABASE_ID/export \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"output_format":"polling"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.d1.database.export('xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  output_format: 'polling',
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
response = client.d1.database.export(
    database_id="xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    output_format="polling",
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
  response, err := client.D1.Database.Export(
    context.TODO(),
    "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    d1.DatabaseExportParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      OutputFormat: cloudflare.F(d1.DatabaseExportParamsOutputFormatPolling),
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

Polled successfully, task no longer running (errored or complete)

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "at_bookmark": "string",
    "error": "string",
    "messages": [
      "string"
    ],
    "result": {
      "filename": "string",
      "signed_url": "string"
    },
    "status": "complete",
    "success": true,
    "type": "export"
  }
}
```

- `errors` (`d1-export-database.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`d1-export-database.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`d1-export-database.response.200.errors.message`; string, required)
- `messages` (`d1-export-database.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`d1-export-database.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`d1-export-database.response.200.messages.message`; string, required)
- `success` (`d1-export-database.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result` (`d1-export-database.response.200.result`; object, required)
  - `at_bookmark` (`d1-export-database.response.200.result.at_bookmark`; string, optional) — The current time-travel bookmark for your D1, used to poll for updates. Will not change for the duration of the export task.
  - `error` (`d1-export-database.response.200.result.error`; string, optional) — Only present when status = 'error'. Contains the error message.
  - `messages` (`d1-export-database.response.200.result.messages`; array of string, optional) — Logs since the last time you polled
  - `result` (`d1-export-database.response.200.result.result`; object, optional) — Only present when status = 'complete'
    - `filename` (`d1-export-database.response.200.result.result.filename`; string, optional) — The generated SQL filename.
    - `signed_url` (`d1-export-database.response.200.result.result.signed_url`; string, optional) — The URL to download the exported SQL. Available for one hour.
  - `status` (`d1-export-database.response.200.result.status`; string, optional)
    - one of `"complete"`, `"error"`
  - `success` (`d1-export-database.response.200.result.success`; boolean, optional)
  - `type` (`d1-export-database.response.200.result.type`; string, optional)
    - one of `"export"`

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
    "type": "export"
  }
}
```

- `errors` (`d1-export-database.response.202.errors`; array of object, required)
  - example: `[]`
  - `code` (`d1-export-database.response.202.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`d1-export-database.response.202.errors.message`; string, required)
- `messages` (`d1-export-database.response.202.messages`; array of object, required)
  - example: `[]`
  - `code` (`d1-export-database.response.202.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`d1-export-database.response.202.messages.message`; string, required)
- `success` (`d1-export-database.response.202.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result` (`d1-export-database.response.202.result`; object, required)
  - `at_bookmark` (`d1-export-database.response.202.result.at_bookmark`; string, optional) — The current time-travel bookmark for your D1, used to poll for updates. Will not change for the duration of the export task.
  - `messages` (`d1-export-database.response.202.result.messages`; array of string, optional) — Logs since the last time you polled
  - `status` (`d1-export-database.response.202.result.status`; string, optional)
    - one of `"active"`
  - `success` (`d1-export-database.response.202.result.success`; boolean, optional)
  - `type` (`d1-export-database.response.202.result.type`; string, optional)
    - one of `"export"`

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

- `errors` (`d1-export-database.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`d1-export-database.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`d1-export-database.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`d1-export-database.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/d1/methods/export/index.md
