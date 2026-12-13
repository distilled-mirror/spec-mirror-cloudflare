---
title: "Set Enablement for Zone"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Set Enablement for Zone

Path: API Reference › SSL › Origin TLS Client Auth › Settings

`PUT /zones/{zone_id}/origin_tls_client_auth/settings`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/origin_tls_client_auth/settings`

Enable or disable zone-level authenticated origin pulls. 'enabled' should be set true either before/after the certificate is uploaded to see the certificate in use.

Accepted token permissions (at least one required): `SSL and Certificates Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`zone-level-authenticated-origin-pulls-set-enablement-for-zone.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `enabled` (`zone-level-authenticated-origin-pulls-set-enablement-for-zone.enabled`; boolean, required) — Indicates whether zone-level authenticated origin pulls is enabled.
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
cf ssl origin-tls-client-auth settings update \
    --enabled
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/zones/$ZONE_ID/origin_tls_client_auth/settings \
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

const setting = await client.originTLSClientAuth.settings.update({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  enabled: true,
});

console.log(setting.enabled);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
setting = client.origin_tls_client_auth.settings.update(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    enabled=True,
)
print(setting.enabled)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/origin_tls_client_auth"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  setting, err := client.OriginTLSClientAuth.Settings.Update(context.TODO(), origin_tls_client_auth.SettingUpdateParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Enabled: cloudflare.F(true),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", setting.Enabled)
}

```

### Terraform

```terraform
resource "cloudflare_authenticated_origin_pulls_settings" "example_authenticated_origin_pulls_settings" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  enabled = true
}

# Import an existing cloudflare_authenticated_origin_pulls_settings:
# terraform import cloudflare_authenticated_origin_pulls_settings.example '<zone_id>'
```

## Responses

### 200

Set Enablement for Zone response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "enabled": true
  }
}
```

- `errors` (`zone-level-authenticated-origin-pulls-set-enablement-for-zone.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zone-level-authenticated-origin-pulls-set-enablement-for-zone.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-level-authenticated-origin-pulls-set-enablement-for-zone.response.200.errors.message`; string, required)
  - `documentation_url` (`zone-level-authenticated-origin-pulls-set-enablement-for-zone.response.200.errors.documentation_url`; string, optional)
  - `source` (`zone-level-authenticated-origin-pulls-set-enablement-for-zone.response.200.errors.source`; object, optional)
    - `pointer` (`zone-level-authenticated-origin-pulls-set-enablement-for-zone.response.200.errors.source.pointer`; string, optional)
- `messages` (`zone-level-authenticated-origin-pulls-set-enablement-for-zone.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zone-level-authenticated-origin-pulls-set-enablement-for-zone.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-level-authenticated-origin-pulls-set-enablement-for-zone.response.200.messages.message`; string, required)
  - `documentation_url` (`zone-level-authenticated-origin-pulls-set-enablement-for-zone.response.200.messages.documentation_url`; string, optional)
  - `source` (`zone-level-authenticated-origin-pulls-set-enablement-for-zone.response.200.messages.source`; object, optional)
    - `pointer` (`zone-level-authenticated-origin-pulls-set-enablement-for-zone.response.200.messages.source.pointer`; string, optional)
- `success` (`zone-level-authenticated-origin-pulls-set-enablement-for-zone.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`zone-level-authenticated-origin-pulls-set-enablement-for-zone.response.200.result`; object, optional)
  - `enabled` (`zone-level-authenticated-origin-pulls-set-enablement-for-zone.response.200.result.enabled`; boolean, optional) — Indicates whether zone-level authenticated origin pulls is enabled.
    - example: `true`

### 4XX

Set Enablement for Zone response failure.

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

- `errors` (`zone-level-authenticated-origin-pulls-set-enablement-for-zone.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zone-level-authenticated-origin-pulls-set-enablement-for-zone.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`zone-level-authenticated-origin-pulls-set-enablement-for-zone.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`zone-level-authenticated-origin-pulls-set-enablement-for-zone.response.4XX.result`; object, required, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/ssl/origin-tls-client-auth/settings/methods/update/index.md
