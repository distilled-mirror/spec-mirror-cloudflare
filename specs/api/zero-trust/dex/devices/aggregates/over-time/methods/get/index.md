---
title: "Get over time aggregate details for devices by dimension"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get over time aggregate details for devices by dimension

Path: API Reference › Zero Trust › DEX › Devices › Aggregates › Over Time

`GET /accounts/{account_id}/dex/fleet-status/over-time`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dex/fleet-status/over-time`

Get aggregate details for devices using WARP, up to 7 days.

Accepted token permissions (at least one required): `Cloudflare DEX Write`, `Cloudflare DEX Read`, `Zero Trust Report`, `Zero Trust Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`dex-fleet-status-over-time.path.account_id`; string, required) — Unique Cloudflare account ID.
  - maxLength: `32` · example: `"01a7362d577a6c3019a474fd6f485823"`

## Query parameters

- `to` (`dex-fleet-status-over-time.query.to`; string, required) — End of the time range to query. Timestamp can be provided in ISO 8601 datetime format or milliseconds since epoch.
  - example: `"2023-10-11 00:00:00+00"`
- `from` (`dex-fleet-status-over-time.query.from`; string, required) — Start of the time range to query. Timestamp can be provided in ISO 8601 datetime format or milliseconds since epoch.
  - example: `"2023-10-11 00:00:00+00"`
- `colo` (`dex-fleet-status-over-time.query.colo`; string, optional) — Cloudflare colo airport code.
  - example: `"SJC"`
- `device_id` (`dex-fleet-status-over-time.query.device_id`; string, optional) — Device-specific ID, given as UUID.
  - example: `"cb49c27f-7f97-49c5-b6f3-f7c01ead0fd7"`

## Code samples

### cf CLI

```cf
cf zero-trust dex devices aggregates over-time get \
    --to <to> \
    --from <from>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dex/fleet-status/over-time \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "to=$TO" \
    --url-query "from=$FROM"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.zeroTrust.dex.fleetStatus.overTime({
  account_id: '01a7362d577a6c3019a474fd6f485823',
  from: '2023-10-11 00:00:00+00',
  to: '2023-10-11 00:00:00+00',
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
response = client.zero_trust.dex.fleet_status.over_time(
    account_id="01a7362d577a6c3019a474fd6f485823",
    from_="2023-10-11 00:00:00+00",
    to="2023-10-11 00:00:00+00",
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
  response, err := client.ZeroTrust.DEX.FleetStatus.OverTime(context.TODO(), zero_trust.DEXFleetStatusOverTimeParams{
    AccountID: cloudflare.F("01a7362d577a6c3019a474fd6f485823"),
    From: cloudflare.F("2023-10-11 00:00:00+00"),
    To: cloudflare.F("2023-10-11 00:00:00+00"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.DeviceStats)
}

```

## Responses

### 200

Get DEX devices aggregate success response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "deviceStats": {
      "byMode": [
        {
          "timestamp": "2023-10-11 00:00:00+00",
          "uniqueDevicesTotal": 0,
          "value": "string"
        }
      ],
      "byStatus": [
        {
          "timestamp": "2023-10-11 00:00:00+00",
          "uniqueDevicesTotal": 0,
          "value": "string"
        }
      ],
      "uniqueDevicesTotal": 0
    }
  }
}
```

- `errors` (`dex-fleet-status-over-time.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dex-fleet-status-over-time.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dex-fleet-status-over-time.response.200.errors.message`; string, required)
  - `documentation_url` (`dex-fleet-status-over-time.response.200.errors.documentation_url`; string, optional)
  - `source` (`dex-fleet-status-over-time.response.200.errors.source`; object, optional)
    - `pointer` (`dex-fleet-status-over-time.response.200.errors.source.pointer`; string, optional)
- `messages` (`dex-fleet-status-over-time.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dex-fleet-status-over-time.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dex-fleet-status-over-time.response.200.messages.message`; string, required)
  - `documentation_url` (`dex-fleet-status-over-time.response.200.messages.documentation_url`; string, optional)
  - `source` (`dex-fleet-status-over-time.response.200.messages.source`; object, optional)
    - `pointer` (`dex-fleet-status-over-time.response.200.messages.source.pointer`; string, optional)
- `success` (`dex-fleet-status-over-time.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dex-fleet-status-over-time.response.200.result`; object, optional)
  - `deviceStats` (`dex-fleet-status-over-time.response.200.result.deviceStats`; object, optional)
    - `byMode` (`dex-fleet-status-over-time.response.200.result.deviceStats.byMode`; array of object, optional)
      - `timestamp` (`dex-fleet-status-over-time.response.200.result.deviceStats.byMode.timestamp`; string, optional)
        - example: `"2023-10-11 00:00:00+00"`
      - `uniqueDevicesTotal` (`dex-fleet-status-over-time.response.200.result.deviceStats.byMode.uniqueDevicesTotal`; number, optional) — Number of unique devices
      - `value` (`dex-fleet-status-over-time.response.200.result.deviceStats.byMode.value`; string, optional)
    - `byStatus` (`dex-fleet-status-over-time.response.200.result.deviceStats.byStatus`; array of object, optional)
      - `timestamp` (`dex-fleet-status-over-time.response.200.result.deviceStats.byStatus.timestamp`; string, optional)
        - example: `"2023-10-11 00:00:00+00"`
      - `uniqueDevicesTotal` (`dex-fleet-status-over-time.response.200.result.deviceStats.byStatus.uniqueDevicesTotal`; number, optional) — Number of unique devices
      - `value` (`dex-fleet-status-over-time.response.200.result.deviceStats.byStatus.value`; string, optional)
    - `uniqueDevicesTotal` (`dex-fleet-status-over-time.response.200.result.deviceStats.uniqueDevicesTotal`; number, optional) — Number of unique devices

### 4XX

Get DEX devices aggregate failure response.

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

- `errors` (`dex-fleet-status-over-time.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dex-fleet-status-over-time.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dex-fleet-status-over-time.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dex-fleet-status-over-time.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dex/devices/aggregates/over-time/methods/get/index.md
