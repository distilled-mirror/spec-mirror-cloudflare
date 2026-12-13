---
title: "Get details and aggregate metrics for a traceroute test"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get details and aggregate metrics for a traceroute test

Path: API Reference › Zero Trust › DEX › Test Results › Traceroute

`GET /accounts/{account_id}/dex/traceroute-tests/{test_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dex/traceroute-tests/{test_id}`

Get test details and aggregate performance metrics for a traceroute test for a given time period between 1 hour and 7 days.

Accepted token permissions (at least one required): `Cloudflare DEX Write`, `Cloudflare DEX Read`, `Zero Trust Report`, `Zero Trust Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`dex-endpoints-traceroute-test-details.path.account_id`; string, required) — Unique Cloudflare account ID.
  - maxLength: `32` · example: `"01a7362d577a6c3019a474fd6f485823"`
- `test_id` (`dex-endpoints-traceroute-test-details.path.test_id`; string, required) — Unique identifier for a specific test.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Query parameters

- `from` (`dex-endpoints-traceroute-test-details.query.from`; string, required) — Start time for aggregate metrics in ISO ms.
  - example: `1689520412000`
- `to` (`dex-endpoints-traceroute-test-details.query.to`; string, required) — End time for aggregate metrics in ISO ms.
  - example: `1689606812000`
- `interval` (`dex-endpoints-traceroute-test-details.query.interval`; string, required) — Time interval for aggregate time slots.
  - one of `"minute"`, `"hour"`
- `deviceId` (`dex-endpoints-traceroute-test-details.query.deviceId`; array of string, optional) — Optionally filter result stats to a specific device(s). Cannot be used in combination with colo param.
- `colo` (`dex-endpoints-traceroute-test-details.query.colo`; string, optional) — Optionally filter result stats to a Cloudflare colo. Cannot be used in combination with deviceId param.

## Code samples

### cf CLI

```cf
cf zero-trust dex test-results traceroute get <test-id> \
    --from <from> \
    --to <to> \
    --interval <interval>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dex/traceroute-tests/$TEST_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "from=$FROM" \
    --url-query "to=$TO" \
    --url-query "interval=$INTERVAL"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const traceroute = await client.zeroTrust.dex.tracerouteTests.get(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  {
    account_id: '01a7362d577a6c3019a474fd6f485823',
    from: '1689520412000',
    interval: 'minute',
    to: '1689606812000',
  },
);

console.log(traceroute.host);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
traceroute = client.zero_trust.dex.traceroute_tests.get(
    test_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="01a7362d577a6c3019a474fd6f485823",
    from_="1689520412000",
    interval="minute",
    to="1689606812000",
)
print(traceroute.host)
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
  traceroute, err := client.ZeroTrust.DEX.TracerouteTests.Get(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.DEXTracerouteTestGetParams{
      AccountID: cloudflare.F("01a7362d577a6c3019a474fd6f485823"),
      From: cloudflare.F("1689520412000"),
      Interval: cloudflare.F(zero_trust.DEXTracerouteTestGetParamsIntervalMinute),
      To: cloudflare.F("1689606812000"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", traceroute.Host)
}

```

## Responses

### 200

DEX traceroute test details response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "host": "1.1.1.1",
    "interval": "0h5m0s",
    "kind": "traceroute",
    "name": "Atlassian Sign In Page",
    "target_policies": [
      {
        "default": true,
        "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
        "name": "string"
      }
    ],
    "targeted": true,
    "tracerouteStats": {
      "availabilityPct": {
        "avg": 0.1,
        "max": 0.1,
        "min": 0.1,
        "slots": [
          {
            "timestamp": "2023-07-16 15:00:00+00",
            "value": 0.1
          }
        ]
      },
      "hopsCount": {
        "avg": 0,
        "max": 0,
        "min": 0,
        "slots": [
          {
            "timestamp": "2023-07-16 15:00:00+00",
            "value": 0
          }
        ]
      },
      "packetLossPct": {
        "avg": 0.1,
        "max": 0.1,
        "min": 0.1,
        "slots": [
          {
            "timestamp": "2023-07-16 15:00:00+00",
            "value": 0.1
          }
        ]
      },
      "roundTripTimeMs": {
        "avg": 0,
        "max": 0,
        "min": 0,
        "slots": [
          {
            "timestamp": "2023-07-16 15:00:00+00",
            "value": 0
          }
        ]
      },
      "uniqueDevicesTotal": 57
    },
    "tracerouteStatsByColo": [
      {
        "availabilityPct": {
          "avg": 0.1,
          "max": 0.1,
          "min": 0.1,
          "slots": [
            {
              "timestamp": "2023-07-16 15:00:00+00",
              "value": 0.1
            }
          ]
        },
        "colo": "DFW",
        "hopsCount": {
          "avg": 0,
          "max": 0,
          "min": 0,
          "slots": [
            {
              "timestamp": "2023-07-16 15:00:00+00",
              "value": 0
            }
          ]
        },
        "packetLossPct": {
          "avg": 0.1,
          "max": 0.1,
          "min": 0.1,
          "slots": [
            {
              "timestamp": "2023-07-16 15:00:00+00",
              "value": 0.1
            }
          ]
        },
        "roundTripTimeMs": {
          "avg": 0,
          "max": 0,
          "min": 0,
          "slots": [
            {
              "timestamp": "2023-07-16 15:00:00+00",
              "value": 0
            }
          ]
        },
        "uniqueDevicesTotal": 57
      }
    ]
  }
}
```

- `errors` (`dex-endpoints-traceroute-test-details.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dex-endpoints-traceroute-test-details.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dex-endpoints-traceroute-test-details.response.200.errors.message`; string, required)
  - `documentation_url` (`dex-endpoints-traceroute-test-details.response.200.errors.documentation_url`; string, optional)
  - `source` (`dex-endpoints-traceroute-test-details.response.200.errors.source`; object, optional)
    - `pointer` (`dex-endpoints-traceroute-test-details.response.200.errors.source.pointer`; string, optional)
- `messages` (`dex-endpoints-traceroute-test-details.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dex-endpoints-traceroute-test-details.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dex-endpoints-traceroute-test-details.response.200.messages.message`; string, required)
  - `documentation_url` (`dex-endpoints-traceroute-test-details.response.200.messages.documentation_url`; string, optional)
  - `source` (`dex-endpoints-traceroute-test-details.response.200.messages.source`; object, optional)
    - `pointer` (`dex-endpoints-traceroute-test-details.response.200.messages.source.pointer`; string, optional)
- `success` (`dex-endpoints-traceroute-test-details.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dex-endpoints-traceroute-test-details.response.200.result`; object, optional)
  - `host` (`dex-endpoints-traceroute-test-details.response.200.result.host`; string, required) — The host of the Traceroute synthetic application test.
    - example: `"1.1.1.1"`
  - `interval` (`dex-endpoints-traceroute-test-details.response.200.result.interval`; string, required) — The interval at which the Traceroute synthetic application test is set to run.
    - example: `"0h5m0s"`
  - `kind` (`dex-endpoints-traceroute-test-details.response.200.result.kind`; string, required)
    - one of `"traceroute"`
  - `name` (`dex-endpoints-traceroute-test-details.response.200.result.name`; string, required) — The name of the Traceroute synthetic application test.
    - example: `"Atlassian Sign In Page"`
  - `target_policies` (`dex-endpoints-traceroute-test-details.response.200.result.target_policies`; array of object, optional, nullable)
    - `default` (`dex-endpoints-traceroute-test-details.response.200.result.target_policies.default`; boolean, required) — Whether the policy is the default for the account.
    - `id` (`dex-endpoints-traceroute-test-details.response.200.result.target_policies.id`; string, required) — API Resource UUID tag.
      - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `name` (`dex-endpoints-traceroute-test-details.response.200.result.target_policies.name`; string, required)
  - `targeted` (`dex-endpoints-traceroute-test-details.response.200.result.targeted`; boolean, optional)
  - `tracerouteStats` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStats`; object, optional, nullable)
    - `availabilityPct` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStats.availabilityPct`; object, required)
      - `slots` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStats.availabilityPct.slots`; array of object, required)
        - `timestamp` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStats.availabilityPct.slots.timestamp`; string, required)
          - example: `"2023-07-16 15:00:00+00"`
        - `value` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStats.availabilityPct.slots.value`; number, required)
          - format: `float`
      - `avg` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStats.availabilityPct.avg`; number, optional, nullable) — average observed in the time period.
        - format: `float`
      - `max` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStats.availabilityPct.max`; number, optional, nullable) — highest observed in the time period.
        - format: `float`
      - `min` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStats.availabilityPct.min`; number, optional, nullable) — lowest observed in the time period.
        - format: `float`
    - `hopsCount` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStats.hopsCount`; object, required)
      - `slots` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStats.hopsCount.slots`; array of object, required)
        - `timestamp` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStats.hopsCount.slots.timestamp`; string, required)
          - example: `"2023-07-16 15:00:00+00"`
        - `value` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStats.hopsCount.slots.value`; integer, required)
      - `avg` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStats.hopsCount.avg`; integer, optional, nullable) — average observed in the time period.
      - `max` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStats.hopsCount.max`; integer, optional, nullable) — highest observed in the time period.
      - `min` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStats.hopsCount.min`; integer, optional, nullable) — lowest observed in the time period.
    - `packetLossPct` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStats.packetLossPct`; object, required)
      - `slots` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStats.packetLossPct.slots`; array of object, required)
        - `timestamp` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStats.packetLossPct.slots.timestamp`; string, required)
          - example: `"2023-07-16 15:00:00+00"`
        - `value` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStats.packetLossPct.slots.value`; number, required)
          - format: `float`
      - `avg` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStats.packetLossPct.avg`; number, optional, nullable) — average observed in the time period.
        - format: `float`
      - `max` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStats.packetLossPct.max`; number, optional, nullable) — highest observed in the time period.
        - format: `float`
      - `min` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStats.packetLossPct.min`; number, optional, nullable) — lowest observed in the time period.
        - format: `float`
    - `roundTripTimeMs` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStats.roundTripTimeMs`; object, required)
      - `slots` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStats.roundTripTimeMs.slots`; array of object, required)
        - `timestamp` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStats.roundTripTimeMs.slots.timestamp`; string, required)
          - example: `"2023-07-16 15:00:00+00"`
        - `value` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStats.roundTripTimeMs.slots.value`; integer, required)
      - `avg` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStats.roundTripTimeMs.avg`; integer, optional, nullable) — average observed in the time period.
      - `max` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStats.roundTripTimeMs.max`; integer, optional, nullable) — highest observed in the time period.
      - `min` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStats.roundTripTimeMs.min`; integer, optional, nullable) — lowest observed in the time period.
    - `uniqueDevicesTotal` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStats.uniqueDevicesTotal`; integer, required) — Count of unique devices that have run this test in the given time period.
      - example: `57`
  - `tracerouteStatsByColo` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStatsByColo`; array of object, optional)
    - `availabilityPct` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStatsByColo.availabilityPct`; object, required)
      - `slots` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStatsByColo.availabilityPct.slots`; array of object, required)
        - `timestamp` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStatsByColo.availabilityPct.slots.timestamp`; string, required)
          - example: `"2023-07-16 15:00:00+00"`
        - `value` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStatsByColo.availabilityPct.slots.value`; number, required)
          - format: `float`
      - `avg` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStatsByColo.availabilityPct.avg`; number, optional, nullable) — average observed in the time period.
        - format: `float`
      - `max` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStatsByColo.availabilityPct.max`; number, optional, nullable) — highest observed in the time period.
        - format: `float`
      - `min` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStatsByColo.availabilityPct.min`; number, optional, nullable) — lowest observed in the time period.
        - format: `float`
    - `colo` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStatsByColo.colo`; string, required)
      - example: `"DFW"`
    - `hopsCount` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStatsByColo.hopsCount`; object, required)
      - `slots` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStatsByColo.hopsCount.slots`; array of object, required)
        - `timestamp` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStatsByColo.hopsCount.slots.timestamp`; string, required)
          - example: `"2023-07-16 15:00:00+00"`
        - `value` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStatsByColo.hopsCount.slots.value`; integer, required)
      - `avg` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStatsByColo.hopsCount.avg`; integer, optional, nullable) — average observed in the time period.
      - `max` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStatsByColo.hopsCount.max`; integer, optional, nullable) — highest observed in the time period.
      - `min` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStatsByColo.hopsCount.min`; integer, optional, nullable) — lowest observed in the time period.
    - `packetLossPct` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStatsByColo.packetLossPct`; object, required)
      - `slots` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStatsByColo.packetLossPct.slots`; array of object, required)
        - `timestamp` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStatsByColo.packetLossPct.slots.timestamp`; string, required)
          - example: `"2023-07-16 15:00:00+00"`
        - `value` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStatsByColo.packetLossPct.slots.value`; number, required)
          - format: `float`
      - `avg` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStatsByColo.packetLossPct.avg`; number, optional, nullable) — average observed in the time period.
        - format: `float`
      - `max` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStatsByColo.packetLossPct.max`; number, optional, nullable) — highest observed in the time period.
        - format: `float`
      - `min` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStatsByColo.packetLossPct.min`; number, optional, nullable) — lowest observed in the time period.
        - format: `float`
    - `roundTripTimeMs` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStatsByColo.roundTripTimeMs`; object, required)
      - `slots` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStatsByColo.roundTripTimeMs.slots`; array of object, required)
        - `timestamp` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStatsByColo.roundTripTimeMs.slots.timestamp`; string, required)
          - example: `"2023-07-16 15:00:00+00"`
        - `value` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStatsByColo.roundTripTimeMs.slots.value`; integer, required)
      - `avg` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStatsByColo.roundTripTimeMs.avg`; integer, optional, nullable) — average observed in the time period.
      - `max` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStatsByColo.roundTripTimeMs.max`; integer, optional, nullable) — highest observed in the time period.
      - `min` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStatsByColo.roundTripTimeMs.min`; integer, optional, nullable) — lowest observed in the time period.
    - `uniqueDevicesTotal` (`dex-endpoints-traceroute-test-details.response.200.result.tracerouteStatsByColo.uniqueDevicesTotal`; integer, required) — Count of unique devices that have run this test in the given time period.
      - example: `57`

### 4XX

DEX traceroute test details response failure response.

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

- `errors` (`dex-endpoints-traceroute-test-details.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dex-endpoints-traceroute-test-details.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dex-endpoints-traceroute-test-details.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dex-endpoints-traceroute-test-details.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dex/test-results/traceroute/methods/get/index.md
