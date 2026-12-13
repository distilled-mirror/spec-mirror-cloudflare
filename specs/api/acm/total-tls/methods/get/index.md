---
title: "Total TLS Settings Details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Total TLS Settings Details

Path: API Reference › ACM › Total TLS

`GET /zones/{zone_id}/acm/total_tls`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/acm/total_tls`

Get Total TLS Settings for a Zone.

Accepted token permissions (at least one required): `SSL and Certificates Write`, `SSL and Certificates Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`total-tls-total-tls-settings-details.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf acm total-tls get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/acm/total_tls \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const totalTLS = await client.acm.totalTLS.get({ zone_id: '023e105f4ecef8ad9ca31a8372d0c353' });

console.log(totalTLS.validity_period);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
total_tls = client.acm.total_tls.get(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(total_tls.validity_period)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/acm"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  totalTLS, err := client.ACM.TotalTLS.Get(context.TODO(), acm.TotalTLSGetParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", totalTLS.ValidityPeriod)
}

```

### Terraform

```terraform
resource "cloudflare_total_tls" "example_total_tls" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  enabled = true
  certificate_authority = "google"
}

# Import an existing cloudflare_total_tls:
# terraform import cloudflare_total_tls.example '<zone_id>'

data "cloudflare_total_tls" "example_total_tls" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

Total TLS Settings Details response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "certificate_authority": "google",
    "enabled": true,
    "validity_period": 90
  }
}
```

- `errors` (`total-tls-total-tls-settings-details.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`total-tls-total-tls-settings-details.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`total-tls-total-tls-settings-details.response.200.errors.message`; string, required)
  - `documentation_url` (`total-tls-total-tls-settings-details.response.200.errors.documentation_url`; string, optional)
  - `source` (`total-tls-total-tls-settings-details.response.200.errors.source`; object, optional)
    - `pointer` (`total-tls-total-tls-settings-details.response.200.errors.source.pointer`; string, optional)
- `messages` (`total-tls-total-tls-settings-details.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`total-tls-total-tls-settings-details.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`total-tls-total-tls-settings-details.response.200.messages.message`; string, required)
  - `documentation_url` (`total-tls-total-tls-settings-details.response.200.messages.documentation_url`; string, optional)
  - `source` (`total-tls-total-tls-settings-details.response.200.messages.source`; object, optional)
    - `pointer` (`total-tls-total-tls-settings-details.response.200.messages.source.pointer`; string, optional)
- `success` (`total-tls-total-tls-settings-details.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`total-tls-total-tls-settings-details.response.200.result`; object, optional)
  - `certificate_authority` (`total-tls-total-tls-settings-details.response.200.result.certificate_authority`; string, optional) — The Certificate Authority that Total TLS certificates will be issued through. Not returned in responses when Total TLS is disabled.
    - one of `"google"`, `"lets_encrypt"`, `"ssl_com"` · example: `"google"`
  - `enabled` (`total-tls-total-tls-settings-details.response.200.result.enabled`; boolean, optional) — If enabled, Total TLS will order a hostname specific TLS certificate for any proxied A, AAAA, or CNAME record in your zone.
    - example: `true`
  - `validity_period` (`total-tls-total-tls-settings-details.response.200.result.validity_period`; integer, optional) — The validity period in days for the certificates ordered via Total TLS. Not returned when Total TLS is disabled.
    - one of `90`

### 4XX

Total TLS Settings Details response failure.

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

- `errors` (`total-tls-total-tls-settings-details.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`total-tls-total-tls-settings-details.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`total-tls-total-tls-settings-details.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`total-tls-total-tls-settings-details.response.4XX.result`; object, required, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/acm/total-tls/methods/get/index.md
