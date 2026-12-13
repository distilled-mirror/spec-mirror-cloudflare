---
title: "Update device settings (deprecated)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update device settings (deprecated)

> **Deprecated.**

Path: API Reference › Zero Trust › Devices › V1 › Settings

`PUT /accounts/{account_id}/devices/settings`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/devices/settings`

Deprecated: use "PATCH /accounts/{account_id}/devices/settings" instead

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`zero-trust-accounts-update-device-settings-for-the-zero-trust-account.path.account_id`; string, required)
  - example: `"699d98642c564d2e855e9661899b7252"`

## Request body

_Required._

- `disable_for_time` (`zero-trust-accounts-update-device-settings-for-the-zero-trust-account.disable_for_time`; number, optional) — Sets the time limit, in seconds, that a user can use an override code to bypass WARP.
- `external_emergency_signal_enabled` (`zero-trust-accounts-update-device-settings-for-the-zero-trust-account.external_emergency_signal_enabled`; boolean, optional) — Controls whether the external emergency disconnect feature is enabled.
  - example: `true`
- `external_emergency_signal_fingerprint` (`zero-trust-accounts-update-device-settings-for-the-zero-trust-account.external_emergency_signal_fingerprint`; string, optional) — The SHA256 fingerprint (64 hexadecimal characters) of the HTTPS server certificate for the external_emergency_signal_url. If provided, the WARP client will use this value to verify the server's identity. The device will ignore any response if the server's certificate fingerprint does not exactly match this value.
  - example: `"abcd1234567890abcd1234567890abcd1234567890abcd1234567890abcd1234"`
- `external_emergency_signal_interval` (`zero-trust-accounts-update-device-settings-for-the-zero-trust-account.external_emergency_signal_interval`; string, optional) — The interval at which the WARP client fetches the emergency disconnect signal, formatted as a duration string (e.g., "5m", "2m30s", "1h"). Minimum 30 seconds.
  - example: `"5m"`
- `external_emergency_signal_url` (`zero-trust-accounts-update-device-settings-for-the-zero-trust-account.external_emergency_signal_url`; string, optional) — The HTTPS URL from which to fetch the emergency disconnect signal. Must use HTTPS and have an IPv4 or IPv6 address as the host.
  - example: `"https://192.0.2.1/signal"`
- `gateway_proxy_enabled` (`zero-trust-accounts-update-device-settings-for-the-zero-trust-account.gateway_proxy_enabled`; boolean, optional) — Enable gateway proxy filtering on TCP.
  - example: `true`
- `gateway_udp_proxy_enabled` (`zero-trust-accounts-update-device-settings-for-the-zero-trust-account.gateway_udp_proxy_enabled`; boolean, optional) — Enable gateway proxy filtering on UDP.
  - example: `true`
- `root_certificate_installation_enabled` (`zero-trust-accounts-update-device-settings-for-the-zero-trust-account.root_certificate_installation_enabled`; boolean, optional) — Enable installation of cloudflare managed root certificate.
  - example: `true`
- `use_zt_virtual_ip` (`zero-trust-accounts-update-device-settings-for-the-zero-trust-account.use_zt_virtual_ip`; boolean, optional) — Enable using CGNAT virtual IPv4.
  - example: `true`

## Example request

```json
{
  "disable_for_time": 0,
  "external_emergency_signal_enabled": true,
  "external_emergency_signal_fingerprint": "abcd1234567890abcd1234567890abcd1234567890abcd1234567890abcd1234",
  "external_emergency_signal_interval": "5m",
  "external_emergency_signal_url": "https://192.0.2.1/signal",
  "gateway_proxy_enabled": true,
  "gateway_udp_proxy_enabled": true,
  "root_certificate_installation_enabled": true,
  "use_zt_virtual_ip": true
}
```

## Code samples

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/devices/settings \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"external_emergency_signal_enabled":true,"external_emergency_signal_fingerprint":"abcd1234567890abcd1234567890abcd1234567890abcd1234567890abcd1234","external_emergency_signal_interval":"5m","external_emergency_signal_url":"https://192.0.2.1/signal","gateway_proxy_enabled":true,"gateway_udp_proxy_enabled":true,"root_certificate_installation_enabled":true,"use_zt_virtual_ip":true}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const deviceSettings = await client.zeroTrust.devices.settings.update({
  account_id: '699d98642c564d2e855e9661899b7252',
});

console.log(deviceSettings.disable_for_time);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
device_settings = client.zero_trust.devices.settings.update(
    account_id="699d98642c564d2e855e9661899b7252",
)
print(device_settings.disable_for_time)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  deviceSettings, err := client.ZeroTrust.Devices.Settings.Update(context.TODO(), zero_trust.DeviceSettingUpdateParams{
    AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
    DeviceSettings: zero_trust.DeviceSettingsParam{

    },
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", deviceSettings.DisableForTime)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_device_settings" "example_zero_trust_device_settings" {
  account_id = "699d98642c564d2e855e9661899b7252"
  disable_for_time = 0
  external_emergency_signal_enabled = true
  external_emergency_signal_fingerprint = "abcd1234567890abcd1234567890abcd1234567890abcd1234567890abcd1234"
  external_emergency_signal_interval = "5m"
  external_emergency_signal_url = "https://192.0.2.1/signal"
  gateway_proxy_enabled = true
  gateway_udp_proxy_enabled = true
  root_certificate_installation_enabled = true
  use_zt_virtual_ip = true
}
```

## Responses

### 200

Update device settings for a Zero Trust account response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "disable_for_time": 0,
    "external_emergency_signal_enabled": true,
    "external_emergency_signal_fingerprint": "abcd1234567890abcd1234567890abcd1234567890abcd1234567890abcd1234",
    "external_emergency_signal_interval": "5m",
    "external_emergency_signal_url": "https://192.0.2.1/signal",
    "gateway_proxy_enabled": true,
    "gateway_udp_proxy_enabled": true,
    "root_certificate_installation_enabled": true,
    "use_zt_virtual_ip": true
  },
  "success": true
}
```

- `errors` (`zero-trust-accounts-update-device-settings-for-the-zero-trust-account.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-accounts-update-device-settings-for-the-zero-trust-account.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-accounts-update-device-settings-for-the-zero-trust-account.response.200.errors.message`; string, required)
- `messages` (`zero-trust-accounts-update-device-settings-for-the-zero-trust-account.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-accounts-update-device-settings-for-the-zero-trust-account.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-accounts-update-device-settings-for-the-zero-trust-account.response.200.messages.message`; string, required)
- `result` (`zero-trust-accounts-update-device-settings-for-the-zero-trust-account.response.200.result`; object, required)
  - `disable_for_time` (`zero-trust-accounts-update-device-settings-for-the-zero-trust-account.response.200.result.disable_for_time`; number, optional) — Sets the time limit, in seconds, that a user can use an override code to bypass WARP.
  - `external_emergency_signal_enabled` (`zero-trust-accounts-update-device-settings-for-the-zero-trust-account.response.200.result.external_emergency_signal_enabled`; boolean, optional) — Controls whether the external emergency disconnect feature is enabled.
    - example: `true`
  - `external_emergency_signal_fingerprint` (`zero-trust-accounts-update-device-settings-for-the-zero-trust-account.response.200.result.external_emergency_signal_fingerprint`; string, optional) — The SHA256 fingerprint (64 hexadecimal characters) of the HTTPS server certificate for the external_emergency_signal_url. If provided, the WARP client will use this value to verify the server's identity. The device will ignore any response if the server's certificate fingerprint does not exactly match this value.
    - example: `"abcd1234567890abcd1234567890abcd1234567890abcd1234567890abcd1234"`
  - `external_emergency_signal_interval` (`zero-trust-accounts-update-device-settings-for-the-zero-trust-account.response.200.result.external_emergency_signal_interval`; string, optional) — The interval at which the WARP client fetches the emergency disconnect signal, formatted as a duration string (e.g., "5m", "2m30s", "1h"). Minimum 30 seconds.
    - example: `"5m"`
  - `external_emergency_signal_url` (`zero-trust-accounts-update-device-settings-for-the-zero-trust-account.response.200.result.external_emergency_signal_url`; string, optional) — The HTTPS URL from which to fetch the emergency disconnect signal. Must use HTTPS and have an IPv4 or IPv6 address as the host.
    - example: `"https://192.0.2.1/signal"`
  - `gateway_proxy_enabled` (`zero-trust-accounts-update-device-settings-for-the-zero-trust-account.response.200.result.gateway_proxy_enabled`; boolean, optional) — Enable gateway proxy filtering on TCP.
    - example: `true`
  - `gateway_udp_proxy_enabled` (`zero-trust-accounts-update-device-settings-for-the-zero-trust-account.response.200.result.gateway_udp_proxy_enabled`; boolean, optional) — Enable gateway proxy filtering on UDP.
    - example: `true`
  - `root_certificate_installation_enabled` (`zero-trust-accounts-update-device-settings-for-the-zero-trust-account.response.200.result.root_certificate_installation_enabled`; boolean, optional) — Enable installation of cloudflare managed root certificate.
    - example: `true`
  - `use_zt_virtual_ip` (`zero-trust-accounts-update-device-settings-for-the-zero-trust-account.response.200.result.use_zt_virtual_ip`; boolean, optional) — Enable using CGNAT virtual IPv4.
    - example: `true`
- `success` (`zero-trust-accounts-update-device-settings-for-the-zero-trust-account.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Update device settings for a Zero Trust account response failure.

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

- `errors` (`zero-trust-accounts-update-device-settings-for-the-zero-trust-account.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-accounts-update-device-settings-for-the-zero-trust-account.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zero-trust-accounts-update-device-settings-for-the-zero-trust-account.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-accounts-update-device-settings-for-the-zero-trust-account.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/devices/v1/settings/methods/update/index.md
