---
title: "Get Certificate Pack Quotas"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Certificate Pack Quotas

Path: API Reference › SSL › Certificate Packs › Quota

`GET /zones/{zone_id}/ssl/certificate_packs/quota`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/ssl/certificate_packs/quota`

For a given zone, list certificate pack quotas.

Accepted token permissions (at least one required): `SSL and Certificates Write`, `SSL and Certificates Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`certificate-packs-get-certificate-pack-quotas.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf ssl certificate-packs quota get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/ssl/certificate_packs/quota \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const quota = await client.ssl.certificatePacks.quota.get({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(quota.advanced);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
quota = client.ssl.certificate_packs.quota.get(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(quota.advanced)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/ssl"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  quota, err := client.SSL.CertificatePacks.Quota.Get(context.TODO(), ssl.CertificatePackQuotaGetParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", quota.Advanced)
}

```

## Responses

### 200

Get Certificate Pack Quotas response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "advanced": {
      "allocated": 0,
      "used": 0
    }
  }
}
```

- `errors` (`certificate-packs-get-certificate-pack-quotas.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`certificate-packs-get-certificate-pack-quotas.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`certificate-packs-get-certificate-pack-quotas.response.200.errors.message`; string, required)
  - `documentation_url` (`certificate-packs-get-certificate-pack-quotas.response.200.errors.documentation_url`; string, optional)
  - `source` (`certificate-packs-get-certificate-pack-quotas.response.200.errors.source`; object, optional)
    - `pointer` (`certificate-packs-get-certificate-pack-quotas.response.200.errors.source.pointer`; string, optional)
- `messages` (`certificate-packs-get-certificate-pack-quotas.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`certificate-packs-get-certificate-pack-quotas.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`certificate-packs-get-certificate-pack-quotas.response.200.messages.message`; string, required)
  - `documentation_url` (`certificate-packs-get-certificate-pack-quotas.response.200.messages.documentation_url`; string, optional)
  - `source` (`certificate-packs-get-certificate-pack-quotas.response.200.messages.source`; object, optional)
    - `pointer` (`certificate-packs-get-certificate-pack-quotas.response.200.messages.source.pointer`; string, optional)
- `success` (`certificate-packs-get-certificate-pack-quotas.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`certificate-packs-get-certificate-pack-quotas.response.200.result`; object, optional)
  - `advanced` (`certificate-packs-get-certificate-pack-quotas.response.200.result.advanced`; object, optional)
    - `allocated` (`certificate-packs-get-certificate-pack-quotas.response.200.result.advanced.allocated`; integer, optional) — Quantity Allocated.
    - `used` (`certificate-packs-get-certificate-pack-quotas.response.200.result.advanced.used`; integer, optional) — Quantity Used.

### 4XX

Get Certificate Pack Quotas response failure.

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "success": false,
  "result": null
}
```

- `errors` (`certificate-packs-get-certificate-pack-quotas.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`certificate-packs-get-certificate-pack-quotas.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`certificate-packs-get-certificate-pack-quotas.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`certificate-packs-get-certificate-pack-quotas.response.4XX.result`; object, required, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/ssl/certificate-packs/quota/methods/get/index.md
