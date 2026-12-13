---
title: "Get details and aggregate metrics for an http test"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get details and aggregate metrics for an http test

Path: API Reference › Zero Trust › DEX › Test Results › HTTP

`GET /accounts/{account_id}/dex/http-tests/{test_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dex/http-tests/{test_id}`

Get test details and aggregate performance metrics for an http test for a given time period between 1 hour and 7 days.

Accepted token permissions (at least one required): `Cloudflare DEX Write`, `Cloudflare DEX Read`, `Zero Trust Report`, `Zero Trust Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`dex-endpoints-http-test-details.path.account_id`; string, required) — Unique Cloudflare account ID.
  - maxLength: `32` · example: `"01a7362d577a6c3019a474fd6f485823"`
- `test_id` (`dex-endpoints-http-test-details.path.test_id`; string, required) — Unique identifier for a specific test.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Query parameters

- `from` (`dex-endpoints-http-test-details.query.from`; string, required) — Start time for aggregate metrics in ISO ms.
  - example: `1689520412000`
- `to` (`dex-endpoints-http-test-details.query.to`; string, required) — End time for aggregate metrics in ISO ms.
  - example: `1689606812000`
- `interval` (`dex-endpoints-http-test-details.query.interval`; string, required) — Time interval for aggregate time slots.
  - one of `"minute"`, `"hour"`
- `deviceId` (`dex-endpoints-http-test-details.query.deviceId`; array of string, optional) — Optionally filter result stats to a specific device(s). Cannot be used in combination with colo param.
- `colo` (`dex-endpoints-http-test-details.query.colo`; string, optional) — Optionally filter result stats to a Cloudflare colo. Cannot be used in combination with deviceId param.
  - example: `"SJC"`

## Code samples

### cf CLI

```cf
cf zero-trust dex test-results http get <test-id> \
    --from <from> \
    --to <to> \
    --interval <interval>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dex/http-tests/$TEST_ID \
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

const httpDetails = await client.zeroTrust.dex.httpTests.get(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  {
    account_id: '01a7362d577a6c3019a474fd6f485823',
    from: '1689520412000',
    interval: 'minute',
    to: '1689606812000',
  },
);

console.log(httpDetails.host);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
http_details = client.zero_trust.dex.http_tests.get(
    test_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="01a7362d577a6c3019a474fd6f485823",
    from_="1689520412000",
    interval="minute",
    to="1689606812000",
)
print(http_details.host)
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
  httpDetails, err := client.ZeroTrust.DEX.HTTPTests.Get(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.DEXHTTPTestGetParams{
      AccountID: cloudflare.F("01a7362d577a6c3019a474fd6f485823"),
      From: cloudflare.F("1689520412000"),
      Interval: cloudflare.F(zero_trust.DexhttpTestGetParamsIntervalMinute),
      To: cloudflare.F("1689606812000"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", httpDetails.Host)
}

```

## Responses

### 200

DEX HTTP test details response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "host": "http://example.com",
    "httpStats": {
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
      "dnsResponseTimeMs": {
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
      "httpStatusCode": [
        {
          "status200": 0,
          "status300": 0,
          "status400": 0,
          "status500": 0,
          "timestamp": "2023-07-16 15:00:00+00"
        }
      ],
      "resourceFetchTimeMs": {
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
      "serverResponseTimeMs": {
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
    "httpStatsByColo": [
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
        "dnsResponseTimeMs": {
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
        "httpStatusCode": [
          {
            "status200": 0,
            "status300": 0,
            "status400": 0,
            "status500": 0,
            "timestamp": "2023-07-16 15:00:00+00"
          }
        ],
        "resourceFetchTimeMs": {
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
        "serverResponseTimeMs": {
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
    ],
    "interval": "0h5m0s",
    "kind": "http",
    "method": "GET",
    "name": "Atlassian Sign In Page",
    "target_policies": [
      {
        "default": true,
        "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
        "name": "string"
      }
    ],
    "targeted": true
  }
}
```

- `errors` (`dex-endpoints-http-test-details.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dex-endpoints-http-test-details.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dex-endpoints-http-test-details.response.200.errors.message`; string, required)
  - `documentation_url` (`dex-endpoints-http-test-details.response.200.errors.documentation_url`; string, optional)
  - `source` (`dex-endpoints-http-test-details.response.200.errors.source`; object, optional)
    - `pointer` (`dex-endpoints-http-test-details.response.200.errors.source.pointer`; string, optional)
- `messages` (`dex-endpoints-http-test-details.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dex-endpoints-http-test-details.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dex-endpoints-http-test-details.response.200.messages.message`; string, required)
  - `documentation_url` (`dex-endpoints-http-test-details.response.200.messages.documentation_url`; string, optional)
  - `source` (`dex-endpoints-http-test-details.response.200.messages.source`; object, optional)
    - `pointer` (`dex-endpoints-http-test-details.response.200.messages.source.pointer`; string, optional)
- `success` (`dex-endpoints-http-test-details.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dex-endpoints-http-test-details.response.200.result`; object, optional)
  - `host` (`dex-endpoints-http-test-details.response.200.result.host`; string, optional) — The url of the HTTP synthetic application test.
    - example: `"http://example.com"`
  - `httpStats` (`dex-endpoints-http-test-details.response.200.result.httpStats`; object, optional, nullable)
    - `availabilityPct` (`dex-endpoints-http-test-details.response.200.result.httpStats.availabilityPct`; object, required)
      - `slots` (`dex-endpoints-http-test-details.response.200.result.httpStats.availabilityPct.slots`; array of object, required)
        - `timestamp` (`dex-endpoints-http-test-details.response.200.result.httpStats.availabilityPct.slots.timestamp`; string, required)
          - example: `"2023-07-16 15:00:00+00"`
        - `value` (`dex-endpoints-http-test-details.response.200.result.httpStats.availabilityPct.slots.value`; number, required)
          - format: `float`
      - `avg` (`dex-endpoints-http-test-details.response.200.result.httpStats.availabilityPct.avg`; number, optional, nullable) — average observed in the time period.
        - format: `float`
      - `max` (`dex-endpoints-http-test-details.response.200.result.httpStats.availabilityPct.max`; number, optional, nullable) — highest observed in the time period.
        - format: `float`
      - `min` (`dex-endpoints-http-test-details.response.200.result.httpStats.availabilityPct.min`; number, optional, nullable) — lowest observed in the time period.
        - format: `float`
    - `dnsResponseTimeMs` (`dex-endpoints-http-test-details.response.200.result.httpStats.dnsResponseTimeMs`; object, required)
      - `slots` (`dex-endpoints-http-test-details.response.200.result.httpStats.dnsResponseTimeMs.slots`; array of object, required)
        - `timestamp` (`dex-endpoints-http-test-details.response.200.result.httpStats.dnsResponseTimeMs.slots.timestamp`; string, required)
          - example: `"2023-07-16 15:00:00+00"`
        - `value` (`dex-endpoints-http-test-details.response.200.result.httpStats.dnsResponseTimeMs.slots.value`; integer, required)
      - `avg` (`dex-endpoints-http-test-details.response.200.result.httpStats.dnsResponseTimeMs.avg`; integer, optional, nullable) — average observed in the time period.
      - `max` (`dex-endpoints-http-test-details.response.200.result.httpStats.dnsResponseTimeMs.max`; integer, optional, nullable) — highest observed in the time period.
      - `min` (`dex-endpoints-http-test-details.response.200.result.httpStats.dnsResponseTimeMs.min`; integer, optional, nullable) — lowest observed in the time period.
    - `httpStatusCode` (`dex-endpoints-http-test-details.response.200.result.httpStats.httpStatusCode`; array of object, required)
      - `status200` (`dex-endpoints-http-test-details.response.200.result.httpStats.httpStatusCode.status200`; integer, required)
      - `status300` (`dex-endpoints-http-test-details.response.200.result.httpStats.httpStatusCode.status300`; integer, required)
      - `status400` (`dex-endpoints-http-test-details.response.200.result.httpStats.httpStatusCode.status400`; integer, required)
      - `status500` (`dex-endpoints-http-test-details.response.200.result.httpStats.httpStatusCode.status500`; integer, required)
      - `timestamp` (`dex-endpoints-http-test-details.response.200.result.httpStats.httpStatusCode.timestamp`; string, required)
        - example: `"2023-07-16 15:00:00+00"`
    - `resourceFetchTimeMs` (`dex-endpoints-http-test-details.response.200.result.httpStats.resourceFetchTimeMs`; object, required)
      - `slots` (`dex-endpoints-http-test-details.response.200.result.httpStats.resourceFetchTimeMs.slots`; array of object, required)
        - `timestamp` (`dex-endpoints-http-test-details.response.200.result.httpStats.resourceFetchTimeMs.slots.timestamp`; string, required)
          - example: `"2023-07-16 15:00:00+00"`
        - `value` (`dex-endpoints-http-test-details.response.200.result.httpStats.resourceFetchTimeMs.slots.value`; integer, required)
      - `avg` (`dex-endpoints-http-test-details.response.200.result.httpStats.resourceFetchTimeMs.avg`; integer, optional, nullable) — average observed in the time period.
      - `max` (`dex-endpoints-http-test-details.response.200.result.httpStats.resourceFetchTimeMs.max`; integer, optional, nullable) — highest observed in the time period.
      - `min` (`dex-endpoints-http-test-details.response.200.result.httpStats.resourceFetchTimeMs.min`; integer, optional, nullable) — lowest observed in the time period.
    - `serverResponseTimeMs` (`dex-endpoints-http-test-details.response.200.result.httpStats.serverResponseTimeMs`; object, required)
      - `slots` (`dex-endpoints-http-test-details.response.200.result.httpStats.serverResponseTimeMs.slots`; array of object, required)
        - `timestamp` (`dex-endpoints-http-test-details.response.200.result.httpStats.serverResponseTimeMs.slots.timestamp`; string, required)
          - example: `"2023-07-16 15:00:00+00"`
        - `value` (`dex-endpoints-http-test-details.response.200.result.httpStats.serverResponseTimeMs.slots.value`; integer, required)
      - `avg` (`dex-endpoints-http-test-details.response.200.result.httpStats.serverResponseTimeMs.avg`; integer, optional, nullable) — average observed in the time period.
      - `max` (`dex-endpoints-http-test-details.response.200.result.httpStats.serverResponseTimeMs.max`; integer, optional, nullable) — highest observed in the time period.
      - `min` (`dex-endpoints-http-test-details.response.200.result.httpStats.serverResponseTimeMs.min`; integer, optional, nullable) — lowest observed in the time period.
    - `uniqueDevicesTotal` (`dex-endpoints-http-test-details.response.200.result.httpStats.uniqueDevicesTotal`; integer, required) — Count of unique devices that have run this test in the given time period.
      - example: `57`
  - `httpStatsByColo` (`dex-endpoints-http-test-details.response.200.result.httpStatsByColo`; array of object, optional)
    - `availabilityPct` (`dex-endpoints-http-test-details.response.200.result.httpStatsByColo.availabilityPct`; object, required)
      - `slots` (`dex-endpoints-http-test-details.response.200.result.httpStatsByColo.availabilityPct.slots`; array of object, required)
        - `timestamp` (`dex-endpoints-http-test-details.response.200.result.httpStatsByColo.availabilityPct.slots.timestamp`; string, required)
          - example: `"2023-07-16 15:00:00+00"`
        - `value` (`dex-endpoints-http-test-details.response.200.result.httpStatsByColo.availabilityPct.slots.value`; number, required)
          - format: `float`
      - `avg` (`dex-endpoints-http-test-details.response.200.result.httpStatsByColo.availabilityPct.avg`; number, optional, nullable) — average observed in the time period.
        - format: `float`
      - `max` (`dex-endpoints-http-test-details.response.200.result.httpStatsByColo.availabilityPct.max`; number, optional, nullable) — highest observed in the time period.
        - format: `float`
      - `min` (`dex-endpoints-http-test-details.response.200.result.httpStatsByColo.availabilityPct.min`; number, optional, nullable) — lowest observed in the time period.
        - format: `float`
    - `colo` (`dex-endpoints-http-test-details.response.200.result.httpStatsByColo.colo`; string, required)
      - example: `"DFW"`
    - `dnsResponseTimeMs` (`dex-endpoints-http-test-details.response.200.result.httpStatsByColo.dnsResponseTimeMs`; object, required)
      - `slots` (`dex-endpoints-http-test-details.response.200.result.httpStatsByColo.dnsResponseTimeMs.slots`; array of object, required)
        - `timestamp` (`dex-endpoints-http-test-details.response.200.result.httpStatsByColo.dnsResponseTimeMs.slots.timestamp`; string, required)
          - example: `"2023-07-16 15:00:00+00"`
        - `value` (`dex-endpoints-http-test-details.response.200.result.httpStatsByColo.dnsResponseTimeMs.slots.value`; integer, required)
      - `avg` (`dex-endpoints-http-test-details.response.200.result.httpStatsByColo.dnsResponseTimeMs.avg`; integer, optional, nullable) — average observed in the time period.
      - `max` (`dex-endpoints-http-test-details.response.200.result.httpStatsByColo.dnsResponseTimeMs.max`; integer, optional, nullable) — highest observed in the time period.
      - `min` (`dex-endpoints-http-test-details.response.200.result.httpStatsByColo.dnsResponseTimeMs.min`; integer, optional, nullable) — lowest observed in the time period.
    - `httpStatusCode` (`dex-endpoints-http-test-details.response.200.result.httpStatsByColo.httpStatusCode`; array of object, required)
      - `status200` (`dex-endpoints-http-test-details.response.200.result.httpStatsByColo.httpStatusCode.status200`; integer, required)
      - `status300` (`dex-endpoints-http-test-details.response.200.result.httpStatsByColo.httpStatusCode.status300`; integer, required)
      - `status400` (`dex-endpoints-http-test-details.response.200.result.httpStatsByColo.httpStatusCode.status400`; integer, required)
      - `status500` (`dex-endpoints-http-test-details.response.200.result.httpStatsByColo.httpStatusCode.status500`; integer, required)
      - `timestamp` (`dex-endpoints-http-test-details.response.200.result.httpStatsByColo.httpStatusCode.timestamp`; string, required)
        - example: `"2023-07-16 15:00:00+00"`
    - `resourceFetchTimeMs` (`dex-endpoints-http-test-details.response.200.result.httpStatsByColo.resourceFetchTimeMs`; object, required)
      - `slots` (`dex-endpoints-http-test-details.response.200.result.httpStatsByColo.resourceFetchTimeMs.slots`; array of object, required)
        - `timestamp` (`dex-endpoints-http-test-details.response.200.result.httpStatsByColo.resourceFetchTimeMs.slots.timestamp`; string, required)
          - example: `"2023-07-16 15:00:00+00"`
        - `value` (`dex-endpoints-http-test-details.response.200.result.httpStatsByColo.resourceFetchTimeMs.slots.value`; integer, required)
      - `avg` (`dex-endpoints-http-test-details.response.200.result.httpStatsByColo.resourceFetchTimeMs.avg`; integer, optional, nullable) — average observed in the time period.
      - `max` (`dex-endpoints-http-test-details.response.200.result.httpStatsByColo.resourceFetchTimeMs.max`; integer, optional, nullable) — highest observed in the time period.
      - `min` (`dex-endpoints-http-test-details.response.200.result.httpStatsByColo.resourceFetchTimeMs.min`; integer, optional, nullable) — lowest observed in the time period.
    - `serverResponseTimeMs` (`dex-endpoints-http-test-details.response.200.result.httpStatsByColo.serverResponseTimeMs`; object, required)
      - `slots` (`dex-endpoints-http-test-details.response.200.result.httpStatsByColo.serverResponseTimeMs.slots`; array of object, required)
        - `timestamp` (`dex-endpoints-http-test-details.response.200.result.httpStatsByColo.serverResponseTimeMs.slots.timestamp`; string, required)
          - example: `"2023-07-16 15:00:00+00"`
        - `value` (`dex-endpoints-http-test-details.response.200.result.httpStatsByColo.serverResponseTimeMs.slots.value`; integer, required)
      - `avg` (`dex-endpoints-http-test-details.response.200.result.httpStatsByColo.serverResponseTimeMs.avg`; integer, optional, nullable) — average observed in the time period.
      - `max` (`dex-endpoints-http-test-details.response.200.result.httpStatsByColo.serverResponseTimeMs.max`; integer, optional, nullable) — highest observed in the time period.
      - `min` (`dex-endpoints-http-test-details.response.200.result.httpStatsByColo.serverResponseTimeMs.min`; integer, optional, nullable) — lowest observed in the time period.
    - `uniqueDevicesTotal` (`dex-endpoints-http-test-details.response.200.result.httpStatsByColo.uniqueDevicesTotal`; integer, required) — Count of unique devices that have run this test in the given time period.
      - example: `57`
  - `interval` (`dex-endpoints-http-test-details.response.200.result.interval`; string, optional) — The interval at which the HTTP synthetic application test is set to run.
    - example: `"0h5m0s"`
  - `kind` (`dex-endpoints-http-test-details.response.200.result.kind`; string, optional)
    - one of `"http"`
  - `method` (`dex-endpoints-http-test-details.response.200.result.method`; string, optional) — The HTTP method to use when running the test.
    - example: `"GET"`
  - `name` (`dex-endpoints-http-test-details.response.200.result.name`; string, optional) — The name of the HTTP synthetic application test.
    - example: `"Atlassian Sign In Page"`
  - `target_policies` (`dex-endpoints-http-test-details.response.200.result.target_policies`; array of object, optional, nullable)
    - `default` (`dex-endpoints-http-test-details.response.200.result.target_policies.default`; boolean, required) — Whether the policy is the default for the account.
    - `id` (`dex-endpoints-http-test-details.response.200.result.target_policies.id`; string, required) — API Resource UUID tag.
      - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `name` (`dex-endpoints-http-test-details.response.200.result.target_policies.name`; string, required)
  - `targeted` (`dex-endpoints-http-test-details.response.200.result.targeted`; boolean, optional)

### 4XX

DEX HTTP test details failure response.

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

- `errors` (`dex-endpoints-http-test-details.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dex-endpoints-http-test-details.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dex-endpoints-http-test-details.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dex-endpoints-http-test-details.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dex/test-results/http/methods/get/index.md
