---
title: "Validate SQL"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Validate SQL

Path: API Reference › Pipelines

`POST /accounts/{account_id}/pipelines/v1/validate_sql`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/pipelines/v1/validate_sql`

Validates that the Pipelines SQL is correct.

Accepted token permissions (at least one required): `Pipelines Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`postV4AccountsByAccount_idPipelinesV1Validate_sql.path.account_id`; string, required) — Specifies the public ID of the account.
  - example: `"0123105f4ecef8ad9ca31a8372d0c353"`

## Request body

- `sql` (`postV4AccountsByAccount_idPipelinesV1Validate_sql.sql`; string, required) — Specifies SQL to validate.
  - example: `"insert into sink select * from source;"`

## Example request

```json
{
  "sql": "insert into sink select * from source;"
}
```

## Code samples

### cf CLI

```cf
cf pipelines validate-sql \
    --sql <sql>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/pipelines/v1/validate_sql \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"sql":"insert into sink select * from source;"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.pipelines.validateSql({
  account_id: '0123105f4ecef8ad9ca31a8372d0c353',
  sql: 'insert into sink select * from source;',
});

console.log(response.tables);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.pipelines.validate_sql(
    account_id="0123105f4ecef8ad9ca31a8372d0c353",
    sql="insert into sink select * from source;",
)
print(response.tables)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/pipelines"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.Pipelines.ValidateSql(context.TODO(), pipelines.PipelineValidateSqlParams{
    AccountID: cloudflare.F("0123105f4ecef8ad9ca31a8372d0c353"),
    Sql: cloudflare.F("insert into sink select * from source;"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Tables)
}

```

## Responses

### 200

Indicates SQL validation success.

#### Example

```json
{
  "result": {
    "graph": {
      "edges": [
        {
          "dest_id": 0,
          "edge_type": "string",
          "key_type": "string",
          "src_id": 0,
          "value_type": "string"
        }
      ],
      "nodes": [
        {
          "description": "string",
          "node_id": 0,
          "operator": "string",
          "parallelism": 0
        }
      ]
    },
    "tables": {
      "property1": {
        "id": "string",
        "name": "string",
        "type": "string",
        "version": 0
      },
      "property2": {
        "id": "string",
        "name": "string",
        "type": "string",
        "version": 0
      }
    }
  },
  "success": true
}
```

- `result` (`postV4AccountsByAccount_idPipelinesV1Validate_sql.response.200.result`; object, required)
  - `tables` (`postV4AccountsByAccount_idPipelinesV1Validate_sql.response.200.result.tables`; map of object, required) — Indicates tables involved in the processing.
  - `graph` (`postV4AccountsByAccount_idPipelinesV1Validate_sql.response.200.result.graph`; object, optional) — Indicates the processing flow to implement the SQL.
    - `edges` (`postV4AccountsByAccount_idPipelinesV1Validate_sql.response.200.result.graph.edges`; array of object, required)
      - `dest_id` (`postV4AccountsByAccount_idPipelinesV1Validate_sql.response.200.result.graph.edges.dest_id`; integer, required)
        - format: `int32` · minimum: `0`
      - `edge_type` (`postV4AccountsByAccount_idPipelinesV1Validate_sql.response.200.result.graph.edges.edge_type`; string, required)
      - `key_type` (`postV4AccountsByAccount_idPipelinesV1Validate_sql.response.200.result.graph.edges.key_type`; string, required)
      - `src_id` (`postV4AccountsByAccount_idPipelinesV1Validate_sql.response.200.result.graph.edges.src_id`; integer, required)
        - format: `int32` · minimum: `0`
      - `value_type` (`postV4AccountsByAccount_idPipelinesV1Validate_sql.response.200.result.graph.edges.value_type`; string, required)
    - `nodes` (`postV4AccountsByAccount_idPipelinesV1Validate_sql.response.200.result.graph.nodes`; array of object, required)
      - `description` (`postV4AccountsByAccount_idPipelinesV1Validate_sql.response.200.result.graph.nodes.description`; string, required)
      - `node_id` (`postV4AccountsByAccount_idPipelinesV1Validate_sql.response.200.result.graph.nodes.node_id`; integer, required)
        - format: `int32` · minimum: `0`
      - `operator` (`postV4AccountsByAccount_idPipelinesV1Validate_sql.response.200.result.graph.nodes.operator`; string, required)
      - `parallelism` (`postV4AccountsByAccount_idPipelinesV1Validate_sql.response.200.result.graph.nodes.parallelism`; integer, required)
        - format: `int32` · minimum: `0`
- `success` (`postV4AccountsByAccount_idPipelinesV1Validate_sql.response.200.success`; boolean, required) — Indicates whether the API call was successful.
  - example: `true`

### 422

Indicates SQL validation failed.

#### Example

```json
{
  "diagnostics": [
    {
      "message": "string",
      "span": {
        "end": {
          "column": 0,
          "line": 0
        },
        "start": {
          "column": 0,
          "line": 0
        }
      }
    }
  ],
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `diagnostics` (`postV4AccountsByAccount_idPipelinesV1Validate_sql.response.422.diagnostics`; array of object, required)
  - `message` (`postV4AccountsByAccount_idPipelinesV1Validate_sql.response.422.diagnostics.message`; string, required)
  - `span` (`postV4AccountsByAccount_idPipelinesV1Validate_sql.response.422.diagnostics.span`; object, optional, nullable)
    - `end` (`postV4AccountsByAccount_idPipelinesV1Validate_sql.response.422.diagnostics.span.end`; object, required)
      - `column` (`postV4AccountsByAccount_idPipelinesV1Validate_sql.response.422.diagnostics.span.end.column`; integer, required)
        - minimum: `0`
      - `line` (`postV4AccountsByAccount_idPipelinesV1Validate_sql.response.422.diagnostics.span.end.line`; integer, required)
        - minimum: `0`
    - `start` (`postV4AccountsByAccount_idPipelinesV1Validate_sql.response.422.diagnostics.span.start`; object, required)
      - `column` (`postV4AccountsByAccount_idPipelinesV1Validate_sql.response.422.diagnostics.span.start.column`; integer, required)
        - minimum: `0`
      - `line` (`postV4AccountsByAccount_idPipelinesV1Validate_sql.response.422.diagnostics.span.start.line`; integer, required)
        - minimum: `0`
- `errors` (`postV4AccountsByAccount_idPipelinesV1Validate_sql.response.422.errors`; array of object, required)
  - `code` (`postV4AccountsByAccount_idPipelinesV1Validate_sql.response.422.errors.code`; number, required)
  - `message` (`postV4AccountsByAccount_idPipelinesV1Validate_sql.response.422.errors.message`; string, required)
- `result` (`postV4AccountsByAccount_idPipelinesV1Validate_sql.response.422.result`; object, required, nullable)
- `success` (`postV4AccountsByAccount_idPipelinesV1Validate_sql.response.422.success`; boolean, required)
  - one of `false`

### 4XX

Indicates SQL validation failed.


Source: https://docs.cf-api-docs.workers.dev/api/pipelines/methods/validate-sql/index.md
