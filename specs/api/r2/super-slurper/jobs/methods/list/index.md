---
title: "List jobs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List jobs

Path: API Reference › R2 › Super Slurper › Jobs

`GET /accounts/{account_id}/slurper/jobs`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/slurper/jobs`

Lists all R2 Super Slurper migration jobs for the account with their status.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`slurper-list-jobs.path.account_id`; string, required)

## Query parameters

- `limit` (`slurper-list-jobs.query.limit`; integer, optional)
  - maximum: `50`
- `offset` (`slurper-list-jobs.query.offset`; integer, optional)

## Code samples

### cf CLI

```cf
cf r2 super-slurper jobs list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/slurper/jobs \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const jobListResponse of client.r2.superSlurper.jobs.list({
  account_id: 'account_id',
})) {
  console.log(jobListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.r2.super_slurper.jobs.list(
    account_id="account_id",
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
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/r2"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.R2.SuperSlurper.Jobs.List(context.TODO(), r2.SuperSlurperJobListParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

A list of jobs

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
  "success": true,
  "result": [
    {
      "createdAt": "string",
      "finishedAt": "string",
      "id": "string",
      "overwrite": true,
      "source": {
        "bucket": "string",
        "endpoint": "http://example.com",
        "keys": [
          "string"
        ],
        "pathPrefix": "string",
        "vendor": "s3"
      },
      "status": "running",
      "target": {
        "bucket": "string",
        "jurisdiction": "default",
        "vendor": "r2"
      }
    }
  ]
}
```

- `errors` (`slurper-list-jobs.response.200.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`slurper-list-jobs.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`slurper-list-jobs.response.200.errors.message`; string, required)
- `messages` (`slurper-list-jobs.response.200.messages`; array of string, optional)
  - example: `[]`
- `success` (`slurper-list-jobs.response.200.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `true`
- `result` (`slurper-list-jobs.response.200.result`; array of object, optional)
  - `createdAt` (`slurper-list-jobs.response.200.result.createdAt`; string, optional)
  - `finishedAt` (`slurper-list-jobs.response.200.result.finishedAt`; string, optional, nullable)
  - `id` (`slurper-list-jobs.response.200.result.id`; string, optional)
  - `overwrite` (`slurper-list-jobs.response.200.result.overwrite`; boolean, optional)
  - `source` (`slurper-list-jobs.response.200.result.source`; one of, optional)
    - every option has:
      - `bucket` (`<option>.bucket`; string, optional)
      - `keys` (`<option>.keys`; array of string, optional, nullable)
      - `pathPrefix` (`<option>.pathPrefix`; string, optional, nullable)
    - one of the following, each adding:
      - `S3SourceResponseSchema` (`slurper-list-jobs.response.200.result.source.1`)
        - `endpoint` (`slurper-list-jobs.response.200.result.source.1.endpoint`; string, optional, nullable)
          - format: `uri`
        - `vendor` (`slurper-list-jobs.response.200.result.source.1.vendor`; string, optional)
          - one of `"s3"`
      - `GCSSourceResponseSchema` (`slurper-list-jobs.response.200.result.source.2`)
        - `vendor` (`slurper-list-jobs.response.200.result.source.2.vendor`; string, optional)
          - one of `"gcs"`
      - `R2SourceResponseSchema` (`slurper-list-jobs.response.200.result.source.3`)
        - `jurisdiction` (`slurper-list-jobs.response.200.result.source.3.jurisdiction`; string, optional, nullable)
          - one of `"default"`, `"eu"`, `"us"`, `"fedramp"`
        - `vendor` (`slurper-list-jobs.response.200.result.source.3.vendor`; string, optional)
          - one of `"r2"`
  - `status` (`slurper-list-jobs.response.200.result.status`; string, optional)
    - one of `"running"`, `"paused"`, `"aborted"`, `"completed"`
  - `target` (`slurper-list-jobs.response.200.result.target`; object, optional)
    - `bucket` (`slurper-list-jobs.response.200.result.target.bucket`; string, optional)
    - `jurisdiction` (`slurper-list-jobs.response.200.result.target.jurisdiction`; string, optional, nullable)
      - one of `"default"`, `"eu"`, `"us"`, `"fedramp"`
    - `vendor` (`slurper-list-jobs.response.200.result.target.vendor`; string, optional)
      - one of `"r2"`

### 4XX

Failure response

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
  "success": false
}
```

- `errors` (`slurper-list-jobs.response.4XX.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`slurper-list-jobs.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`slurper-list-jobs.response.4XX.errors.message`; string, required)
- `messages` (`slurper-list-jobs.response.4XX.messages`; array of string, optional)
  - example: `[]`
- `success` (`slurper-list-jobs.response.4XX.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/r2/super-slurper/jobs/methods/list/index.md
