---
title: "Delete Bucket"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Bucket

Path: API Reference › R2 › Buckets

`DELETE /accounts/{account_id}/r2/buckets/{bucket_name}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/r2/buckets/{bucket_name}`

Deletes an empty R2 bucket and its configuration. The bucket must have no objects, no in-progress multipart uploads, and no event notification rules; otherwise the request fails.

Accepted token permissions (at least one required): `Auto Rag Write Run Engine`, `Workers R2 Storage Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `bucket_name` (`r2-delete-bucket.path.bucket_name`; string, required) — Name of the bucket.
  - maxLength: `64` · minLength: `3` · pattern: `^[a-z0-9][a-z0-9-]*[a-z0-9]` · example: `"example-bucket"`
- `account_id` (`r2-delete-bucket.path.account_id`; string, required) — Cloudflare account ID that owns the R2 resource.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Header parameters

- `cf-r2-jurisdiction` (`r2-delete-bucket.header.cf-r2-jurisdiction`; string, optional) — Jurisdiction where objects in this bucket are guaranteed to be stored.
  - one of `"default"`, `"eu"`, `"us"`, `"fedramp"`, `"fedramp-high"` · default: `"default"`

## Code samples

### cf CLI

```cf
cf r2 buckets delete <bucket-name>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/r2/buckets/$BUCKET_NAME \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const bucket = await client.r2.buckets.delete('example-bucket', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(bucket);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
bucket = client.r2.buckets.delete(
    bucket_name="example-bucket",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(bucket)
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
  bucket, err := client.R2.Buckets.Delete(
    context.TODO(),
    "example-bucket",
    r2.BucketDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", bucket)
}

```

### Terraform

```terraform
resource "cloudflare_r2_bucket" "example_r2_bucket" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  name = "example-bucket"
  location = "apac"
  storage_class = "Standard"
}

# Import an existing cloudflare_r2_bucket:
# terraform import cloudflare_r2_bucket.example '<account_id>/<bucket_name>/<jurisdiction>'
```

## Responses

### 200

Delete Bucket response.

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

- `errors` (`r2-delete-bucket.response.200.errors`; array of object, required)
  - `code` (`r2-delete-bucket.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-delete-bucket.response.200.errors.message`; string, required)
- `messages` (`r2-delete-bucket.response.200.messages`; array of string, required)
- `result` (`r2-delete-bucket.response.200.result`; object, required)
- `success` (`r2-delete-bucket.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true`

### 4XX

Delete Bucket response failure.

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

- `errors` (`r2-delete-bucket.response.4XX.errors`; array of object, required)
  - `code` (`r2-delete-bucket.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-delete-bucket.response.4XX.errors.message`; string, required)
- `messages` (`r2-delete-bucket.response.4XX.messages`; array of string, required)
- `result` (`r2-delete-bucket.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`r2-delete-bucket.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/r2/buckets/methods/delete/index.md
