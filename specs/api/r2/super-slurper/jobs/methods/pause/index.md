---
title: "Pause a job"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Pause a job

Path: API Reference › R2 › Super Slurper › Jobs

`PUT /accounts/{account_id}/slurper/jobs/{job_id}/pause`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/slurper/jobs/{job_id}/pause`

Pauses a running R2 Super Slurper migration job. The job can be resumed later to continue transferring.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`slurper-pause-job.path.account_id`; string, required)
- `job_id` (`slurper-pause-job.path.job_id`; string, required)

## Code samples

### cf CLI

```cf
cf r2 super-slurper jobs pause <job-id>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/slurper/jobs/$JOB_ID/pause \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.r2.superSlurper.jobs.pause('job_id', { account_id: 'account_id' });

console.log(response);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.r2.super_slurper.jobs.pause(
    job_id="job_id",
    account_id="account_id",
)
print(response)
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
  response, err := client.R2.SuperSlurper.Jobs.Pause(
    context.TODO(),
    "job_id",
    r2.SuperSlurperJobPauseParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response)
}

```

## Responses

### 200

Job paused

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
  "result": "string"
}
```

- `errors` (`slurper-pause-job.response.200.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`slurper-pause-job.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`slurper-pause-job.response.200.errors.message`; string, required)
- `messages` (`slurper-pause-job.response.200.messages`; array of string, optional)
  - example: `[]`
- `success` (`slurper-pause-job.response.200.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `true`
- `result` (`slurper-pause-job.response.200.result`; string, optional)

### 409

Job is not paused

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

- `errors` (`slurper-pause-job.response.409.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`slurper-pause-job.response.409.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`slurper-pause-job.response.409.errors.message`; string, required)
- `messages` (`slurper-pause-job.response.409.messages`; array of string, optional)
  - example: `[]`
- `success` (`slurper-pause-job.response.409.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `false` · example: `false`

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

- `errors` (`slurper-pause-job.response.4XX.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`slurper-pause-job.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`slurper-pause-job.response.4XX.errors.message`; string, required)
- `messages` (`slurper-pause-job.response.4XX.messages`; array of string, optional)
  - example: `[]`
- `success` (`slurper-pause-job.response.4XX.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/r2/super-slurper/jobs/methods/pause/index.md
