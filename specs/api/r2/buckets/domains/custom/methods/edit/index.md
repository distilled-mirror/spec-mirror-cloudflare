---
title: "Configure Custom Domain Settings"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Configure Custom Domain Settings

Path: API Reference › R2 › Buckets › Domains › Custom

`PUT /accounts/{account_id}/r2/buckets/{bucket_name}/domains/custom/{domain}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/r2/buckets/{bucket_name}/domains/custom/{domain}`

Edit the configuration for a custom domain on an existing R2 bucket.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`r2-edit-custom-domain-settings.path.account_id`; string, required) — Cloudflare account ID that owns the R2 resource.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `bucket_name` (`r2-edit-custom-domain-settings.path.bucket_name`; string, required) — Name of the bucket.
  - maxLength: `64` · minLength: `3` · pattern: `^[a-z0-9][a-z0-9-]*[a-z0-9]` · example: `"example-bucket"`
- `domain` (`r2-edit-custom-domain-settings.path.domain`; string, required) — Name of the custom domain.
  - example: `"example-domain/custom-domain.com"`

## Header parameters

- `cf-r2-jurisdiction` (`r2-edit-custom-domain-settings.header.cf-r2-jurisdiction`; string, optional) — Jurisdiction where objects in this bucket are guaranteed to be stored.
  - one of `"default"`, `"eu"`, `"us"`, `"fedramp"`, `"fedramp-high"` · default: `"default"`

## Request body

_Required._

- `ciphers` (`r2-edit-custom-domain-settings.ciphers`; array of string, optional) — An allowlist of ciphers for TLS termination. These ciphers must be in the BoringSSL format.
- `enabled` (`r2-edit-custom-domain-settings.enabled`; boolean, optional) — Whether to enable public bucket access at the specified custom domain.
- `minTLS` (`r2-edit-custom-domain-settings.minTLS`; string, optional) — Minimum TLS Version the custom domain will accept for incoming connections. If not set, defaults to previous value.
  - one of `"1.0"`, `"1.1"`, `"1.2"`, `"1.3"`

## Example request

```json
{
  "enabled": true,
  "minTLS": "1.2"
}
```

## Code samples

### cf CLI

```cf
cf r2 buckets domains custom edit <domain> \
    --bucket-name <bucket-name>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/r2/buckets/$BUCKET_NAME/domains/custom/$DOMAIN \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"enabled":true,"minTLS":"1.2"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const custom = await client.r2.buckets.domains.custom.update('example-domain/custom-domain.com', {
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
custom = client.r2.buckets.domains.custom.update(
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
  custom, err := client.R2.Buckets.Domains.Custom.Update(
    context.TODO(),
    "example-bucket",
    "example-domain/custom-domain.com",
    r2.BucketDomainCustomUpdateParams{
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
```

## Responses

### 200

Edit Custom Domain Configuration response.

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
    "enabled": true
  },
  "success": true
}
```

- `errors` (`r2-edit-custom-domain-settings.response.200.errors`; array of object, required)
  - `code` (`r2-edit-custom-domain-settings.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-edit-custom-domain-settings.response.200.errors.message`; string, required)
- `messages` (`r2-edit-custom-domain-settings.response.200.messages`; array of string, required)
- `result` (`r2-edit-custom-domain-settings.response.200.result`; object, required)
  - example: `{"domain":"example-domain.com","enabled":true}`
  - `domain` (`r2-edit-custom-domain-settings.response.200.result.domain`; string, required) — Domain name of the affected custom domain.
  - `ciphers` (`r2-edit-custom-domain-settings.response.200.result.ciphers`; array of string, optional) — An allowlist of ciphers for TLS termination. These ciphers must be in the BoringSSL format.
  - `enabled` (`r2-edit-custom-domain-settings.response.200.result.enabled`; boolean, optional) — Whether this bucket is publicly accessible at the specified custom domain.
  - `minTLS` (`r2-edit-custom-domain-settings.response.200.result.minTLS`; string, optional) — Minimum TLS Version the custom domain will accept for incoming connections. If not set, defaults to 1.0.
    - one of `"1.0"`, `"1.1"`, `"1.2"`, `"1.3"`
- `success` (`r2-edit-custom-domain-settings.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true`

### 4XX

Edit Custom Domain Configuration response failure.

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

- `errors` (`r2-edit-custom-domain-settings.response.4XX.errors`; array of object, required)
  - `code` (`r2-edit-custom-domain-settings.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-edit-custom-domain-settings.response.4XX.errors.message`; string, required)
- `messages` (`r2-edit-custom-domain-settings.response.4XX.messages`; array of string, required)
- `result` (`r2-edit-custom-domain-settings.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`r2-edit-custom-domain-settings.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/r2/buckets/domains/custom/methods/edit/index.md
