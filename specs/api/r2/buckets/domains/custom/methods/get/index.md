---
title: "Get Custom Domain Settings"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Custom Domain Settings

Path: API Reference › R2 › Buckets › Domains › Custom

`GET /accounts/{account_id}/r2/buckets/{bucket_name}/domains/custom/{domain}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/r2/buckets/{bucket_name}/domains/custom/{domain}`

Get the configuration for a custom domain on an existing R2 bucket.

Accepted token permissions (at least one required): `Workers R2 Storage Metadata Read`, `AI Search Index Engine`, `Auto Rag Write Run Engine`, `Workers R2 Storage Write`, `Workers R2 Storage Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`r2-get-custom-domain-settings.path.account_id`; string, required) — Cloudflare account ID that owns the R2 resource.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `bucket_name` (`r2-get-custom-domain-settings.path.bucket_name`; string, required) — Name of the bucket.
  - maxLength: `64` · minLength: `3` · pattern: `^[a-z0-9][a-z0-9-]*[a-z0-9]` · example: `"example-bucket"`
- `domain` (`r2-get-custom-domain-settings.path.domain`; string, required) — Name of the custom domain.
  - example: `"example-domain/custom-domain.com"`

## Header parameters

- `cf-r2-jurisdiction` (`r2-get-custom-domain-settings.header.cf-r2-jurisdiction`; string, optional) — Jurisdiction where objects in this bucket are guaranteed to be stored.
  - one of `"default"`, `"eu"`, `"us"`, `"fedramp"`, `"fedramp-high"` · default: `"default"`

## Code samples

### cf CLI

```cf
cf r2 buckets domains custom get <domain> \
    --bucket-name <bucket-name>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/r2/buckets/$BUCKET_NAME/domains/custom/$DOMAIN \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const custom = await client.r2.buckets.domains.custom.get('example-domain/custom-domain.com', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  bucket_name: 'example-bucket',
});

console.log(custom.domain);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
custom = client.r2.buckets.domains.custom.get(
    domain="example-domain/custom-domain.com",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    bucket_name="example-bucket",
)
print(custom.domain)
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
  custom, err := client.R2.Buckets.Domains.Custom.Get(
    context.TODO(),
    "example-bucket",
    "example-domain/custom-domain.com",
    r2.BucketDomainCustomGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", custom.Domain)
}

```

### Terraform

```terraform
resource "cloudflare_r2_custom_domain" "example_r2_custom_domain" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  bucket_name = "example-bucket"
  domain = "prefix.example-domain.com"
  enabled = true
  zone_id = "36ca64a6d92827b8a6b90be344bb1bfd"
  ciphers = ["string"]
  min_tls = "1.0"
}

data "cloudflare_r2_custom_domain" "example_r2_custom_domain" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  bucket_name = "example-bucket"
  domain = "example-domain/custom-domain.com"
}
```

## Responses

### 200

Get Custom Domain Configuration response.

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
    "domain": "prefix.example-domain.one.com",
    "enabled": false,
    "status": {
      "ownership": "deactivated",
      "ssl": "pending"
    },
    "zoneId": "36ca64a6d92827b8a6b90be344bb1bfd",
    "zoneName": "example-domain.one.com"
  },
  "success": true
}
```

- `errors` (`r2-get-custom-domain-settings.response.200.errors`; array of object, required)
  - `code` (`r2-get-custom-domain-settings.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-get-custom-domain-settings.response.200.errors.message`; string, required)
- `messages` (`r2-get-custom-domain-settings.response.200.messages`; array of string, required)
- `result` (`r2-get-custom-domain-settings.response.200.result`; object, required)
  - example: `{"domain":"prefix.example-domain.one.com","enabled":false,"status":{"ownership":"deactivated","ssl":"pending"},"zoneId":"36ca64a6d92827b8a6b90be344bb1bfd","zoneName":"example-domain.one.com"}`
  - `domain` (`r2-get-custom-domain-settings.response.200.result.domain`; string, required) — Domain name of the custom domain to be added.
  - `enabled` (`r2-get-custom-domain-settings.response.200.result.enabled`; boolean, required) — Whether this bucket is publicly accessible at the specified custom domain.
  - `status` (`r2-get-custom-domain-settings.response.200.result.status`; object, required)
    - `ownership` (`r2-get-custom-domain-settings.response.200.result.status.ownership`; string, required) — Ownership status of the domain.
      - one of `"pending"`, `"active"`, `"deactivated"`, `"blocked"`, `"error"`, `"unknown"`
    - `ssl` (`r2-get-custom-domain-settings.response.200.result.status.ssl`; string, required) — SSL certificate status.
      - one of `"initializing"`, `"pending"`, `"active"`, `"deactivated"`, `"error"`, `"unknown"`
  - `ciphers` (`r2-get-custom-domain-settings.response.200.result.ciphers`; array of string, optional) — An allowlist of ciphers for TLS termination. These ciphers must be in the BoringSSL format.
  - `minTLS` (`r2-get-custom-domain-settings.response.200.result.minTLS`; string, optional) — Minimum TLS Version the custom domain will accept for incoming connections. If not set, defaults to 1.0.
    - one of `"1.0"`, `"1.1"`, `"1.2"`, `"1.3"`
  - `zoneId` (`r2-get-custom-domain-settings.response.200.result.zoneId`; string, optional) — Zone ID of the custom domain resides in.
  - `zoneName` (`r2-get-custom-domain-settings.response.200.result.zoneName`; string, optional) — Zone that the custom domain resides in.
- `success` (`r2-get-custom-domain-settings.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true`

### 4XX

Get Custom Domain Configuration response failure.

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

- `errors` (`r2-get-custom-domain-settings.response.4XX.errors`; array of object, required)
  - `code` (`r2-get-custom-domain-settings.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-get-custom-domain-settings.response.4XX.errors.message`; string, required)
- `messages` (`r2-get-custom-domain-settings.response.4XX.messages`; array of string, required)
- `result` (`r2-get-custom-domain-settings.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`r2-get-custom-domain-settings.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/r2/buckets/domains/custom/methods/get/index.md
