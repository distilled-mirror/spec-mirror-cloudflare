---
title: "Check target connectivity"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Check target connectivity

Path: API Reference › R2 › Super Slurper › Connectivity Precheck

`PUT /accounts/{account_id}/slurper/target/connectivity-precheck`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/slurper/target/connectivity-precheck`

Check whether tokens are valid against the target bucket

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`slurper-check-target-connectivity.path.account_id`; string, required)

## Request body

_Required._

- `bucket` (`slurper-check-target-connectivity.bucket`; string, required)
- `secret` (`slurper-check-target-connectivity.secret`; object, required)
  - `accessKeyId` (`slurper-check-target-connectivity.secret.accessKeyId`; string, required)
  - `secretAccessKey` (`slurper-check-target-connectivity.secret.secretAccessKey`; string, required)
- `vendor` (`slurper-check-target-connectivity.vendor`; string, required)
  - one of `"r2"`
- `jurisdiction` (`slurper-check-target-connectivity.jurisdiction`; string, optional, nullable)
  - one of `"default"`, `"eu"`, `"us"`, `"fedramp"`

## Example request

```json
{
  "bucket": "string",
  "jurisdiction": "default",
  "secret": {
    "accessKeyId": "string",
    "secretAccessKey": "string"
  },
  "vendor": "r2"
}
```

## Code samples

### cf CLI

```cf
cf r2 super-slurper connectivity-precheck target \
    --bucket <bucket> \
    --secret-access-key-id <secret-access-key-id> \
    --secret-secret-access-key <secret-secret-access-key> \
    --vendor <vendor>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/slurper/target/connectivity-precheck \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"bucket":"<bucket>","secret":{"accessKeyId":"<accessKeyId>","secretAccessKey":"<secretAccessKey>"},"vendor":"r2"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.r2.superSlurper.connectivityPrecheck.target({
  account_id: 'account_id',
  bucket: 'bucket',
  secret: { accessKeyId: 'accessKeyId', secretAccessKey: 'secretAccessKey' },
  vendor: 'r2',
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
response = client.r2.super_slurper.connectivity_precheck.target(
    account_id="account_id",
    bucket="bucket",
    secret={
        "access_key_id": "accessKeyId",
        "secret_access_key": "secretAccessKey",
    },
    vendor="r2",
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
  response, err := client.R2.SuperSlurper.ConnectivityPrecheck.Target(context.TODO(), r2.SuperSlurperConnectivityPrecheckTargetParams{
    AccountID: cloudflare.F("account_id"),
    Bucket: cloudflare.F("bucket"),
    Secret: cloudflare.F(r2.SuperSlurperConnectivityPrecheckTargetParamsSecret{
      AccessKeyID: cloudflare.F("accessKeyId"),
      SecretAccessKey: cloudflare.F("secretAccessKey"),
    }),
    Vendor: cloudflare.F(r2.ProviderR2),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ConnectivityStatus)
}

```

## Responses

### 200

Target connectivity checked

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

- `errors` (`slurper-check-target-connectivity.response.200.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`slurper-check-target-connectivity.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`slurper-check-target-connectivity.response.200.errors.message`; string, required)
- `messages` (`slurper-check-target-connectivity.response.200.messages`; array of string, optional)
  - example: `[]`
- `success` (`slurper-check-target-connectivity.response.200.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `true`
- `result` (`slurper-check-target-connectivity.response.200.result`; object, optional)
  - `connectivityStatus` (`slurper-check-target-connectivity.response.200.result.connectivityStatus`; string, optional)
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

- `errors` (`slurper-check-target-connectivity.response.4XX.errors`; array of object, optional)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
  - `code` (`slurper-check-target-connectivity.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`slurper-check-target-connectivity.response.4XX.errors.message`; string, required)
- `messages` (`slurper-check-target-connectivity.response.4XX.messages`; array of string, optional)
  - example: `[]`
- `success` (`slurper-check-target-connectivity.response.4XX.success`; boolean, optional) — Indicates if the API call was successful or not.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/r2/super-slurper/connectivity-precheck/methods/target/index.md
