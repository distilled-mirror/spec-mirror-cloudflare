---
title: "Update Google Tag Gateway configuration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Google Tag Gateway configuration

Path: API Reference › Google Tag Gateway › Config

`PUT /zones/{zone_id}/settings/google-tag-gateway/config`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/settings/google-tag-gateway/config`

Updates the Google Tag Gateway configuration for a zone.

Accepted token permissions (at least one required): `Zaraz Edit`, `Zaraz Admin`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`zone-settings-change-google-tag-gateway-config.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `enabled` (`zone-settings-change-google-tag-gateway-config.enabled`; boolean, required) — Enables or disables Google Tag Gateway for this zone.
  - example: `true`
- `endpoint` (`zone-settings-change-google-tag-gateway-config.endpoint`; string, required) — Specifies the endpoint path for proxying Google Tag Manager requests. Use an absolute path starting with '/', with no nested paths and alphanumeric characters only (e.g. /metrics).
  - example: `"/metrics"`
- `measurementId` (`zone-settings-change-google-tag-gateway-config.measurementId`; string, required) — Specify the Google Tag Manager container or measurement ID (e.g. GTM-XXXXXXX or G-XXXXXXXXXX).
  - example: `"GTM-P2F3N47Q"`
- `forwardClientIpHeaders` (`zone-settings-change-google-tag-gateway-config.forwardClientIpHeaders`; boolean, optional) — Requests forwarding of client IP-related headers when enabled. Forwarding occurs only when the deployed Google Tag Gateway worker supports this setting; otherwise, the headers are stripped. When disabled, client IP-related headers are stripped. If omitted, the previously stored value is kept; new configurations default to true.
  - example: `true`
- `hideOriginalIp` (`zone-settings-change-google-tag-gateway-config.hideOriginalIp`; boolean, optional, deprecated) — Deprecated. This value is stored but has no effect on traffic. Use `forwardClientIpHeaders` to request forwarding of client IP-related headers to Google. Optional in requests: if omitted, the previously stored value is kept. Responses always include it.
  - example: `true`
- `setUpTag` (`zone-settings-change-google-tag-gateway-config.setUpTag`; boolean, optional, nullable) — Set up the associated Google Tag on the zone automatically when enabled.
  - example: `true`

## Example request

```json
{
  "enabled": true,
  "endpoint": "/metrics",
  "forwardClientIpHeaders": true,
  "hideOriginalIp": true,
  "measurementId": "GTM-P2F3N47Q",
  "setUpTag": true
}
```

## Code samples

### cf CLI

```cf
cf google-tag-gateway config update \
    --enabled \
    --endpoint <endpoint> \
    --measurement-id <measurement-id>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/zones/$ZONE_ID/settings/google-tag-gateway/config \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"enabled":true,"endpoint":"/metrics","measurementId":"GTM-P2F3N47Q"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const config = await client.googleTagGateway.config.update({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  enabled: true,
  endpoint: '/metrics',
  measurementId: 'GTM-P2F3N47Q',
});

console.log(config.hideOriginalIp);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
config = client.google_tag_gateway.config.update(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    enabled=True,
    endpoint="/metrics",
    measurement_id="GTM-P2F3N47Q",
)
print(config.hide_original_ip)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/google_tag_gateway"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  config, err := client.GoogleTagGateway.Config.Update(context.TODO(), google_tag_gateway.ConfigUpdateParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Config: google_tag_gateway.ConfigParam{
      Enabled: cloudflare.F(true),
      Endpoint: cloudflare.F("/metrics"),
      MeasurementID: cloudflare.F("GTM-P2F3N47Q"),
    },
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", config.HideOriginalIP)
}

```

### Terraform

```terraform
resource "cloudflare_google_tag_gateway" "example_google_tag_gateway" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  enabled = true
  endpoint = "/metrics"
  hide_original_ip = true
  measurement_id = "GTM-P2F3N47Q"
  set_up_tag = true
}

# Import an existing cloudflare_google_tag_gateway:
# terraform import cloudflare_google_tag_gateway.example '<zone_id>'
```

## Responses

### 200

Update Google Tag Gateway configuration response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "enabled": true,
    "endpoint": "/metrics",
    "forwardClientIpHeaders": true,
    "hideOriginalIp": true,
    "measurementId": "GTM-P2F3N47Q",
    "setUpTag": true
  }
}
```

- `errors` (`zone-settings-change-google-tag-gateway-config.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zone-settings-change-google-tag-gateway-config.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-settings-change-google-tag-gateway-config.response.200.errors.message`; string, required)
  - `documentation_url` (`zone-settings-change-google-tag-gateway-config.response.200.errors.documentation_url`; string, optional)
  - `source` (`zone-settings-change-google-tag-gateway-config.response.200.errors.source`; object, optional)
    - `pointer` (`zone-settings-change-google-tag-gateway-config.response.200.errors.source.pointer`; string, optional)
- `messages` (`zone-settings-change-google-tag-gateway-config.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zone-settings-change-google-tag-gateway-config.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-settings-change-google-tag-gateway-config.response.200.messages.message`; string, required)
  - `documentation_url` (`zone-settings-change-google-tag-gateway-config.response.200.messages.documentation_url`; string, optional)
  - `source` (`zone-settings-change-google-tag-gateway-config.response.200.messages.source`; object, optional)
    - `pointer` (`zone-settings-change-google-tag-gateway-config.response.200.messages.source.pointer`; string, optional)
- `success` (`zone-settings-change-google-tag-gateway-config.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`zone-settings-change-google-tag-gateway-config.response.200.result`; object, optional) — Google Tag Gateway configuration for a zone.
  - `enabled` (`zone-settings-change-google-tag-gateway-config.response.200.result.enabled`; boolean, required) — Enables or disables Google Tag Gateway for this zone.
    - example: `true`
  - `endpoint` (`zone-settings-change-google-tag-gateway-config.response.200.result.endpoint`; string, required) — Specifies the endpoint path for proxying Google Tag Manager requests. Use an absolute path starting with '/', with no nested paths and alphanumeric characters only (e.g. /metrics).
    - example: `"/metrics"`
  - `hideOriginalIp` (`zone-settings-change-google-tag-gateway-config.response.200.result.hideOriginalIp`; boolean, required, deprecated) — Deprecated. This value is stored but has no effect on traffic. Use `forwardClientIpHeaders` to request forwarding of client IP-related headers to Google. Optional in requests: if omitted, the previously stored value is kept. Responses always include it.
    - example: `true`
  - `measurementId` (`zone-settings-change-google-tag-gateway-config.response.200.result.measurementId`; string, required) — Specify the Google Tag Manager container or measurement ID (e.g. GTM-XXXXXXX or G-XXXXXXXXXX).
    - example: `"GTM-P2F3N47Q"`
  - `forwardClientIpHeaders` (`zone-settings-change-google-tag-gateway-config.response.200.result.forwardClientIpHeaders`; boolean, optional) — Requests forwarding of client IP-related headers when enabled. Forwarding occurs only when the deployed Google Tag Gateway worker supports this setting; otherwise, the headers are stripped. When disabled, client IP-related headers are stripped. If omitted, the previously stored value is kept; new configurations default to true.
    - example: `true`
  - `setUpTag` (`zone-settings-change-google-tag-gateway-config.response.200.result.setUpTag`; boolean, optional, nullable) — Set up the associated Google Tag on the zone automatically when enabled.
    - example: `true`

### 4XX

Update Google Tag Gateway configuration response failure.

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

- `errors` (`zone-settings-change-google-tag-gateway-config.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zone-settings-change-google-tag-gateway-config.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zone-settings-change-google-tag-gateway-config.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zone-settings-change-google-tag-gateway-config.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/google-tag-gateway/config/methods/update/index.md
