---
title: "Check source connectivity"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Check source connectivity

Path: API Reference › R2 › Super Slurper › Connectivity Precheck

`PUT /accounts/{account_id}/slurper/source/connectivity-precheck`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/slurper/source/connectivity-precheck`

Check whether tokens are valid against the source bucket

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`slurper-check-source-connectivity.path.account_id`; string, required)

## Request body

_Required._

Every option has:

- `bucket` (`<option>.bucket`; string, required)
- `keys` (`<option>.keys`; array of string, optional, nullable)
- `pathPrefix` (`<option>.pathPrefix`; string, optional, nullable)

One of the following, each adding:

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

## Example request

```json
{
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
}
```

## Code samples

### cf CLI

```cf
cf r2 super-slurper connectivity-precheck source \
    --bucket <bucket> \
    --vendor <vendor>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/slurper/source/connectivity-precheck \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"bucket":"<bucket>","secret":{"accessKeyId":"<accessKeyId>","secretAccessKey":"<secretAccessKey>"},"vendor":"s3"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.r2.superSlurper.connectivityPrecheck.source({
  account_id: 'account_id',
  bucket: 'bucket',
  secret: { accessKeyId: 'accessKeyId', secretAccessKey: 'secretAccessKey' },
  vendor: 's3',
});

console.log(response.connectivityStatus);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.r2.super_slurper.connectivity_precheck.source(
    account_id="account_id",
    bucket="bucket",
    secret={
        "access_key_id": "accessKeyId",
        "secret_access_key": "secretAccessKey",
    },
    vendor="s3",
)
print(response.connectivity_status)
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
  response, err := client.R2.SuperSlurper.ConnectivityPrecheck.Source(context.TODO(), r2.SuperSlurperConnectivityPrecheckSourceParams{
    AccountID: cloudflare.F("account_id"),
    Body: r2.SuperSlurperConnectivityPrecheckSourceParamsBodyR2SlurperS3SourceSchema{
      Bucket: cloudflare.F("bucket"),
      Secret: cloudflare.F(r2.SuperSlurperConnectivityPrecheckSourceParamsBodyR2SlurperS3SourceSchemaSecret{
        AccessKeyID: cloudflare.F("accessKeyId"),
        SecretAccessKey: cloudflare.F("secretAccessKey"),
      }),
      Vendor: cloudflare.F(r2.SuperSlurperConnectivityPrecheckSourceParamsBodyR2SlurperS3SourceSchemaVendorS3),
    },
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ConnectivityStatus)
}

```

## Responses

### 200

Source connectivity checked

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
    "connectivityStatus": "success"
  }
}
```

- `errors` (`slurper-check-source-connectivity.response.200.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`slurper-check-source-connectivity.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`slurper-check-source-connectivity.response.200.errors.message`; string, required)
- `messages` (`slurper-check-source-connectivity.response.200.messages`; array of string, optional)
  - example: `[]`
- `success` (`slurper-check-source-connectivity.response.200.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `true`
- `result` (`slurper-check-source-connectivity.response.200.result`; object, optional)
  - `connectivityStatus` (`slurper-check-source-connectivity.response.200.result.connectivityStatus`; string, optional)
    - one of `"success"`, `"error"`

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

- `errors` (`slurper-check-source-connectivity.response.4XX.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`slurper-check-source-connectivity.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`slurper-check-source-connectivity.response.4XX.errors.message`; string, required)
- `messages` (`slurper-check-source-connectivity.response.4XX.messages`; array of string, optional)
  - example: `[]`
- `success` (`slurper-check-source-connectivity.response.4XX.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/r2/super-slurper/connectivity-precheck/methods/source/index.md
