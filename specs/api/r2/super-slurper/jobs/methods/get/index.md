---
title: "Get job details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get job details

Path: API Reference › R2 › Super Slurper › Jobs

`GET /accounts/{account_id}/slurper/jobs/{job_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/slurper/jobs/{job_id}`

Retrieves detailed status and configuration for a specific R2 Super Slurper migration job.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`slurper-get-job.path.account_id`; string, required)
- `job_id` (`slurper-get-job.path.job_id`; string, required)

## Code samples

### cf CLI

```cf
cf r2 super-slurper jobs get <job-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/slurper/jobs/$JOB_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const job = await client.r2.superSlurper.jobs.get('job_id', { account_id: 'account_id' });

console.log(job.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
job = client.r2.super_slurper.jobs.get(
    job_id="job_id",
    account_id="account_id",
)
print(job.id)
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
  job, err := client.R2.SuperSlurper.Jobs.Get(
    context.TODO(),
    "job_id",
    r2.SuperSlurperJobGetParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", job.ID)
}

```

## Responses

### 200

Job details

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
  "result": {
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
}
```

- `errors` (`slurper-get-job.response.200.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`slurper-get-job.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`slurper-get-job.response.200.errors.message`; string, required)
- `messages` (`slurper-get-job.response.200.messages`; array of string, optional)
  - example: `[]`
- `success` (`slurper-get-job.response.200.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `true`
- `result` (`slurper-get-job.response.200.result`; object, optional)
  - `createdAt` (`slurper-get-job.response.200.result.createdAt`; string, optional)
  - `finishedAt` (`slurper-get-job.response.200.result.finishedAt`; string, optional, nullable)
  - `id` (`slurper-get-job.response.200.result.id`; string, optional)
  - `overwrite` (`slurper-get-job.response.200.result.overwrite`; boolean, optional)
  - `source` (`slurper-get-job.response.200.result.source`; one of, optional)
    - every option has:
      - `bucket` (`<option>.bucket`; string, optional)
      - `keys` (`<option>.keys`; array of string, optional, nullable)
      - `pathPrefix` (`<option>.pathPrefix`; string, optional, nullable)
    - one of the following, each adding:
      - `S3SourceResponseSchema` (`slurper-get-job.response.200.result.source.1`)
        - `endpoint` (`slurper-get-job.response.200.result.source.1.endpoint`; string, optional, nullable)
          - format: `uri`
        - `vendor` (`slurper-get-job.response.200.result.source.1.vendor`; string, optional)
          - one of `"s3"`
      - `GCSSourceResponseSchema` (`slurper-get-job.response.200.result.source.2`)
        - `vendor` (`slurper-get-job.response.200.result.source.2.vendor`; string, optional)
          - one of `"gcs"`
      - `R2SourceResponseSchema` (`slurper-get-job.response.200.result.source.3`)
        - `jurisdiction` (`slurper-get-job.response.200.result.source.3.jurisdiction`; string, optional, nullable)
          - one of `"default"`, `"eu"`, `"us"`, `"fedramp"`
        - `vendor` (`slurper-get-job.response.200.result.source.3.vendor`; string, optional)
          - one of `"r2"`
  - `status` (`slurper-get-job.response.200.result.status`; string, optional)
    - one of `"running"`, `"paused"`, `"aborted"`, `"completed"`
  - `target` (`slurper-get-job.response.200.result.target`; object, optional)
    - `bucket` (`slurper-get-job.response.200.result.target.bucket`; string, optional)
    - `jurisdiction` (`slurper-get-job.response.200.result.target.jurisdiction`; string, optional, nullable)
      - one of `"default"`, `"eu"`, `"us"`, `"fedramp"`
    - `vendor` (`slurper-get-job.response.200.result.target.vendor`; string, optional)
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

- `errors` (`slurper-get-job.response.4XX.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`slurper-get-job.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`slurper-get-job.response.4XX.errors.message`; string, required)
- `messages` (`slurper-get-job.response.4XX.messages`; array of string, optional)
  - example: `[]`
- `success` (`slurper-get-job.response.4XX.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/r2/super-slurper/jobs/methods/get/index.md
