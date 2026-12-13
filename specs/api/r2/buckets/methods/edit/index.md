---
title: "Patch Bucket"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Patch Bucket

Path: API Reference › R2 › Buckets

`PATCH /accounts/{account_id}/r2/buckets/{bucket_name}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/r2/buckets/{bucket_name}`

Changes the default storage class for newly uploaded objects in an existing R2 bucket. Existing objects retain their storage class, and individual uploads can override the bucket default.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`r2-patch-bucket.path.account_id`; string, required) — Cloudflare account ID that owns the R2 resource.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `bucket_name` (`r2-patch-bucket.path.bucket_name`; string, required) — Name of the bucket.
  - maxLength: `64` · minLength: `3` · pattern: `^[a-z0-9][a-z0-9-]*[a-z0-9]` · example: `"example-bucket"`

## Header parameters

- `cf-r2-storage-class` (`r2-patch-bucket.header.cf-r2-storage-class`; string, required) — Storage class for newly uploaded objects, unless specified otherwise.
  - one of `"Standard"`, `"InfrequentAccess"` · default: `"Standard"`
- `cf-r2-jurisdiction` (`r2-patch-bucket.header.cf-r2-jurisdiction`; string, optional) — Jurisdiction where objects in this bucket are guaranteed to be stored.
  - one of `"default"`, `"eu"`, `"us"`, `"fedramp"`, `"fedramp-high"` · default: `"default"`

## Code samples

### cf CLI

```cf
cf r2 buckets edit <bucket-name> \
    --cf-r2-storage-class <cf-r2-storage-class>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/r2/buckets/$BUCKET_NAME \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H "cf-r2-storage-class: $CF_R2_STORAGE_CLASS"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const bucket = await client.r2.buckets.edit('example-bucket', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  storage_class: 'Standard',
});

console.log(bucket.creation_date);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
bucket = client.r2.buckets.edit(
    bucket_name="example-bucket",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    storage_class="Standard",
)
print(bucket.creation_date)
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
  bucket, err := client.R2.Buckets.Edit(
    context.TODO(),
    "example-bucket",
    r2.BucketEditParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      StorageClass: cloudflare.F(r2.BucketEditParamsCfR2StorageClassStandard),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", bucket.CreationDate)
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

Patch Bucket response.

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
    "creation_date": "string",
    "jurisdiction": "default",
    "location": "apac",
    "name": "example-bucket",
    "storage_class": "Standard"
  },
  "success": true
}
```

- `errors` (`r2-patch-bucket.response.200.errors`; array of object, required)
  - `code` (`r2-patch-bucket.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-patch-bucket.response.200.errors.message`; string, required)
- `messages` (`r2-patch-bucket.response.200.messages`; array of string, required)
- `result` (`r2-patch-bucket.response.200.result`; object, required) — A single R2 bucket.
  - `creation_date` (`r2-patch-bucket.response.200.result.creation_date`; string, optional) — Creation timestamp.
  - `jurisdiction` (`r2-patch-bucket.response.200.result.jurisdiction`; string, optional) — Jurisdiction where objects in this bucket are guaranteed to be stored.
    - one of `"default"`, `"eu"`, `"us"`, `"fedramp"`, `"fedramp-high"` · default: `"default"`
  - `location` (`r2-patch-bucket.response.200.result.location`; string, optional) — Location of the bucket.
    - one of `"apac"`, `"eeur"`, `"enam"`, `"weur"`, `"wnam"`, `"oc"`
  - `name` (`r2-patch-bucket.response.200.result.name`; string, optional) — Name of the bucket.
    - maxLength: `64` · minLength: `3` · pattern: `^[a-z0-9][a-z0-9-]*[a-z0-9]` · example: `"example-bucket"`
  - `storage_class` (`r2-patch-bucket.response.200.result.storage_class`; string, optional) — Storage class for newly uploaded objects, unless specified otherwise.
    - one of `"Standard"`, `"InfrequentAccess"` · default: `"Standard"`
- `success` (`r2-patch-bucket.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true`

### 4XX

Get Bucket response failure.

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

- `errors` (`r2-patch-bucket.response.4XX.errors`; array of object, required)
  - `code` (`r2-patch-bucket.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-patch-bucket.response.4XX.errors.message`; string, required)
- `messages` (`r2-patch-bucket.response.4XX.messages`; array of string, required)
- `result` (`r2-patch-bucket.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`r2-patch-bucket.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/r2/buckets/methods/edit/index.md
