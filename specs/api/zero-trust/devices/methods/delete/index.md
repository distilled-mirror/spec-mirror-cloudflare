---
title: "Delete device"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete device

Path: API Reference › Zero Trust › Devices

`DELETE /accounts/{account_id}/devices/physical-devices/{device_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/devices/physical-devices/{device_id}`

Deletes a WARP device.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `device_id` (`delete-device.path.device_id`; string, required)
- `account_id` (`delete-device.path.account_id`; string, required)

## Code samples

### cf CLI

```cf
cf zero-trust devices delete <device-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/devices/physical-devices/$DEVICE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const device = await client.zeroTrust.devices.devices.delete('device_id', {
  account_id: 'account_id',
});

console.log(device);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
device = client.zero_trust.devices.devices.delete(
    device_id="device_id",
    account_id="account_id",
)
print(device)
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
  device, err := client.ZeroTrust.Devices.Devices.Delete(
    context.TODO(),
    "device_id",
    zero_trust.DeviceDeviceDeleteParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", device)
}

```

## Responses

### 200

Device was successfully deleted.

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

- `errors` (`delete-device.response.200.errors`; array of object, required)
  - `code` (`delete-device.response.200.errors.code`; integer, required)
  - `message` (`delete-device.response.200.errors.message`; string, required)
- `messages` (`delete-device.response.200.messages`; array of object, required)
  - `code` (`delete-device.response.200.messages.code`; integer, required)
  - `message` (`delete-device.response.200.messages.message`; string, required)
- `success` (`delete-device.response.200.success`; boolean, required) — Whether the API call was successful.
- `result` (`delete-device.response.200.result`; object, optional, nullable)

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

- `errors` (`delete-device.response.4XX.errors`; array of object, required)
  - `code` (`delete-device.response.4XX.errors.code`; integer, required)
  - `message` (`delete-device.response.4XX.errors.message`; string, required)
- `messages` (`delete-device.response.4XX.messages`; array of object, required)
  - `code` (`delete-device.response.4XX.messages.code`; integer, required)
  - `message` (`delete-device.response.4XX.messages.message`; string, required)
- `result` (`delete-device.response.4XX.result`; object, required, nullable)
- `success` (`delete-device.response.4XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/devices/methods/delete/index.md
