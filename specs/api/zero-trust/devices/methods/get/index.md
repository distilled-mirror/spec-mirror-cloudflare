---
title: "Get device"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get device

Path: API Reference › Zero Trust › Devices

`GET /accounts/{account_id}/devices/physical-devices/{device_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/devices/physical-devices/{device_id}`

Fetches a single WARP device.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `device_id` (`get-device.path.device_id`; string, required)
- `account_id` (`get-device.path.account_id`; string, required)

## Query parameters

- `include` (`get-device.query.include`; string, optional) — Comma-separated list of additional information that should be included in the device response. Supported values are: "last_seen_registration.policy".

## Code samples

### cf CLI

```cf
cf zero-trust devices get <device-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/devices/physical-devices/$DEVICE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const device = await client.zeroTrust.devices.devices.get('device_id', {
  account_id: 'account_id',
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
device = client.zero_trust.devices.devices.get(
    device_id="device_id",
    account_id="account_id",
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
  device, err := client.ZeroTrust.Devices.Devices.Get(
    context.TODO(),
    "device_id",
    zero_trust.DeviceDeviceGetParams{
      AccountID: cloudflare.F("account_id"),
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

Returns a Device.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {
    "active_registrations": 1,
    "client_version": "1.0.0",
    "created_at": "2025-02-14T13:17:00Z",
    "deleted_at": "2025-02-14T13:17:00Z",
    "device_type": "linux",
    "hardware_id": "string",
    "id": "fc9ab6ab-3b94-4319-9941-459462b3d73e",
    "last_seen_at": "2025-02-14T13:17:00Z",
    "last_seen_registration": {
      "policy": {
        "default": true,
        "deleted": true,
        "id": "11ffb86f-3f0c-4306-b4a2-e62f872b166a",
        "name": "string",
        "updated_at": "2025-02-14T13:17:00Z"
      }
    },
    "last_seen_user": {
      "email": "user@example.com",
      "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
      "name": "John Appleseed"
    },
    "mac_address": "f5:01:73:cf:12:23",
    "manufacturer": "ACME",
    "model": "Mark VII",
    "multiuser": true,
    "name": "My Device",
    "os_version": "string",
    "os_version_extra": "string",
    "public_ip": "1.1.1.1",
    "serial_number": "ABS765ASD8A",
    "tags": {
      "environment": "production",
      "fleet": "warehouse"
    },
    "updated_at": "2025-02-14T13:17:00Z"
  },
  "success": true
}
```

- `errors` (`get-device.response.200.errors`; array of object, required)
  - `code` (`get-device.response.200.errors.code`; integer, required)
  - `message` (`get-device.response.200.errors.message`; string, required)
- `messages` (`get-device.response.200.messages`; array of object, required)
  - `code` (`get-device.response.200.messages.code`; integer, required)
  - `message` (`get-device.response.200.messages.message`; string, required)
- `result` (`get-device.response.200.result`; object, required) — A WARP Device.
  - `active_registrations` (`get-device.response.200.result.active_registrations`; integer, required) — The number of active registrations for the device. Active registrations are those which haven't been revoked or deleted.
    - example: `1`
  - `created_at` (`get-device.response.200.result.created_at`; string, required) — The RFC3339 timestamp when the device was created.
    - example: `"2025-02-14T13:17:00Z"`
  - `id` (`get-device.response.200.result.id`; string, required) — The unique ID of the device.
    - example: `"fc9ab6ab-3b94-4319-9941-459462b3d73e"`
  - `last_seen_at` (`get-device.response.200.result.last_seen_at`; string, required, nullable) — The RFC3339 timestamp when the device was last seen.
    - example: `"2025-02-14T13:17:00Z"`
  - `name` (`get-device.response.200.result.name`; string, required) — The name of the device.
    - example: `"My Device"`
  - `tags` (`get-device.response.200.result.tags`; map of string, required) — Tags assigned to the device. An empty object if the device has no tags.
    - example: `{"environment":"production","fleet":"warehouse"}`
  - `updated_at` (`get-device.response.200.result.updated_at`; string, required) — The RFC3339 timestamp when the device was last updated.
    - example: `"2025-02-14T13:17:00Z"`
  - `client_version` (`get-device.response.200.result.client_version`; string, optional, nullable) — Version of the WARP client.
    - example: `"1.0.0"`
  - `deleted_at` (`get-device.response.200.result.deleted_at`; string, optional, nullable) — The RFC3339 timestamp when the device was deleted.
    - example: `"2025-02-14T13:17:00Z"`
  - `device_type` (`get-device.response.200.result.device_type`; string, optional, nullable) — The device operating system.
    - example: `"linux"`
  - `hardware_id` (`get-device.response.200.result.hardware_id`; string, optional, nullable) — A string that uniquely identifies the hardware or virtual machine (VM).
  - `last_seen_registration` (`get-device.response.200.result.last_seen_registration`; object, optional, nullable) — The last seen registration for the device.
    - `policy` (`get-device.response.200.result.last_seen_registration.policy`; object, optional, nullable) — A summary of the device profile evaluated for the registration.
      - `default` (`get-device.response.200.result.last_seen_registration.policy.default`; boolean, required) — Whether the device settings profile is the default profile for the account.
      - `deleted` (`get-device.response.200.result.last_seen_registration.policy.deleted`; boolean, required) — Whether the device settings profile was deleted.
      - `id` (`get-device.response.200.result.last_seen_registration.policy.id`; string, required) — The ID of the device settings profile.
        - example: `"11ffb86f-3f0c-4306-b4a2-e62f872b166a"`
      - `name` (`get-device.response.200.result.last_seen_registration.policy.name`; string, required) — The name of the device settings profile.
      - `updated_at` (`get-device.response.200.result.last_seen_registration.policy.updated_at`; string, required) — The RFC3339 timestamp of when the device settings profile last changed for the registration.
        - example: `"2025-02-14T13:17:00Z"`
  - `last_seen_user` (`get-device.response.200.result.last_seen_user`; object, optional, nullable) — The last user to use the WARP device.
    - `email` (`get-device.response.200.result.last_seen_user.email`; string, optional) — The contact email address of the user.
      - maxLength: `90` · example: `"user@example.com"`
    - `id` (`get-device.response.200.result.last_seen_user.id`; string, optional) — UUID.
      - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `name` (`get-device.response.200.result.last_seen_user.name`; string, optional) — The enrolled device user's name.
      - example: `"John Appleseed"`
  - `mac_address` (`get-device.response.200.result.mac_address`; string, optional, nullable) — The device MAC address.
    - example: `"f5:01:73:cf:12:23"`
  - `manufacturer` (`get-device.response.200.result.manufacturer`; string, optional, nullable) — The device manufacturer.
    - example: `"ACME"`
  - `model` (`get-device.response.200.result.model`; string, optional, nullable) — The model name of the device.
    - example: `"Mark VII"`
  - `multiuser` (`get-device.response.200.result.multiuser`; boolean, optional) — True if this device is in [multi-user mode](https://developers.cloudflare.com/cloudflare-one/connections/connect-devices/warp/deployment/mdm-deployment/windows-multiuser/).
    - example: `true`
  - `os_version` (`get-device.response.200.result.os_version`; string, optional, nullable) — The device operating system version number.
  - `os_version_extra` (`get-device.response.200.result.os_version_extra`; string, optional, nullable) — Additional operating system version details. For Windows, the UBR (Update Build Revision). For Mac or iOS, the Product Version Extra. For Linux, the distribution name and version.
  - `public_ip` (`get-device.response.200.result.public_ip`; string, optional, nullable, deprecated) — **Deprecated**: IP information is provided by DEX - see https://developers.cloudflare.com/api/resources/zero_trust/subresources/dex/subresources/fleet_status/subresources/devices/methods/list/
    - example: `"1.1.1.1"`
  - `serial_number` (`get-device.response.200.result.serial_number`; string, optional, nullable) — The device serial number.
    - example: `"ABS765ASD8A"`
- `success` (`get-device.response.200.success`; boolean, required) — Whether the API call was successful.

### 4XX

Client error response.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`get-device.response.4XX.errors`; array of object, required)
  - `code` (`get-device.response.4XX.errors.code`; integer, required)
  - `message` (`get-device.response.4XX.errors.message`; string, required)
- `messages` (`get-device.response.4XX.messages`; array of object, required)
  - `code` (`get-device.response.4XX.messages.code`; integer, required)
  - `message` (`get-device.response.4XX.messages.message`; string, required)
- `result` (`get-device.response.4XX.result`; object, required, nullable)
- `success` (`get-device.response.4XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/devices/methods/get/index.md
