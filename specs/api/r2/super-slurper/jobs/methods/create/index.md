---
title: "Create a job"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a job

Path: API Reference › R2 › Super Slurper › Jobs

`POST /accounts/{account_id}/slurper/jobs`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/slurper/jobs`

Creates a new R2 Super Slurper migration job to transfer objects from a source bucket (e.g. S3, GCS, R2) to R2.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`slurper-create-job.path.account_id`; string, required)

## Request body

_Required._

- `overwrite` (`slurper-create-job.overwrite`; boolean, optional)
  - default: `true`
- `source` (`slurper-create-job.source`; r2-slurper\_SourceJobSchema, optional)
  - every option has:
    - `bucket` (`<option>.bucket`; string, required)
    - `keys` (`<option>.keys`; array of string, optional, nullable)
    - `pathPrefix` (`<option>.pathPrefix`; string, optional, nullable)
  - one of the following, each adding:
    - `r2-slurper_S3SourceSchema`
      - `secret` (`r2-slurper_S3SourceSchema.secret`; object, required)
        - `accessKeyId` (`r2-slurper_S3SourceSchema.secret.accessKeyId`; string, required)
        - `secretAccessKey` (`r2-slurper_S3SourceSchema.secret.secretAccessKey`; string, required)
      - `vendor` (`r2-slurper_S3SourceSchema.vendor`; string, required)
        - one of `"s3"`
      - `endpoint` (`r2-slurper_S3SourceSchema.endpoint`; string, optional, nullable) — Custom S3-compatible endpoint that must use https://.
        - format: `uri`
      - `region` (`r2-slurper_S3SourceSchema.region`; string, optional, nullable)
    - `r2-slurper_GCSSourceSchema`
      - `secret` (`r2-slurper_GCSSourceSchema.secret`; object, required)
        - `clientEmail` (`r2-slurper_GCSSourceSchema.secret.clientEmail`; string, required)
        - `privateKey` (`r2-slurper_GCSSourceSchema.secret.privateKey`; string, required)
      - `vendor` (`r2-slurper_GCSSourceSchema.vendor`; string, required)
        - one of `"gcs"`
    - `r2-slurper_R2SourceSchema`
      - `secret` (`r2-slurper_R2SourceSchema.secret`; object, required)
        - `accessKeyId` (`r2-slurper_R2SourceSchema.secret.accessKeyId`; string, required)
        - `secretAccessKey` (`r2-slurper_R2SourceSchema.secret.secretAccessKey`; string, required)
      - `vendor` (`r2-slurper_R2SourceSchema.vendor`; string, required)
        - one of `"r2"`
      - `jurisdiction` (`r2-slurper_R2SourceSchema.jurisdiction`; string, optional, nullable)
        - one of `"default"`, `"eu"`, `"us"`, `"fedramp"`
- `target` (`slurper-create-job.target`; object, optional)
  - `bucket` (`slurper-create-job.target.bucket`; string, required)
  - `secret` (`slurper-create-job.target.secret`; object, required)
    - `accessKeyId` (`slurper-create-job.target.secret.accessKeyId`; string, required)
    - `secretAccessKey` (`slurper-create-job.target.secret.secretAccessKey`; string, required)
  - `vendor` (`slurper-create-job.target.vendor`; string, required)
    - one of `"r2"`
  - `jurisdiction` (`slurper-create-job.target.jurisdiction`; string, optional, nullable)
    - one of `"default"`, `"eu"`, `"us"`, `"fedramp"`

## Example request

```json
{
  "overwrite": true,
  "source": {
    "bucket": "string",
    "endpoint": "http://example.com",
    "keys": [
      "string"
    ],
    "pathPrefix": "string",
    "region": "string",
    "secret": {
      "accessKeyId": "string",
      "secretAccessKey": "string"
    },
    "vendor": "s3"
  },
  "target": {
    "bucket": "string",
    "jurisdiction": "default",
    "secret": {
      "accessKeyId": "string",
      "secretAccessKey": "string"
    },
    "vendor": "r2"
  }
}
```

## Code samples

### cf CLI

```cf
cf r2 super-slurper jobs create
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/slurper/jobs \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const job = await client.r2.superSlurper.jobs.create({ account_id: 'account_id' });

console.log(job.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
job = client.r2.super_slurper.jobs.create(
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
  job, err := client.R2.SuperSlurper.Jobs.New(context.TODO(), r2.SuperSlurperJobNewParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", job.ID)
}

```

## Responses

### 201

Job created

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
    "id": "string"
  }
}
```

- `errors` (`slurper-create-job.response.201.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`slurper-create-job.response.201.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`slurper-create-job.response.201.errors.message`; string, required)
- `messages` (`slurper-create-job.response.201.messages`; array of string, optional)
  - example: `[]`
- `success` (`slurper-create-job.response.201.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `true`
- `result` (`slurper-create-job.response.201.result`; object, optional)
  - `id` (`slurper-create-job.response.201.result.id`; string, optional)

### 409

Maximum number of concurrent jobs has been reached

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

- `errors` (`slurper-create-job.response.409.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`slurper-create-job.response.409.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`slurper-create-job.response.409.errors.message`; string, required)
- `messages` (`slurper-create-job.response.409.messages`; array of string, optional)
  - example: `[]`
- `success` (`slurper-create-job.response.409.success`; boolean, optional) — Indicates if the API call was successful or not.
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

- `errors` (`slurper-create-job.response.4XX.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`slurper-create-job.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`slurper-create-job.response.4XX.errors.message`; string, required)
- `messages` (`slurper-create-job.response.4XX.messages`; array of string, optional)
  - example: `[]`
- `success` (`slurper-create-job.response.4XX.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/r2/super-slurper/jobs/methods/create/index.md
