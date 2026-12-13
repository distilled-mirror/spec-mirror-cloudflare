---
title: "Get live aggregate device details by dimension"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get live aggregate device details by dimension

Path: API Reference › Zero Trust › DEX › Devices › Aggregates › Live

`GET /accounts/{account_id}/dex/fleet-status/live`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dex/fleet-status/live`

Get details for live (up to 60 minutes) devices using WARP.

Accepted token permissions (at least one required): `Cloudflare DEX Write`, `Cloudflare DEX Read`, `Zero Trust Report`, `Zero Trust Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`dex-fleet-status-live.path.account_id`; string, required) — Unique Cloudflare account ID.
  - maxLength: `32` · example: `"01a7362d577a6c3019a474fd6f485823"`

## Query parameters

- `since_minutes` (`dex-fleet-status-live.query.since_minutes`; number, required) — Number of minutes before current time.
  - maximum: `60` · minimum: `1` · default: `10` · example: `10`

## Code samples

### cf CLI

```cf
cf zero-trust dex devices aggregates live get \
    --since-minutes <since-minutes>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dex/fleet-status/live \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "since_minutes=$SINCE_MINUTES"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.zeroTrust.dex.fleetStatus.live({
  account_id: '01a7362d577a6c3019a474fd6f485823',
  since_minutes: 10,
});

console.log(response.deviceStats);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.zero_trust.dex.fleet_status.live(
    account_id="01a7362d577a6c3019a474fd6f485823",
    since_minutes=10,
)
print(response.device_stats)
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
  response, err := client.ZeroTrust.DEX.FleetStatus.Live(context.TODO(), zero_trust.DEXFleetStatusLiveParams{
    AccountID: cloudflare.F("01a7362d577a6c3019a474fd6f485823"),
    SinceMinutes: cloudflare.F(10.000000),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.DeviceStats)
}

```

## Responses

### 200

Get device details (live) response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "deviceStats": {
      "byColo": [
        {
          "uniqueDevicesTotal": 0,
          "value": "string"
        }
      ],
      "byMode": [
        {
          "uniqueDevicesTotal": 0,
          "value": "string"
        }
      ],
      "byPlatform": [
        {
          "uniqueDevicesTotal": 0,
          "value": "string"
        }
      ],
      "byStatus": [
        {
          "uniqueDevicesTotal": 0,
          "value": "string"
        }
      ],
      "byVersion": [
        {
          "uniqueDevicesTotal": 0,
          "value": "string"
        }
      ],
      "uniqueDevicesTotal": 0
    }
  }
}
```

- `errors` (`dex-fleet-status-live.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dex-fleet-status-live.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dex-fleet-status-live.response.200.errors.message`; string, required)
  - `documentation_url` (`dex-fleet-status-live.response.200.errors.documentation_url`; string, optional)
  - `source` (`dex-fleet-status-live.response.200.errors.source`; object, optional)
    - `pointer` (`dex-fleet-status-live.response.200.errors.source.pointer`; string, optional)
- `messages` (`dex-fleet-status-live.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dex-fleet-status-live.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dex-fleet-status-live.response.200.messages.message`; string, required)
  - `documentation_url` (`dex-fleet-status-live.response.200.messages.documentation_url`; string, optional)
  - `source` (`dex-fleet-status-live.response.200.messages.source`; object, optional)
    - `pointer` (`dex-fleet-status-live.response.200.messages.source.pointer`; string, optional)
- `success` (`dex-fleet-status-live.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dex-fleet-status-live.response.200.result`; object, optional)
  - `deviceStats` (`dex-fleet-status-live.response.200.result.deviceStats`; object, optional)
    - `byColo` (`dex-fleet-status-live.response.200.result.deviceStats.byColo`; array of object, optional, nullable)
      - `uniqueDevicesTotal` (`dex-fleet-status-live.response.200.result.deviceStats.byColo.uniqueDevicesTotal`; number, optional) — Number of unique devices
      - `value` (`dex-fleet-status-live.response.200.result.deviceStats.byColo.value`; string, optional)
    - `byMode` (`dex-fleet-status-live.response.200.result.deviceStats.byMode`; array of object, optional, nullable)
      - `uniqueDevicesTotal` (`dex-fleet-status-live.response.200.result.deviceStats.byMode.uniqueDevicesTotal`; number, optional) — Number of unique devices
      - `value` (`dex-fleet-status-live.response.200.result.deviceStats.byMode.value`; string, optional)
    - `byPlatform` (`dex-fleet-status-live.response.200.result.deviceStats.byPlatform`; array of object, optional, nullable)
      - `uniqueDevicesTotal` (`dex-fleet-status-live.response.200.result.deviceStats.byPlatform.uniqueDevicesTotal`; number, optional) — Number of unique devices
      - `value` (`dex-fleet-status-live.response.200.result.deviceStats.byPlatform.value`; string, optional)
    - `byStatus` (`dex-fleet-status-live.response.200.result.deviceStats.byStatus`; array of object, optional, nullable)
      - `uniqueDevicesTotal` (`dex-fleet-status-live.response.200.result.deviceStats.byStatus.uniqueDevicesTotal`; number, optional) — Number of unique devices
      - `value` (`dex-fleet-status-live.response.200.result.deviceStats.byStatus.value`; string, optional)
    - `byVersion` (`dex-fleet-status-live.response.200.result.deviceStats.byVersion`; array of object, optional, nullable)
      - `uniqueDevicesTotal` (`dex-fleet-status-live.response.200.result.deviceStats.byVersion.uniqueDevicesTotal`; number, optional) — Number of unique devices
      - `value` (`dex-fleet-status-live.response.200.result.deviceStats.byVersion.value`; string, optional)
    - `uniqueDevicesTotal` (`dex-fleet-status-live.response.200.result.deviceStats.uniqueDevicesTotal`; number, optional) — Number of unique devices

### 4XX

Get device details (live) response failure.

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

- `errors` (`dex-fleet-status-live.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dex-fleet-status-live.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dex-fleet-status-live.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dex-fleet-status-live.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dex/devices/aggregates/live/methods/get/index.md
