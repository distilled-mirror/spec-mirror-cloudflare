---
title: "Edit TLS setting for hostname"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Edit TLS setting for hostname

Path: API Reference › Zones › Hostnames › Settings › TLS

`PUT /zones/{zone_id}/hostnames/settings/{setting_id}/{hostname}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/hostnames/settings/{setting_id}/{hostname}`

Update the tls setting value for the hostname.

Accepted token permissions (at least one required): `SSL and Certificates Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`per-hostname-tls-settings-put.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `setting_id` (`per-hostname-tls-settings-put.path.setting_id`; string, required) — The TLS Setting name. The value type depends on the setting: - `ciphers`: value is an array of cipher suite strings (e.g., `["ECDHE-RSA-AES128-GCM-SHA256", "AES128-GCM-SHA256"]`). - `min_tls_version`: value is a TLS version string (`"1.0"`, `"1.1"`, `"1.2"`, or `"1.3"`). - `http2`: value is `"on"` or `"off"`.
  - one of `"ciphers"`, `"min_tls_version"`, `"http2"`
- `hostname` (`per-hostname-tls-settings-put.path.hostname`; string, required) — The hostname for which the tls settings are set.
  - example: `"app.example.com"`

## Request body

_Required._

- `value` (`per-hostname-tls-settings-put.value`; tls-certificates-and-hostnames\_value, required) — The TLS setting value. The type depends on the `setting_id` used in the request path: - `ciphers`: an array of allowed cipher suite strings in BoringSSL format (e.g., `["ECDHE-RSA-AES128-GCM-SHA256", "AES128-GCM-SHA256"]`). - `min_tls_version`: a string indicating the minimum TLS version — one of `"1.0"`, `"1.1"`, `"1.2"`, or `"1.3"` (e.g., `"1.2"`). - `http2`: a string indicating whether HTTP/2 is enabled — `"on"` or `"off"` (e.g., `"on"`).
  - one of the following:
    - `array<string>` — Used when `setting_id` is `ciphers`. An array of allowed cipher suite strings.
    - `string`: one of `"1.0"`, `"1.1"`, `"1.2"`, `"1.3"` — Used when `setting_id` is `min_tls_version`. The minimum TLS version.
    - `string`: one of `"on"`, `"off"` — Used when `setting_id` is `http2`. Whether HTTP/2 is enabled.

## Example request

```json
{
  "value": [
    "ECDHE-RSA-AES128-GCM-SHA256",
    "AES128-GCM-SHA256"
  ]
}
```

## Code samples

### cf CLI

```cf
cf zones hostnames settings tls update <hostname> \
    --setting-id <setting-id>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/zones/$ZONE_ID/hostnames/settings/$SETTING_ID/$HOSTNAME \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"value":["ECDHE-RSA-AES128-GCM-SHA256","AES128-GCM-SHA256"]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const setting = await client.hostnames.settings.tls.update('app.example.com', {
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  setting_id: 'ciphers',
  value: ['ECDHE-RSA-AES128-GCM-SHA256', 'AES128-GCM-SHA256'],
});

console.log(setting.created_at);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
setting = client.hostnames.settings.tls.update(
    hostname="app.example.com",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    setting_id="ciphers",
    value=["ECDHE-RSA-AES128-GCM-SHA256", "AES128-GCM-SHA256"],
)
print(setting.created_at)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/hostnames"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  setting, err := client.Hostnames.Settings.TLS.Update(
    context.TODO(),
    hostnames.SettingTLSUpdateParamsSettingIDCiphers,
    "app.example.com",
    hostnames.SettingTLSUpdateParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Value: cloudflare.F[hostnames.SettingValueUnionParam](hostnames.SettingValueArrayParam([]string{"ECDHE-RSA-AES128-GCM-SHA256", "AES128-GCM-SHA256"})),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", setting.CreatedAt)
}

```

### Terraform

```terraform
resource "cloudflare_hostname_tls_setting" "example_hostname_tls_setting" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  setting_id = "ciphers"
  hostname = "app.example.com"
  value = ["ECDHE-RSA-AES128-GCM-SHA256", "AES128-GCM-SHA256"]
}

# Import an existing cloudflare_hostname_tls_setting:
# terraform import cloudflare_hostname_tls_setting.example '<zone_id>/<setting_id>/<hostname>'
```

## Responses

### 200

Edit TLS setting for hostname response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created_at": "2023-07-10T20:01:50.219171Z",
    "hostname": "app.example.com",
    "status": "pending_deployment",
    "updated_at": "2023-07-10T20:01:50.219171Z",
    "value": [
      "ECDHE-RSA-AES128-GCM-SHA256",
      "AES128-GCM-SHA256"
    ]
  }
}
```

- `errors` (`per-hostname-tls-settings-put.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`per-hostname-tls-settings-put.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`per-hostname-tls-settings-put.response.200.errors.message`; string, required)
  - `documentation_url` (`per-hostname-tls-settings-put.response.200.errors.documentation_url`; string, optional)
  - `source` (`per-hostname-tls-settings-put.response.200.errors.source`; object, optional)
    - `pointer` (`per-hostname-tls-settings-put.response.200.errors.source.pointer`; string, optional)
- `messages` (`per-hostname-tls-settings-put.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`per-hostname-tls-settings-put.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`per-hostname-tls-settings-put.response.200.messages.message`; string, required)
  - `documentation_url` (`per-hostname-tls-settings-put.response.200.messages.documentation_url`; string, optional)
  - `source` (`per-hostname-tls-settings-put.response.200.messages.source`; object, optional)
    - `pointer` (`per-hostname-tls-settings-put.response.200.messages.source.pointer`; string, optional)
- `success` (`per-hostname-tls-settings-put.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`per-hostname-tls-settings-put.response.200.result`; object, optional)
  - `created_at` (`per-hostname-tls-settings-put.response.200.result.created_at`; string, optional) — This is the time the tls setting was originally created for this hostname.
    - format: `date-time` · example: `"2023-07-10T20:01:50.219171Z"`
  - `hostname` (`per-hostname-tls-settings-put.response.200.result.hostname`; string, optional) — The hostname for which the tls settings are set.
    - example: `"app.example.com"`
  - `status` (`per-hostname-tls-settings-put.response.200.result.status`; string, optional) — Deployment status for the given tls setting.
    - example: `"pending_deployment"`
  - `updated_at` (`per-hostname-tls-settings-put.response.200.result.updated_at`; string, optional) — This is the time the tls setting was updated.
    - format: `date-time` · example: `"2023-07-10T20:01:50.219171Z"`
  - `value` (`per-hostname-tls-settings-put.response.200.result.value`; tls-certificates-and-hostnames\_value, optional) — The TLS setting value. The type depends on the `setting_id` used in the request path: - `ciphers`: an array of allowed cipher suite strings in BoringSSL format (e.g., `["ECDHE-RSA-AES128-GCM-SHA256", "AES128-GCM-SHA256"]`). - `min_tls_version`: a string indicating the minimum TLS version — one of `"1.0"`, `"1.1"`, `"1.2"`, or `"1.3"` (e.g., `"1.2"`). - `http2`: a string indicating whether HTTP/2 is enabled — `"on"` or `"off"` (e.g., `"on"`).
    - one of the following:
      - `array<string>` — Used when `setting_id` is `ciphers`. An array of allowed cipher suite strings.
      - `string`: one of `"1.0"`, `"1.1"`, `"1.2"`, `"1.3"` — Used when `setting_id` is `min_tls_version`. The minimum TLS version.
      - `string`: one of `"on"`, `"off"` — Used when `setting_id` is `http2`. Whether HTTP/2 is enabled.

### 4XX

Edit TLS setting for hostname response failure.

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

- `errors` (`per-hostname-tls-settings-put.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`per-hostname-tls-settings-put.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`per-hostname-tls-settings-put.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`per-hostname-tls-settings-put.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zones/hostnames/settings/tls/methods/update/index.md
