---
title: "List details of devices using WARP."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List details of devices using WARP.

Path: API Reference › Zero Trust › DEX › Devices

`GET /accounts/{account_id}/dex/fleet-status/devices`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dex/fleet-status/devices`

List details of devices using WARP.

Accepted token permissions (at least one required): `Cloudflare DEX Write`, `Cloudflare DEX Read`, `Zero Trust Report`, `Zero Trust Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`dex-fleet-status-devices.path.account_id`; string, required) — Unique Cloudflare account ID.
  - maxLength: `32` · example: `"01a7362d577a6c3019a474fd6f485823"`

## Query parameters

- `to` (`dex-fleet-status-devices.query.to`; string, required) — End of the time range to query. Timestamp can be provided in ISO 8601 datetime format or milliseconds since epoch.
  - example: `"2023-10-11 00:00:00+00"`
- `from` (`dex-fleet-status-devices.query.from`; string, required) — Start of the time range to query. Timestamp can be provided in ISO 8601 datetime format or milliseconds since epoch.
  - example: `"2023-10-11 00:00:00+00"`
- `page` (`dex-fleet-status-devices.query.page`; number, required) — Page number of paginated results.
  - minimum: `1` · default: `1` · example: `1`
- `per_page` (`dex-fleet-status-devices.query.per_page`; number, required) — Number of results per page.
  - maximum: `50` · minimum: `1` · example: `10`
- `sort_by` (`dex-fleet-status-devices.query.sort_by`; string, optional) — Dimension to sort results by.
  - one of `"colo"`, `"device_id"`, `"mode"`, `"platform"`, `"status"`, `"timestamp"`, `"version"` · default: `"timestamp"`
- `colo` (`dex-fleet-status-devices.query.colo`; string, optional) — Cloudflare colo airport code.
  - example: `"SJC"`
- `device_id` (`dex-fleet-status-devices.query.device_id`; string, optional) — Device-specific ID, given as UUID.
  - example: `"cb49c27f-7f97-49c5-b6f3-f7c01ead0fd7"`
- `mode` (`dex-fleet-status-devices.query.mode`; string, optional) — The mode under which the WARP client is run.
  - example: `"proxy"`
- `status` (`dex-fleet-status-devices.query.status`; string, optional) — Network status.
  - example: `"connected"`
- `platform` (`dex-fleet-status-devices.query.platform`; string, optional) — Operating system.
  - example: `"windows"`
- `version` (`dex-fleet-status-devices.query.version`; string, optional) — WARP client version.
  - example: `"1.0.0"`
- `source` (`dex-fleet-status-devices.query.source`; string, optional) — Source: * `hourly` - device details aggregated hourly, up to 7 days prior * `last_seen` - device details, up to 60 minutes prior. Time windows exceeding 60 minutes will be rejected from June 1st, 2026. Please use 'hourly' or 'raw' instead for longer time ranges. * `raw` - device details, up to 7 days prior
  - one of `"last_seen"`, `"hourly"`, `"raw"` · default: `"last_seen"` · example: `"last_seen"`

## Code samples

### cf CLI

```cf
cf zero-trust dex devices list \
    --to <to> \
    --from <from> \
    --page <page> \
    --per-page <per-page>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dex/fleet-status/devices \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "to=$TO" \
    --url-query "from=$FROM" \
    --url-query "page=$PAGE" \
    --url-query "per_page=$PER_PAGE"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const deviceListResponse of client.zeroTrust.dex.fleetStatus.devices.list({
  account_id: '01a7362d577a6c3019a474fd6f485823',
  from: '2023-10-11 00:00:00+00',
  page: 1,
  per_page: 10,
  to: '2023-10-11 00:00:00+00',
})) {
  console.log(deviceListResponse.networkSsid);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.dex.fleet_status.devices.list(
    account_id="01a7362d577a6c3019a474fd6f485823",
    from_="2023-10-11 00:00:00+00",
    page=1,
    per_page=10,
    to="2023-10-11 00:00:00+00",
)
page = page.result[0]
print(page.network_ssid)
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
  page, err := client.ZeroTrust.DEX.FleetStatus.Devices.List(context.TODO(), zero_trust.DEXFleetStatusDeviceListParams{
    AccountID: cloudflare.F("01a7362d577a6c3019a474fd6f485823"),
    From: cloudflare.F("2023-10-11 00:00:00+00"),
    Page: cloudflare.F(1.000000),
    PerPage: cloudflare.F(10.000000),
    To: cloudflare.F("2023-10-11 00:00:00+00"),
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
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000,
    "total_pages": 100
  },
  "result": [
    {
      "alwaysOn": true,
      "batteryCharging": true,
      "batteryCycles": 0,
      "batteryPct": 0.1,
      "colo": "SJC",
      "connectionType": "string",
      "cpuPct": 0.1,
      "cpuPctByApp": [
        {
          "cpu_pct": 100,
          "name": "string"
        }
      ],
      "deviceId": "string",
      "deviceIpv4": {
        "address": "string",
        "asn": 0,
        "aso": "string",
        "location": {
          "city": "string",
          "country_iso": "string",
          "state_iso": "string",
          "zip": "string"
        },
        "name": "string",
        "netmask": "string",
        "version": 1
      },
      "deviceIpv6": {
        "address": "string",
        "asn": 0,
        "aso": "string",
        "location": {
          "city": "string",
          "country_iso": "string",
          "state_iso": "string",
          "zip": "string"
        },
        "name": "string",
        "netmask": "string",
        "version": 1
      },
      "deviceName": "string",
      "deviceRegistration": "string",
      "diskReadBps": 0,
      "diskUsagePct": 0.1,
      "diskWriteBps": 0,
      "dohSubdomain": "string",
      "estimatedLossPct": 0.1,
      "firewallEnabled": true,
      "gatewayIpv4": {
        "address": "string",
        "asn": 0,
        "aso": "string",
        "location": {
          "city": "string",
          "country_iso": "string",
          "state_iso": "string",
          "zip": "string"
        },
        "name": "string",
        "netmask": "string",
        "version": 1
      },
      "gatewayIpv6": {
        "address": "string",
        "asn": 0,
        "aso": "string",
        "location": {
          "city": "string",
          "country_iso": "string",
          "state_iso": "string",
          "zip": "string"
        },
        "name": "string",
        "netmask": "string",
        "version": 1
      },
      "handshakeLatencyMs": 0,
      "ispIpv4": {
        "address": "string",
        "asn": 0,
        "aso": "string",
        "location": {
          "city": "string",
          "country_iso": "string",
          "state_iso": "string",
          "zip": "string"
        },
        "name": "string",
        "netmask": "string",
        "version": 1
      },
      "ispIpv6": {
        "address": "string",
        "asn": 0,
        "aso": "string",
        "location": {
          "city": "string",
          "country_iso": "string",
          "state_iso": "string",
          "zip": "string"
        },
        "name": "string",
        "netmask": "string",
        "version": 1
      },
      "metal": "string",
      "mode": "proxy",
      "networkRcvdBps": 0,
      "networkSentBps": 0,
      "networkSsid": "string",
      "personEmail": "string",
      "platform": "windows",
      "ramAvailableKb": 0,
      "ramUsedPct": 0.1,
      "ramUsedPctByApp": [
        {
          "name": "string",
          "ram_used_pct": 100
        }
      ],
      "registrationId": "string",
      "rtt": {
        "minRttUs": {
          "downstream": 0,
          "upstream": 0
        },
        "rttUs": {
          "downstream": 0,
          "upstream": 0
        },
        "rttVarUs": {
          "downstream": 0,
          "upstream": 0
        }
      },
      "status": "connected",
      "switchLocked": true,
      "timestamp": "2023-10-11 00:00:00+00",
      "tunnelStats": {
        "bytesLost": {
          "downstream": 0,
          "upstream": 0
        },
        "bytesReceived": {
          "downstream": 0,
          "upstream": 0
        },
        "bytesRetransmitted": {
          "downstream": 0,
          "upstream": 0
        },
        "bytesSent": {
          "downstream": 0,
          "upstream": 0
        },
        "packetsLost": {
          "downstream": 0,
          "upstream": 0
        },
        "packetsReceived": {
          "downstream": 0,
          "upstream": 0
        },
        "packetsRetransmitted": {
          "downstream": 0,
          "upstream": 0
        },
        "packetsSent": {
          "downstream": 0,
          "upstream": 0
        },
        "statsWindowMs": 0
      },
      "tunnelType": "string",
      "version": "1.0.0",
      "wifiStrengthDbm": 0
    }
  ]
}
```

- `errors` (`dex-fleet-status-devices.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dex-fleet-status-devices.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dex-fleet-status-devices.response.200.errors.message`; string, required)
  - `documentation_url` (`dex-fleet-status-devices.response.200.errors.documentation_url`; string, optional)
  - `source` (`dex-fleet-status-devices.response.200.errors.source`; object, optional)
    - `pointer` (`dex-fleet-status-devices.response.200.errors.source.pointer`; string, optional)
- `messages` (`dex-fleet-status-devices.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dex-fleet-status-devices.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dex-fleet-status-devices.response.200.messages.message`; string, required)
  - `documentation_url` (`dex-fleet-status-devices.response.200.messages.documentation_url`; string, optional)
  - `source` (`dex-fleet-status-devices.response.200.messages.source`; object, optional)
    - `pointer` (`dex-fleet-status-devices.response.200.messages.source.pointer`; string, optional)
- `success` (`dex-fleet-status-devices.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`dex-fleet-status-devices.response.200.result_info`; object, optional)
  - `count` (`dex-fleet-status-devices.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`dex-fleet-status-devices.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`dex-fleet-status-devices.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`dex-fleet-status-devices.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`dex-fleet-status-devices.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`dex-fleet-status-devices.response.200.result`; array of object, optional)
  - `colo` (`dex-fleet-status-devices.response.200.result.colo`; string, required) — Cloudflare colo airport code.
    - example: `"SJC"`
  - `deviceId` (`dex-fleet-status-devices.response.200.result.deviceId`; string, required) — Device identifier (UUID v4)
  - `mode` (`dex-fleet-status-devices.response.200.result.mode`; string, required) — The mode under which the WARP client is run.
    - example: `"proxy"`
  - `platform` (`dex-fleet-status-devices.response.200.result.platform`; string, required) — Operating system.
    - example: `"windows"`
  - `status` (`dex-fleet-status-devices.response.200.result.status`; string, required) — Network status.
    - example: `"connected"`
  - `timestamp` (`dex-fleet-status-devices.response.200.result.timestamp`; string, required)
    - example: `"2023-10-11 00:00:00+00"`
  - `version` (`dex-fleet-status-devices.response.200.result.version`; string, required) — WARP client version.
    - example: `"1.0.0"`
  - `alwaysOn` (`dex-fleet-status-devices.response.200.result.alwaysOn`; boolean, optional, nullable)
  - `batteryCharging` (`dex-fleet-status-devices.response.200.result.batteryCharging`; boolean, optional, nullable)
  - `batteryCycles` (`dex-fleet-status-devices.response.200.result.batteryCycles`; integer, optional, nullable)
    - format: `int64`
  - `batteryPct` (`dex-fleet-status-devices.response.200.result.batteryPct`; number, optional, nullable)
    - format: `float`
  - `connectionType` (`dex-fleet-status-devices.response.200.result.connectionType`; string, optional, nullable)
  - `cpuPct` (`dex-fleet-status-devices.response.200.result.cpuPct`; number, optional, nullable)
    - format: `float`
  - `cpuPctByApp` (`dex-fleet-status-devices.response.200.result.cpuPctByApp`; array of object, optional, nullable)
    - `cpu_pct` (`dex-fleet-status-devices.response.200.result.cpuPctByApp.cpu_pct`; number, optional, nullable) — CPU usage percentage, on a scale of 0 to 100.
      - format: `float` · maximum: `100` · minimum: `0`
    - `name` (`dex-fleet-status-devices.response.200.result.cpuPctByApp.name`; string, optional, nullable) — Application name.
  - `deviceIpv4` (`dex-fleet-status-devices.response.200.result.deviceIpv4`; object, optional, nullable)
    - `address` (`dex-fleet-status-devices.response.200.result.deviceIpv4.address`; string, optional, nullable)
    - `asn` (`dex-fleet-status-devices.response.200.result.deviceIpv4.asn`; integer, optional, nullable)
    - `aso` (`dex-fleet-status-devices.response.200.result.deviceIpv4.aso`; string, optional, nullable)
    - `location` (`dex-fleet-status-devices.response.200.result.deviceIpv4.location`; object, optional)
      - `city` (`dex-fleet-status-devices.response.200.result.deviceIpv4.location.city`; string, optional, nullable)
      - `country_iso` (`dex-fleet-status-devices.response.200.result.deviceIpv4.location.country_iso`; string, optional, nullable)
      - `state_iso` (`dex-fleet-status-devices.response.200.result.deviceIpv4.location.state_iso`; string, optional, nullable)
      - `zip` (`dex-fleet-status-devices.response.200.result.deviceIpv4.location.zip`; string, optional, nullable)
    - `name` (`dex-fleet-status-devices.response.200.result.deviceIpv4.name`; string, optional, nullable)
    - `netmask` (`dex-fleet-status-devices.response.200.result.deviceIpv4.netmask`; string, optional, nullable)
    - `version` (`dex-fleet-status-devices.response.200.result.deviceIpv4.version`; integer, optional) — IP version (`1` for IPv4, `2` for IPv6, `0` if unknown).
      - example: `1`
  - `deviceIpv6` (`dex-fleet-status-devices.response.200.result.deviceIpv6`; object, optional, nullable)
    - `address` (`dex-fleet-status-devices.response.200.result.deviceIpv6.address`; string, optional, nullable)
    - `asn` (`dex-fleet-status-devices.response.200.result.deviceIpv6.asn`; integer, optional, nullable)
    - `aso` (`dex-fleet-status-devices.response.200.result.deviceIpv6.aso`; string, optional, nullable)
    - `location` (`dex-fleet-status-devices.response.200.result.deviceIpv6.location`; object, optional)
      - `city` (`dex-fleet-status-devices.response.200.result.deviceIpv6.location.city`; string, optional, nullable)
      - `country_iso` (`dex-fleet-status-devices.response.200.result.deviceIpv6.location.country_iso`; string, optional, nullable)
      - `state_iso` (`dex-fleet-status-devices.response.200.result.deviceIpv6.location.state_iso`; string, optional, nullable)
      - `zip` (`dex-fleet-status-devices.response.200.result.deviceIpv6.location.zip`; string, optional, nullable)
    - `name` (`dex-fleet-status-devices.response.200.result.deviceIpv6.name`; string, optional, nullable)
    - `netmask` (`dex-fleet-status-devices.response.200.result.deviceIpv6.netmask`; string, optional, nullable)
    - `version` (`dex-fleet-status-devices.response.200.result.deviceIpv6.version`; integer, optional) — IP version (`1` for IPv4, `2` for IPv6, `0` if unknown).
      - example: `1`
  - `deviceName` (`dex-fleet-status-devices.response.200.result.deviceName`; string, optional) — Device identifier (human readable).
  - `deviceRegistration` (`dex-fleet-status-devices.response.200.result.deviceRegistration`; string, optional, nullable, deprecated) — Deprecated: use registrationId. Device registration identifier (UUID).
  - `diskReadBps` (`dex-fleet-status-devices.response.200.result.diskReadBps`; integer, optional, nullable)
    - format: `int64`
  - `diskUsagePct` (`dex-fleet-status-devices.response.200.result.diskUsagePct`; number, optional, nullable)
    - format: `float`
  - `diskWriteBps` (`dex-fleet-status-devices.response.200.result.diskWriteBps`; integer, optional, nullable)
    - format: `int64`
  - `dohSubdomain` (`dex-fleet-status-devices.response.200.result.dohSubdomain`; string, optional, nullable)
  - `estimatedLossPct` (`dex-fleet-status-devices.response.200.result.estimatedLossPct`; number, optional, nullable)
    - format: `float`
  - `firewallEnabled` (`dex-fleet-status-devices.response.200.result.firewallEnabled`; boolean, optional, nullable)
  - `gatewayIpv4` (`dex-fleet-status-devices.response.200.result.gatewayIpv4`; object, optional, nullable)
    - `address` (`dex-fleet-status-devices.response.200.result.gatewayIpv4.address`; string, optional, nullable)
    - `asn` (`dex-fleet-status-devices.response.200.result.gatewayIpv4.asn`; integer, optional, nullable)
    - `aso` (`dex-fleet-status-devices.response.200.result.gatewayIpv4.aso`; string, optional, nullable)
    - `location` (`dex-fleet-status-devices.response.200.result.gatewayIpv4.location`; object, optional)
      - `city` (`dex-fleet-status-devices.response.200.result.gatewayIpv4.location.city`; string, optional, nullable)
      - `country_iso` (`dex-fleet-status-devices.response.200.result.gatewayIpv4.location.country_iso`; string, optional, nullable)
      - `state_iso` (`dex-fleet-status-devices.response.200.result.gatewayIpv4.location.state_iso`; string, optional, nullable)
      - `zip` (`dex-fleet-status-devices.response.200.result.gatewayIpv4.location.zip`; string, optional, nullable)
    - `name` (`dex-fleet-status-devices.response.200.result.gatewayIpv4.name`; string, optional, nullable)
    - `netmask` (`dex-fleet-status-devices.response.200.result.gatewayIpv4.netmask`; string, optional, nullable)
    - `version` (`dex-fleet-status-devices.response.200.result.gatewayIpv4.version`; integer, optional) — IP version (`1` for IPv4, `2` for IPv6, `0` if unknown).
      - example: `1`
  - `gatewayIpv6` (`dex-fleet-status-devices.response.200.result.gatewayIpv6`; object, optional, nullable)
    - `address` (`dex-fleet-status-devices.response.200.result.gatewayIpv6.address`; string, optional, nullable)
    - `asn` (`dex-fleet-status-devices.response.200.result.gatewayIpv6.asn`; integer, optional, nullable)
    - `aso` (`dex-fleet-status-devices.response.200.result.gatewayIpv6.aso`; string, optional, nullable)
    - `location` (`dex-fleet-status-devices.response.200.result.gatewayIpv6.location`; object, optional)
      - `city` (`dex-fleet-status-devices.response.200.result.gatewayIpv6.location.city`; string, optional, nullable)
      - `country_iso` (`dex-fleet-status-devices.response.200.result.gatewayIpv6.location.country_iso`; string, optional, nullable)
      - `state_iso` (`dex-fleet-status-devices.response.200.result.gatewayIpv6.location.state_iso`; string, optional, nullable)
      - `zip` (`dex-fleet-status-devices.response.200.result.gatewayIpv6.location.zip`; string, optional, nullable)
    - `name` (`dex-fleet-status-devices.response.200.result.gatewayIpv6.name`; string, optional, nullable)
    - `netmask` (`dex-fleet-status-devices.response.200.result.gatewayIpv6.netmask`; string, optional, nullable)
    - `version` (`dex-fleet-status-devices.response.200.result.gatewayIpv6.version`; integer, optional) — IP version (`1` for IPv4, `2` for IPv6, `0` if unknown).
      - example: `1`
  - `handshakeLatencyMs` (`dex-fleet-status-devices.response.200.result.handshakeLatencyMs`; number, optional, nullable)
    - format: `int64`
  - `ispIpv4` (`dex-fleet-status-devices.response.200.result.ispIpv4`; object, optional, nullable)
    - `address` (`dex-fleet-status-devices.response.200.result.ispIpv4.address`; string, optional, nullable)
    - `asn` (`dex-fleet-status-devices.response.200.result.ispIpv4.asn`; integer, optional, nullable)
    - `aso` (`dex-fleet-status-devices.response.200.result.ispIpv4.aso`; string, optional, nullable)
    - `location` (`dex-fleet-status-devices.response.200.result.ispIpv4.location`; object, optional)
      - `city` (`dex-fleet-status-devices.response.200.result.ispIpv4.location.city`; string, optional, nullable)
      - `country_iso` (`dex-fleet-status-devices.response.200.result.ispIpv4.location.country_iso`; string, optional, nullable)
      - `state_iso` (`dex-fleet-status-devices.response.200.result.ispIpv4.location.state_iso`; string, optional, nullable)
      - `zip` (`dex-fleet-status-devices.response.200.result.ispIpv4.location.zip`; string, optional, nullable)
    - `name` (`dex-fleet-status-devices.response.200.result.ispIpv4.name`; string, optional, nullable)
    - `netmask` (`dex-fleet-status-devices.response.200.result.ispIpv4.netmask`; string, optional, nullable)
    - `version` (`dex-fleet-status-devices.response.200.result.ispIpv4.version`; integer, optional) — IP version (`1` for IPv4, `2` for IPv6, `0` if unknown).
      - example: `1`
  - `ispIpv6` (`dex-fleet-status-devices.response.200.result.ispIpv6`; object, optional, nullable)
    - `address` (`dex-fleet-status-devices.response.200.result.ispIpv6.address`; string, optional, nullable)
    - `asn` (`dex-fleet-status-devices.response.200.result.ispIpv6.asn`; integer, optional, nullable)
    - `aso` (`dex-fleet-status-devices.response.200.result.ispIpv6.aso`; string, optional, nullable)
    - `location` (`dex-fleet-status-devices.response.200.result.ispIpv6.location`; object, optional)
      - `city` (`dex-fleet-status-devices.response.200.result.ispIpv6.location.city`; string, optional, nullable)
      - `country_iso` (`dex-fleet-status-devices.response.200.result.ispIpv6.location.country_iso`; string, optional, nullable)
      - `state_iso` (`dex-fleet-status-devices.response.200.result.ispIpv6.location.state_iso`; string, optional, nullable)
      - `zip` (`dex-fleet-status-devices.response.200.result.ispIpv6.location.zip`; string, optional, nullable)
    - `name` (`dex-fleet-status-devices.response.200.result.ispIpv6.name`; string, optional, nullable)
    - `netmask` (`dex-fleet-status-devices.response.200.result.ispIpv6.netmask`; string, optional, nullable)
    - `version` (`dex-fleet-status-devices.response.200.result.ispIpv6.version`; integer, optional) — IP version (`1` for IPv4, `2` for IPv6, `0` if unknown).
      - example: `1`
  - `metal` (`dex-fleet-status-devices.response.200.result.metal`; string, optional, nullable)
  - `networkRcvdBps` (`dex-fleet-status-devices.response.200.result.networkRcvdBps`; integer, optional, nullable)
    - format: `int64`
  - `networkSentBps` (`dex-fleet-status-devices.response.200.result.networkSentBps`; integer, optional, nullable)
    - format: `int64`
  - `networkSsid` (`dex-fleet-status-devices.response.200.result.networkSsid`; string, optional, nullable)
  - `personEmail` (`dex-fleet-status-devices.response.200.result.personEmail`; string, optional) — User contact email address
  - `ramAvailableKb` (`dex-fleet-status-devices.response.200.result.ramAvailableKb`; integer, optional, nullable)
    - format: `int64`
  - `ramUsedPct` (`dex-fleet-status-devices.response.200.result.ramUsedPct`; number, optional, nullable)
    - format: `float`
  - `ramUsedPctByApp` (`dex-fleet-status-devices.response.200.result.ramUsedPctByApp`; array of object, optional, nullable)
    - `name` (`dex-fleet-status-devices.response.200.result.ramUsedPctByApp.name`; string, optional, nullable) — Application name.
    - `ram_used_pct` (`dex-fleet-status-devices.response.200.result.ramUsedPctByApp.ram_used_pct`; number, optional, nullable) — RAM usage percentage, on a scale of 0 to 100.
      - format: `float` · maximum: `100` · minimum: `0`
  - `registrationId` (`dex-fleet-status-devices.response.200.result.registrationId`; string, optional, nullable) — Device registration identifier (UUID v4). On multi-user devices, this uniquely identifies a user's registration on the device.
  - `rtt` (`dex-fleet-status-devices.response.200.result.rtt`; object, optional, nullable) — Round-trip time statistics for the WARP tunnel.
    - `minRttUs` (`dex-fleet-status-devices.response.200.result.rtt.minRttUs`; object, optional, nullable) — Minimum round-trip time in microseconds.
      - `downstream` (`dex-fleet-status-devices.response.200.result.rtt.minRttUs.downstream`; integer, optional, nullable)
      - `upstream` (`dex-fleet-status-devices.response.200.result.rtt.minRttUs.upstream`; integer, optional, nullable)
    - `rttUs` (`dex-fleet-status-devices.response.200.result.rtt.rttUs`; object, optional, nullable) — Round-trip time in microseconds.
      - `downstream` (`dex-fleet-status-devices.response.200.result.rtt.rttUs.downstream`; integer, optional, nullable)
      - `upstream` (`dex-fleet-status-devices.response.200.result.rtt.rttUs.upstream`; integer, optional, nullable)
    - `rttVarUs` (`dex-fleet-status-devices.response.200.result.rtt.rttVarUs`; object, optional, nullable) — Round-trip time variance in microseconds.
      - `downstream` (`dex-fleet-status-devices.response.200.result.rtt.rttVarUs.downstream`; integer, optional, nullable)
      - `upstream` (`dex-fleet-status-devices.response.200.result.rtt.rttVarUs.upstream`; integer, optional, nullable)
  - `switchLocked` (`dex-fleet-status-devices.response.200.result.switchLocked`; boolean, optional, nullable)
  - `tunnelStats` (`dex-fleet-status-devices.response.200.result.tunnelStats`; object, optional, nullable) — WARP tunnel packet and byte counters.
    - `bytesLost` (`dex-fleet-status-devices.response.200.result.tunnelStats.bytesLost`; object, optional, nullable) — Number of bytes lost, split by direction.
      - `downstream` (`dex-fleet-status-devices.response.200.result.tunnelStats.bytesLost.downstream`; integer, optional, nullable)
      - `upstream` (`dex-fleet-status-devices.response.200.result.tunnelStats.bytesLost.upstream`; integer, optional, nullable)
    - `bytesReceived` (`dex-fleet-status-devices.response.200.result.tunnelStats.bytesReceived`; object, optional, nullable) — Number of bytes received, split by direction.
      - `downstream` (`dex-fleet-status-devices.response.200.result.tunnelStats.bytesReceived.downstream`; integer, optional, nullable)
      - `upstream` (`dex-fleet-status-devices.response.200.result.tunnelStats.bytesReceived.upstream`; integer, optional, nullable)
    - `bytesRetransmitted` (`dex-fleet-status-devices.response.200.result.tunnelStats.bytesRetransmitted`; object, optional, nullable) — Number of bytes retransmitted, split by direction.
      - `downstream` (`dex-fleet-status-devices.response.200.result.tunnelStats.bytesRetransmitted.downstream`; integer, optional, nullable)
      - `upstream` (`dex-fleet-status-devices.response.200.result.tunnelStats.bytesRetransmitted.upstream`; integer, optional, nullable)
    - `bytesSent` (`dex-fleet-status-devices.response.200.result.tunnelStats.bytesSent`; object, optional, nullable) — Number of bytes sent, split by direction.
      - `downstream` (`dex-fleet-status-devices.response.200.result.tunnelStats.bytesSent.downstream`; integer, optional, nullable)
      - `upstream` (`dex-fleet-status-devices.response.200.result.tunnelStats.bytesSent.upstream`; integer, optional, nullable)
    - `packetsLost` (`dex-fleet-status-devices.response.200.result.tunnelStats.packetsLost`; object, optional, nullable) — Number of packets lost, split by direction.
      - `downstream` (`dex-fleet-status-devices.response.200.result.tunnelStats.packetsLost.downstream`; integer, optional, nullable)
      - `upstream` (`dex-fleet-status-devices.response.200.result.tunnelStats.packetsLost.upstream`; integer, optional, nullable)
    - `packetsReceived` (`dex-fleet-status-devices.response.200.result.tunnelStats.packetsReceived`; object, optional, nullable) — Number of packets received, split by direction.
      - `downstream` (`dex-fleet-status-devices.response.200.result.tunnelStats.packetsReceived.downstream`; integer, optional, nullable)
      - `upstream` (`dex-fleet-status-devices.response.200.result.tunnelStats.packetsReceived.upstream`; integer, optional, nullable)
    - `packetsRetransmitted` (`dex-fleet-status-devices.response.200.result.tunnelStats.packetsRetransmitted`; object, optional, nullable) — Number of packets retransmitted, split by direction.
      - `downstream` (`dex-fleet-status-devices.response.200.result.tunnelStats.packetsRetransmitted.downstream`; integer, optional, nullable)
      - `upstream` (`dex-fleet-status-devices.response.200.result.tunnelStats.packetsRetransmitted.upstream`; integer, optional, nullable)
    - `packetsSent` (`dex-fleet-status-devices.response.200.result.tunnelStats.packetsSent`; object, optional, nullable) — Number of packets sent, split by direction.
      - `downstream` (`dex-fleet-status-devices.response.200.result.tunnelStats.packetsSent.downstream`; integer, optional, nullable)
      - `upstream` (`dex-fleet-status-devices.response.200.result.tunnelStats.packetsSent.upstream`; integer, optional, nullable)
    - `statsWindowMs` (`dex-fleet-status-devices.response.200.result.tunnelStats.statsWindowMs`; integer, optional, nullable) — The measurement window duration in milliseconds.
  - `tunnelType` (`dex-fleet-status-devices.response.200.result.tunnelType`; string, optional, nullable)
  - `wifiStrengthDbm` (`dex-fleet-status-devices.response.200.result.wifiStrengthDbm`; integer, optional, nullable)
    - format: `int64`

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

- `errors` (`dex-fleet-status-devices.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dex-fleet-status-devices.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dex-fleet-status-devices.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dex-fleet-status-devices.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dex/devices/methods/list/index.md
