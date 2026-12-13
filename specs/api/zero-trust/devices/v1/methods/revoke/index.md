---
title: "Revoke devices (deprecated)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Revoke devices (deprecated)

> **Deprecated.**

Path: API Reference › Zero Trust › Devices › V1

`POST /accounts/{account_id}/devices/revoke`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/devices/revoke`

Revokes a list of devices. Not supported when [multi-user mode](https://developers.cloudflare.com/cloudflare-one/connections/connect-devices/warp/deployment/mdm-deployment/windows-multiuser/) is enabled.

**Deprecated**: please use POST /accounts/{account_id}/devices/registrations/revoke instead.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`devices-revoke-devices.path.account_id`; string, required)
  - example: `"699d98642c564d2e855e9661899b7252"`

## Request body

_Required._

Type: `array<string>`

- maxLength: `36`

## Example request

```json
[
  "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
]
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/devices/revoke \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '["f174e90a-fafe-4643-bbbc-4a0ed4fc8415"]'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const revoke = await client.zeroTrust.devices.revoke.create({
  account_id: '699d98642c564d2e855e9661899b7252',
  body: ['f174e90a-fafe-4643-bbbc-4a0ed4fc8415'],
});

console.log(revoke);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
revoke = client.zero_trust.devices.revoke.create(
    account_id="699d98642c564d2e855e9661899b7252",
    body=["f174e90a-fafe-4643-bbbc-4a0ed4fc8415"],
)
print(revoke)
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
  revoke, err := client.ZeroTrust.Devices.Revoke.New(context.TODO(), zero_trust.DeviceRevokeNewParams{
    AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
    Body: []string{"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"},
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", revoke)
}

```

## Responses

### 200

Revoke devices response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {},
  "success": true
}
```

- `errors` (`devices-revoke-devices.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`devices-revoke-devices.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`devices-revoke-devices.response.200.errors.message`; string, required)
- `messages` (`devices-revoke-devices.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`devices-revoke-devices.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`devices-revoke-devices.response.200.messages.message`; string, required)
- `result` (`devices-revoke-devices.response.200.result`; any of, required, nullable)
  - any of the following: `object`, `string`
- `success` (`devices-revoke-devices.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Revoke devices response failure.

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

- `errors` (`devices-revoke-devices.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`devices-revoke-devices.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`devices-revoke-devices.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`devices-revoke-devices.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/devices/v1/methods/revoke/index.md
