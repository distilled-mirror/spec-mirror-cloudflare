---
title: "Get job progress"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get job progress

Path: API Reference › R2 › Super Slurper › Jobs

`GET /accounts/{account_id}/slurper/jobs/{job_id}/progress`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/slurper/jobs/{job_id}/progress`

Retrieves current progress metrics for an R2 Super Slurper migration job

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`slurper-get-job-progress.path.account_id`; string, required)
- `job_id` (`slurper-get-job-progress.path.job_id`; string, required)

## Code samples

### cf CLI

```cf
cf r2 super-slurper jobs progress <job-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/slurper/jobs/$JOB_ID/progress \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.r2.superSlurper.jobs.progress('job_id', { account_id: 'account_id' });

console.log(response.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.r2.super_slurper.jobs.progress(
    job_id="job_id",
    account_id="account_id",
)
print(response.id)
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
  response, err := client.R2.SuperSlurper.Jobs.Progress(
    context.TODO(),
    "job_id",
    r2.SuperSlurperJobProgressParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ID)
}

```

## Responses

### 200

Job progress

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
    "failedObjects": 0,
    "id": "string",
    "objects": 0,
    "skippedObjects": 0,
    "status": "running",
    "transferredObjects": 0
  }
}
```

- `errors` (`slurper-get-job-progress.response.200.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`slurper-get-job-progress.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`slurper-get-job-progress.response.200.errors.message`; string, required)
- `messages` (`slurper-get-job-progress.response.200.messages`; array of string, optional)
  - example: `[]`
- `success` (`slurper-get-job-progress.response.200.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `true`
- `result` (`slurper-get-job-progress.response.200.result`; object, optional)
  - `createdAt` (`slurper-get-job-progress.response.200.result.createdAt`; string, optional)
  - `failedObjects` (`slurper-get-job-progress.response.200.result.failedObjects`; integer, optional)
  - `id` (`slurper-get-job-progress.response.200.result.id`; string, optional)
  - `objects` (`slurper-get-job-progress.response.200.result.objects`; integer, optional)
  - `skippedObjects` (`slurper-get-job-progress.response.200.result.skippedObjects`; integer, optional)
  - `status` (`slurper-get-job-progress.response.200.result.status`; string, optional)
    - one of `"running"`, `"paused"`, `"aborted"`, `"completed"`
  - `transferredObjects` (`slurper-get-job-progress.response.200.result.transferredObjects`; integer, optional)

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

- `errors` (`slurper-get-job-progress.response.4XX.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`slurper-get-job-progress.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`slurper-get-job-progress.response.4XX.errors.message`; string, required)
- `messages` (`slurper-get-job-progress.response.4XX.messages`; array of string, optional)
  - example: `[]`
- `success` (`slurper-get-job-progress.response.4XX.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/r2/super-slurper/jobs/methods/progress/index.md
