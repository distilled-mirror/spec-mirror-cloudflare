---
title: "Get override codes (deprecated)\n"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get override codes (deprecated)

> **Deprecated.**

Path: API Reference › Zero Trust › Devices › Override Codes

`GET /accounts/{account_id}/devices/{device_id}/override_codes`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/devices/{device_id}/override_codes`

Fetches a one-time use admin override code for a device. This relies on the **Admin Override** setting being enabled in your device configuration. Not supported when [multi-user mode](https://developers.cloudflare.com/cloudflare-one/connections/connect-devices/warp/deployment/mdm-deployment/windows-multiuser/) is enabled for the account.
**Deprecated:** please use GET /accounts/{account_id}/devices/registrations/{registration_id}/override_codes instead.

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `device_id` (`devices-list-admin-override-code-for-device.path.device_id`; string, required) — Registration ID. Equal to Device ID except for accounts which enabled [multi-user mode](https://developers.cloudflare.com/cloudflare-one/connections/connect-devices/warp/deployment/mdm-deployment/windows-multiuser/).
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `account_id` (`devices-list-admin-override-code-for-device.path.account_id`; string, required)
  - example: `"699d98642c564d2e855e9661899b7252"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/devices/$DEVICE_ID/override_codes \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const overrideCodes = await client.zeroTrust.devices.overrideCodes.list(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { account_id: '699d98642c564d2e855e9661899b7252' },
);

console.log(overrideCodes.disable_for_time);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
override_codes = client.zero_trust.devices.override_codes.list(
    device_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="699d98642c564d2e855e9661899b7252",
)
print(override_codes.disable_for_time)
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
  overrideCodes, err := client.ZeroTrust.Devices.OverrideCodes.List(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.DeviceOverrideCodeListParams{
      AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", overrideCodes.DisableForTime)
}

```

## Responses

### 200

Get an admin override code for a device response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "disable_for_time": {
      "1": "9106681",
      "3": "5356247",
      "6": "9478972",
      "12": "3424359",
      "24": "2887634"
    }
  },
  "success": true
}
```

- `errors` (`devices-list-admin-override-code-for-device.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`devices-list-admin-override-code-for-device.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`devices-list-admin-override-code-for-device.response.200.errors.message`; string, required)
- `messages` (`devices-list-admin-override-code-for-device.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`devices-list-admin-override-code-for-device.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`devices-list-admin-override-code-for-device.response.200.messages.message`; string, required)
- `result` (`devices-list-admin-override-code-for-device.response.200.result`; object, required)
  - `disable_for_time` (`devices-list-admin-override-code-for-device.response.200.result.disable_for_time`; object, optional)
    - `1` (`devices-list-admin-override-code-for-device.response.200.result.disable_for_time.1`; string, optional) — Override code that is valid for 1 hour.
      - example: `"9106681"`
    - `3` (`devices-list-admin-override-code-for-device.response.200.result.disable_for_time.3`; string, optional) — Override code that is valid for 3 hours.
      - example: `"5356247"`
    - `6` (`devices-list-admin-override-code-for-device.response.200.result.disable_for_time.6`; string, optional) — Override code that is valid for 6 hours.
      - example: `"9478972"`
    - `12` (`devices-list-admin-override-code-for-device.response.200.result.disable_for_time.12`; string, optional) — Override code that is valid for 12 hour2.
      - example: `"3424359"`
    - `24` (`devices-list-admin-override-code-for-device.response.200.result.disable_for_time.24`; string, optional) — Override code that is valid for 24 hour.2.
      - example: `"2887634"`
- `success` (`devices-list-admin-override-code-for-device.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Get an admin override code for a device response failure.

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

- `errors` (`devices-list-admin-override-code-for-device.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`devices-list-admin-override-code-for-device.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`devices-list-admin-override-code-for-device.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`devices-list-admin-override-code-for-device.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/devices/override-codes/methods/list/index.md
