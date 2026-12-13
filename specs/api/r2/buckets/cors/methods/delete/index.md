---
title: "Delete Bucket CORS Policy"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Bucket CORS Policy

Path: API Reference › R2 › Buckets › CORS

`DELETE /accounts/{account_id}/r2/buckets/{bucket_name}/cors`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/r2/buckets/{bucket_name}/cors`

Delete the CORS policy for a bucket.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `bucket_name` (`r2-delete-bucket-cors-policy.path.bucket_name`; string, required) — Name of the bucket.
  - maxLength: `64` · minLength: `3` · pattern: `^[a-z0-9][a-z0-9-]*[a-z0-9]` · example: `"example-bucket"`
- `account_id` (`r2-delete-bucket-cors-policy.path.account_id`; string, required) — Cloudflare account ID that owns the R2 resource.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Header parameters

- `cf-r2-jurisdiction` (`r2-delete-bucket-cors-policy.header.cf-r2-jurisdiction`; string, optional) — Jurisdiction where objects in this bucket are guaranteed to be stored.
  - one of `"default"`, `"eu"`, `"us"`, `"fedramp"`, `"fedramp-high"` · default: `"default"`

## Code samples

### cf CLI

```cf
cf r2 buckets cors delete <bucket-name>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/r2/buckets/$BUCKET_NAME/cors \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const cors = await client.r2.buckets.cors.delete('example-bucket', {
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
cors = client.r2.buckets.cors.delete(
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
  cors, err := client.R2.Buckets.CORS.Delete(
    context.TODO(),
    "example-bucket",
    r2.BucketCORSDeleteParams{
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

- `errors` (`r2-delete-bucket-cors-policy.response.200.errors`; array of object, required)
  - `code` (`r2-delete-bucket-cors-policy.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-delete-bucket-cors-policy.response.200.errors.message`; string, required)
- `messages` (`r2-delete-bucket-cors-policy.response.200.messages`; array of string, required)
- `result` (`r2-delete-bucket-cors-policy.response.200.result`; object, required)
- `success` (`r2-delete-bucket-cors-policy.response.200.success`; boolean, required) — Whether the API call was successful.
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

- `errors` (`r2-delete-bucket-cors-policy.response.4XX.errors`; array of object, required)
  - `code` (`r2-delete-bucket-cors-policy.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-delete-bucket-cors-policy.response.4XX.errors.message`; string, required)
- `messages` (`r2-delete-bucket-cors-policy.response.4XX.messages`; array of string, required)
- `result` (`r2-delete-bucket-cors-policy.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`r2-delete-bucket-cors-policy.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/r2/buckets/cors/methods/delete/index.md
