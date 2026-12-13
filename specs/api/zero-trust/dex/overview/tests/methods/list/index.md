---
title: "List DEX test analytics"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List DEX test analytics

Path: API Reference › Zero Trust › DEX › Overview › Tests

`GET /accounts/{account_id}/dex/tests/overview`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dex/tests/overview`

List DEX tests with overview metrics.

Accepted token permissions (at least one required): `Cloudflare DEX Write`, `Cloudflare DEX Read`, `Zero Trust Report`, `Zero Trust Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`dex-endpoints-list-tests-overview.path.account_id`; string, required) — Unique Cloudflare account ID.
  - maxLength: `32` · example: `"01a7362d577a6c3019a474fd6f485823"`

## Query parameters

- `colo` (`dex-endpoints-list-tests-overview.query.colo`; string, optional) — Optionally filter result stats to a Cloudflare colo. Cannot be used in combination with deviceId param.
  - example: `"SJC"`
- `testName` (`dex-endpoints-list-tests-overview.query.testName`; string, optional) — Optionally filter results by test name.
- `deviceId` (`dex-endpoints-list-tests-overview.query.deviceId`; array of string, optional) — Optionally filter result stats to a specific device(s). Cannot be used in combination with colo param.
- `registration_id` (`dex-endpoints-list-tests-overview.query.registration_id`; string, optional) — Optionally filter results to a specific device registration. Must be used in combination with a single deviceId.
  - example: `"a1b2c3d4-e5f6-7890-abcd-ef1234567890"`
- `page` (`dex-endpoints-list-tests-overview.query.page`; number, optional) — Page number of paginated results
  - minimum: `1` · default: `1` · example: `1`
- `per_page` (`dex-endpoints-list-tests-overview.query.per_page`; number, optional) — Number of items per page
  - maximum: `50` · minimum: `1` · default: `10` · example: `10`
- `kind` (`dex-endpoints-list-tests-overview.query.kind`; string, optional) — Filter by test type.
  - one of `"http"`, `"traceroute"`

## Code samples

### cf CLI

```cf
cf zero-trust dex overview tests list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dex/tests/overview \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const tests of client.zeroTrust.dex.tests.list({
  account_id: '01a7362d577a6c3019a474fd6f485823',
})) {
  console.log(tests.overviewMetrics);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.dex.tests.list(
    account_id="01a7362d577a6c3019a474fd6f485823",
)
page = page.result.items[0]
print(page.overview_metrics)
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
  page, err := client.ZeroTrust.DEX.Tests.List(context.TODO(), zero_trust.DEXTestListParams{
    AccountID: cloudflare.F("01a7362d577a6c3019a474fd6f485823"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Success response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "overviewMetrics": {
      "avgHttpAvailabilityPct": 0.1,
      "avgTracerouteAvailabilityPct": 0.1,
      "testsTotal": 0
    },
    "tests": [
      {
        "created": "string",
        "description": "string",
        "enabled": true,
        "host": "string",
        "httpResults": {
          "resourceFetchTime": {
            "avgMs": 0,
            "history": [
              {
                "timePeriod": {}
              }
            ],
            "overTime": {
              "timePeriod": {},
              "values": [
                {}
              ]
            }
          }
        },
        "httpResultsByColo": [
          {
            "colo": "SJC",
            "resourceFetchTime": {
              "avgMs": 0,
              "history": [
                {}
              ],
              "overTime": {
                "timePeriod": {},
                "values": []
              }
            }
          }
        ],
        "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
        "interval": "string",
        "kind": "http",
        "method": "string",
        "name": "string",
        "target_policies": [
          {
            "default": true,
            "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
            "name": "string"
          }
        ],
        "targeted": true,
        "tracerouteResults": {
          "roundTripTime": {
            "avgMs": 0,
            "history": [
              {
                "timePeriod": {}
              }
            ],
            "overTime": {
              "timePeriod": {},
              "values": [
                {}
              ]
            }
          }
        },
        "tracerouteResultsByColo": [
          {
            "colo": "SJC",
            "roundTripTime": {
              "avgMs": 0,
              "history": [
                {}
              ],
              "overTime": {
                "timePeriod": {},
                "values": []
              }
            }
          }
        ],
        "updated": "string"
      }
    ]
  }
}
```

- `errors` (`dex-endpoints-list-tests-overview.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dex-endpoints-list-tests-overview.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dex-endpoints-list-tests-overview.response.200.errors.message`; string, required)
  - `documentation_url` (`dex-endpoints-list-tests-overview.response.200.errors.documentation_url`; string, optional)
  - `source` (`dex-endpoints-list-tests-overview.response.200.errors.source`; object, optional)
    - `pointer` (`dex-endpoints-list-tests-overview.response.200.errors.source.pointer`; string, optional)
- `messages` (`dex-endpoints-list-tests-overview.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dex-endpoints-list-tests-overview.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dex-endpoints-list-tests-overview.response.200.messages.message`; string, required)
  - `documentation_url` (`dex-endpoints-list-tests-overview.response.200.messages.documentation_url`; string, optional)
  - `source` (`dex-endpoints-list-tests-overview.response.200.messages.source`; object, optional)
    - `pointer` (`dex-endpoints-list-tests-overview.response.200.messages.source.pointer`; string, optional)
- `success` (`dex-endpoints-list-tests-overview.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dex-endpoints-list-tests-overview.response.200.result`; object, optional)
  - `overviewMetrics` (`dex-endpoints-list-tests-overview.response.200.result.overviewMetrics`; object, required)
    - `testsTotal` (`dex-endpoints-list-tests-overview.response.200.result.overviewMetrics.testsTotal`; integer, required) — number of tests.
    - `avgHttpAvailabilityPct` (`dex-endpoints-list-tests-overview.response.200.result.overviewMetrics.avgHttpAvailabilityPct`; number, optional, nullable) — percentage availability for all HTTP test results in response.
      - format: `float`
    - `avgTracerouteAvailabilityPct` (`dex-endpoints-list-tests-overview.response.200.result.overviewMetrics.avgTracerouteAvailabilityPct`; number, optional, nullable) — percentage availability for all traceroutes results in response.
      - format: `float`
  - `tests` (`dex-endpoints-list-tests-overview.response.200.result.tests`; array of object, required) — array of test results objects.
    - `created` (`dex-endpoints-list-tests-overview.response.200.result.tests.created`; string, required) — date the test was created.
    - `description` (`dex-endpoints-list-tests-overview.response.200.result.tests.description`; string, required) — the test description defined during configuration
    - `enabled` (`dex-endpoints-list-tests-overview.response.200.result.tests.enabled`; boolean, required) — if true, then the test will run on targeted devices. Else, the test will not run.
    - `host` (`dex-endpoints-list-tests-overview.response.200.result.tests.host`; string, required)
    - `id` (`dex-endpoints-list-tests-overview.response.200.result.tests.id`; string, required) — API Resource UUID tag.
      - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `interval` (`dex-endpoints-list-tests-overview.response.200.result.tests.interval`; string, required) — The interval at which the synthetic application test is set to run.
    - `kind` (`dex-endpoints-list-tests-overview.response.200.result.tests.kind`; string, required) — test type, http or traceroute
      - one of `"http"`, `"traceroute"`
    - `name` (`dex-endpoints-list-tests-overview.response.200.result.tests.name`; string, required) — name given to this test
    - `updated` (`dex-endpoints-list-tests-overview.response.200.result.tests.updated`; string, required)
    - `httpResults` (`dex-endpoints-list-tests-overview.response.200.result.tests.httpResults`; object, optional, nullable)
      - `resourceFetchTime` (`dex-endpoints-list-tests-overview.response.200.result.tests.httpResults.resourceFetchTime`; object, required)
        - `history` (`dex-endpoints-list-tests-overview.response.200.result.tests.httpResults.resourceFetchTime.history`; array of object, required)
          - `timePeriod` (`dex-endpoints-list-tests-overview.response.200.result.tests.httpResults.resourceFetchTime.history.timePeriod`; object, required)
            - `units` (`dex-endpoints-list-tests-overview.response.200.result.tests.httpResults.resourceFetchTime.history.timePeriod.units`; string, required)
              - one of `"hours"`, `"days"`, `"testRuns"`
            - `value` (`dex-endpoints-list-tests-overview.response.200.result.tests.httpResults.resourceFetchTime.history.timePeriod.value`; integer, required)
          - `avgMs` (`dex-endpoints-list-tests-overview.response.200.result.tests.httpResults.resourceFetchTime.history.avgMs`; integer, optional, nullable)
          - `deltaPct` (`dex-endpoints-list-tests-overview.response.200.result.tests.httpResults.resourceFetchTime.history.deltaPct`; number, optional, nullable)
            - format: `float`
        - `avgMs` (`dex-endpoints-list-tests-overview.response.200.result.tests.httpResults.resourceFetchTime.avgMs`; integer, optional, nullable)
        - `overTime` (`dex-endpoints-list-tests-overview.response.200.result.tests.httpResults.resourceFetchTime.overTime`; object, optional, nullable)
          - `timePeriod` (`dex-endpoints-list-tests-overview.response.200.result.tests.httpResults.resourceFetchTime.overTime.timePeriod`; object, required)
            - `units` (`dex-endpoints-list-tests-overview.response.200.result.tests.httpResults.resourceFetchTime.overTime.timePeriod.units`; string, required)
              - one of `"hours"`, `"days"`, `"testRuns"`
            - `value` (`dex-endpoints-list-tests-overview.response.200.result.tests.httpResults.resourceFetchTime.overTime.timePeriod.value`; integer, required)
          - `values` (`dex-endpoints-list-tests-overview.response.200.result.tests.httpResults.resourceFetchTime.overTime.values`; array of object, required)
            - `avgMs` (`dex-endpoints-list-tests-overview.response.200.result.tests.httpResults.resourceFetchTime.overTime.values.avgMs`; integer, required)
            - `timestamp` (`dex-endpoints-list-tests-overview.response.200.result.tests.httpResults.resourceFetchTime.overTime.values.timestamp`; string, required)
    - `httpResultsByColo` (`dex-endpoints-list-tests-overview.response.200.result.tests.httpResultsByColo`; array of object, optional)
      - `colo` (`dex-endpoints-list-tests-overview.response.200.result.tests.httpResultsByColo.colo`; string, required) — Cloudflare colo
        - example: `"SJC"`
      - `resourceFetchTime` (`dex-endpoints-list-tests-overview.response.200.result.tests.httpResultsByColo.resourceFetchTime`; object, required)
        - `history` (`dex-endpoints-list-tests-overview.response.200.result.tests.httpResultsByColo.resourceFetchTime.history`; array of object, required)
          - `timePeriod` (`dex-endpoints-list-tests-overview.response.200.result.tests.httpResultsByColo.resourceFetchTime.history.timePeriod`; object, required)
            - `units` (`dex-endpoints-list-tests-overview.response.200.result.tests.httpResultsByColo.resourceFetchTime.history.timePeriod.units`; string, required)
              - one of `"hours"`, `"days"`, `"testRuns"`
            - `value` (`dex-endpoints-list-tests-overview.response.200.result.tests.httpResultsByColo.resourceFetchTime.history.timePeriod.value`; integer, required)
          - `avgMs` (`dex-endpoints-list-tests-overview.response.200.result.tests.httpResultsByColo.resourceFetchTime.history.avgMs`; integer, optional, nullable)
          - `deltaPct` (`dex-endpoints-list-tests-overview.response.200.result.tests.httpResultsByColo.resourceFetchTime.history.deltaPct`; number, optional, nullable)
            - format: `float`
        - `avgMs` (`dex-endpoints-list-tests-overview.response.200.result.tests.httpResultsByColo.resourceFetchTime.avgMs`; integer, optional, nullable)
        - `overTime` (`dex-endpoints-list-tests-overview.response.200.result.tests.httpResultsByColo.resourceFetchTime.overTime`; object, optional, nullable)
          - `timePeriod` (`dex-endpoints-list-tests-overview.response.200.result.tests.httpResultsByColo.resourceFetchTime.overTime.timePeriod`; object, required)
            - `units` (`dex-endpoints-list-tests-overview.response.200.result.tests.httpResultsByColo.resourceFetchTime.overTime.timePeriod.units`; string, required)
              - one of `"hours"`, `"days"`, `"testRuns"`
            - `value` (`dex-endpoints-list-tests-overview.response.200.result.tests.httpResultsByColo.resourceFetchTime.overTime.timePeriod.value`; integer, required)
          - `values` (`dex-endpoints-list-tests-overview.response.200.result.tests.httpResultsByColo.resourceFetchTime.overTime.values`; array of object, required)
            - `avgMs` (`dex-endpoints-list-tests-overview.response.200.result.tests.httpResultsByColo.resourceFetchTime.overTime.values.avgMs`; integer, required)
            - `timestamp` (`dex-endpoints-list-tests-overview.response.200.result.tests.httpResultsByColo.resourceFetchTime.overTime.values.timestamp`; string, required)
    - `method` (`dex-endpoints-list-tests-overview.response.200.result.tests.method`; string, optional) — for HTTP, the method to use when running the test
    - `target_policies` (`dex-endpoints-list-tests-overview.response.200.result.tests.target_policies`; array of object, optional, nullable)
      - `default` (`dex-endpoints-list-tests-overview.response.200.result.tests.target_policies.default`; boolean, required) — Whether the policy is the default for the account
      - `id` (`dex-endpoints-list-tests-overview.response.200.result.tests.target_policies.id`; string, required) — API Resource UUID tag.
        - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
      - `name` (`dex-endpoints-list-tests-overview.response.200.result.tests.target_policies.name`; string, required)
    - `targeted` (`dex-endpoints-list-tests-overview.response.200.result.tests.targeted`; boolean, optional)
    - `tracerouteResults` (`dex-endpoints-list-tests-overview.response.200.result.tests.tracerouteResults`; object, optional, nullable)
      - `roundTripTime` (`dex-endpoints-list-tests-overview.response.200.result.tests.tracerouteResults.roundTripTime`; object, required)
        - `history` (`dex-endpoints-list-tests-overview.response.200.result.tests.tracerouteResults.roundTripTime.history`; array of object, required)
          - `timePeriod` (`dex-endpoints-list-tests-overview.response.200.result.tests.tracerouteResults.roundTripTime.history.timePeriod`; object, required)
            - `units` (`dex-endpoints-list-tests-overview.response.200.result.tests.tracerouteResults.roundTripTime.history.timePeriod.units`; string, required)
              - one of `"hours"`, `"days"`, `"testRuns"`
            - `value` (`dex-endpoints-list-tests-overview.response.200.result.tests.tracerouteResults.roundTripTime.history.timePeriod.value`; integer, required)
          - `avgMs` (`dex-endpoints-list-tests-overview.response.200.result.tests.tracerouteResults.roundTripTime.history.avgMs`; integer, optional, nullable)
          - `deltaPct` (`dex-endpoints-list-tests-overview.response.200.result.tests.tracerouteResults.roundTripTime.history.deltaPct`; number, optional, nullable)
            - format: `float`
        - `avgMs` (`dex-endpoints-list-tests-overview.response.200.result.tests.tracerouteResults.roundTripTime.avgMs`; integer, optional, nullable)
        - `overTime` (`dex-endpoints-list-tests-overview.response.200.result.tests.tracerouteResults.roundTripTime.overTime`; object, optional, nullable)
          - `timePeriod` (`dex-endpoints-list-tests-overview.response.200.result.tests.tracerouteResults.roundTripTime.overTime.timePeriod`; object, required)
            - `units` (`dex-endpoints-list-tests-overview.response.200.result.tests.tracerouteResults.roundTripTime.overTime.timePeriod.units`; string, required)
              - one of `"hours"`, `"days"`, `"testRuns"`
            - `value` (`dex-endpoints-list-tests-overview.response.200.result.tests.tracerouteResults.roundTripTime.overTime.timePeriod.value`; integer, required)
          - `values` (`dex-endpoints-list-tests-overview.response.200.result.tests.tracerouteResults.roundTripTime.overTime.values`; array of object, required)
            - `avgMs` (`dex-endpoints-list-tests-overview.response.200.result.tests.tracerouteResults.roundTripTime.overTime.values.avgMs`; integer, required)
            - `timestamp` (`dex-endpoints-list-tests-overview.response.200.result.tests.tracerouteResults.roundTripTime.overTime.values.timestamp`; string, required)
    - `tracerouteResultsByColo` (`dex-endpoints-list-tests-overview.response.200.result.tests.tracerouteResultsByColo`; array of object, optional)
      - `colo` (`dex-endpoints-list-tests-overview.response.200.result.tests.tracerouteResultsByColo.colo`; string, required) — Cloudflare colo
        - example: `"SJC"`
      - `roundTripTime` (`dex-endpoints-list-tests-overview.response.200.result.tests.tracerouteResultsByColo.roundTripTime`; object, required)
        - `history` (`dex-endpoints-list-tests-overview.response.200.result.tests.tracerouteResultsByColo.roundTripTime.history`; array of object, required)
          - `timePeriod` (`dex-endpoints-list-tests-overview.response.200.result.tests.tracerouteResultsByColo.roundTripTime.history.timePeriod`; object, required)
            - `units` (`dex-endpoints-list-tests-overview.response.200.result.tests.tracerouteResultsByColo.roundTripTime.history.timePeriod.units`; string, required)
              - one of `"hours"`, `"days"`, `"testRuns"`
            - `value` (`dex-endpoints-list-tests-overview.response.200.result.tests.tracerouteResultsByColo.roundTripTime.history.timePeriod.value`; integer, required)
          - `avgMs` (`dex-endpoints-list-tests-overview.response.200.result.tests.tracerouteResultsByColo.roundTripTime.history.avgMs`; integer, optional, nullable)
          - `deltaPct` (`dex-endpoints-list-tests-overview.response.200.result.tests.tracerouteResultsByColo.roundTripTime.history.deltaPct`; number, optional, nullable)
            - format: `float`
        - `avgMs` (`dex-endpoints-list-tests-overview.response.200.result.tests.tracerouteResultsByColo.roundTripTime.avgMs`; integer, optional, nullable)
        - `overTime` (`dex-endpoints-list-tests-overview.response.200.result.tests.tracerouteResultsByColo.roundTripTime.overTime`; object, optional, nullable)
          - `timePeriod` (`dex-endpoints-list-tests-overview.response.200.result.tests.tracerouteResultsByColo.roundTripTime.overTime.timePeriod`; object, required)
            - `units` (`dex-endpoints-list-tests-overview.response.200.result.tests.tracerouteResultsByColo.roundTripTime.overTime.timePeriod.units`; string, required)
              - one of `"hours"`, `"days"`, `"testRuns"`
            - `value` (`dex-endpoints-list-tests-overview.response.200.result.tests.tracerouteResultsByColo.roundTripTime.overTime.timePeriod.value`; integer, required)
          - `values` (`dex-endpoints-list-tests-overview.response.200.result.tests.tracerouteResultsByColo.roundTripTime.overTime.values`; array of object, required)
            - `avgMs` (`dex-endpoints-list-tests-overview.response.200.result.tests.tracerouteResultsByColo.roundTripTime.overTime.values.avgMs`; integer, required)
            - `timestamp` (`dex-endpoints-list-tests-overview.response.200.result.tests.tracerouteResultsByColo.roundTripTime.overTime.values.timestamp`; string, required)

### 4XX

Failure response.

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

- `errors` (`dex-endpoints-list-tests-overview.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dex-endpoints-list-tests-overview.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dex-endpoints-list-tests-overview.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dex-endpoints-list-tests-overview.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dex/overview/tests/methods/list/index.md
