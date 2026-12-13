---
title: "List devices"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List devices

Path: API Reference › Zero Trust › Devices

`GET /accounts/{account_id}/devices/physical-devices`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/devices/physical-devices`

Lists WARP devices.

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`list-devices.path.account_id`; string, required)

## Query parameters

- `cursor` (`list-devices.query.cursor`; string, optional) — Opaque token indicating the starting position when requesting the next set of records. A cursor value can be obtained from the result_info.cursor field in the response.
- `sort_by` (`list-devices.query.sort_by`; string, optional) — The device field to order results by.
  - one of `"name"`, `"id"`, `"client_version"`, `"last_seen_user.email"`, `"last_seen_at"`, `"active_registrations"`, `"created_at"`
- `sort_order` (`list-devices.query.sort_order`; string, optional) — Sort direction.
  - one of `"asc"`, `"desc"`
- `last_seen_user.email` (`list-devices.query.last_seen_user.email`; string, optional) — Filter by the last seen user's email.
- `seen_after` (`list-devices.query.seen_after`; string, optional) — Filter by the last_seen timestamp - returns only devices last seen after this timestamp.
- `seen_before` (`list-devices.query.seen_before`; string, optional) — Filter by the last_seen timestamp - returns only devices last seen before this timestamp.
- `per_page` (`list-devices.query.per_page`; integer, optional) — The maximum number of devices to return in a single response.
  - format: `uint64` · minimum: `1`
- `search` (`list-devices.query.search`; string, optional) — Search by device details.
- `active_registrations` (`list-devices.query.active_registrations`; string, optional) — Include or exclude devices with active registrations. The default is "only" - return only devices with active registrations.
  - one of `"include"`, `"only"`, `"exclude"`
- `has_registration_type` (`list-devices.query.has_registration_type`; string, optional) — Filter by the type of active registration associated with the device.
  - one of `"warp"`, `"browser_extension"` · example: `"warp"`
- `id` (`list-devices.query.id`; array of string, optional) — Filter by a one or more device IDs.
- `tag` (`list-devices.query.tag`; array of string, optional) — Filter by one or more device tags in key:value format. Devices must match all provided tags.
  - example: `["environment:production","fleet:warehouse"]`
- `last_seen_registration.policy.id` (`list-devices.query.last_seen_registration.policy.id`; string, optional) — Filter by the ID of the device settings profile assigned to the device registration.
  - format: `uuid` · example: `"11ffb86f-3f0c-4306-b4a2-e62f872b166a"`
- `include` (`list-devices.query.include`; string, optional) — Comma-separated list of additional information that should be included in the device response. Supported values are: "last_seen_registration.policy".

## Code samples

### cf CLI

```cf
cf zero-trust devices list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/devices/physical-devices \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const deviceListResponse of client.zeroTrust.devices.devices.list({
  account_id: 'account_id',
})) {
  console.log(deviceListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.devices.devices.list(
    account_id="account_id",
)
page = page.result[0]
print(page.id)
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
  page, err := client.ZeroTrust.Devices.Devices.List(context.TODO(), zero_trust.DeviceDeviceListParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Returns a list of Devices.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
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
    }
  ],
  "result_info": {
    "count": 1,
    "cursor": "ais86dftf.asdf7ba8",
    "per_page": 10,
    "total_count": null
  },
  "success": true
}
```

- `errors` (`list-devices.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`list-devices.response.200.errors.code`; integer, required)
  - `message` (`list-devices.response.200.errors.message`; string, required)
- `messages` (`list-devices.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`list-devices.response.200.messages.code`; integer, required)
  - `message` (`list-devices.response.200.messages.message`; string, required)
- `result` (`list-devices.response.200.result`; array of object, required)
  - `active_registrations` (`list-devices.response.200.result.active_registrations`; integer, required) — The number of active registrations for the device. Active registrations are those which haven't been revoked or deleted.
    - example: `1`
  - `created_at` (`list-devices.response.200.result.created_at`; string, required) — The RFC3339 timestamp when the device was created.
    - example: `"2025-02-14T13:17:00Z"`
  - `id` (`list-devices.response.200.result.id`; string, required) — The unique ID of the device.
    - example: `"fc9ab6ab-3b94-4319-9941-459462b3d73e"`
  - `last_seen_at` (`list-devices.response.200.result.last_seen_at`; string, required, nullable) — The RFC3339 timestamp when the device was last seen.
    - example: `"2025-02-14T13:17:00Z"`
  - `name` (`list-devices.response.200.result.name`; string, required) — The name of the device.
    - example: `"My Device"`
  - `tags` (`list-devices.response.200.result.tags`; map of string, required) — Tags assigned to the device. An empty object if the device has no tags.
    - example: `{"environment":"production","fleet":"warehouse"}`
  - `updated_at` (`list-devices.response.200.result.updated_at`; string, required) — The RFC3339 timestamp when the device was last updated.
    - example: `"2025-02-14T13:17:00Z"`
  - `client_version` (`list-devices.response.200.result.client_version`; string, optional, nullable) — Version of the WARP client.
    - example: `"1.0.0"`
  - `deleted_at` (`list-devices.response.200.result.deleted_at`; string, optional, nullable) — The RFC3339 timestamp when the device was deleted.
    - example: `"2025-02-14T13:17:00Z"`
  - `device_type` (`list-devices.response.200.result.device_type`; string, optional, nullable) — The device operating system.
    - example: `"linux"`
  - `hardware_id` (`list-devices.response.200.result.hardware_id`; string, optional, nullable) — A string that uniquely identifies the hardware or virtual machine (VM).
  - `last_seen_registration` (`list-devices.response.200.result.last_seen_registration`; object, optional, nullable) — The last seen registration for the device.
    - `policy` (`list-devices.response.200.result.last_seen_registration.policy`; object, optional, nullable) — A summary of the device profile evaluated for the registration.
      - `default` (`list-devices.response.200.result.last_seen_registration.policy.default`; boolean, required) — Whether the device settings profile is the default profile for the account.
      - `deleted` (`list-devices.response.200.result.last_seen_registration.policy.deleted`; boolean, required) — Whether the device settings profile was deleted.
      - `id` (`list-devices.response.200.result.last_seen_registration.policy.id`; string, required) — The ID of the device settings profile.
        - example: `"11ffb86f-3f0c-4306-b4a2-e62f872b166a"`
      - `name` (`list-devices.response.200.result.last_seen_registration.policy.name`; string, required) — The name of the device settings profile.
      - `updated_at` (`list-devices.response.200.result.last_seen_registration.policy.updated_at`; string, required) — The RFC3339 timestamp of when the device settings profile last changed for the registration.
        - example: `"2025-02-14T13:17:00Z"`
  - `last_seen_user` (`list-devices.response.200.result.last_seen_user`; object, optional, nullable) — The last user to use the WARP device.
    - `email` (`list-devices.response.200.result.last_seen_user.email`; string, optional) — The contact email address of the user.
      - maxLength: `90` · example: `"user@example.com"`
    - `id` (`list-devices.response.200.result.last_seen_user.id`; string, optional) — UUID.
      - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `name` (`list-devices.response.200.result.last_seen_user.name`; string, optional) — The enrolled device user's name.
      - example: `"John Appleseed"`
  - `mac_address` (`list-devices.response.200.result.mac_address`; string, optional, nullable) — The device MAC address.
    - example: `"f5:01:73:cf:12:23"`
  - `manufacturer` (`list-devices.response.200.result.manufacturer`; string, optional, nullable) — The device manufacturer.
    - example: `"ACME"`
  - `model` (`list-devices.response.200.result.model`; string, optional, nullable) — The model name of the device.
    - example: `"Mark VII"`
  - `multiuser` (`list-devices.response.200.result.multiuser`; boolean, optional) — True if this device is in [multi-user mode](https://developers.cloudflare.com/cloudflare-one/connections/connect-devices/warp/deployment/mdm-deployment/windows-multiuser/).
    - example: `true`
  - `os_version` (`list-devices.response.200.result.os_version`; string, optional, nullable) — The device operating system version number.
  - `os_version_extra` (`list-devices.response.200.result.os_version_extra`; string, optional, nullable) — Additional operating system version details. For Windows, the UBR (Update Build Revision). For Mac or iOS, the Product Version Extra. For Linux, the distribution name and version.
  - `public_ip` (`list-devices.response.200.result.public_ip`; string, optional, nullable, deprecated) — **Deprecated**: IP information is provided by DEX - see https://developers.cloudflare.com/api/resources/zero_trust/subresources/dex/subresources/fleet_status/subresources/devices/methods/list/
    - example: `"1.1.1.1"`
  - `serial_number` (`list-devices.response.200.result.serial_number`; string, optional, nullable) — The device serial number.
    - example: `"ABS765ASD8A"`
- `success` (`list-devices.response.200.success`; boolean, required) — Whether the API call was successful.
- `result_info` (`list-devices.response.200.result_info`; object, optional) — V4 public API Pagination/Cursor info.
  - example: `{"count":1,"cursor":"ais86dftf.asdf7ba8","per_page":10,"total_count":null}`
  - `count` (`list-devices.response.200.result_info.count`; integer, required) — Number of records in the response.
  - `cursor` (`list-devices.response.200.result_info.cursor`; string, required) — Opaque token to request the next set of records.
  - `per_page` (`list-devices.response.200.result_info.per_page`; integer, required) — The limit for the number of records in the response.
  - `total_count` (`list-devices.response.200.result_info.total_count`; integer, optional, nullable) — Total number of records available.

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

- `errors` (`list-devices.response.4XX.errors`; array of object, required)
  - `code` (`list-devices.response.4XX.errors.code`; integer, required)
  - `message` (`list-devices.response.4XX.errors.message`; string, required)
- `messages` (`list-devices.response.4XX.messages`; array of object, required)
  - `code` (`list-devices.response.4XX.messages.code`; integer, required)
  - `message` (`list-devices.response.4XX.messages.message`; string, required)
- `result` (`list-devices.response.4XX.result`; object, required, nullable)
- `success` (`list-devices.response.4XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/devices/methods/list/index.md
