---
title: "Get Origin TLS Compliance Modes setting"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Origin TLS Compliance Modes setting

Path: API Reference › Zones › Origin TLS Compliance Modes

`GET /zones/{zone_id}/settings/origin_tls_compliance_modes`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/settings/origin_tls_compliance_modes`

Origin TLS Compliance Modes constrains the set of TLS key-exchange algorithms Cloudflare may use when establishing the TLS connection to the zone's origin. The value is a list of named compliance modes (currently `fips` and `pqh`). Multiple modes are combined as the intersection of their permitted algorithm lists. An empty list (or no rule configured) means no compliance constraint is applied.

Accepted token permissions (at least one required): `Zone Settings Write`, `Zone Settings Read`, `Zone Read`, `Zone Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`zone-cache-settings-get-origin-tls-compliance-modes-setting.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf zones origin-tls-compliance-modes get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/settings/origin_tls_compliance_modes \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const originTLSComplianceMode = await client.originTLSComplianceModes.get({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(originTLSComplianceMode.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
origin_tls_compliance_mode = client.origin_tls_compliance_modes.get(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(origin_tls_compliance_mode.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/origin_tls_compliance_modes"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  originTLSComplianceMode, err := client.OriginTLSComplianceModes.Get(context.TODO(), origin_tls_compliance_modes.OriginTLSComplianceModeGetParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", originTLSComplianceMode.ID)
}

```

### Terraform

```terraform
resource "cloudflare_origin_tls_compliance_modes" "example_origin_tls_compliance_modes" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  value = ["fips", "pqh"]
}

# Import an existing cloudflare_origin_tls_compliance_modes:
# terraform import cloudflare_origin_tls_compliance_modes.example '<zone_id>'

data "cloudflare_origin_tls_compliance_modes" "example_origin_tls_compliance_modes" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

Get Origin TLS Compliance Modes setting response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "editable": true,
    "id": "origin_tls_compliance_modes",
    "modified_on": "2014-01-01T05:20:00.12345Z",
    "value": [
      "fips",
      "pqh"
    ]
  }
}
```

- `errors` (`zone-cache-settings-get-origin-tls-compliance-modes-setting.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zone-cache-settings-get-origin-tls-compliance-modes-setting.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-cache-settings-get-origin-tls-compliance-modes-setting.response.200.errors.message`; string, required)
- `messages` (`zone-cache-settings-get-origin-tls-compliance-modes-setting.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zone-cache-settings-get-origin-tls-compliance-modes-setting.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-cache-settings-get-origin-tls-compliance-modes-setting.response.200.messages.message`; string, required)
- `success` (`zone-cache-settings-get-origin-tls-compliance-modes-setting.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`zone-cache-settings-get-origin-tls-compliance-modes-setting.response.200.result`; object, optional) — Origin TLS Compliance Modes constrains the set of TLS key-exchange algorithms Cloudflare may use when establishing the TLS connection to the zone's origin. The value is a list of named compliance modes (currently `fips` and `pqh`). Multiple modes are combined as the intersection of their permitted algorithm lists.
  - `id` (`zone-cache-settings-get-origin-tls-compliance-modes-setting.response.200.result.id`; string, required) — ID of the zone setting.
    - one of `"origin_tls_compliance_modes"` · example: `"origin_tls_compliance_modes"`
  - `value` (`zone-cache-settings-get-origin-tls-compliance-modes-setting.response.200.result.value`; array of string, required) — List of TLS compliance modes that constrain the key-exchange algorithms Cloudflare may use when establishing the TLS connection to the zone's origin. Currently supported values are `fips` (FIPS-approved curves) and `pqh` (post-quantum hybrid). Future modes (e.g. `cnsa2`) may be added; clients should treat unknown values as opaque strings. Multiple modes are combined as the intersection of their permitted algorithm lists; selections whose intersection is empty are rejected. An empty list clears the constraint.
    - maxLength: `64` · example: `["fips","pqh"]`
  - `modified_on` (`zone-cache-settings-get-origin-tls-compliance-modes-setting.response.200.result.modified_on`; string, optional, nullable) — Last time this setting was modified.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`

### 4XX

Get Origin TLS Compliance Modes setting response failure.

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

- `errors` (`zone-cache-settings-get-origin-tls-compliance-modes-setting.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zone-cache-settings-get-origin-tls-compliance-modes-setting.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zone-cache-settings-get-origin-tls-compliance-modes-setting.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zone-cache-settings-get-origin-tls-compliance-modes-setting.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zones/origin-tls-compliance-modes/methods/get/index.md
