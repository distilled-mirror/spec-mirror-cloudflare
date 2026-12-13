---
title: "Edit Universal SSL Settings"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Edit Universal SSL Settings

Path: API Reference › SSL › Universal › Settings

`PATCH /zones/{zone_id}/ssl/universal/settings`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/ssl/universal/settings`

Patch Universal SSL Settings for a Zone.

Accepted token permissions (at least one required): `SSL and Certificates Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`universal-ssl-settings-for-a-zone-edit-universal-ssl-settings.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `enabled` (`universal-ssl-settings-for-a-zone-edit-universal-ssl-settings.enabled`; boolean, optional) — Disabling Universal SSL removes any currently active Universal SSL certificates for your zone from the edge and prevents any future Universal SSL certificates from being ordered. If there are no advanced certificates or custom certificates uploaded for the domain, visitors will be unable to access the domain over HTTPS. By disabling Universal SSL, you understand that the following Cloudflare settings and preferences will result in visitors being unable to visit your domain unless you have uploaded a custom certificate or purchased an advanced certificate. * HSTS * Always Use HTTPS * Opportunistic Encryption * Onion Routing * Any Page Rules redirecting traffic to HTTPS Similarly, any HTTP redirect to HTTPS at the origin while the Cloudflare proxy is enabled will result in users being unable to visit your site without a valid certificate at Cloudflare's edge. If you do not have a valid custom or advanced certificate at Cloudflare's edge and are unsure if any of the above Cloudflare settings are enabled, or if any HTTP redirects exist at your origin, we advise leaving Universal SSL enabled for your domain.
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
cf ssl universal settings edit
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/zones/$ZONE_ID/ssl/universal/settings \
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

const universalSSLSettings = await client.ssl.universal.settings.edit({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(universalSSLSettings.enabled);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
universal_ssl_settings = client.ssl.universal.settings.edit(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(universal_ssl_settings.enabled)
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
  universalSSLSettings, err := client.SSL.Universal.Settings.Edit(context.TODO(), ssl.UniversalSettingEditParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    UniversalSSLSettings: ssl.UniversalSSLSettingsParam{

    },
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", universalSSLSettings.Enabled)
}

```

### Terraform

```terraform
resource "cloudflare_universal_ssl_setting" "example_universal_ssl_setting" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  enabled = true
}

# Import an existing cloudflare_universal_ssl_setting:
# terraform import cloudflare_universal_ssl_setting.example '<zone_id>'
```

## Responses

### 200

Edit Universal SSL Settings response.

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

- `errors` (`universal-ssl-settings-for-a-zone-edit-universal-ssl-settings.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`universal-ssl-settings-for-a-zone-edit-universal-ssl-settings.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`universal-ssl-settings-for-a-zone-edit-universal-ssl-settings.response.200.errors.message`; string, required)
  - `documentation_url` (`universal-ssl-settings-for-a-zone-edit-universal-ssl-settings.response.200.errors.documentation_url`; string, optional)
  - `source` (`universal-ssl-settings-for-a-zone-edit-universal-ssl-settings.response.200.errors.source`; object, optional)
    - `pointer` (`universal-ssl-settings-for-a-zone-edit-universal-ssl-settings.response.200.errors.source.pointer`; string, optional)
- `messages` (`universal-ssl-settings-for-a-zone-edit-universal-ssl-settings.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`universal-ssl-settings-for-a-zone-edit-universal-ssl-settings.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`universal-ssl-settings-for-a-zone-edit-universal-ssl-settings.response.200.messages.message`; string, required)
  - `documentation_url` (`universal-ssl-settings-for-a-zone-edit-universal-ssl-settings.response.200.messages.documentation_url`; string, optional)
  - `source` (`universal-ssl-settings-for-a-zone-edit-universal-ssl-settings.response.200.messages.source`; object, optional)
    - `pointer` (`universal-ssl-settings-for-a-zone-edit-universal-ssl-settings.response.200.messages.source.pointer`; string, optional)
- `success` (`universal-ssl-settings-for-a-zone-edit-universal-ssl-settings.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`universal-ssl-settings-for-a-zone-edit-universal-ssl-settings.response.200.result`; object, optional)
  - `enabled` (`universal-ssl-settings-for-a-zone-edit-universal-ssl-settings.response.200.result.enabled`; boolean, optional) — Disabling Universal SSL removes any currently active Universal SSL certificates for your zone from the edge and prevents any future Universal SSL certificates from being ordered. If there are no advanced certificates or custom certificates uploaded for the domain, visitors will be unable to access the domain over HTTPS. By disabling Universal SSL, you understand that the following Cloudflare settings and preferences will result in visitors being unable to visit your domain unless you have uploaded a custom certificate or purchased an advanced certificate. * HSTS * Always Use HTTPS * Opportunistic Encryption * Onion Routing * Any Page Rules redirecting traffic to HTTPS Similarly, any HTTP redirect to HTTPS at the origin while the Cloudflare proxy is enabled will result in users being unable to visit your site without a valid certificate at Cloudflare's edge. If you do not have a valid custom or advanced certificate at Cloudflare's edge and are unsure if any of the above Cloudflare settings are enabled, or if any HTTP redirects exist at your origin, we advise leaving Universal SSL enabled for your domain.
    - example: `true`

### 4XX

Edit Universal SSL Settings response failure.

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

- `errors` (`universal-ssl-settings-for-a-zone-edit-universal-ssl-settings.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`universal-ssl-settings-for-a-zone-edit-universal-ssl-settings.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`universal-ssl-settings-for-a-zone-edit-universal-ssl-settings.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`universal-ssl-settings-for-a-zone-edit-universal-ssl-settings.response.4XX.result`; object, required, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/ssl/universal/settings/methods/edit/index.md
