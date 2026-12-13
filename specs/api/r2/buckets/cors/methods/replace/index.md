---
title: "Set Bucket CORS Policy"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Set Bucket CORS Policy

Path: API Reference › R2 › Buckets › CORS

`PUT /accounts/{account_id}/r2/buckets/{bucket_name}/cors`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/r2/buckets/{bucket_name}/cors`

Replaces the Cross-Origin Resource Sharing (CORS) rules for an R2 bucket. Rules specify which origins, methods, and headers are allowed for browser requests to objects in the bucket.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `bucket_name` (`r2-put-bucket-cors-policy.path.bucket_name`; string, required) — Name of the bucket.
  - maxLength: `64` · minLength: `3` · pattern: `^[a-z0-9][a-z0-9-]*[a-z0-9]` · example: `"example-bucket"`
- `account_id` (`r2-put-bucket-cors-policy.path.account_id`; string, required) — Cloudflare account ID that owns the R2 resource.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Header parameters

- `cf-r2-jurisdiction` (`r2-put-bucket-cors-policy.header.cf-r2-jurisdiction`; string, optional) — Jurisdiction where objects in this bucket are guaranteed to be stored.
  - one of `"default"`, `"eu"`, `"us"`, `"fedramp"`, `"fedramp-high"` · default: `"default"`

## Request body

_Required._

- `rules` (`r2-put-bucket-cors-policy.rules`; array of object, optional)
  - `allowed` (`r2-put-bucket-cors-policy.rules.allowed`; object, required) — Object specifying allowed origins, methods and headers for this CORS rule.
    - `methods` (`r2-put-bucket-cors-policy.rules.allowed.methods`; array of string, required) — Specifies the value for the Access-Control-Allow-Methods header R2 sets when requesting objects in a bucket from a browser.
      - one of `"GET"`, `"PUT"`, `"POST"`, `"DELETE"`, `"HEAD"`
    - `origins` (`r2-put-bucket-cors-policy.rules.allowed.origins`; array of string, required) — Specifies the value for the Access-Control-Allow-Origin header R2 sets when requesting objects in a bucket from a browser.
    - `headers` (`r2-put-bucket-cors-policy.rules.allowed.headers`; array of string, optional) — Specifies the value for the Access-Control-Allow-Headers header R2 sets when requesting objects in this bucket from a browser. Cross-origin requests that include custom headers (e.g. x-user-id) should specify these headers as AllowedHeaders.
  - `exposeHeaders` (`r2-put-bucket-cors-policy.rules.exposeHeaders`; array of string, optional) — Specifies the headers that can be exposed back, and accessed by, the JavaScript making the cross-origin request. If you need to access headers beyond the safelisted response headers, such as Content-Encoding or cf-cache-status, you must specify it here.
  - `id` (`r2-put-bucket-cors-policy.rules.id`; string, optional) — Identifier for this rule.
    - example: `"Allow Local Development"`
  - `maxAgeSeconds` (`r2-put-bucket-cors-policy.rules.maxAgeSeconds`; number, optional) — Specifies the amount of time (in seconds) browsers are allowed to cache CORS preflight responses. Browsers may limit this to 2 hours or less, even if the maximum value (86400) is specified.
    - example: `3600`

## Example request

```json
{
  "rules": [
    {
      "allowed": {
        "headers": [
          "x-requested-by"
        ],
        "methods": [
          "GET"
        ],
        "origins": [
          "http://localhost:3000"
        ]
      },
      "exposeHeaders": [
        "Content-Encoding"
      ],
      "id": "Allow Local Development",
      "maxAgeSeconds": 3600
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf r2 buckets cors replace <bucket-name>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/r2/buckets/$BUCKET_NAME/cors \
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

const cors = await client.r2.buckets.cors.update('example-bucket', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(cors);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
cors = client.r2.buckets.cors.update(
    bucket_name="example-bucket",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(cors)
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
  cors, err := client.R2.Buckets.CORS.Update(
    context.TODO(),
    "example-bucket",
    r2.BucketCORSUpdateParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", cors)
}

```

### Terraform

```terraform
resource "cloudflare_r2_bucket_cors" "example_r2_bucket_cors" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  bucket_name = "example-bucket"
  rules = [{
    allowed = {
      methods = ["GET"]
      origins = ["http://localhost:3000"]
      headers = ["x-requested-by"]
    }
    id = "Allow Local Development"
    expose_headers = ["Content-Encoding"]
    max_age_seconds = 3600
  }]
}
```

## Responses

### 200

Success Response.

#### Example

```json
{
  "errors": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "messages": [
    "string"
  ],
  "result": {},
  "success": true
}
```

- `errors` (`r2-put-bucket-cors-policy.response.200.errors`; array of object, required)
  - `code` (`r2-put-bucket-cors-policy.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-put-bucket-cors-policy.response.200.errors.message`; string, required)
- `messages` (`r2-put-bucket-cors-policy.response.200.messages`; array of string, required)
- `result` (`r2-put-bucket-cors-policy.response.200.result`; object, required)
- `success` (`r2-put-bucket-cors-policy.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true`

### 4XX

Error Response.

#### Example

```json
{
  "errors": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "messages": [
    "string"
  ],
  "result": null,
  "success": false
}
```

- `errors` (`r2-put-bucket-cors-policy.response.4XX.errors`; array of object, required)
  - `code` (`r2-put-bucket-cors-policy.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-put-bucket-cors-policy.response.4XX.errors.message`; string, required)
- `messages` (`r2-put-bucket-cors-policy.response.4XX.messages`; array of string, required)
- `result` (`r2-put-bucket-cors-policy.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`r2-put-bucket-cors-policy.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/r2/buckets/cors/methods/replace/index.md
