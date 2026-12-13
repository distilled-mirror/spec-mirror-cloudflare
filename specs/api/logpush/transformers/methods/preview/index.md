---
title: "Preview transformer"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Preview transformer

Path: API Reference › Logpush › Transformers

`POST /accounts/{account_id}/logpush/transformers/preview`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/logpush/transformers/preview`

Executes a SQL transformer against a single input record and returns the transformed output. This is a stateless endpoint — nothing is persisted.

Accepted token permissions (at least one required): `Logs Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post-accounts-account_id-logpush-transformers-preview.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `input` (`post-accounts-account_id-logpush-transformers-preview.input`; object, required) — A single log record to transform (JSON object).
  - example: `{"ClientIP":"198.51.100.1","ClientRequestHost":"example.com","EdgeStartTimestamp":1722513600000000000,"RayID":"abcdef1234567890"}`
- `sql` (`post-accounts-account_id-logpush-transformers-preview.sql`; string, required) — The SQL transformer query. Maximum 32 KB. The query must contain a FROM clause referencing a valid logpush dataset.
  - maxLength: `32768` · example: `"SELECT ClientIP, RayID FROM http_requests"`

## Example request

```json
{
  "input": {
    "ClientIP": "198.51.100.1",
    "ClientRequestHost": "example.com",
    "EdgeStartTimestamp": 1722513600000000000,
    "RayID": "abcdef1234567890"
  },
  "sql": "SELECT ClientIP, RayID FROM http_requests"
}
```

## Code samples

### cf CLI

```cf
cf logpush transformers preview \
    --input <input> \
    --sql <sql>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/logpush/transformers/preview \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"input":{"ClientIP":"198.51.100.1","ClientRequestHost":"example.com","EdgeStartTimestamp":1722513600000000000,"RayID":"abcdef1234567890"},"sql":"SELECT ClientIP, RayID FROM http_requests"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const transformerPreviewResponse of client.logpush.transformers.preview({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  input: {
    ClientIP: 'bar',
    ClientRequestHost: 'bar',
    EdgeStartTimestamp: 'bar',
    RayID: 'bar',
  },
  sql: 'SELECT ClientIP, RayID FROM http_requests',
})) {
  console.log(transformerPreviewResponse);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.logpush.transformers.preview(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    input={
        "ClientIP": "bar",
        "ClientRequestHost": "bar",
        "EdgeStartTimestamp": "bar",
        "RayID": "bar",
    },
    sql="SELECT ClientIP, RayID FROM http_requests",
)
page = page.result[0]
print(page)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/logpush"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Logpush.Transformers.Preview(context.TODO(), logpush.TransformerPreviewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Input: cloudflare.F(map[string]interface{}{
    "ClientIP": "bar",
    "ClientRequestHost": "bar",
    "EdgeStartTimestamp": "bar",
    "RayID": "bar",
    }),
    Sql: cloudflare.F("SELECT ClientIP, RayID FROM http_requests"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Preview transformer response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "ClientIP": "198.51.100.1",
      "RayID": "abcdef1234567890"
    }
  ]
}
```

- `errors` (`post-accounts-account_id-logpush-transformers-preview.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`post-accounts-account_id-logpush-transformers-preview.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`post-accounts-account_id-logpush-transformers-preview.response.200.errors.message`; string, required)
  - `documentation_url` (`post-accounts-account_id-logpush-transformers-preview.response.200.errors.documentation_url`; string, optional)
  - `source` (`post-accounts-account_id-logpush-transformers-preview.response.200.errors.source`; object, optional)
    - `pointer` (`post-accounts-account_id-logpush-transformers-preview.response.200.errors.source.pointer`; string, optional)
- `messages` (`post-accounts-account_id-logpush-transformers-preview.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`post-accounts-account_id-logpush-transformers-preview.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`post-accounts-account_id-logpush-transformers-preview.response.200.messages.message`; string, required)
  - `documentation_url` (`post-accounts-account_id-logpush-transformers-preview.response.200.messages.documentation_url`; string, optional)
  - `source` (`post-accounts-account_id-logpush-transformers-preview.response.200.messages.source`; object, optional)
    - `pointer` (`post-accounts-account_id-logpush-transformers-preview.response.200.messages.source.pointer`; string, optional)
- `success` (`post-accounts-account_id-logpush-transformers-preview.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`post-accounts-account_id-logpush-transformers-preview.response.200.result`; array of object, optional, nullable) — An array of transformed log records. Queries that produce multiple rows from a single input (e.g. via UNNEST) return one object per output row. Null if the query filtered out the input record.
  - example: `[{"ClientIP":"198.51.100.1","RayID":"abcdef1234567890"}]`

### 4XX

Preview transformer response failure.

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

- `errors` (`post-accounts-account_id-logpush-transformers-preview.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`post-accounts-account_id-logpush-transformers-preview.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`post-accounts-account_id-logpush-transformers-preview.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`post-accounts-account_id-logpush-transformers-preview.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/logpush/transformers/methods/preview/index.md
