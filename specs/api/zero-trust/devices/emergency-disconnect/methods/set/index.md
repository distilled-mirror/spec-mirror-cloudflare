---
title: "Set Global Disconnect"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Set Global Disconnect

Path: API Reference › Zero Trust › Devices › Emergency Disconnect

`POST /accounts/{account_id}/devices/resilience/disconnect`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/devices/resilience/disconnect`

Sets the Global WARP disconnect state.

Accepted token permissions (at least one required): `Zero Trust Resilience Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`devices-resilience-set-global-warp-override.path.account_id`; string, required)
  - example: `"699d98642c564d2e855e9661899b7252"`

## Request body

_Required._

- `disconnect` (`devices-resilience-set-global-warp-override.disconnect`; boolean, required) — Disconnects all devices on the account using Global WARP override.
  - example: `false`
- `justification` (`devices-resilience-set-global-warp-override.justification`; string, optional) — Reasoning for setting the Global WARP override state. This will be surfaced in the audit log.
  - example: `"Turning off WARP for testing purposes."`

## Example request

```json
{
  "disconnect": false,
  "justification": "Turning off WARP for testing purposes."
}
```

## Code samples

### cf CLI

```cf
cf zero-trust devices emergency-disconnect set \
    --disconnect
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/devices/resilience/disconnect \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"disconnect":false}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const globalWARPOverride = await client.zeroTrust.devices.resilience.globalWARPOverride.create({
  account_id: '699d98642c564d2e855e9661899b7252',
  disconnect: false,
});

console.log(globalWARPOverride.disconnect);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
global_warp_override = client.zero_trust.devices.resilience.global_warp_override.create(
    account_id="699d98642c564d2e855e9661899b7252",
    disconnect=False,
)
print(global_warp_override.disconnect)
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
  globalWARPOverride, err := client.ZeroTrust.Devices.Resilience.GlobalWARPOverride.New(context.TODO(), zero_trust.DeviceResilienceGlobalWARPOverrideNewParams{
    AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
    Disconnect: cloudflare.F(false),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", globalWARPOverride.Disconnect)
}

```

## Responses

### 200

Set Global WARP disconnect state response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "disconnect": false,
    "timestamp": "1970-01-01T00:00:00.000Z"
  },
  "success": true
}
```

- `errors` (`devices-resilience-set-global-warp-override.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`devices-resilience-set-global-warp-override.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`devices-resilience-set-global-warp-override.response.200.errors.message`; string, required)
- `messages` (`devices-resilience-set-global-warp-override.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`devices-resilience-set-global-warp-override.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`devices-resilience-set-global-warp-override.response.200.messages.message`; string, required)
- `result` (`devices-resilience-set-global-warp-override.response.200.result`; object, required)
  - `disconnect` (`devices-resilience-set-global-warp-override.response.200.result.disconnect`; boolean, optional) — Disconnects all devices on the account using Global WARP override.
    - example: `false`
  - `timestamp` (`devices-resilience-set-global-warp-override.response.200.result.timestamp`; string, optional) — When the Global WARP override state was updated.
    - format: `date-time` · example: `"1970-01-01T00:00:00.000Z"`
- `success` (`devices-resilience-set-global-warp-override.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Set Global WARP disconnect state response failure.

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

- `errors` (`devices-resilience-set-global-warp-override.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`devices-resilience-set-global-warp-override.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`devices-resilience-set-global-warp-override.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`devices-resilience-set-global-warp-override.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/devices/emergency-disconnect/methods/set/index.md
