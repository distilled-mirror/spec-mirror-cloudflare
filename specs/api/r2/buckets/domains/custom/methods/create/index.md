---
title: "Attach Custom Domain To Bucket"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Attach Custom Domain To Bucket

Path: API Reference › R2 › Buckets › Domains › Custom

`POST /accounts/{account_id}/r2/buckets/{bucket_name}/domains/custom`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/r2/buckets/{bucket_name}/domains/custom`

Register a new custom domain for an existing R2 bucket.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`r2-add-custom-domain.path.account_id`; string, required) — Cloudflare account ID that owns the R2 resource.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `bucket_name` (`r2-add-custom-domain.path.bucket_name`; string, required) — Name of the bucket.
  - maxLength: `64` · minLength: `3` · pattern: `^[a-z0-9][a-z0-9-]*[a-z0-9]` · example: `"example-bucket"`

## Header parameters

- `cf-r2-jurisdiction` (`r2-add-custom-domain.header.cf-r2-jurisdiction`; string, optional) — Jurisdiction where objects in this bucket are guaranteed to be stored.
  - one of `"default"`, `"eu"`, `"us"`, `"fedramp"`, `"fedramp-high"` · default: `"default"`

## Request body

_Required._

- `domain` (`r2-add-custom-domain.domain`; string, required) — Name of the custom domain to be added.
- `enabled` (`r2-add-custom-domain.enabled`; boolean, required) — Whether to enable public bucket access at the custom domain. If undefined, the domain will be enabled.
- `zoneId` (`r2-add-custom-domain.zoneId`; string, required) — Zone ID of the custom domain.
- `ciphers` (`r2-add-custom-domain.ciphers`; array of string, optional) — An allowlist of ciphers for TLS termination. These ciphers must be in the BoringSSL format.
- `minTLS` (`r2-add-custom-domain.minTLS`; string, optional) — Minimum TLS Version the custom domain will accept for incoming connections. If not set, defaults to 1.0.
  - one of `"1.0"`, `"1.1"`, `"1.2"`, `"1.3"`

## Example request

```json
{
  "domain": "prefix.example-domain.com",
  "enabled": true,
  "zoneId": "36ca64a6d92827b8a6b90be344bb1bfd"
}
```

## Code samples

### cf CLI

```cf
cf r2 buckets domains custom create <bucket-name> \
    --domain <domain> \
    --enabled \
    --zone-id <zone-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/r2/buckets/$BUCKET_NAME/domains/custom \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"domain":"prefix.example-domain.com","enabled":true,"zoneId":"36ca64a6d92827b8a6b90be344bb1bfd"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const custom = await client.r2.buckets.domains.custom.create('example-bucket', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  domain: 'prefix.example-domain.com',
  enabled: true,
  zoneId: '36ca64a6d92827b8a6b90be344bb1bfd',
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
custom = client.r2.buckets.domains.custom.create(
    bucket_name="example-bucket",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    domain="prefix.example-domain.com",
    enabled=True,
    zone_id="36ca64a6d92827b8a6b90be344bb1bfd",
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
  custom, err := client.R2.Buckets.Domains.Custom.New(
    context.TODO(),
    "example-bucket",
    r2.BucketDomainCustomNewParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Domain: cloudflare.F("prefix.example-domain.com"),
      Enabled: cloudflare.F(true),
      ZoneID: cloudflare.F("36ca64a6d92827b8a6b90be344bb1bfd"),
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
```

## Responses

### 200

Add Custom Domain response.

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
    "domain": "example-domain.com",
    "enabled": true,
    "zoneId": "36ca64a6d92827b8a6b90be344bb1bfd"
  },
  "success": true
}
```

- `errors` (`r2-add-custom-domain.response.200.errors`; array of object, required)
  - `code` (`r2-add-custom-domain.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-add-custom-domain.response.200.errors.message`; string, required)
- `messages` (`r2-add-custom-domain.response.200.messages`; array of string, required)
- `result` (`r2-add-custom-domain.response.200.result`; object, required)
  - example: `{"domain":"example-domain.com","enabled":true,"zoneId":"36ca64a6d92827b8a6b90be344bb1bfd"}`
  - `domain` (`r2-add-custom-domain.response.200.result.domain`; string, required) — Domain name of the affected custom domain.
  - `enabled` (`r2-add-custom-domain.response.200.result.enabled`; boolean, required) — Whether this bucket is publicly accessible at the specified custom domain.
  - `zoneId` (`r2-add-custom-domain.response.200.result.zoneId`; string, required) — Zone ID of the custom domain.
  - `ciphers` (`r2-add-custom-domain.response.200.result.ciphers`; array of string, optional) — An allowlist of ciphers for TLS termination. These ciphers must be in the BoringSSL format.
  - `minTLS` (`r2-add-custom-domain.response.200.result.minTLS`; string, optional) — Minimum TLS Version the custom domain will accept for incoming connections. If not set, defaults to 1.0.
    - one of `"1.0"`, `"1.1"`, `"1.2"`, `"1.3"`
- `success` (`r2-add-custom-domain.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true`

### 4XX

Add Custom Domain response failure.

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

- `errors` (`r2-add-custom-domain.response.4XX.errors`; array of object, required)
  - `code` (`r2-add-custom-domain.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-add-custom-domain.response.4XX.errors.message`; string, required)
- `messages` (`r2-add-custom-domain.response.4XX.messages`; array of string, required)
- `result` (`r2-add-custom-domain.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`r2-add-custom-domain.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/r2/buckets/domains/custom/methods/create/index.md
