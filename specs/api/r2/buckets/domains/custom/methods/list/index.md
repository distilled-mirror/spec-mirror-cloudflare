---
title: "List Custom Domains of Bucket"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Custom Domains of Bucket

Path: API Reference › R2 › Buckets › Domains › Custom

`GET /accounts/{account_id}/r2/buckets/{bucket_name}/domains/custom`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/r2/buckets/{bucket_name}/domains/custom`

Gets a list of all custom domains registered with an existing R2 bucket.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`r2-list-custom-domains.path.account_id`; string, required) — Cloudflare account ID that owns the R2 resource.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `bucket_name` (`r2-list-custom-domains.path.bucket_name`; string, required) — Name of the bucket.
  - maxLength: `64` · minLength: `3` · pattern: `^[a-z0-9][a-z0-9-]*[a-z0-9]` · example: `"example-bucket"`

## Header parameters

- `cf-r2-jurisdiction` (`r2-list-custom-domains.header.cf-r2-jurisdiction`; string, optional) — Jurisdiction where objects in this bucket are guaranteed to be stored.
  - one of `"default"`, `"eu"`, `"us"`, `"fedramp"`, `"fedramp-high"` · default: `"default"`

## Code samples

### cf CLI

```cf
cf r2 buckets domains custom list \
    --bucket-name <bucket-name>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/r2/buckets/$BUCKET_NAME/domains/custom \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const customs = await client.r2.buckets.domains.custom.list('example-bucket', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(customs.domains);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
customs = client.r2.buckets.domains.custom.list(
    bucket_name="example-bucket",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(customs.domains)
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
  customs, err := client.R2.Buckets.Domains.Custom.List(
    context.TODO(),
    "example-bucket",
    r2.BucketDomainCustomListParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", customs.Domains)
}

```

## Responses

### 200

List Custom Domains response.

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
    "domains": [
      {
        "domain": "prefix.example-domain.one.com",
        "enabled": false,
        "status": {
          "ownership": "deactivated",
          "ssl": "pending"
        },
        "zoneId": "36ca64a6d92827b8a6b90be344bb1bfd",
        "zoneName": "example-domain.one.com"
      },
      {
        "domain": "prefix.example-domain.two.com",
        "enabled": true,
        "status": {
          "ownership": "active",
          "ssl": "active"
        },
        "zoneId": "d9d28585d5f8f5b0f857b055bf574f19"
      }
    ]
  },
  "success": true
}
```

- `errors` (`r2-list-custom-domains.response.200.errors`; array of object, required)
  - `code` (`r2-list-custom-domains.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-list-custom-domains.response.200.errors.message`; string, required)
- `messages` (`r2-list-custom-domains.response.200.messages`; array of string, required)
- `result` (`r2-list-custom-domains.response.200.result`; object, required)
  - example: `{"domains":[{"domain":"prefix.example-domain.one.com","enabled":false,"status":{"ownership":"deactivated","ssl":"pending"},"zoneId":"36ca64a6d92827b8a6b90be344bb1bfd","zoneName":"example-domain.one.com"},{"domain":"prefix.example-domain.two.com","enabled":true,"status":{"ownership":"active","ssl":"active"},"zoneId":"d9d28585d5f8f5b0f857b055bf574f19"}]}`
  - `domains` (`r2-list-custom-domains.response.200.result.domains`; array of object, required)
    - `domain` (`r2-list-custom-domains.response.200.result.domains.domain`; string, required) — Domain name of the custom domain to be added.
    - `enabled` (`r2-list-custom-domains.response.200.result.domains.enabled`; boolean, required) — Whether this bucket is publicly accessible at the specified custom domain.
    - `status` (`r2-list-custom-domains.response.200.result.domains.status`; object, required)
      - `ownership` (`r2-list-custom-domains.response.200.result.domains.status.ownership`; string, required) — Ownership status of the domain.
        - one of `"pending"`, `"active"`, `"deactivated"`, `"blocked"`, `"error"`, `"unknown"`
      - `ssl` (`r2-list-custom-domains.response.200.result.domains.status.ssl`; string, required) — SSL certificate status.
        - one of `"initializing"`, `"pending"`, `"active"`, `"deactivated"`, `"error"`, `"unknown"`
    - `ciphers` (`r2-list-custom-domains.response.200.result.domains.ciphers`; array of string, optional) — An allowlist of ciphers for TLS termination. These ciphers must be in the BoringSSL format.
    - `minTLS` (`r2-list-custom-domains.response.200.result.domains.minTLS`; string, optional) — Minimum TLS Version the custom domain will accept for incoming connections. If not set, defaults to 1.0.
      - one of `"1.0"`, `"1.1"`, `"1.2"`, `"1.3"`
    - `zoneId` (`r2-list-custom-domains.response.200.result.domains.zoneId`; string, optional) — Zone ID of the custom domain resides in.
    - `zoneName` (`r2-list-custom-domains.response.200.result.domains.zoneName`; string, optional) — Zone that the custom domain resides in.
- `success` (`r2-list-custom-domains.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true`

### 4XX

List Custom Domains response failure.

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

- `errors` (`r2-list-custom-domains.response.4XX.errors`; array of object, required)
  - `code` (`r2-list-custom-domains.response.4XX.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`r2-list-custom-domains.response.4XX.errors.message`; string, required)
- `messages` (`r2-list-custom-domains.response.4XX.messages`; array of string, required)
- `result` (`r2-list-custom-domains.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`r2-list-custom-domains.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/r2/buckets/domains/custom/methods/list/index.md
