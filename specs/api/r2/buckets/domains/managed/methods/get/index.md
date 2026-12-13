---
title: "Get r2.dev Domain of Bucket"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get r2.dev Domain of Bucket

Path: API Reference › R2 › Buckets › Domains › Managed

`GET /accounts/{account_id}/r2/buckets/{bucket_name}/domains/managed`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/r2/buckets/{bucket_name}/domains/managed`

Gets the R2 bucket's managed r2.dev domain and whether public access is enabled. The r2.dev domain is rate-limited and intended for development use.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`r2-get-bucket-public-policy.path.account_id`; string, required) — Cloudflare account ID that owns the R2 resource.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `bucket_name` (`r2-get-bucket-public-policy.path.bucket_name`; string, required) — Name of the bucket.
  - maxLength: `64` · minLength: `3` · pattern: `^[a-z0-9][a-z0-9-]*[a-z0-9]` · example: `"example-bucket"`

## Header parameters

- `cf-r2-jurisdiction` (`r2-get-bucket-public-policy.header.cf-r2-jurisdiction`; string, optional) — Jurisdiction where objects in this bucket are guaranteed to be stored.
  - one of `"default"`, `"eu"`, `"us"`, `"fedramp"`, `"fedramp-high"` · default: `"default"`

## Code samples

### cf CLI

```cf
cf r2 buckets domains managed get <bucket-name>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/r2/buckets/$BUCKET_NAME/domains/managed \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const manageds = await client.r2.buckets.domains.managed.list('example-bucket', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(manageds.bucketId);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
manageds = client.r2.buckets.domains.managed.list(
    bucket_name="example-bucket",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(manageds.bucket_id)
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
  manageds, err := client.R2.Buckets.Domains.Managed.List(
    context.TODO(),
    "example-bucket",
    r2.BucketDomainManagedListParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", manageds.BucketID)
}

```

## Responses

### 200

Get Managed Subdomain response.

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
    "bucketId": "0113a9e4549cf9b1ff1bf56e04da0cef",
    "domain": "pub-0113a9e4549cf9b1ff1bf56e04da0cef.r2.dev",
    "enabled": true
  },
  "success": true
}
```

- `errors` (`r2-get-bucket-public-policy.response.200.errors`; array of object, required)
  - `code` (`r2-get-bucket-public-policy.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-get-bucket-public-policy.response.200.errors.message`; string, required)
- `messages` (`r2-get-bucket-public-policy.response.200.messages`; array of string, required)
- `result` (`r2-get-bucket-public-policy.response.200.result`; object, required)
  - example: `{"bucketId":"0113a9e4549cf9b1ff1bf56e04da0cef","domain":"pub-0113a9e4549cf9b1ff1bf56e04da0cef.r2.dev","enabled":true}`
  - `bucketId` (`r2-get-bucket-public-policy.response.200.result.bucketId`; string, required) — Bucket ID.
    - maxLength: `32`
  - `domain` (`r2-get-bucket-public-policy.response.200.result.domain`; string, required) — Domain name of the bucket's r2.dev domain.
  - `enabled` (`r2-get-bucket-public-policy.response.200.result.enabled`; boolean, required) — Whether this bucket is publicly accessible at the r2.dev domain.
- `success` (`r2-get-bucket-public-policy.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true`

### 4XX

Get Managed Subdomain response failure.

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

- `errors` (`r2-get-bucket-public-policy.response.4XX.errors`; array of object, required)
  - `code` (`r2-get-bucket-public-policy.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-get-bucket-public-policy.response.4XX.errors.message`; string, required)
- `messages` (`r2-get-bucket-public-policy.response.4XX.messages`; array of string, required)
- `result` (`r2-get-bucket-public-policy.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`r2-get-bucket-public-policy.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/r2/buckets/domains/managed/methods/get/index.md
