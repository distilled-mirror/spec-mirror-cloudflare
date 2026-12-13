---
title: "Update transformer"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update transformer

Path: API Reference › Logpush › Transformers

`PUT /accounts/{account_id}/logpush/transformers/{transformer_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/logpush/transformers/{transformer_id}`

Updates an existing custom log transformer. When `code` is provided, the SQL query is validated and a new version is created. When `code` is omitted, only the name and description are updated. Omitting `description` clears the existing description.

Accepted token permissions (at least one required): `Logs Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`put-accounts-account_id-logpush-transformers-transformer_id.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `transformer_id` (`put-accounts-account_id-logpush-transformers-transformer_id.path.transformer_id`; integer, required) — The transformer ID.
  - minimum: `1` · example: `42`

## Request body

_Required._

- `name` (`put-accounts-account_id-logpush-transformers-transformer_id.name`; string, required) — Customer-provided name for identification.
  - maxLength: `255` · example: `"redact-pii"`
- `code` (`put-accounts-account_id-logpush-transformers-transformer_id.code`; string, optional) — The SQL transformer query. Maximum 32 KB. The query must contain a FROM clause referencing a valid logpush dataset.
  - maxLength: `32768` · example: `"SELECT ClientIP, RayID FROM http_requests"`
- `description` (`put-accounts-account_id-logpush-transformers-transformer_id.description`; string, optional) — Optional customer-provided description.
  - maxLength: `4096` · example: `"Redacts PII fields from HTTP request logs."`

## Example request

```json
{
  "code": "SELECT ClientIP, RayID FROM http_requests",
  "description": "Redacts PII fields from HTTP request logs.",
  "name": "redact-pii"
}
```

## Code samples

### cf CLI

```cf
cf logpush transformers update <transformer-id> \
    --name <name>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/logpush/transformers/$TRANSFORMER_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"redact-pii"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const transformer = await client.logpush.transformers.update(42, {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  name: 'redact-pii',
});

console.log(transformer.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
transformer = client.logpush.transformers.update(
    transformer_id=42,
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    name="redact-pii",
)
print(transformer.id)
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
  transformer, err := client.Logpush.Transformers.Update(
    context.TODO(),
    int64(42),
    logpush.TransformerUpdateParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Name: cloudflare.F("redact-pii"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", transformer.ID)
}

```

## Responses

### 200

Update transformer response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "associated_jobs": [
      {
        "id": 123,
        "name": "s3-export",
        "object_tag": "023e105f4ecef8ad9ca31a8372d0c353",
        "object_type": "zone"
      }
    ],
    "created_at": "2026-08-01T12:00:00Z",
    "dataset": "http_requests",
    "description": "Redacts PII fields from HTTP request logs.",
    "id": 42,
    "name": "redact-pii",
    "updated_at": "2026-08-10T15:30:00Z"
  }
}
```

- `errors` (`put-accounts-account_id-logpush-transformers-transformer_id.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`put-accounts-account_id-logpush-transformers-transformer_id.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`put-accounts-account_id-logpush-transformers-transformer_id.response.200.errors.message`; string, required)
  - `documentation_url` (`put-accounts-account_id-logpush-transformers-transformer_id.response.200.errors.documentation_url`; string, optional)
  - `source` (`put-accounts-account_id-logpush-transformers-transformer_id.response.200.errors.source`; object, optional)
    - `pointer` (`put-accounts-account_id-logpush-transformers-transformer_id.response.200.errors.source.pointer`; string, optional)
- `messages` (`put-accounts-account_id-logpush-transformers-transformer_id.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`put-accounts-account_id-logpush-transformers-transformer_id.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`put-accounts-account_id-logpush-transformers-transformer_id.response.200.messages.message`; string, required)
  - `documentation_url` (`put-accounts-account_id-logpush-transformers-transformer_id.response.200.messages.documentation_url`; string, optional)
  - `source` (`put-accounts-account_id-logpush-transformers-transformer_id.response.200.messages.source`; object, optional)
    - `pointer` (`put-accounts-account_id-logpush-transformers-transformer_id.response.200.messages.source.pointer`; string, optional)
- `success` (`put-accounts-account_id-logpush-transformers-transformer_id.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`put-accounts-account_id-logpush-transformers-transformer_id.response.200.result`; object, optional)
  - `associated_jobs` (`put-accounts-account_id-logpush-transformers-transformer_id.response.200.result.associated_jobs`; array of object, optional) — Logpush jobs that reference this transformer.
    - `id` (`put-accounts-account_id-logpush-transformers-transformer_id.response.200.result.associated_jobs.id`; integer, optional) — The logpush job ID.
      - example: `123`
    - `name` (`put-accounts-account_id-logpush-transformers-transformer_id.response.200.result.associated_jobs.name`; string, optional) — The logpush job destination name.
      - example: `"s3-export"`
    - `object_tag` (`put-accounts-account_id-logpush-transformers-transformer_id.response.200.result.associated_jobs.object_tag`; string, optional) — The zone or account tag.
      - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `object_type` (`put-accounts-account_id-logpush-transformers-transformer_id.response.200.result.associated_jobs.object_type`; string, optional) — Whether the job is zone-scoped or account-scoped.
      - one of `"zone"`, `"account"` · example: `"zone"`
  - `created_at` (`put-accounts-account_id-logpush-transformers-transformer_id.response.200.result.created_at`; string, optional) — When the transformer was created (RFC 3339).
    - format: `date-time` · example: `"2026-08-01T12:00:00Z"`
  - `dataset` (`put-accounts-account_id-logpush-transformers-transformer_id.response.200.result.dataset`; string, optional, nullable) — The dataset this transformer operates on, derived from the SQL query's FROM clause. Informational only. May be absent if the dataset cannot be determined from the query.
    - example: `"http_requests"`
  - `description` (`put-accounts-account_id-logpush-transformers-transformer_id.response.200.result.description`; string, optional) — Optional customer-provided description.
    - maxLength: `4096` · example: `"Redacts PII fields from HTTP request logs."`
  - `id` (`put-accounts-account_id-logpush-transformers-transformer_id.response.200.result.id`; integer, optional) — The transformer ID.
    - minimum: `1` · example: `42`
  - `name` (`put-accounts-account_id-logpush-transformers-transformer_id.response.200.result.name`; string, optional) — Customer-provided name for identification.
    - maxLength: `255` · example: `"redact-pii"`
  - `updated_at` (`put-accounts-account_id-logpush-transformers-transformer_id.response.200.result.updated_at`; string, optional) — When the transformer was last modified (RFC 3339).
    - format: `date-time` · example: `"2026-08-10T15:30:00Z"`

### 4XX

Update transformer response failure.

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

- `errors` (`put-accounts-account_id-logpush-transformers-transformer_id.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`put-accounts-account_id-logpush-transformers-transformer_id.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`put-accounts-account_id-logpush-transformers-transformer_id.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`put-accounts-account_id-logpush-transformers-transformer_id.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/logpush/transformers/methods/update/index.md
