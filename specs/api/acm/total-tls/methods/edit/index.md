---
title: "Enable or Disable Total TLS"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Enable or Disable Total TLS

Path: API Reference › ACM › Total TLS

`POST /zones/{zone_id}/acm/total_tls`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/acm/total_tls`

Set Total TLS Settings or disable the feature for a Zone.

Accepted token permissions (at least one required): `SSL and Certificates Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`total-tls-enable-or-disable-total-tls.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `enabled` (`total-tls-enable-or-disable-total-tls.enabled`; boolean, required) — If enabled, Total TLS will order a hostname specific TLS certificate for any proxied A, AAAA, or CNAME record in your zone.
  - example: `true`
- `certificate_authority` (`total-tls-enable-or-disable-total-tls.certificate_authority`; string, optional) — The Certificate Authority that Total TLS certificates will be issued through. Not returned in responses when Total TLS is disabled.
  - one of `"google"`, `"lets_encrypt"`, `"ssl_com"` · example: `"google"`

## Example request

```json
{
  "certificate_authority": "google",
  "enabled": true
}
```

## Code samples

### cf CLI

```cf
cf acm total-tls edit \
    --enabled
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/zones/$ZONE_ID/acm/total_tls \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"enabled":true}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.acm.totalTLS.edit({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  enabled: true,
});

console.log(response.validity_period);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.acm.total_tls.edit(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    enabled=True,
)
print(response.validity_period)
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
  response, err := client.ACM.TotalTLS.Edit(context.TODO(), acm.TotalTLSEditParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Enabled: cloudflare.F(true),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ValidityPeriod)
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
```

## Responses

### 200

Enable or Disable Total TLS response.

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

- `errors` (`total-tls-enable-or-disable-total-tls.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`total-tls-enable-or-disable-total-tls.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`total-tls-enable-or-disable-total-tls.response.200.errors.message`; string, required)
  - `documentation_url` (`total-tls-enable-or-disable-total-tls.response.200.errors.documentation_url`; string, optional)
  - `source` (`total-tls-enable-or-disable-total-tls.response.200.errors.source`; object, optional)
    - `pointer` (`total-tls-enable-or-disable-total-tls.response.200.errors.source.pointer`; string, optional)
- `messages` (`total-tls-enable-or-disable-total-tls.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`total-tls-enable-or-disable-total-tls.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`total-tls-enable-or-disable-total-tls.response.200.messages.message`; string, required)
  - `documentation_url` (`total-tls-enable-or-disable-total-tls.response.200.messages.documentation_url`; string, optional)
  - `source` (`total-tls-enable-or-disable-total-tls.response.200.messages.source`; object, optional)
    - `pointer` (`total-tls-enable-or-disable-total-tls.response.200.messages.source.pointer`; string, optional)
- `success` (`total-tls-enable-or-disable-total-tls.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`total-tls-enable-or-disable-total-tls.response.200.result`; object, optional)
  - `certificate_authority` (`total-tls-enable-or-disable-total-tls.response.200.result.certificate_authority`; string, optional) — The Certificate Authority that Total TLS certificates will be issued through. Not returned in responses when Total TLS is disabled.
    - one of `"google"`, `"lets_encrypt"`, `"ssl_com"` · example: `"google"`
  - `enabled` (`total-tls-enable-or-disable-total-tls.response.200.result.enabled`; boolean, optional) — If enabled, Total TLS will order a hostname specific TLS certificate for any proxied A, AAAA, or CNAME record in your zone.
    - example: `true`
  - `validity_period` (`total-tls-enable-or-disable-total-tls.response.200.result.validity_period`; integer, optional) — The validity period in days for the certificates ordered via Total TLS. Not returned when Total TLS is disabled.
    - one of `90`

### 4XX

Enable or Disable Total TLS response failure.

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
  "result": null,
  "success": false
}
```

- `errors` (`total-tls-enable-or-disable-total-tls.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`total-tls-enable-or-disable-total-tls.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`total-tls-enable-or-disable-total-tls.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`total-tls-enable-or-disable-total-tls.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/acm/total-tls/methods/edit/index.md
