---
title: "Get device (deprecated)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get device (deprecated)

> **Deprecated.**

Path: API Reference › Zero Trust › Devices › V1

`GET /accounts/{account_id}/devices/{device_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/devices/{device_id}`

Fetches a single WARP device. Not supported when [multi-user mode](https://developers.cloudflare.com/cloudflare-one/connections/connect-devices/warp/deployment/mdm-deployment/windows-multiuser/) is enabled for the account.

**Deprecated**: please use one of the following endpoints instead:
- GET /accounts/{account_id}/devices/physical-devices/{device_id}
- GET /accounts/{account_id}/devices/registrations/{registration_id}

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `device_id` (`devices-device-details.path.device_id`; string, required) — Registration ID. Equal to Device ID except for accounts which enabled [multi-user mode](https://developers.cloudflare.com/cloudflare-one/connections/connect-devices/warp/deployment/mdm-deployment/windows-multiuser/).
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `account_id` (`devices-device-details.path.account_id`; string, required)
  - example: `"699d98642c564d2e855e9661899b7252"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/devices/$DEVICE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const device = await client.zeroTrust.devices.get('f174e90a-fafe-4643-bbbc-4a0ed4fc8415', {
  account_id: '699d98642c564d2e855e9661899b7252',
});

console.log(device.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
device = client.zero_trust.devices.get(
    device_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="699d98642c564d2e855e9661899b7252",
)
print(device.id)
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
  device, err := client.ZeroTrust.Devices.Get(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.DeviceGetParams{
      AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", device.ID)
}

```

## Responses

### 200

Get device details response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "account": {
      "account_type": "string",
      "id": "string",
      "name": "Company"
    },
    "created": "2017-06-14T00:00:00Z",
    "deleted": true,
    "device_type": "windows",
    "gateway_device_id": "PD33E90AXfafe14643cbbbc-4a0ed4fc8415Q",
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "ip": "1.1.1.1",
    "key": "yek0SUYoOQ10vMGsIYAevozXUQpQtNFJFfFGqER/BGc=",
    "key_type": "curve25519",
    "last_seen": "2017-06-14T00:00:00Z",
    "mac_address": "00-00-5E-00-53-00",
    "model": "MyPhone(pro-X)",
    "name": "My mobile device",
    "os_version": "10.0.0",
    "serial_number": "EXAMPLEHMD6R",
    "tunnel_type": "masque",
    "updated": "2017-06-14T00:00:00Z",
    "user": {
      "email": "user@example.com",
      "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
      "name": "John Appleseed"
    },
    "version": "1.0.0"
  },
  "success": true
}
```

- `errors` (`devices-device-details.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`devices-device-details.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`devices-device-details.response.200.errors.message`; string, required)
- `messages` (`devices-device-details.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`devices-device-details.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`devices-device-details.response.200.messages.message`; string, required)
- `result` (`devices-device-details.response.200.result`; object, required)
  - `account` (`devices-device-details.response.200.result.account`; object, optional)
    - `account_type` (`devices-device-details.response.200.result.account.account_type`; string, optional, deprecated)
    - `id` (`devices-device-details.response.200.result.account.id`; string, optional, deprecated)
    - `name` (`devices-device-details.response.200.result.account.name`; string, optional) — The name of the enrolled account.
      - example: `"Company"`
  - `created` (`devices-device-details.response.200.result.created`; string, optional) — When the device was created.
    - format: `date-time` · example: `"2017-06-14T00:00:00Z"`
  - `deleted` (`devices-device-details.response.200.result.deleted`; boolean, optional) — True if the device was deleted.
    - example: `true`
  - `device_type` (`devices-device-details.response.200.result.device_type`; string, optional)
    - example: `"windows"`
  - `gateway_device_id` (`devices-device-details.response.200.result.gateway_device_id`; string, optional, deprecated)
    - example: `"PD33E90AXfafe14643cbbbc-4a0ed4fc8415Q"`
  - `id` (`devices-device-details.response.200.result.id`; string, optional) — Registration ID. Equal to Device ID except for accounts which enabled [multi-user mode](https://developers.cloudflare.com/cloudflare-one/connections/connect-devices/warp/deployment/mdm-deployment/windows-multiuser/).
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `ip` (`devices-device-details.response.200.result.ip`; string, optional) — IPv4 or IPv6 address.
    - example: `"1.1.1.1"`
  - `key` (`devices-device-details.response.200.result.key`; string, optional) — The device's public key.
    - example: `"yek0SUYoOQ10vMGsIYAevozXUQpQtNFJFfFGqER/BGc="`
  - `key_type` (`devices-device-details.response.200.result.key_type`; string, optional) — Type of the key.
    - example: `"curve25519"`
  - `last_seen` (`devices-device-details.response.200.result.last_seen`; string, optional) — When the device last connected to Cloudflare services.
    - format: `date-time` · example: `"2017-06-14T00:00:00Z"`
  - `mac_address` (`devices-device-details.response.200.result.mac_address`; string, optional) — The device mac address.
    - example: `"00-00-5E-00-53-00"`
  - `model` (`devices-device-details.response.200.result.model`; string, optional) — The device model name.
    - example: `"MyPhone(pro-X)"`
  - `name` (`devices-device-details.response.200.result.name`; string, optional) — The device name.
    - example: `"My mobile device"`
  - `os_version` (`devices-device-details.response.200.result.os_version`; string, optional) — The operating system version.
    - example: `"10.0.0"`
  - `serial_number` (`devices-device-details.response.200.result.serial_number`; string, optional) — The device serial number.
    - example: `"EXAMPLEHMD6R"`
  - `tunnel_type` (`devices-device-details.response.200.result.tunnel_type`; string, optional) — Type of the tunnel connection used.
    - example: `"masque"`
  - `updated` (`devices-device-details.response.200.result.updated`; string, optional) — When the device was updated.
    - format: `date-time` · example: `"2017-06-14T00:00:00Z"`
  - `user` (`devices-device-details.response.200.result.user`; object, optional)
    - `email` (`devices-device-details.response.200.result.user.email`; string, optional) — The contact email address of the user.
      - maxLength: `90` · example: `"user@example.com"`
    - `id` (`devices-device-details.response.200.result.user.id`; string, optional) — UUID.
      - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `name` (`devices-device-details.response.200.result.user.name`; string, optional) — The enrolled device user's name.
      - example: `"John Appleseed"`
  - `version` (`devices-device-details.response.200.result.version`; string, optional) — The WARP client version.
    - example: `"1.0.0"`
- `success` (`devices-device-details.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Get device details response failure.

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

- `errors` (`devices-device-details.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`devices-device-details.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`devices-device-details.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`devices-device-details.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/devices/v1/methods/get/index.md
