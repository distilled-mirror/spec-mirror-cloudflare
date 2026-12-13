---
title: "Get Auto-Origin TLS KEX enrollment status for the given zone"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Auto-Origin TLS KEX enrollment status for the given zone

Path: API Reference › SSL › Auto Origin TLS KEX

`GET /zones/{zone_id}/settings/auto_origin_tls_kex`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/settings/auto_origin_tls_kex`

When enabled, Cloudflare automatically selects the preferred TLS key-exchange algorithm to use when establishing the TLS connection to the zone's origin, picking from the algorithms permitted by the zone's `origin_tls_compliance_modes` setting. When disabled, the default key-exchange ordering is used.

Accepted token permissions (at least one required): `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Zone Settings Write`, `Zone Settings Read`, `Workers Routes Write`, `Workers Routes Read`, `SSL and Certificates Write`, `SSL and Certificates Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`ssl-detector-auto-origin-tls-kex-get-enrollment.path.zone_id`; string, required)
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf ssl auto-origin-tls-kex get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/settings/auto_origin_tls_kex \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const autoOriginTLSKex = await client.ssl.autoOriginTLSKex.get({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(autoOriginTLSKex.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
auto_origin_tls_kex = client.ssl.auto_origin_tls_kex.get(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(auto_origin_tls_kex.id)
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
  autoOriginTLSKex, err := client.SSL.AutoOriginTLSKex.Get(context.TODO(), ssl.AutoOriginTLSKexGetParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", autoOriginTLSKex.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zone_auto_origin_tls_kex" "example_zone_auto_origin_tls_kex" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  enabled = true
}

# Import an existing cloudflare_zone_auto_origin_tls_kex:
# terraform import cloudflare_zone_auto_origin_tls_kex.example '<zone_id>'

data "cloudflare_zone_auto_origin_tls_kex" "example_zone_auto_origin_tls_kex" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

Get Auto-Origin TLS KEX enrollment status response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "enabled": false,
    "id": "auto_origin_tls_kex",
    "modified_on": "2014-01-01T05:20:00.12345Z"
  },
  "success": true
}
```

- `errors` (`ssl-detector-auto-origin-tls-kex-get-enrollment.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`ssl-detector-auto-origin-tls-kex-get-enrollment.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`ssl-detector-auto-origin-tls-kex-get-enrollment.response.200.errors.message`; string, required)
- `messages` (`ssl-detector-auto-origin-tls-kex-get-enrollment.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`ssl-detector-auto-origin-tls-kex-get-enrollment.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ssl-detector-auto-origin-tls-kex-get-enrollment.response.200.messages.message`; string, required)
- `result` (`ssl-detector-auto-origin-tls-kex-get-enrollment.response.200.result`; object, required)
  - `enabled` (`ssl-detector-auto-origin-tls-kex-get-enrollment.response.200.result.enabled`; boolean, required) — Whether Auto-Origin TLS KEX selection is enabled for the zone.
    - example: `true`
  - `id` (`ssl-detector-auto-origin-tls-kex-get-enrollment.response.200.result.id`; string, required)
    - example: `"auto_origin_tls_kex"`
  - `modified_on` (`ssl-detector-auto-origin-tls-kex-get-enrollment.response.200.result.modified_on`; string, required) — Last time this setting was modified.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
- `success` (`ssl-detector-auto-origin-tls-kex-get-enrollment.response.200.success`; boolean, required) — Indicates the API call's success or failure.
  - example: `true`

### 4XX

Get Auto-Origin TLS KEX enrollment status failure.

#### Example

```json
{
  "errors": [
    {
      "code": 1009,
      "message": "Missing field 'enabled' in JSON body"
    }
  ],
  "messages": [],
  "result": {
    "enabled": false,
    "id": "auto_origin_tls_kex",
    "modified_on": "2014-01-01T05:20:00.12345Z"
  },
  "success": false
}
```

- `errors` (`ssl-detector-auto-origin-tls-kex-get-enrollment.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[]`
- `messages` (`ssl-detector-auto-origin-tls-kex-get-enrollment.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`ssl-detector-auto-origin-tls-kex-get-enrollment.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ssl-detector-auto-origin-tls-kex-get-enrollment.response.4XX.messages.message`; string, required)
- `result` (`ssl-detector-auto-origin-tls-kex-get-enrollment.response.4XX.result`; object, required)
  - `enabled` (`ssl-detector-auto-origin-tls-kex-get-enrollment.response.4XX.result.enabled`; boolean, required) — Whether Auto-Origin TLS KEX selection is enabled for the zone.
    - example: `true`
  - `id` (`ssl-detector-auto-origin-tls-kex-get-enrollment.response.4XX.result.id`; string, required)
    - example: `"auto_origin_tls_kex"`
  - `modified_on` (`ssl-detector-auto-origin-tls-kex-get-enrollment.response.4XX.result.modified_on`; string, required) — Last time this setting was modified.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
- `success` (`ssl-detector-auto-origin-tls-kex-get-enrollment.response.4XX.success`; boolean, required) — Indicates the API call's success or failure.
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/ssl/auto-origin-tls-kex/methods/get/index.md
