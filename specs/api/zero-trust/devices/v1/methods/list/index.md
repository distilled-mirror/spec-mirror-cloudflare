---
title: "List devices (deprecated)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List devices (deprecated)

> **Deprecated.**

Path: API Reference › Zero Trust › Devices › V1

`GET /accounts/{account_id}/devices`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/devices`

List WARP devices. Not supported when [multi-user mode](https://developers.cloudflare.com/cloudflare-one/connections/connect-devices/warp/deployment/mdm-deployment/windows-multiuser/) is enabled for the account.

**Deprecated**: please use one of the following endpoints instead:
- GET /accounts/{account_id}/devices/physical-devices
- GET /accounts/{account_id}/devices/registrations

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`devices-list-devices.path.account_id`; string, required)
  - example: `"699d98642c564d2e855e9661899b7252"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/devices \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const device of client.zeroTrust.devices.list({
  account_id: '699d98642c564d2e855e9661899b7252',
})) {
  console.log(device.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.devices.list(
    account_id="699d98642c564d2e855e9661899b7252",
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
  page, err := client.ZeroTrust.Devices.List(context.TODO(), zero_trust.DeviceListParams{
    AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

List devices response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "created": "2017-06-14T00:00:00Z",
      "deleted": true,
      "device_type": "windows",
      "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
      "ip": "1.1.1.1",
      "key": "yek0SUYoOQ10vMGsIYAevozXUQpQtNFJFfFGqER/BGc=",
      "last_seen": "2017-06-14T00:00:00Z",
      "mac_address": "00-00-5E-00-53-00",
      "manufacturer": "My phone corp",
      "model": "MyPhone(pro-X)",
      "name": "My mobile device",
      "os_distro_name": "ubuntu",
      "os_distro_revision": "1.0.0",
      "os_version": "10.0.0",
      "os_version_extra": "(a) or 6889 or Ubuntu 24.04",
      "revoked_at": "2017-06-14T00:00:00Z",
      "serial_number": "EXAMPLEHMD6R",
      "updated": "2017-06-14T00:00:00Z",
      "user": {
        "email": "user@example.com",
        "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
        "name": "John Appleseed"
      },
      "version": "1.0.0"
    }
  ],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000
  }
}
```

- `errors` (`devices-list-devices.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`devices-list-devices.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`devices-list-devices.response.200.errors.message`; string, required)
- `messages` (`devices-list-devices.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`devices-list-devices.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`devices-list-devices.response.200.messages.message`; string, required)
- `result` (`devices-list-devices.response.200.result`; array of object, required)
  - `created` (`devices-list-devices.response.200.result.created`; string, optional) — When the device was created.
    - format: `date-time` · example: `"2017-06-14T00:00:00Z"`
  - `deleted` (`devices-list-devices.response.200.result.deleted`; boolean, optional) — True if the device was deleted.
    - example: `true`
  - `device_type` (`devices-list-devices.response.200.result.device_type`; string, optional)
    - one of `"windows"`, `"mac"`, `"linux"`, `"android"`, `"ios"`, `"chromeos"` · example: `"windows"`
  - `id` (`devices-list-devices.response.200.result.id`; string, optional) — Registration ID. Equal to Device ID except for accounts which enabled [multi-user mode](https://developers.cloudflare.com/cloudflare-one/connections/connect-devices/warp/deployment/mdm-deployment/windows-multiuser/).
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `ip` (`devices-list-devices.response.200.result.ip`; string, optional) — IPv4 or IPv6 address.
    - example: `"1.1.1.1"`
  - `key` (`devices-list-devices.response.200.result.key`; string, optional) — The device's public key.
    - example: `"yek0SUYoOQ10vMGsIYAevozXUQpQtNFJFfFGqER/BGc="`
  - `last_seen` (`devices-list-devices.response.200.result.last_seen`; string, optional) — When the device last connected to Cloudflare services.
    - format: `date-time` · example: `"2017-06-14T00:00:00Z"`
  - `mac_address` (`devices-list-devices.response.200.result.mac_address`; string, optional) — The device mac address.
    - example: `"00-00-5E-00-53-00"`
  - `manufacturer` (`devices-list-devices.response.200.result.manufacturer`; string, optional) — The device manufacturer name.
    - example: `"My phone corp"`
  - `model` (`devices-list-devices.response.200.result.model`; string, optional) — The device model name.
    - example: `"MyPhone(pro-X)"`
  - `name` (`devices-list-devices.response.200.result.name`; string, optional) — The device name.
    - example: `"My mobile device"`
  - `os_distro_name` (`devices-list-devices.response.200.result.os_distro_name`; string, optional) — The Linux distro name.
    - example: `"ubuntu"`
  - `os_distro_revision` (`devices-list-devices.response.200.result.os_distro_revision`; string, optional) — The Linux distro revision.
    - example: `"1.0.0"`
  - `os_version` (`devices-list-devices.response.200.result.os_version`; string, optional) — The operating system version.
    - example: `"10.0.0"`
  - `os_version_extra` (`devices-list-devices.response.200.result.os_version_extra`; string, optional) — Additional operating system version details. For Windows, the UBR (Update Build Revision). For Mac or iOS, the Product Version Extra. For Linux, the distribution name and version.
    - example: `"(a) or 6889 or Ubuntu 24.04"`
  - `revoked_at` (`devices-list-devices.response.200.result.revoked_at`; string, optional) — When the device was revoked.
    - format: `date-time` · example: `"2017-06-14T00:00:00Z"`
  - `serial_number` (`devices-list-devices.response.200.result.serial_number`; string, optional) — The device serial number.
    - example: `"EXAMPLEHMD6R"`
  - `updated` (`devices-list-devices.response.200.result.updated`; string, optional) — When the device was updated.
    - format: `date-time` · example: `"2017-06-14T00:00:00Z"`
  - `user` (`devices-list-devices.response.200.result.user`; object, optional)
    - `email` (`devices-list-devices.response.200.result.user.email`; string, optional) — The contact email address of the user.
      - maxLength: `90` · example: `"user@example.com"`
    - `id` (`devices-list-devices.response.200.result.user.id`; string, optional) — UUID.
      - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `name` (`devices-list-devices.response.200.result.user.name`; string, optional) — The enrolled device user's name.
      - example: `"John Appleseed"`
  - `version` (`devices-list-devices.response.200.result.version`; string, optional) — The WARP client version.
    - example: `"1.0.0"`
- `success` (`devices-list-devices.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`devices-list-devices.response.200.result_info`; object, optional)
  - `count` (`devices-list-devices.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`devices-list-devices.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`devices-list-devices.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`devices-list-devices.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`

### 4XX

List devices response failure.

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

- `errors` (`devices-list-devices.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`devices-list-devices.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`devices-list-devices.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`devices-list-devices.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/devices/v1/methods/list/index.md
