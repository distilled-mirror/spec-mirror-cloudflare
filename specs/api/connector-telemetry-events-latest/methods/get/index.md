---
title: "Get latest Events"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get latest Events

Path: API Reference › Connector Telemetry Events Latest

`GET /accounts/{account_id}/magic/connectors/{connector_id}/telemetry/events/latest`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/connectors/{connector_id}/telemetry/events/latest`

Gets latest Magic WAN Connector Telemetry Events

Accepted token permissions (at least one required): `Magic WAN Write`, `Magic WAN Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`mconn-connector-telemetry-events-latest-get.path.account_id`; string, required) — Account identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `connector_id` (`mconn-connector-telemetry-events-latest-get.path.connector_id`; string, required)

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/connectors/$CONNECTOR_ID/telemetry/events/latest \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const latests = await client.magicTransit.connectors.events.latest.list('connector_id', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(latests.count);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
latests = client.magic_transit.connectors.events.latest.list(
    connector_id="connector_id",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(latests.count)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/magic_transit"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  latests, err := client.MagicTransit.Connectors.Events.Latest.List(
    context.TODO(),
    "connector_id",
    magic_transit.ConnectorEventLatestListParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", latests.Count)
}

```

## Responses

### 200

OK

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
  "success": true,
  "result": {
    "count": 0,
    "items": [
      {
        "e": {
          "k": "Init"
        },
        "n": 0,
        "t": 0,
        "v": "string"
      }
    ]
  }
}
```

- `success` (`mconn-connector-telemetry-events-latest-get.response.200.success`; boolean, required)
- `result` (`mconn-connector-telemetry-events-latest-get.response.200.result`; object, required)
  - `count` (`mconn-connector-telemetry-events-latest-get.response.200.result.count`; number, required)
  - `items` (`mconn-connector-telemetry-events-latest-get.response.200.result.items`; array of object, required)
    - `e` (`mconn-connector-telemetry-events-latest-get.response.200.result.items.e`; object, required) — Event kind plus event-specific payload fields. Event kinds: - `Init`: Initialized process - `Leave`: Stopped process - `StartAttestation`: Started attestation - `FinishAttestationSuccess`: Finished attestation - `FinishAttestationFailure`: Failed attestation - `StartRotateCryptKey`: Started crypt key rotation - `FinishRotateCryptKeySuccess`: Finished crypt key rotation - `FinishRotateCryptKeyFailure`: Failed crypt key rotation - `StartRotatePki`: Started PKI rotation - `FinishRotatePkiSuccess`: Finished PKI rotation - `FinishRotatePkiFailure`: Failed PKI rotation - `StartUpgrade`: Started upgrade - `FinishUpgradeSuccess`: Finished upgrade - `FinishUpgradeFailure`: Failed upgrade - `BlessSlotSuccess`: Blessed boot entry slot - `BlessSlotPending`: Boot entry slot is not yet blessed - `BlessSlotFailure`: Failed to bless boot entry slot - `Reconcile`: Reconciled - `ConfigureCloudflaredTunnel`: Configured Cloudflared tunnel - `RekeyInstallBoth`: Installed initial inbound and outbound keys - `RekeyStart`: Installed new inbound key, kept old outbound - `RekeyRestart`: Restarted in-progress rekey with newer key material - `RekeyAdvance`: Confirmed traffic on new inbound key, swapped outbound to new - `RekeyComplete`: Deleted old keys - `RekeyReset`: Deleted all keys after receiving an unexpected key - `HaTransition`: Completed HA state transition - `HaError`: Received unexpected HA error - `HaInit`: Initialized HA subsystem - `HaLeave`: Stopped HA subsystem
      - `k` (`mconn-connector-telemetry-events-latest-get.response.200.result.items.e.k`; string, required) — Event kind
        - one of `"Init"`, `"Leave"`, `"StartAttestation"`, `"FinishAttestationSuccess"`, `"FinishAttestationFailure"`, `"StartRotateCryptKey"`, `"FinishRotateCryptKeySuccess"`, `"FinishRotateCryptKeyFailure"`, `"StartRotatePki"`, `"FinishRotatePkiSuccess"`, `"FinishRotatePkiFailure"`, `"StartUpgrade"`, `"FinishUpgradeSuccess"`, `"FinishUpgradeFailure"`, `"BlessSlotSuccess"`, `"BlessSlotPending"`, `"BlessSlotFailure"`, `"Reconcile"`, `"ConfigureCloudflaredTunnel"`, `"RekeyInstallBoth"`, `"RekeyStart"`, `"RekeyRestart"`, `"RekeyAdvance"`, `"RekeyComplete"`, `"RekeyReset"`, `"HaTransition"`, `"HaError"`, `"HaInit"`, `"HaLeave"`
    - `n` (`mconn-connector-telemetry-events-latest-get.response.200.result.items.n`; number, required) — Sequence number, used to order events with the same timestamp
    - `t` (`mconn-connector-telemetry-events-latest-get.response.200.result.items.t`; number, required) — Time the Event was recorded (seconds since the Unix epoch)
    - `v` (`mconn-connector-telemetry-events-latest-get.response.200.result.items.v`; string, optional) — Version
- `errors` (`mconn-connector-telemetry-events-latest-get.response.200.errors`; array of object, optional)
  - `code` (`mconn-connector-telemetry-events-latest-get.response.200.errors.code`; number, required)
  - `message` (`mconn-connector-telemetry-events-latest-get.response.200.errors.message`; string, required)
- `messages` (`mconn-connector-telemetry-events-latest-get.response.200.messages`; array of object, optional)
  - `code` (`mconn-connector-telemetry-events-latest-get.response.200.messages.code`; number, required)
  - `message` (`mconn-connector-telemetry-events-latest-get.response.200.messages.message`; string, required)

### 400

Bad Request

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
  "success": true
}
```

- `success` (`mconn-connector-telemetry-events-latest-get.response.400.success`; boolean, required)
- `errors` (`mconn-connector-telemetry-events-latest-get.response.400.errors`; array of object, optional)
  - `code` (`mconn-connector-telemetry-events-latest-get.response.400.errors.code`; number, required)
  - `message` (`mconn-connector-telemetry-events-latest-get.response.400.errors.message`; string, required)
- `messages` (`mconn-connector-telemetry-events-latest-get.response.400.messages`; array of object, optional)
  - `code` (`mconn-connector-telemetry-events-latest-get.response.400.messages.code`; number, required)
  - `message` (`mconn-connector-telemetry-events-latest-get.response.400.messages.message`; string, required)

### 401

Unauthorized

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
  "success": true
}
```

- `success` (`mconn-connector-telemetry-events-latest-get.response.401.success`; boolean, required)
- `errors` (`mconn-connector-telemetry-events-latest-get.response.401.errors`; array of object, optional)
  - `code` (`mconn-connector-telemetry-events-latest-get.response.401.errors.code`; number, required)
  - `message` (`mconn-connector-telemetry-events-latest-get.response.401.errors.message`; string, required)
- `messages` (`mconn-connector-telemetry-events-latest-get.response.401.messages`; array of object, optional)
  - `code` (`mconn-connector-telemetry-events-latest-get.response.401.messages.code`; number, required)
  - `message` (`mconn-connector-telemetry-events-latest-get.response.401.messages.message`; string, required)

### 403

Forbidden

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
  "success": true
}
```

- `success` (`mconn-connector-telemetry-events-latest-get.response.403.success`; boolean, required)
- `errors` (`mconn-connector-telemetry-events-latest-get.response.403.errors`; array of object, optional)
  - `code` (`mconn-connector-telemetry-events-latest-get.response.403.errors.code`; number, required)
  - `message` (`mconn-connector-telemetry-events-latest-get.response.403.errors.message`; string, required)
- `messages` (`mconn-connector-telemetry-events-latest-get.response.403.messages`; array of object, optional)
  - `code` (`mconn-connector-telemetry-events-latest-get.response.403.messages.code`; number, required)
  - `message` (`mconn-connector-telemetry-events-latest-get.response.403.messages.message`; string, required)

### 404

Not Found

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
  "success": true
}
```

- `success` (`mconn-connector-telemetry-events-latest-get.response.404.success`; boolean, required)
- `errors` (`mconn-connector-telemetry-events-latest-get.response.404.errors`; array of object, optional)
  - `code` (`mconn-connector-telemetry-events-latest-get.response.404.errors.code`; number, required)
  - `message` (`mconn-connector-telemetry-events-latest-get.response.404.errors.message`; string, required)
- `messages` (`mconn-connector-telemetry-events-latest-get.response.404.messages`; array of object, optional)
  - `code` (`mconn-connector-telemetry-events-latest-get.response.404.messages.code`; number, required)
  - `message` (`mconn-connector-telemetry-events-latest-get.response.404.messages.message`; string, required)

### 429

Too Many Requests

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
  "success": true
}
```

- `success` (`mconn-connector-telemetry-events-latest-get.response.429.success`; boolean, required)
- `errors` (`mconn-connector-telemetry-events-latest-get.response.429.errors`; array of object, optional)
  - `code` (`mconn-connector-telemetry-events-latest-get.response.429.errors.code`; number, required)
  - `message` (`mconn-connector-telemetry-events-latest-get.response.429.errors.message`; string, required)
- `messages` (`mconn-connector-telemetry-events-latest-get.response.429.messages`; array of object, optional)
  - `code` (`mconn-connector-telemetry-events-latest-get.response.429.messages.code`; number, required)
  - `message` (`mconn-connector-telemetry-events-latest-get.response.429.messages.message`; string, required)

### 500

Internal Server Error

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
  "success": true
}
```

- `success` (`mconn-connector-telemetry-events-latest-get.response.500.success`; boolean, required)
- `errors` (`mconn-connector-telemetry-events-latest-get.response.500.errors`; array of object, optional)
  - `code` (`mconn-connector-telemetry-events-latest-get.response.500.errors.code`; number, required)
  - `message` (`mconn-connector-telemetry-events-latest-get.response.500.errors.message`; string, required)
- `messages` (`mconn-connector-telemetry-events-latest-get.response.500.messages`; array of object, optional)
  - `code` (`mconn-connector-telemetry-events-latest-get.response.500.messages.code`; number, required)
  - `message` (`mconn-connector-telemetry-events-latest-get.response.500.messages.message`; string, required)


Source: https://docs.cf-api-docs.workers.dev/api/connector-telemetry-events-latest/methods/get/index.md
