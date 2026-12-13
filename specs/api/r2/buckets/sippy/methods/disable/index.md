---
title: "Disable Sippy"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Disable Sippy

Path: API Reference › R2 › Buckets › Sippy

`DELETE /accounts/{account_id}/r2/buckets/{bucket_name}/sippy`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/r2/buckets/{bucket_name}/sippy`

Disables Sippy on-demand migration for an R2 bucket. Requests no longer fetch missing objects from the source storage provider. Objects already copied to R2 remain in the bucket.

Accepted token permissions (at least one required): `Auto Rag Write Run Engine`, `Workers R2 Storage Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `bucket_name` (`r2-delete-bucket-sippy-config.path.bucket_name`; string, required) — Name of the bucket.
  - maxLength: `64` · minLength: `3` · pattern: `^[a-z0-9][a-z0-9-]*[a-z0-9]` · example: `"example-bucket"`
- `account_id` (`r2-delete-bucket-sippy-config.path.account_id`; string, required) — Cloudflare account ID that owns the R2 resource.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Header parameters

- `cf-r2-jurisdiction` (`r2-delete-bucket-sippy-config.header.cf-r2-jurisdiction`; string, optional) — Jurisdiction where objects in this bucket are guaranteed to be stored.
  - one of `"default"`, `"eu"`, `"us"`, `"fedramp"`, `"fedramp-high"` · default: `"default"`

## Code samples

### cf CLI

```cf
cf r2 buckets sippy disable <bucket-name>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/r2/buckets/$BUCKET_NAME/sippy \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const sippy = await client.r2.buckets.sippy.delete('example-bucket', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(sippy.enabled);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
sippy = client.r2.buckets.sippy.delete(
    bucket_name="example-bucket",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(sippy.enabled)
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
  sippy, err := client.R2.Buckets.Sippy.Delete(
    context.TODO(),
    "example-bucket",
    r2.BucketSippyDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", sippy.Enabled)
}

```

### Terraform

```terraform
resource "cloudflare_r2_bucket_sippy" "example_r2_bucket_sippy" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  bucket_name = "example-bucket"
  destination = {
    access_key_id = "accessKeyId"
    cloud_provider = "r2"
    secret_access_key = "secretAccessKey"
  }
  source = {
    access_key_id = "accessKeyId"
    bucket = "bucket"
    cloud_provider = "aws"
    region = "region"
    secret_access_key = "secretAccessKey"
  }
}
```

## Responses

### 200

Delete Sippy Configuration response.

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
  "result": {
    "enabled": false
  },
  "success": true
}
```

- `errors` (`r2-delete-bucket-sippy-config.response.200.errors`; array of object, required)
  - `code` (`r2-delete-bucket-sippy-config.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-delete-bucket-sippy-config.response.200.errors.message`; string, required)
- `messages` (`r2-delete-bucket-sippy-config.response.200.messages`; array of string, required)
- `result` (`r2-delete-bucket-sippy-config.response.200.result`; object, required)
  - `enabled` (`r2-delete-bucket-sippy-config.response.200.result.enabled`; boolean, optional)
    - one of `false`
- `success` (`r2-delete-bucket-sippy-config.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true`

### 4XX

Delete Sippy Configuration response failure.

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

- `errors` (`r2-delete-bucket-sippy-config.response.4XX.errors`; array of object, required)
  - `code` (`r2-delete-bucket-sippy-config.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-delete-bucket-sippy-config.response.4XX.errors.message`; string, required)
- `messages` (`r2-delete-bucket-sippy-config.response.4XX.messages`; array of string, required)
- `result` (`r2-delete-bucket-sippy-config.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`r2-delete-bucket-sippy-config.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/r2/buckets/sippy/methods/disable/index.md
