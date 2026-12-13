---
title: "Revoke device registrations"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Revoke device registrations

> **Deprecated.**

Path: API Reference › Zero Trust › Devices

`POST /accounts/{account_id}/devices/physical-devices/{device_id}/revoke`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/devices/physical-devices/{device_id}/revoke`

Revokes all WARP registrations associated with the specified device. Prefer "delete" operation instead, "revoke" does not release virtual IPs.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`revoke-device.path.account_id`; string, required)
- `device_id` (`revoke-device.path.device_id`; string, required)

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/devices/physical-devices/$DEVICE_ID/revoke \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.zeroTrust.devices.devices.revoke('device_id', {
  account_id: 'account_id',
});

console.log(response);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.zero_trust.devices.devices.revoke(
    device_id="device_id",
    account_id="account_id",
)
print(response)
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
  response, err := client.ZeroTrust.Devices.Devices.Revoke(
    context.TODO(),
    "device_id",
    zero_trust.DeviceDeviceRevokeParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response)
}

```

## Responses

### 200

Revoke device registrations response.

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
  "success": true
}
```

- `errors` (`revoke-device.response.200.errors`; array of object, required)
  - `code` (`revoke-device.response.200.errors.code`; integer, required)
  - `message` (`revoke-device.response.200.errors.message`; string, required)
- `messages` (`revoke-device.response.200.messages`; array of object, required)
  - `code` (`revoke-device.response.200.messages.code`; integer, required)
  - `message` (`revoke-device.response.200.messages.message`; string, required)
- `success` (`revoke-device.response.200.success`; boolean, required) — Whether the API call was successful.
- `result` (`revoke-device.response.200.result`; object, optional, nullable)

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

- `errors` (`revoke-device.response.4XX.errors`; array of object, required)
  - `code` (`revoke-device.response.4XX.errors.code`; integer, required)
  - `message` (`revoke-device.response.4XX.errors.message`; string, required)
- `messages` (`revoke-device.response.4XX.messages`; array of object, required)
  - `code` (`revoke-device.response.4XX.messages.code`; integer, required)
  - `message` (`revoke-device.response.4XX.messages.message`; string, required)
- `result` (`revoke-device.response.4XX.result`; object, required, nullable)
- `success` (`revoke-device.response.4XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/devices/methods/revoke/index.md
