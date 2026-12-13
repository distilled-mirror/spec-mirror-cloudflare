---
title: "Get the latest status of a device."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get the latest status of a device.

Path: API Reference › Zero Trust › DEX › Devices

`GET /accounts/{account_id}/dex/devices/{device_id}/fleet-status/live`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dex/devices/{device_id}/fleet-status/live`

Get the latest status of a device given device_id from the device_state table.

Accepted token permissions (at least one required): `Cloudflare DEX Write`, `Cloudflare DEX Read`, `Zero Trust Report`, `Zero Trust Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`devices-live-status.path.account_id`; string, required) — Unique Cloudflare account ID.
  - maxLength: `32` · example: `"01a7362d577a6c3019a474fd6f485823"`
- `device_id` (`devices-live-status.path.device_id`; string, required) — Device-specific ID, given as UUID.
  - example: `"cb49c27f-7f97-49c5-b6f3-f7c01ead0fd7"`

## Query parameters

- `since_minutes` (`devices-live-status.query.since_minutes`; number, required) — Number of minutes before current time.
  - maximum: `60` · minimum: `1` · default: `10` · example: `10`
- `time_now` (`devices-live-status.query.time_now`; string, optional, deprecated) — Current time in ISO format.
  - example: `"2023-10-11T00:00:00Z"`
- `colo` (`devices-live-status.query.colo`; string, optional) — List of data centers to filter results.
  - example: `"SJC"`

## Code samples

### cf CLI

```cf
cf zero-trust dex devices get <device-id> \
    --since-minutes <since-minutes>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dex/devices/$DEVICE_ID/fleet-status/live \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "since_minutes=$SINCE_MINUTES"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const fleetStatus = await client.zeroTrust.devices.fleetStatus.get(
  'cb49c27f-7f97-49c5-b6f3-f7c01ead0fd7',
  { account_id: '01a7362d577a6c3019a474fd6f485823', since_minutes: 10 },
);

console.log(fleetStatus.networkSsid);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
fleet_status = client.zero_trust.devices.fleet_status.get(
    device_id="cb49c27f-7f97-49c5-b6f3-f7c01ead0fd7",
    account_id="01a7362d577a6c3019a474fd6f485823",
    since_minutes=10,
)
print(fleet_status.network_ssid)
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
  fleetStatus, err := client.ZeroTrust.Devices.FleetStatus.Get(
    context.TODO(),
    "cb49c27f-7f97-49c5-b6f3-f7c01ead0fd7",
    zero_trust.DeviceFleetStatusGetParams{
      AccountID: cloudflare.F("01a7362d577a6c3019a474fd6f485823"),
      SinceMinutes: cloudflare.F(10.000000),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", fleetStatus.NetworkSsid)
}

```

## Responses

### 200

Get the latest status of a device.

#### Example

```json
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
```

- `colo` (`devices-live-status.response.200.colo`; string, required) — Cloudflare colo airport code.
  - example: `"SJC"`
- `deviceId` (`devices-live-status.response.200.deviceId`; string, required) — Device identifier (UUID v4)
- `mode` (`devices-live-status.response.200.mode`; string, required) — The mode under which the WARP client is run.
  - example: `"proxy"`
- `platform` (`devices-live-status.response.200.platform`; string, required) — Operating system.
  - example: `"windows"`
- `status` (`devices-live-status.response.200.status`; string, required) — Network status.
  - example: `"connected"`
- `timestamp` (`devices-live-status.response.200.timestamp`; string, required)
  - example: `"2023-10-11 00:00:00+00"`
- `version` (`devices-live-status.response.200.version`; string, required) — WARP client version.
  - example: `"1.0.0"`
- `alwaysOn` (`devices-live-status.response.200.alwaysOn`; boolean, optional, nullable)
- `batteryCharging` (`devices-live-status.response.200.batteryCharging`; boolean, optional, nullable)
- `batteryCycles` (`devices-live-status.response.200.batteryCycles`; integer, optional, nullable)
  - format: `int64`
- `batteryPct` (`devices-live-status.response.200.batteryPct`; number, optional, nullable)
  - format: `float`
- `connectionType` (`devices-live-status.response.200.connectionType`; string, optional, nullable)
- `cpuPct` (`devices-live-status.response.200.cpuPct`; number, optional, nullable)
  - format: `float`
- `cpuPctByApp` (`devices-live-status.response.200.cpuPctByApp`; array of object, optional, nullable)
  - `cpu_pct` (`devices-live-status.response.200.cpuPctByApp.cpu_pct`; number, optional, nullable) — CPU usage percentage, on a scale of 0 to 100.
    - format: `float` · maximum: `100` · minimum: `0`
  - `name` (`devices-live-status.response.200.cpuPctByApp.name`; string, optional, nullable) — Application name.
- `deviceIpv4` (`devices-live-status.response.200.deviceIpv4`; object, optional, nullable)
  - `address` (`devices-live-status.response.200.deviceIpv4.address`; string, optional, nullable)
  - `asn` (`devices-live-status.response.200.deviceIpv4.asn`; integer, optional, nullable)
  - `aso` (`devices-live-status.response.200.deviceIpv4.aso`; string, optional, nullable)
  - `location` (`devices-live-status.response.200.deviceIpv4.location`; object, optional)
    - `city` (`devices-live-status.response.200.deviceIpv4.location.city`; string, optional, nullable)
    - `country_iso` (`devices-live-status.response.200.deviceIpv4.location.country_iso`; string, optional, nullable)
    - `state_iso` (`devices-live-status.response.200.deviceIpv4.location.state_iso`; string, optional, nullable)
    - `zip` (`devices-live-status.response.200.deviceIpv4.location.zip`; string, optional, nullable)
  - `name` (`devices-live-status.response.200.deviceIpv4.name`; string, optional, nullable)
  - `netmask` (`devices-live-status.response.200.deviceIpv4.netmask`; string, optional, nullable)
  - `version` (`devices-live-status.response.200.deviceIpv4.version`; integer, optional) — IP version (`1` for IPv4, `2` for IPv6, `0` if unknown).
    - example: `1`
- `deviceIpv6` (`devices-live-status.response.200.deviceIpv6`; object, optional, nullable)
  - `address` (`devices-live-status.response.200.deviceIpv6.address`; string, optional, nullable)
  - `asn` (`devices-live-status.response.200.deviceIpv6.asn`; integer, optional, nullable)
  - `aso` (`devices-live-status.response.200.deviceIpv6.aso`; string, optional, nullable)
  - `location` (`devices-live-status.response.200.deviceIpv6.location`; object, optional)
    - `city` (`devices-live-status.response.200.deviceIpv6.location.city`; string, optional, nullable)
    - `country_iso` (`devices-live-status.response.200.deviceIpv6.location.country_iso`; string, optional, nullable)
    - `state_iso` (`devices-live-status.response.200.deviceIpv6.location.state_iso`; string, optional, nullable)
    - `zip` (`devices-live-status.response.200.deviceIpv6.location.zip`; string, optional, nullable)
  - `name` (`devices-live-status.response.200.deviceIpv6.name`; string, optional, nullable)
  - `netmask` (`devices-live-status.response.200.deviceIpv6.netmask`; string, optional, nullable)
  - `version` (`devices-live-status.response.200.deviceIpv6.version`; integer, optional) — IP version (`1` for IPv4, `2` for IPv6, `0` if unknown).
    - example: `1`
- `deviceName` (`devices-live-status.response.200.deviceName`; string, optional) — Device identifier (human readable).
- `deviceRegistration` (`devices-live-status.response.200.deviceRegistration`; string, optional, nullable, deprecated) — Deprecated: use registrationId. Device registration identifier (UUID).
- `diskReadBps` (`devices-live-status.response.200.diskReadBps`; integer, optional, nullable)
  - format: `int64`
- `diskUsagePct` (`devices-live-status.response.200.diskUsagePct`; number, optional, nullable)
  - format: `float`
- `diskWriteBps` (`devices-live-status.response.200.diskWriteBps`; integer, optional, nullable)
  - format: `int64`
- `dohSubdomain` (`devices-live-status.response.200.dohSubdomain`; string, optional, nullable)
- `estimatedLossPct` (`devices-live-status.response.200.estimatedLossPct`; number, optional, nullable)
  - format: `float`
- `firewallEnabled` (`devices-live-status.response.200.firewallEnabled`; boolean, optional, nullable)
- `gatewayIpv4` (`devices-live-status.response.200.gatewayIpv4`; object, optional, nullable)
  - `address` (`devices-live-status.response.200.gatewayIpv4.address`; string, optional, nullable)
  - `asn` (`devices-live-status.response.200.gatewayIpv4.asn`; integer, optional, nullable)
  - `aso` (`devices-live-status.response.200.gatewayIpv4.aso`; string, optional, nullable)
  - `location` (`devices-live-status.response.200.gatewayIpv4.location`; object, optional)
    - `city` (`devices-live-status.response.200.gatewayIpv4.location.city`; string, optional, nullable)
    - `country_iso` (`devices-live-status.response.200.gatewayIpv4.location.country_iso`; string, optional, nullable)
    - `state_iso` (`devices-live-status.response.200.gatewayIpv4.location.state_iso`; string, optional, nullable)
    - `zip` (`devices-live-status.response.200.gatewayIpv4.location.zip`; string, optional, nullable)
  - `name` (`devices-live-status.response.200.gatewayIpv4.name`; string, optional, nullable)
  - `netmask` (`devices-live-status.response.200.gatewayIpv4.netmask`; string, optional, nullable)
  - `version` (`devices-live-status.response.200.gatewayIpv4.version`; integer, optional) — IP version (`1` for IPv4, `2` for IPv6, `0` if unknown).
    - example: `1`
- `gatewayIpv6` (`devices-live-status.response.200.gatewayIpv6`; object, optional, nullable)
  - `address` (`devices-live-status.response.200.gatewayIpv6.address`; string, optional, nullable)
  - `asn` (`devices-live-status.response.200.gatewayIpv6.asn`; integer, optional, nullable)
  - `aso` (`devices-live-status.response.200.gatewayIpv6.aso`; string, optional, nullable)
  - `location` (`devices-live-status.response.200.gatewayIpv6.location`; object, optional)
    - `city` (`devices-live-status.response.200.gatewayIpv6.location.city`; string, optional, nullable)
    - `country_iso` (`devices-live-status.response.200.gatewayIpv6.location.country_iso`; string, optional, nullable)
    - `state_iso` (`devices-live-status.response.200.gatewayIpv6.location.state_iso`; string, optional, nullable)
    - `zip` (`devices-live-status.response.200.gatewayIpv6.location.zip`; string, optional, nullable)
  - `name` (`devices-live-status.response.200.gatewayIpv6.name`; string, optional, nullable)
  - `netmask` (`devices-live-status.response.200.gatewayIpv6.netmask`; string, optional, nullable)
  - `version` (`devices-live-status.response.200.gatewayIpv6.version`; integer, optional) — IP version (`1` for IPv4, `2` for IPv6, `0` if unknown).
    - example: `1`
- `handshakeLatencyMs` (`devices-live-status.response.200.handshakeLatencyMs`; number, optional, nullable)
  - format: `int64`
- `ispIpv4` (`devices-live-status.response.200.ispIpv4`; object, optional, nullable)
  - `address` (`devices-live-status.response.200.ispIpv4.address`; string, optional, nullable)
  - `asn` (`devices-live-status.response.200.ispIpv4.asn`; integer, optional, nullable)
  - `aso` (`devices-live-status.response.200.ispIpv4.aso`; string, optional, nullable)
  - `location` (`devices-live-status.response.200.ispIpv4.location`; object, optional)
    - `city` (`devices-live-status.response.200.ispIpv4.location.city`; string, optional, nullable)
    - `country_iso` (`devices-live-status.response.200.ispIpv4.location.country_iso`; string, optional, nullable)
    - `state_iso` (`devices-live-status.response.200.ispIpv4.location.state_iso`; string, optional, nullable)
    - `zip` (`devices-live-status.response.200.ispIpv4.location.zip`; string, optional, nullable)
  - `name` (`devices-live-status.response.200.ispIpv4.name`; string, optional, nullable)
  - `netmask` (`devices-live-status.response.200.ispIpv4.netmask`; string, optional, nullable)
  - `version` (`devices-live-status.response.200.ispIpv4.version`; integer, optional) — IP version (`1` for IPv4, `2` for IPv6, `0` if unknown).
    - example: `1`
- `ispIpv6` (`devices-live-status.response.200.ispIpv6`; object, optional, nullable)
  - `address` (`devices-live-status.response.200.ispIpv6.address`; string, optional, nullable)
  - `asn` (`devices-live-status.response.200.ispIpv6.asn`; integer, optional, nullable)
  - `aso` (`devices-live-status.response.200.ispIpv6.aso`; string, optional, nullable)
  - `location` (`devices-live-status.response.200.ispIpv6.location`; object, optional)
    - `city` (`devices-live-status.response.200.ispIpv6.location.city`; string, optional, nullable)
    - `country_iso` (`devices-live-status.response.200.ispIpv6.location.country_iso`; string, optional, nullable)
    - `state_iso` (`devices-live-status.response.200.ispIpv6.location.state_iso`; string, optional, nullable)
    - `zip` (`devices-live-status.response.200.ispIpv6.location.zip`; string, optional, nullable)
  - `name` (`devices-live-status.response.200.ispIpv6.name`; string, optional, nullable)
  - `netmask` (`devices-live-status.response.200.ispIpv6.netmask`; string, optional, nullable)
  - `version` (`devices-live-status.response.200.ispIpv6.version`; integer, optional) — IP version (`1` for IPv4, `2` for IPv6, `0` if unknown).
    - example: `1`
- `metal` (`devices-live-status.response.200.metal`; string, optional, nullable)
- `networkRcvdBps` (`devices-live-status.response.200.networkRcvdBps`; integer, optional, nullable)
  - format: `int64`
- `networkSentBps` (`devices-live-status.response.200.networkSentBps`; integer, optional, nullable)
  - format: `int64`
- `networkSsid` (`devices-live-status.response.200.networkSsid`; string, optional, nullable)
- `personEmail` (`devices-live-status.response.200.personEmail`; string, optional) — User contact email address
- `ramAvailableKb` (`devices-live-status.response.200.ramAvailableKb`; integer, optional, nullable)
  - format: `int64`
- `ramUsedPct` (`devices-live-status.response.200.ramUsedPct`; number, optional, nullable)
  - format: `float`
- `ramUsedPctByApp` (`devices-live-status.response.200.ramUsedPctByApp`; array of object, optional, nullable)
  - `name` (`devices-live-status.response.200.ramUsedPctByApp.name`; string, optional, nullable) — Application name.
  - `ram_used_pct` (`devices-live-status.response.200.ramUsedPctByApp.ram_used_pct`; number, optional, nullable) — RAM usage percentage, on a scale of 0 to 100.
    - format: `float` · maximum: `100` · minimum: `0`
- `registrationId` (`devices-live-status.response.200.registrationId`; string, optional, nullable) — Device registration identifier (UUID v4). On multi-user devices, this uniquely identifies a user's registration on the device.
- `rtt` (`devices-live-status.response.200.rtt`; object, optional, nullable) — Round-trip time statistics for the WARP tunnel.
  - `minRttUs` (`devices-live-status.response.200.rtt.minRttUs`; object, optional, nullable) — Minimum round-trip time in microseconds.
    - `downstream` (`devices-live-status.response.200.rtt.minRttUs.downstream`; integer, optional, nullable)
    - `upstream` (`devices-live-status.response.200.rtt.minRttUs.upstream`; integer, optional, nullable)
  - `rttUs` (`devices-live-status.response.200.rtt.rttUs`; object, optional, nullable) — Round-trip time in microseconds.
    - `downstream` (`devices-live-status.response.200.rtt.rttUs.downstream`; integer, optional, nullable)
    - `upstream` (`devices-live-status.response.200.rtt.rttUs.upstream`; integer, optional, nullable)
  - `rttVarUs` (`devices-live-status.response.200.rtt.rttVarUs`; object, optional, nullable) — Round-trip time variance in microseconds.
    - `downstream` (`devices-live-status.response.200.rtt.rttVarUs.downstream`; integer, optional, nullable)
    - `upstream` (`devices-live-status.response.200.rtt.rttVarUs.upstream`; integer, optional, nullable)
- `switchLocked` (`devices-live-status.response.200.switchLocked`; boolean, optional, nullable)
- `tunnelStats` (`devices-live-status.response.200.tunnelStats`; object, optional, nullable) — WARP tunnel packet and byte counters.
  - `bytesLost` (`devices-live-status.response.200.tunnelStats.bytesLost`; object, optional, nullable) — Number of bytes lost, split by direction.
    - `downstream` (`devices-live-status.response.200.tunnelStats.bytesLost.downstream`; integer, optional, nullable)
    - `upstream` (`devices-live-status.response.200.tunnelStats.bytesLost.upstream`; integer, optional, nullable)
  - `bytesReceived` (`devices-live-status.response.200.tunnelStats.bytesReceived`; object, optional, nullable) — Number of bytes received, split by direction.
    - `downstream` (`devices-live-status.response.200.tunnelStats.bytesReceived.downstream`; integer, optional, nullable)
    - `upstream` (`devices-live-status.response.200.tunnelStats.bytesReceived.upstream`; integer, optional, nullable)
  - `bytesRetransmitted` (`devices-live-status.response.200.tunnelStats.bytesRetransmitted`; object, optional, nullable) — Number of bytes retransmitted, split by direction.
    - `downstream` (`devices-live-status.response.200.tunnelStats.bytesRetransmitted.downstream`; integer, optional, nullable)
    - `upstream` (`devices-live-status.response.200.tunnelStats.bytesRetransmitted.upstream`; integer, optional, nullable)
  - `bytesSent` (`devices-live-status.response.200.tunnelStats.bytesSent`; object, optional, nullable) — Number of bytes sent, split by direction.
    - `downstream` (`devices-live-status.response.200.tunnelStats.bytesSent.downstream`; integer, optional, nullable)
    - `upstream` (`devices-live-status.response.200.tunnelStats.bytesSent.upstream`; integer, optional, nullable)
  - `packetsLost` (`devices-live-status.response.200.tunnelStats.packetsLost`; object, optional, nullable) — Number of packets lost, split by direction.
    - `downstream` (`devices-live-status.response.200.tunnelStats.packetsLost.downstream`; integer, optional, nullable)
    - `upstream` (`devices-live-status.response.200.tunnelStats.packetsLost.upstream`; integer, optional, nullable)
  - `packetsReceived` (`devices-live-status.response.200.tunnelStats.packetsReceived`; object, optional, nullable) — Number of packets received, split by direction.
    - `downstream` (`devices-live-status.response.200.tunnelStats.packetsReceived.downstream`; integer, optional, nullable)
    - `upstream` (`devices-live-status.response.200.tunnelStats.packetsReceived.upstream`; integer, optional, nullable)
  - `packetsRetransmitted` (`devices-live-status.response.200.tunnelStats.packetsRetransmitted`; object, optional, nullable) — Number of packets retransmitted, split by direction.
    - `downstream` (`devices-live-status.response.200.tunnelStats.packetsRetransmitted.downstream`; integer, optional, nullable)
    - `upstream` (`devices-live-status.response.200.tunnelStats.packetsRetransmitted.upstream`; integer, optional, nullable)
  - `packetsSent` (`devices-live-status.response.200.tunnelStats.packetsSent`; object, optional, nullable) — Number of packets sent, split by direction.
    - `downstream` (`devices-live-status.response.200.tunnelStats.packetsSent.downstream`; integer, optional, nullable)
    - `upstream` (`devices-live-status.response.200.tunnelStats.packetsSent.upstream`; integer, optional, nullable)
  - `statsWindowMs` (`devices-live-status.response.200.tunnelStats.statsWindowMs`; integer, optional, nullable) — The measurement window duration in milliseconds.
- `tunnelType` (`devices-live-status.response.200.tunnelType`; string, optional, nullable)
- `wifiStrengthDbm` (`devices-live-status.response.200.wifiStrengthDbm`; integer, optional, nullable)
  - format: `int64`

### 4XX

Get the latest status of a device failure.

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

- `errors` (`devices-live-status.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`devices-live-status.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`devices-live-status.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`devices-live-status.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dex/devices/methods/get/index.md
