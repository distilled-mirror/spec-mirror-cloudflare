---
title: "List transformers"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List transformers

Path: API Reference › Logpush › Transformers

`GET /accounts/{account_id}/logpush/transformers`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/logpush/transformers`

Lists all custom log transformers for an account.

Accepted token permissions (at least one required): `Logs Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get-accounts-account_id-logpush-transformers.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf logpush transformers list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/logpush/transformers \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const transformerListResponse of client.logpush.transformers.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(transformerListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.logpush.transformers.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.id)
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
  page, err := client.Logpush.Transformers.List(context.TODO(), logpush.TransformerListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

List transformers response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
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
  ]
}
```

- `errors` (`get-accounts-account_id-logpush-transformers.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`get-accounts-account_id-logpush-transformers.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-accounts-account_id-logpush-transformers.response.200.errors.message`; string, required)
  - `documentation_url` (`get-accounts-account_id-logpush-transformers.response.200.errors.documentation_url`; string, optional)
  - `source` (`get-accounts-account_id-logpush-transformers.response.200.errors.source`; object, optional)
    - `pointer` (`get-accounts-account_id-logpush-transformers.response.200.errors.source.pointer`; string, optional)
- `messages` (`get-accounts-account_id-logpush-transformers.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`get-accounts-account_id-logpush-transformers.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-accounts-account_id-logpush-transformers.response.200.messages.message`; string, required)
  - `documentation_url` (`get-accounts-account_id-logpush-transformers.response.200.messages.documentation_url`; string, optional)
  - `source` (`get-accounts-account_id-logpush-transformers.response.200.messages.source`; object, optional)
    - `pointer` (`get-accounts-account_id-logpush-transformers.response.200.messages.source.pointer`; string, optional)
- `success` (`get-accounts-account_id-logpush-transformers.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`get-accounts-account_id-logpush-transformers.response.200.result`; array of object, optional)
  - `associated_jobs` (`get-accounts-account_id-logpush-transformers.response.200.result.associated_jobs`; array of object, optional) — Logpush jobs that reference this transformer.
    - `id` (`get-accounts-account_id-logpush-transformers.response.200.result.associated_jobs.id`; integer, optional) — The logpush job ID.
      - example: `123`
    - `name` (`get-accounts-account_id-logpush-transformers.response.200.result.associated_jobs.name`; string, optional) — The logpush job destination name.
      - example: `"s3-export"`
    - `object_tag` (`get-accounts-account_id-logpush-transformers.response.200.result.associated_jobs.object_tag`; string, optional) — The zone or account tag.
      - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `object_type` (`get-accounts-account_id-logpush-transformers.response.200.result.associated_jobs.object_type`; string, optional) — Whether the job is zone-scoped or account-scoped.
      - one of `"zone"`, `"account"` · example: `"zone"`
  - `created_at` (`get-accounts-account_id-logpush-transformers.response.200.result.created_at`; string, optional) — When the transformer was created (RFC 3339).
    - format: `date-time` · example: `"2026-08-01T12:00:00Z"`
  - `dataset` (`get-accounts-account_id-logpush-transformers.response.200.result.dataset`; string, optional, nullable) — The dataset this transformer operates on, derived from the SQL query's FROM clause. Informational only. May be absent if the dataset cannot be determined from the query.
    - example: `"http_requests"`
  - `description` (`get-accounts-account_id-logpush-transformers.response.200.result.description`; string, optional) — Optional customer-provided description.
    - maxLength: `4096` · example: `"Redacts PII fields from HTTP request logs."`
  - `id` (`get-accounts-account_id-logpush-transformers.response.200.result.id`; integer, optional) — The transformer ID.
    - minimum: `1` · example: `42`
  - `name` (`get-accounts-account_id-logpush-transformers.response.200.result.name`; string, optional) — Customer-provided name for identification.
    - maxLength: `255` · example: `"redact-pii"`
  - `updated_at` (`get-accounts-account_id-logpush-transformers.response.200.result.updated_at`; string, optional) — When the transformer was last modified (RFC 3339).
    - format: `date-time` · example: `"2026-08-10T15:30:00Z"`

### 4XX

List transformers response failure.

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

- `errors` (`get-accounts-account_id-logpush-transformers.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`get-accounts-account_id-logpush-transformers.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`get-accounts-account_id-logpush-transformers.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`get-accounts-account_id-logpush-transformers.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/logpush/transformers/methods/list/index.md
