---
title: "Get Sippy Configuration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Sippy Configuration

Path: API Reference › R2 › Buckets › Sippy

`GET /accounts/{account_id}/r2/buckets/{bucket_name}/sippy`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/r2/buckets/{bucket_name}/sippy`

Gets configuration for Sippy for an existing R2 bucket.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`r2-get-bucket-sippy-config.path.account_id`; string, required) — Cloudflare account ID that owns the R2 resource.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `bucket_name` (`r2-get-bucket-sippy-config.path.bucket_name`; string, required) — Name of the bucket.
  - maxLength: `64` · minLength: `3` · pattern: `^[a-z0-9][a-z0-9-]*[a-z0-9]` · example: `"example-bucket"`

## Header parameters

- `cf-r2-jurisdiction` (`r2-get-bucket-sippy-config.header.cf-r2-jurisdiction`; string, optional) — Jurisdiction where objects in this bucket are guaranteed to be stored.
  - one of `"default"`, `"eu"`, `"us"`, `"fedramp"`, `"fedramp-high"` · default: `"default"`

## Code samples

### cf CLI

```cf
cf r2 buckets sippy get <bucket-name>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/r2/buckets/$BUCKET_NAME/sippy \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const sippy = await client.r2.buckets.sippy.get('example-bucket', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(sippy.destination);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
sippy = client.r2.buckets.sippy.get(
    bucket_name="example-bucket",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(sippy.destination)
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
  sippy, err := client.R2.Buckets.Sippy.Get(
    context.TODO(),
    "example-bucket",
    r2.BucketSippyGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", sippy.Destination)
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

data "cloudflare_r2_bucket_sippy" "example_r2_bucket_sippy" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  bucket_name = "example-bucket"
}
```

## Responses

### 200

Get Sippy Configuration response.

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
    "destination": {
      "accessKeyId": "string",
      "account": "string",
      "bucket": "string",
      "provider": "r2"
    },
    "enabled": true,
    "source": {
      "bucket": "string",
      "bucketUrl": "string",
      "container": "string",
      "provider": "aws",
      "region": "string"
    }
  },
  "success": true
}
```

- `errors` (`r2-get-bucket-sippy-config.response.200.errors`; array of object, required)
  - `code` (`r2-get-bucket-sippy-config.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-get-bucket-sippy-config.response.200.errors.message`; string, required)
- `messages` (`r2-get-bucket-sippy-config.response.200.messages`; array of string, required)
- `result` (`r2-get-bucket-sippy-config.response.200.result`; object, required)
  - `destination` (`r2-get-bucket-sippy-config.response.200.result.destination`; object, optional) — Details about the configured destination bucket.
    - `accessKeyId` (`r2-get-bucket-sippy-config.response.200.result.destination.accessKeyId`; string, optional) — ID of the Cloudflare API token used when writing objects to this bucket.
    - `account` (`r2-get-bucket-sippy-config.response.200.result.destination.account`; string, optional)
    - `bucket` (`r2-get-bucket-sippy-config.response.200.result.destination.bucket`; string, optional) — Name of the bucket on the provider.
    - `provider` (`r2-get-bucket-sippy-config.response.200.result.destination.provider`; string, optional)
      - one of `"r2"`
  - `enabled` (`r2-get-bucket-sippy-config.response.200.result.enabled`; boolean, optional) — State of Sippy for this bucket.
  - `source` (`r2-get-bucket-sippy-config.response.200.result.source`; object, optional) — Details about the configured source bucket.
    - `bucket` (`r2-get-bucket-sippy-config.response.200.result.source.bucket`; string, optional, nullable) — Name of the bucket on the provider (AWS, GCS only).
    - `bucketUrl` (`r2-get-bucket-sippy-config.response.200.result.source.bucketUrl`; string, optional, nullable) — S3-compatible URL (Generic S3-compatible providers only).
    - `container` (`r2-get-bucket-sippy-config.response.200.result.source.container`; string, optional, nullable) — Name of the Azure Blob Storage container (Azure only).
    - `provider` (`r2-get-bucket-sippy-config.response.200.result.source.provider`; string, optional)
      - one of `"aws"`, `"gcs"`, `"s3"`, `"azure"`
    - `region` (`r2-get-bucket-sippy-config.response.200.result.source.region`; string, optional, nullable) — Region where the bucket resides (AWS only).
- `success` (`r2-get-bucket-sippy-config.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true`

### 4XX

Get Sippy Configuration response failure.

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

- `errors` (`r2-get-bucket-sippy-config.response.4XX.errors`; array of object, required)
  - `code` (`r2-get-bucket-sippy-config.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-get-bucket-sippy-config.response.4XX.errors.message`; string, required)
- `messages` (`r2-get-bucket-sippy-config.response.4XX.messages`; array of string, required)
- `result` (`r2-get-bucket-sippy-config.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`r2-get-bucket-sippy-config.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/r2/buckets/sippy/methods/get/index.md
