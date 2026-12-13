---
title: "Get job logs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get job logs

Path: API Reference › R2 › Super Slurper › Jobs › Logs

`GET /accounts/{account_id}/slurper/jobs/{job_id}/logs`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/slurper/jobs/{job_id}/logs`

Gets log entries for an R2 Super Slurper migration job, showing migration status changes, errors, etc.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`slurper-get-job-logs.path.account_id`; string, required)
- `job_id` (`slurper-get-job-logs.path.job_id`; string, required)

## Query parameters

- `limit` (`slurper-get-job-logs.query.limit`; integer, optional)
  - maximum: `50`
- `offset` (`slurper-get-job-logs.query.offset`; integer, optional)

## Code samples

### cf CLI

```cf
cf r2 super-slurper jobs logs list \
    --job-id <job-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/slurper/jobs/$JOB_ID/logs \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const logListResponse of client.r2.superSlurper.jobs.logs.list('job_id', {
  account_id: 'account_id',
})) {
  console.log(logListResponse.createdAt);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.r2.super_slurper.jobs.logs.list(
    job_id="job_id",
    account_id="account_id",
)
page = page.result[0]
print(page.created_at)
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
  page, err := client.R2.SuperSlurper.Jobs.Logs.List(
    context.TODO(),
    "job_id",
    r2.SuperSlurperJobLogListParams{
      AccountID: cloudflare.F("account_id"),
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

Job logs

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
      "job": "string",
      "logType": "migrationStart",
      "message": "string",
      "objectKey": "string"
    }
  ]
}
```

- `errors` (`slurper-get-job-logs.response.200.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`slurper-get-job-logs.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`slurper-get-job-logs.response.200.errors.message`; string, required)
- `messages` (`slurper-get-job-logs.response.200.messages`; array of string, optional)
  - example: `[]`
- `success` (`slurper-get-job-logs.response.200.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `true`
- `result` (`slurper-get-job-logs.response.200.result`; array of object, optional)
  - `createdAt` (`slurper-get-job-logs.response.200.result.createdAt`; string, optional)
  - `job` (`slurper-get-job-logs.response.200.result.job`; string, optional)
  - `logType` (`slurper-get-job-logs.response.200.result.logType`; string, optional)
    - one of `"migrationStart"`, `"migrationComplete"`, `"migrationAbort"`, `"migrationError"`, `"migrationPause"`, `"migrationResume"`, `"migrationErrorFailedContinuation"`, `"importErrorRetryExhaustion"`, `"importSkippedStorageClass"`, `"importSkippedOversized"`, `"importSkippedEmptyObject"`, `"importSkippedUnsupportedContentType"`, `"importSkippedExcludedContentType"`, `"importSkippedInvalidMedia"`, `"importSkippedRequiresRetrieval"`
  - `message` (`slurper-get-job-logs.response.200.result.message`; string, optional, nullable)
  - `objectKey` (`slurper-get-job-logs.response.200.result.objectKey`; string, optional, nullable)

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

- `errors` (`slurper-get-job-logs.response.4XX.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`slurper-get-job-logs.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`slurper-get-job-logs.response.4XX.errors.message`; string, required)
- `messages` (`slurper-get-job-logs.response.4XX.messages`; array of string, optional)
  - example: `[]`
- `success` (`slurper-get-job-logs.response.4XX.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/r2/super-slurper/jobs/logs/methods/list/index.md
