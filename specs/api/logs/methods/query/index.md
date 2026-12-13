---
title: "Run a log query"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Run a log query

Path: API Reference › Logs

`POST /{account_or_zone}/{account_or_zone_id}/logs/explorer/query/sql`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/logs/explorer/query/sql`

Run a SQL query against account or zone-level datasets.

Timestamp fields are RFC3339 strings. Filter with:
  WHERE {timestamp_field} >= now() - INTERVAL '30' DAY
  WHERE {timestamp_field} >= '2026-04-01T00:00:00Z'
  WHERE {timestamp_field} BETWEEN '2026-04-01T00:00:00Z' AND '2026-04-30T23:59:59Z'

List configured account or zone datasets to see enabled account or zone-level datasets.
Zone-level datasets will not appear here.
List available account or zone datasets to inspect their schemas and timestamp fields.

For more information about the datasets, and the meaning of each field, check out https://developers.cloudflare.com/logs/logpush/logpush-job/datasets/

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_or_zone` (`accounts-logs-explorer-query-post.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `account_or_zone_id` (`accounts-logs-explorer-query-post.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - pattern: `^[a-f0-9]{32}$`

## Request body (text/plain)

_Required._

Type: `string`

- format: `binary`

## Example request

```text
string
```

## Code samples

### cf CLI

```cf
cf logs query
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/logs/explorer/query/sql \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: text/plain' \
    --data-binary @request-body
```

### TypeScript

```typescript
import fs from 'fs';
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const querySqlResponse of client.logs.logExplorer.query.sql({
  body: fs.createReadStream('path/to/file'),
  account_id: 'account_id',
})) {
  console.log(querySqlResponse);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.logs.log_explorer.query.sql(
    body=b"Example data",
    account_id="account_id",
)
page = page.result[0]
print(page)
```

### Go

```go
package main

import (
  "bytes"
  "context"
  "fmt"
  "io"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/logs"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Logs.LogExplorer.Query.Sql(context.TODO(), logs.LogExplorerQuerySqlParams{
    Body: io.Reader(bytes.NewBuffer([]byte("Example data"))),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Query results.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    "string"
  ],
  "result": [
    {}
  ],
  "result_info": {
    "dataset": "string"
  },
  "success": true
}
```

- `errors` (`accounts-logs-explorer-query-post.response.200.errors`; array of object, required)
  - `code` (`accounts-logs-explorer-query-post.response.200.errors.code`; integer, required)
    - format: `int32`
  - `message` (`accounts-logs-explorer-query-post.response.200.errors.message`; string, required)
- `messages` (`accounts-logs-explorer-query-post.response.200.messages`; array of string, required)
- `result_info` (`accounts-logs-explorer-query-post.response.200.result_info`; object, required) — Metadata about the query execution.
  - `dataset` (`accounts-logs-explorer-query-post.response.200.result_info.dataset`; string, required) — Dataset type name queried (e.g. `http_requests`).
- `success` (`accounts-logs-explorer-query-post.response.200.success`; boolean, required)
- `result` (`accounts-logs-explorer-query-post.response.200.result`; array of object, optional, nullable)

### 400

Invalid request or unsupported query.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    "string"
  ],
  "result": {},
  "result_info": {
    "dataset": "string"
  },
  "success": false
}
```

- `errors` (`accounts-logs-explorer-query-post.response.400.errors`; array of object, required)
  - `code` (`accounts-logs-explorer-query-post.response.400.errors.code`; integer, required)
    - format: `int32`
  - `message` (`accounts-logs-explorer-query-post.response.400.errors.message`; string, required)
- `messages` (`accounts-logs-explorer-query-post.response.400.messages`; array of string, required)
- `result` (`accounts-logs-explorer-query-post.response.400.result`; object, required, nullable)
- `success` (`accounts-logs-explorer-query-post.response.400.success`; boolean, required)
  - one of `false`
- `result_info` (`accounts-logs-explorer-query-post.response.400.result_info`; object, optional) — Metadata about the query execution.
  - `dataset` (`accounts-logs-explorer-query-post.response.400.result_info.dataset`; string, required) — Dataset type name queried (e.g. `http_requests`).

### 403

Missing permission to access the requested resource.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    "string"
  ],
  "result": {},
  "result_info": {
    "dataset": "string"
  },
  "success": false
}
```

- `errors` (`accounts-logs-explorer-query-post.response.403.errors`; array of object, required)
  - `code` (`accounts-logs-explorer-query-post.response.403.errors.code`; integer, required)
    - format: `int32`
  - `message` (`accounts-logs-explorer-query-post.response.403.errors.message`; string, required)
- `messages` (`accounts-logs-explorer-query-post.response.403.messages`; array of string, required)
- `result` (`accounts-logs-explorer-query-post.response.403.result`; object, required, nullable)
- `success` (`accounts-logs-explorer-query-post.response.403.success`; boolean, required)
  - one of `false`
- `result_info` (`accounts-logs-explorer-query-post.response.403.result_info`; object, optional) — Metadata about the query execution.
  - `dataset` (`accounts-logs-explorer-query-post.response.403.result_info.dataset`; string, required) — Dataset type name queried (e.g. `http_requests`).

### 404

Requested resource not found.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    "string"
  ],
  "result": {},
  "result_info": {
    "dataset": "string"
  },
  "success": false
}
```

- `errors` (`accounts-logs-explorer-query-post.response.404.errors`; array of object, required)
  - `code` (`accounts-logs-explorer-query-post.response.404.errors.code`; integer, required)
    - format: `int32`
  - `message` (`accounts-logs-explorer-query-post.response.404.errors.message`; string, required)
- `messages` (`accounts-logs-explorer-query-post.response.404.messages`; array of string, required)
- `result` (`accounts-logs-explorer-query-post.response.404.result`; object, required, nullable)
- `success` (`accounts-logs-explorer-query-post.response.404.success`; boolean, required)
  - one of `false`
- `result_info` (`accounts-logs-explorer-query-post.response.404.result_info`; object, optional) — Metadata about the query execution.
  - `dataset` (`accounts-logs-explorer-query-post.response.404.result_info.dataset`; string, required) — Dataset type name queried (e.g. `http_requests`).

### 422

The query needs more memory than a single query is allowed. Narrow the time range or simplify the aggregation.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    "string"
  ],
  "result": {},
  "result_info": {
    "dataset": "string"
  },
  "success": false
}
```

- `errors` (`accounts-logs-explorer-query-post.response.422.errors`; array of object, required)
  - `code` (`accounts-logs-explorer-query-post.response.422.errors.code`; integer, required)
    - format: `int32`
  - `message` (`accounts-logs-explorer-query-post.response.422.errors.message`; string, required)
- `messages` (`accounts-logs-explorer-query-post.response.422.messages`; array of string, required)
- `result` (`accounts-logs-explorer-query-post.response.422.result`; object, required, nullable)
- `success` (`accounts-logs-explorer-query-post.response.422.success`; boolean, required)
  - one of `false`
- `result_info` (`accounts-logs-explorer-query-post.response.422.result_info`; object, optional) — Metadata about the query execution.
  - `dataset` (`accounts-logs-explorer-query-post.response.422.result_info.dataset`; string, required) — Dataset type name queried (e.g. `http_requests`).

### 507

Query exceeded internal memory or resource limits.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    "string"
  ],
  "result": {},
  "result_info": {
    "dataset": "string"
  },
  "success": false
}
```

- `errors` (`accounts-logs-explorer-query-post.response.507.errors`; array of object, required)
  - `code` (`accounts-logs-explorer-query-post.response.507.errors.code`; integer, required)
    - format: `int32`
  - `message` (`accounts-logs-explorer-query-post.response.507.errors.message`; string, required)
- `messages` (`accounts-logs-explorer-query-post.response.507.messages`; array of string, required)
- `result` (`accounts-logs-explorer-query-post.response.507.result`; object, required, nullable)
- `success` (`accounts-logs-explorer-query-post.response.507.success`; boolean, required)
  - one of `false`
- `result_info` (`accounts-logs-explorer-query-post.response.507.result_info`; object, optional) — Metadata about the query execution.
  - `dataset` (`accounts-logs-explorer-query-post.response.507.result_info.dataset`; string, required) — Dataset type name queried (e.g. `http_requests`).


Source: https://docs.cf-api-docs.workers.dev/api/logs/methods/query/index.md
