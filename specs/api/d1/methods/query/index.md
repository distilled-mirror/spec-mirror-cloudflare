---
title: "Query D1 Database"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Query D1 Database

Path: API Reference › D1

`POST /accounts/{account_id}/d1/database/{database_id}/query`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/d1/database/{database_id}/query`

Execute a SQL query against a D1 database and return results as objects.

Accepted token permissions (at least one required): `AI Search Index Engine`, `D1 Read`, `D1 Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`d1-query-database.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `database_id` (`d1-query-database.path.database_id`; string, required) — D1 database identifier (UUID).
  - example: `"xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"`

## Request body

_Required._

One of the following:

- `d1_single-query`
  - `sql` (`d1_single-query.sql`; string, required) — Your SQL query. Supports multiple statements, joined by semicolons, which will be executed as a batch.
    - example: `"SELECT * FROM myTable WHERE field = ? OR field = ?;"`
  - `params` (`d1_single-query.params`; array of string, optional)
    - example: `["firstParam","secondParam"]`
- `multiple queries`
  - `batch` (`d1-query-database.2.batch`; array of object, required)
    - `sql` (`d1-query-database.2.batch.sql`; string, required) — Your SQL query. Supports multiple statements, joined by semicolons, which will be executed as a batch.
      - example: `"SELECT * FROM myTable WHERE field = ? OR field = ?;"`
    - `params` (`d1-query-database.2.batch.params`; array of string, optional)
      - example: `["firstParam","secondParam"]`

## Example request

```json
{
  "params": [
    "firstParam",
    "secondParam"
  ],
  "sql": "SELECT * FROM myTable WHERE field = ? OR field = ?;"
}
```

## Code samples

### cf CLI

```cf
cf d1 query <database-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/d1/database/$DATABASE_ID/query \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"sql":"SELECT * FROM myTable WHERE field = ? OR field = ?;"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const queryResult of client.d1.database.query('xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  sql: 'SELECT * FROM myTable WHERE field = ? OR field = ?;',
})) {
  console.log(queryResult.meta);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.d1.database.query(
    database_id="xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    sql="SELECT * FROM myTable WHERE field = ? OR field = ?;",
)
page = page.result[0]
print(page.meta)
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
  page, err := client.D1.Database.Query(
    context.TODO(),
    "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    d1.DatabaseQueryParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Body: d1.DatabaseQueryParamsBodyD1SingleQuery{
        Sql: cloudflare.F("SELECT * FROM myTable WHERE field = ? OR field = ?;"),
      },
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Query response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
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
      "results": [
        {}
      ],
      "success": true
    }
  ]
}
```

- `errors` (`d1-query-database.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`d1-query-database.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`d1-query-database.response.200.errors.message`; string, required)
- `messages` (`d1-query-database.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`d1-query-database.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`d1-query-database.response.200.messages.message`; string, required)
- `success` (`d1-query-database.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result` (`d1-query-database.response.200.result`; array of object, required)
  - `meta` (`d1-query-database.response.200.result.meta`; object, optional)
    - `changed_db` (`d1-query-database.response.200.result.meta.changed_db`; boolean, optional) — Denotes if the database has been altered in some way, like deleting rows.
    - `changes` (`d1-query-database.response.200.result.meta.changes`; number, optional) — Rough indication of how many rows were modified by the query, as provided by SQLite's `sqlite3_total_changes()`.
    - `duration` (`d1-query-database.response.200.result.meta.duration`; number, optional) — The duration of the SQL query execution inside the database. Does not include any network communication.
    - `last_row_id` (`d1-query-database.response.200.result.meta.last_row_id`; number, optional) — The row ID of the last inserted row in a table with an `INTEGER PRIMARY KEY` as provided by SQLite. Tables created with `WITHOUT ROWID` do not populate this.
    - `rows_read` (`d1-query-database.response.200.result.meta.rows_read`; number, optional) — Number of rows read during the SQL query execution, including indices (not all rows are necessarily returned).
    - `rows_written` (`d1-query-database.response.200.result.meta.rows_written`; number, optional) — Number of rows written during the SQL query execution, including indices.
    - `served_by_colo` (`d1-query-database.response.200.result.meta.served_by_colo`; string, optional) — The three letters airport code of the colo that handled the query.
      - example: `"LHR"`
    - `served_by_primary` (`d1-query-database.response.200.result.meta.served_by_primary`; boolean, optional) — Denotes if the query has been handled by the database primary instance.
    - `served_by_region` (`d1-query-database.response.200.result.meta.served_by_region`; string, optional) — Region location hint of the database instance that handled the query.
      - one of `"WNAM"`, `"ENAM"`, `"WEUR"`, `"EEUR"`, `"APAC"`, `"OC"` · example: `"EEUR"`
    - `size_after` (`d1-query-database.response.200.result.meta.size_after`; number, optional) — Size of the database after the query committed, in bytes.
    - `timings` (`d1-query-database.response.200.result.meta.timings`; object, optional) — Various durations for the query.
      - `sql_duration_ms` (`d1-query-database.response.200.result.meta.timings.sql_duration_ms`; number, optional) — The duration of the SQL query execution inside the database. Does not include any network communication.
  - `results` (`d1-query-database.response.200.result.results`; array of object, optional)
  - `success` (`d1-query-database.response.200.result.success`; boolean, optional)

### 4XX

Query response failure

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

- `errors` (`d1-query-database.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`d1-query-database.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`d1-query-database.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`d1-query-database.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/d1/methods/query/index.md
