---
title: "Enable Sippy"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Enable Sippy

Path: API Reference › R2 › Buckets › Sippy

`PUT /accounts/{account_id}/r2/buckets/{bucket_name}/sippy`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/r2/buckets/{bucket_name}/sippy`

Configures and enables Sippy on-demand migration for an R2 bucket. When a requested object is missing from R2, Sippy serves it from the configured source storage provider and copies it to R2.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`r2-put-bucket-sippy-config.path.account_id`; string, required) — Cloudflare account ID that owns the R2 resource.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `bucket_name` (`r2-put-bucket-sippy-config.path.bucket_name`; string, required) — Name of the bucket.
  - maxLength: `64` · minLength: `3` · pattern: `^[a-z0-9][a-z0-9-]*[a-z0-9]` · example: `"example-bucket"`

## Header parameters

- `cf-r2-jurisdiction` (`r2-put-bucket-sippy-config.header.cf-r2-jurisdiction`; string, optional) — Jurisdiction where objects in this bucket are guaranteed to be stored.
  - one of `"default"`, `"eu"`, `"us"`, `"fedramp"`, `"fedramp-high"` · default: `"default"`

## Request body

_Required._

Every option has:

- `destination` (`<option>.destination`; object, optional) — R2 bucket to copy objects to.
  - `accessKeyId` (`<option>.destination.accessKeyId`; string, optional) — ID of a Cloudflare API token. This is the value labelled "Access Key ID" when creating an API. token from the [R2 dashboard](https://dash.cloudflare.com/?to=/:account/r2/api-tokens). Sippy will use this token when writing objects to R2, so it is best to scope this token to the bucket you're enabling Sippy for.
  - `provider` (`<option>.destination.provider`; string, optional)
    - one of `"r2"`
  - `secretAccessKey` (`<option>.destination.secretAccessKey`; string, optional) — Value of a Cloudflare API token. This is the value labelled "Secret Access Key" when creating an API. token from the [R2 dashboard](https://dash.cloudflare.com/?to=/:account/r2/api-tokens). Sippy will use this token when writing objects to R2, so it is best to scope this token to the bucket you're enabling Sippy for.

One of the following, each adding:

- `r2_enable_sippy_aws`
  - `source` (`r2_enable_sippy_aws.source`; object, optional) — AWS S3 bucket to copy objects from.
    - `accessKeyId` (`r2_enable_sippy_aws.source.accessKeyId`; string, optional) — Access Key ID of an IAM credential (ideally scoped to a single S3 bucket).
    - `bucket` (`r2_enable_sippy_aws.source.bucket`; string, optional) — Name of the AWS S3 bucket. 3-255 characters of letters, digits, `.`, `_` and `-`, starting and ending with a letter or digit, with no adjacent periods.
    - `provider` (`r2_enable_sippy_aws.source.provider`; string, optional)
      - one of `"aws"`
    - `region` (`r2_enable_sippy_aws.source.region`; string, optional) — AWS region containing the source S3 bucket, in AWS region format (for example `us-east-1`).
    - `secretAccessKey` (`r2_enable_sippy_aws.source.secretAccessKey`; string, optional) — Secret Access Key of an IAM credential (ideally scoped to a single S3 bucket).
- `r2_enable_sippy_gcs`
  - `source` (`r2_enable_sippy_gcs.source`; object, optional) — GCS bucket to copy objects from.
    - `bucket` (`r2_enable_sippy_gcs.source.bucket`; string, optional) — Name of the GCS bucket. Lowercase letters, digits, `.`, `_` and `-`, starting and ending with a letter or digit, with no adjacent periods; at least 3 and at most 63 characters, or 222 characters for dot-separated names with labels of at most 63 characters.
    - `clientEmail` (`r2_enable_sippy_gcs.source.clientEmail`; string, optional) — Client email of an IAM credential (ideally scoped to a single GCS bucket).
    - `privateKey` (`r2_enable_sippy_gcs.source.privateKey`; string, optional) — Private Key of an IAM credential (ideally scoped to a single GCS bucket).
    - `provider` (`r2_enable_sippy_gcs.source.provider`; string, optional)
      - one of `"gcs"`
- `r2_enable_sippy_s3`
  - `source` (`r2_enable_sippy_s3.source`; object, optional) — General S3-compatible provider to copy objects from.
    - `accessKeyId` (`r2_enable_sippy_s3.source.accessKeyId`; string, optional) — Access Key ID of an IAM credential (ideally scoped to a single S3 bucket).
    - `bucketUrl` (`r2_enable_sippy_s3.source.bucketUrl`; string, optional) — URL to the S3-compatible API of the bucket. Must be an `https://` URL. It must not contain credentials, a query string or a fragment, and its hostname must not be an R2 or Cloudflare-internal host, `localhost`, a `.local`/`.localdomain`/`.internal`/`.arpa` name, a single-label name, or a private, loopback, link-local or reserved IP address literal. A URL containing `cloudflarestorage.com` anywhere is also rejected. Hostnames are not resolved during validation. Redirects from the source are only followed to URLs that meet the same rules.
    - `provider` (`r2_enable_sippy_s3.source.provider`; string, optional)
      - one of `"s3"`
    - `secretAccessKey` (`r2_enable_sippy_s3.source.secretAccessKey`; string, optional) — Secret Access Key of an IAM credential (ideally scoped to a single S3 bucket).
- `r2_enable_sippy_azure`
  - `source` (`r2_enable_sippy_azure.source`; object, optional) — Azure Blob Storage container to copy objects from.
    - `accountKey` (`r2_enable_sippy_azure.source.accountKey`; string, optional) — Access key for the Azure Storage account. Mutually exclusive with sasToken.
    - `accountName` (`r2_enable_sippy_azure.source.accountName`; string, optional) — Name of the Azure Storage account. 3-24 lowercase letters and digits.
    - `container` (`r2_enable_sippy_azure.source.container`; string, optional) — Name of the Azure Blob Storage container. 3-63 lowercase letters, digits and single hyphens, starting and ending with a letter or digit, or one of `$root`, `$web`, `$logs`.
    - `provider` (`r2_enable_sippy_azure.source.provider`; string, optional)
      - one of `"azure"`
    - `sasToken` (`r2_enable_sippy_azure.source.sasToken`; string, optional) — Shared Access Signature token for the Azure Storage account. Mutually exclusive with accountKey.

## Example request

```json
{
  "destination": {
    "accessKeyId": "string",
    "provider": "r2",
    "secretAccessKey": "string"
  },
  "source": {
    "accessKeyId": "string",
    "bucket": "string",
    "provider": "aws",
    "region": "string",
    "secretAccessKey": "string"
  }
}
```

## Code samples

### cf CLI

```cf
cf r2 buckets sippy enable <bucket-name>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/r2/buckets/$BUCKET_NAME/sippy \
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

const sippy = await client.r2.buckets.sippy.update('example-bucket', {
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
sippy = client.r2.buckets.sippy.update(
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
  sippy, err := client.R2.Buckets.Sippy.Update(
    context.TODO(),
    "example-bucket",
    r2.BucketSippyUpdateParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Body: r2.BucketSippyUpdateParamsBodyR2EnableSippyAws{

      },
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
```

## Responses

### 200

Set Sippy Configuration response.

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

- `errors` (`r2-put-bucket-sippy-config.response.200.errors`; array of object, required)
  - `code` (`r2-put-bucket-sippy-config.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-put-bucket-sippy-config.response.200.errors.message`; string, required)
- `messages` (`r2-put-bucket-sippy-config.response.200.messages`; array of string, required)
- `result` (`r2-put-bucket-sippy-config.response.200.result`; object, required)
  - `destination` (`r2-put-bucket-sippy-config.response.200.result.destination`; object, optional) — Details about the configured destination bucket.
    - `accessKeyId` (`r2-put-bucket-sippy-config.response.200.result.destination.accessKeyId`; string, optional) — ID of the Cloudflare API token used when writing objects to this bucket.
    - `account` (`r2-put-bucket-sippy-config.response.200.result.destination.account`; string, optional)
    - `bucket` (`r2-put-bucket-sippy-config.response.200.result.destination.bucket`; string, optional) — Name of the bucket on the provider.
    - `provider` (`r2-put-bucket-sippy-config.response.200.result.destination.provider`; string, optional)
      - one of `"r2"`
  - `enabled` (`r2-put-bucket-sippy-config.response.200.result.enabled`; boolean, optional) — State of Sippy for this bucket.
  - `source` (`r2-put-bucket-sippy-config.response.200.result.source`; object, optional) — Details about the configured source bucket.
    - `bucket` (`r2-put-bucket-sippy-config.response.200.result.source.bucket`; string, optional, nullable) — Name of the bucket on the provider (AWS, GCS only).
    - `bucketUrl` (`r2-put-bucket-sippy-config.response.200.result.source.bucketUrl`; string, optional, nullable) — S3-compatible URL (Generic S3-compatible providers only).
    - `container` (`r2-put-bucket-sippy-config.response.200.result.source.container`; string, optional, nullable) — Name of the Azure Blob Storage container (Azure only).
    - `provider` (`r2-put-bucket-sippy-config.response.200.result.source.provider`; string, optional)
      - one of `"aws"`, `"gcs"`, `"s3"`, `"azure"`
    - `region` (`r2-put-bucket-sippy-config.response.200.result.source.region`; string, optional, nullable) — Region where the bucket resides (AWS only).
- `success` (`r2-put-bucket-sippy-config.response.200.success`; boolean, required) — Whether the API call was successful.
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

- `errors` (`r2-put-bucket-sippy-config.response.4XX.errors`; array of object, required)
  - `code` (`r2-put-bucket-sippy-config.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-put-bucket-sippy-config.response.4XX.errors.message`; string, required)
- `messages` (`r2-put-bucket-sippy-config.response.4XX.messages`; array of string, required)
- `result` (`r2-put-bucket-sippy-config.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`r2-put-bucket-sippy-config.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/r2/buckets/sippy/methods/enable/index.md
