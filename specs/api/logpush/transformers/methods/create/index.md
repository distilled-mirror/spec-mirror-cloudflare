---
title: "Create transformer"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create transformer

Path: API Reference › Logpush › Transformers

`POST /accounts/{account_id}/logpush/transformers`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/logpush/transformers`

Creates a new custom log transformer for an account.

Accepted token permissions (at least one required): `Logs Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post-accounts-account_id-logpush-transformers.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `code` (`post-accounts-account_id-logpush-transformers.code`; string, required) — The SQL transformer query. Maximum 32 KB. The query must contain a FROM clause referencing a valid logpush dataset.
  - maxLength: `32768` · example: `"SELECT ClientIP, RayID FROM http_requests"`
- `name` (`post-accounts-account_id-logpush-transformers.name`; string, required) — Customer-provided name for identification.
  - maxLength: `255` · example: `"redact-pii"`
- `description` (`post-accounts-account_id-logpush-transformers.description`; string, optional) — Optional customer-provided description.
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
cf logpush transformers create \
    --code <code> \
    --name <name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/logpush/transformers \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"code":"SELECT ClientIP, RayID FROM http_requests","name":"redact-pii"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const transformer = await client.logpush.transformers.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  code: 'SELECT ClientIP, RayID FROM http_requests',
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
transformer = client.logpush.transformers.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    code="SELECT ClientIP, RayID FROM http_requests",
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
  transformer, err := client.Logpush.Transformers.New(context.TODO(), logpush.TransformerNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Code: cloudflare.F("SELECT ClientIP, RayID FROM http_requests"),
    Name: cloudflare.F("redact-pii"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", transformer.ID)
}

```

## Responses

### 201

Create transformer response.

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

- `errors` (`post-accounts-account_id-logpush-transformers.response.201.errors`; array of object, required)
  - example: `[]`
  - `code` (`post-accounts-account_id-logpush-transformers.response.201.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`post-accounts-account_id-logpush-transformers.response.201.errors.message`; string, required)
  - `documentation_url` (`post-accounts-account_id-logpush-transformers.response.201.errors.documentation_url`; string, optional)
  - `source` (`post-accounts-account_id-logpush-transformers.response.201.errors.source`; object, optional)
    - `pointer` (`post-accounts-account_id-logpush-transformers.response.201.errors.source.pointer`; string, optional)
- `messages` (`post-accounts-account_id-logpush-transformers.response.201.messages`; array of object, required)
  - example: `[]`
  - `code` (`post-accounts-account_id-logpush-transformers.response.201.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`post-accounts-account_id-logpush-transformers.response.201.messages.message`; string, required)
  - `documentation_url` (`post-accounts-account_id-logpush-transformers.response.201.messages.documentation_url`; string, optional)
  - `source` (`post-accounts-account_id-logpush-transformers.response.201.messages.source`; object, optional)
    - `pointer` (`post-accounts-account_id-logpush-transformers.response.201.messages.source.pointer`; string, optional)
- `success` (`post-accounts-account_id-logpush-transformers.response.201.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`post-accounts-account_id-logpush-transformers.response.201.result`; object, optional)
  - `associated_jobs` (`post-accounts-account_id-logpush-transformers.response.201.result.associated_jobs`; array of object, optional) — Logpush jobs that reference this transformer.
    - `id` (`post-accounts-account_id-logpush-transformers.response.201.result.associated_jobs.id`; integer, optional) — The logpush job ID.
      - example: `123`
    - `name` (`post-accounts-account_id-logpush-transformers.response.201.result.associated_jobs.name`; string, optional) — The logpush job destination name.
      - example: `"s3-export"`
    - `object_tag` (`post-accounts-account_id-logpush-transformers.response.201.result.associated_jobs.object_tag`; string, optional) — The zone or account tag.
      - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `object_type` (`post-accounts-account_id-logpush-transformers.response.201.result.associated_jobs.object_type`; string, optional) — Whether the job is zone-scoped or account-scoped.
      - one of `"zone"`, `"account"` · example: `"zone"`
  - `created_at` (`post-accounts-account_id-logpush-transformers.response.201.result.created_at`; string, optional) — When the transformer was created (RFC 3339).
    - format: `date-time` · example: `"2026-08-01T12:00:00Z"`
  - `dataset` (`post-accounts-account_id-logpush-transformers.response.201.result.dataset`; string, optional, nullable) — The dataset this transformer operates on, derived from the SQL query's FROM clause. Informational only. May be absent if the dataset cannot be determined from the query.
    - example: `"http_requests"`
  - `description` (`post-accounts-account_id-logpush-transformers.response.201.result.description`; string, optional) — Optional customer-provided description.
    - maxLength: `4096` · example: `"Redacts PII fields from HTTP request logs."`
  - `id` (`post-accounts-account_id-logpush-transformers.response.201.result.id`; integer, optional) — The transformer ID.
    - minimum: `1` · example: `42`
  - `name` (`post-accounts-account_id-logpush-transformers.response.201.result.name`; string, optional) — Customer-provided name for identification.
    - maxLength: `255` · example: `"redact-pii"`
  - `updated_at` (`post-accounts-account_id-logpush-transformers.response.201.result.updated_at`; string, optional) — When the transformer was last modified (RFC 3339).
    - format: `date-time` · example: `"2026-08-10T15:30:00Z"`

### 4XX

Create transformer response failure.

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

- `errors` (`post-accounts-account_id-logpush-transformers.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`post-accounts-account_id-logpush-transformers.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`post-accounts-account_id-logpush-transformers.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`post-accounts-account_id-logpush-transformers.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/logpush/transformers/methods/create/index.md
