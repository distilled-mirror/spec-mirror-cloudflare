---
title: "Patch Auto-Origin TLS KEX enrollment status for the given zone"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Patch Auto-Origin TLS KEX enrollment status for the given zone

Path: API Reference › SSL › Auto Origin TLS KEX

`PATCH /zones/{zone_id}/settings/auto_origin_tls_kex`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/settings/auto_origin_tls_kex`

Enable or disable Auto-Origin TLS KEX selection for the zone by sending `{"enabled": true}` or `{"enabled": false}`. When enabled, Cloudflare runs a periodic scan of the zone's origins to determine the preferred key-exchange algorithm and writes that preference to the edge so it is sent first in the TLS ClientHello to the origin.

Accepted token permissions (at least one required): `Zone Settings Write`, `Workers Routes Write`, `SSL and Certificates Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`ssl-detector-auto-origin-tls-kex-patch-enrollment.path.zone_id`; string, required)
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `enabled` (`ssl-detector-auto-origin-tls-kex-patch-enrollment.enabled`; boolean, required) — Controls enablement of Auto-Origin TLS KEX selection for the zone.
  - example: `true`

## Example request

```json
{
  "enabled": true
}
```

## Code samples

### cf CLI

```cf
cf ssl auto-origin-tls-kex edit \
    --enabled
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/zones/$ZONE_ID/settings/auto_origin_tls_kex \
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

const response = await client.ssl.autoOriginTLSKex.edit({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  enabled: true,
});

console.log(response.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.ssl.auto_origin_tls_kex.edit(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    enabled=True,
)
print(response.id)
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
  response, err := client.SSL.AutoOriginTLSKex.Edit(context.TODO(), ssl.AutoOriginTLSKexEditParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Enabled: cloudflare.F(true),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ID)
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
```

## Responses

### 200

Patch Auto-Origin TLS KEX enrollment status response.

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

- `errors` (`ssl-detector-auto-origin-tls-kex-patch-enrollment.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`ssl-detector-auto-origin-tls-kex-patch-enrollment.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`ssl-detector-auto-origin-tls-kex-patch-enrollment.response.200.errors.message`; string, required)
- `messages` (`ssl-detector-auto-origin-tls-kex-patch-enrollment.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`ssl-detector-auto-origin-tls-kex-patch-enrollment.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ssl-detector-auto-origin-tls-kex-patch-enrollment.response.200.messages.message`; string, required)
- `result` (`ssl-detector-auto-origin-tls-kex-patch-enrollment.response.200.result`; object, required)
  - `enabled` (`ssl-detector-auto-origin-tls-kex-patch-enrollment.response.200.result.enabled`; boolean, required) — Whether Auto-Origin TLS KEX selection is enabled for the zone.
    - example: `true`
  - `id` (`ssl-detector-auto-origin-tls-kex-patch-enrollment.response.200.result.id`; string, required)
    - example: `"auto_origin_tls_kex"`
  - `modified_on` (`ssl-detector-auto-origin-tls-kex-patch-enrollment.response.200.result.modified_on`; string, required) — Last time this setting was modified.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
- `success` (`ssl-detector-auto-origin-tls-kex-patch-enrollment.response.200.success`; boolean, required) — Indicates the API call's success or failure.
  - example: `true`

### 4XX

Patch Auto-Origin TLS KEX enrollment status failure.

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

- `errors` (`ssl-detector-auto-origin-tls-kex-patch-enrollment.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[]`
- `messages` (`ssl-detector-auto-origin-tls-kex-patch-enrollment.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`ssl-detector-auto-origin-tls-kex-patch-enrollment.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ssl-detector-auto-origin-tls-kex-patch-enrollment.response.4XX.messages.message`; string, required)
- `result` (`ssl-detector-auto-origin-tls-kex-patch-enrollment.response.4XX.result`; object, required)
  - `enabled` (`ssl-detector-auto-origin-tls-kex-patch-enrollment.response.4XX.result.enabled`; boolean, required) — Whether Auto-Origin TLS KEX selection is enabled for the zone.
    - example: `true`
  - `id` (`ssl-detector-auto-origin-tls-kex-patch-enrollment.response.4XX.result.id`; string, required)
    - example: `"auto_origin_tls_kex"`
  - `modified_on` (`ssl-detector-auto-origin-tls-kex-patch-enrollment.response.4XX.result.modified_on`; string, required) — Last time this setting was modified.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
- `success` (`ssl-detector-auto-origin-tls-kex-patch-enrollment.response.4XX.success`; boolean, required) — Indicates the API call's success or failure.
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/ssl/auto-origin-tls-kex/methods/edit/index.md
