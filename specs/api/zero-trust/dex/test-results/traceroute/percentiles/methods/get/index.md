---
title: "Get percentiles for a traceroute test"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get percentiles for a traceroute test

Path: API Reference › Zero Trust › DEX › Test Results › Traceroute › Percentiles

`GET /accounts/{account_id}/dex/traceroute-tests/{test_id}/percentiles`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dex/traceroute-tests/{test_id}/percentiles`

Get percentiles for a traceroute test for a given time period between 1 hour and 7 days.

Accepted token permissions (at least one required): `Cloudflare DEX Write`, `Cloudflare DEX Read`, `Zero Trust Report`, `Zero Trust Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`dex-endpoints-traceroute-test-percentiles.path.account_id`; string, required) — Unique Cloudflare account ID.
  - maxLength: `32` · example: `"01a7362d577a6c3019a474fd6f485823"`
- `test_id` (`dex-endpoints-traceroute-test-percentiles.path.test_id`; string, required) — Unique identifier for a specific test.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Query parameters

- `from` (`dex-endpoints-traceroute-test-percentiles.query.from`; string, required) — Start time for the query in ISO (RFC3339 - ISO 8601) format.
  - example: `"2023-09-20T17:00:00Z"`
- `to` (`dex-endpoints-traceroute-test-percentiles.query.to`; string, required) — End time for the query in ISO (RFC3339 - ISO 8601) format.
  - example: `"2023-09-20T17:00:00Z"`
- `deviceId` (`dex-endpoints-traceroute-test-percentiles.query.deviceId`; array of string, optional) — Optionally filter result stats to a specific device(s). Cannot be used in combination with colo param.
- `colo` (`dex-endpoints-traceroute-test-percentiles.query.colo`; string, optional) — Optionally filter result stats to a Cloudflare colo. Cannot be used in combination with deviceId param.

## Code samples

### cf CLI

```cf
cf zero-trust dex test-results traceroute percentiles get <test-id> \
    --from <from> \
    --to <to>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dex/traceroute-tests/$TEST_ID/percentiles \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "from=$FROM" \
    --url-query "to=$TO"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.zeroTrust.dex.tracerouteTests.percentiles(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  {
    account_id: '01a7362d577a6c3019a474fd6f485823',
    from: '2023-09-20T17:00:00Z',
    to: '2023-09-20T17:00:00Z',
  },
);

console.log(response.hopsCount);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.zero_trust.dex.traceroute_tests.percentiles(
    test_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="01a7362d577a6c3019a474fd6f485823",
    from_="2023-09-20T17:00:00Z",
    to="2023-09-20T17:00:00Z",
)
print(response.hops_count)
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
  response, err := client.ZeroTrust.DEX.TracerouteTests.Percentiles(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.DEXTracerouteTestPercentilesParams{
      AccountID: cloudflare.F("01a7362d577a6c3019a474fd6f485823"),
      From: cloudflare.F("2023-09-20T17:00:00Z"),
      To: cloudflare.F("2023-09-20T17:00:00Z"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.HopsCount)
}

```

## Responses

### 200

DEX Traceroute test percentiles response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "hopsCount": {
      "p50": 0,
      "p90": 0,
      "p95": 0,
      "p99": 0
    },
    "packetLossPct": {
      "p50": 0,
      "p90": 0,
      "p95": 0,
      "p99": 0
    },
    "roundTripTimeMs": {
      "p50": 0,
      "p90": 0,
      "p95": 0,
      "p99": 0
    }
  }
}
```

- `errors` (`dex-endpoints-traceroute-test-percentiles.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dex-endpoints-traceroute-test-percentiles.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dex-endpoints-traceroute-test-percentiles.response.200.errors.message`; string, required)
  - `documentation_url` (`dex-endpoints-traceroute-test-percentiles.response.200.errors.documentation_url`; string, optional)
  - `source` (`dex-endpoints-traceroute-test-percentiles.response.200.errors.source`; object, optional)
    - `pointer` (`dex-endpoints-traceroute-test-percentiles.response.200.errors.source.pointer`; string, optional)
- `messages` (`dex-endpoints-traceroute-test-percentiles.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dex-endpoints-traceroute-test-percentiles.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dex-endpoints-traceroute-test-percentiles.response.200.messages.message`; string, required)
  - `documentation_url` (`dex-endpoints-traceroute-test-percentiles.response.200.messages.documentation_url`; string, optional)
  - `source` (`dex-endpoints-traceroute-test-percentiles.response.200.messages.source`; object, optional)
    - `pointer` (`dex-endpoints-traceroute-test-percentiles.response.200.messages.source.pointer`; string, optional)
- `success` (`dex-endpoints-traceroute-test-percentiles.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dex-endpoints-traceroute-test-percentiles.response.200.result`; object, optional)
  - `hopsCount` (`dex-endpoints-traceroute-test-percentiles.response.200.result.hopsCount`; object, optional)
    - `p50` (`dex-endpoints-traceroute-test-percentiles.response.200.result.hopsCount.p50`; number, optional, nullable) — p50 observed in the time period.
    - `p90` (`dex-endpoints-traceroute-test-percentiles.response.200.result.hopsCount.p90`; number, optional, nullable) — p90 observed in the time period.
    - `p95` (`dex-endpoints-traceroute-test-percentiles.response.200.result.hopsCount.p95`; number, optional, nullable) — p95 observed in the time period.
    - `p99` (`dex-endpoints-traceroute-test-percentiles.response.200.result.hopsCount.p99`; number, optional, nullable) — p99 observed in the time period.
  - `packetLossPct` (`dex-endpoints-traceroute-test-percentiles.response.200.result.packetLossPct`; object, optional)
    - `p50` (`dex-endpoints-traceroute-test-percentiles.response.200.result.packetLossPct.p50`; number, optional, nullable) — p50 observed in the time period.
    - `p90` (`dex-endpoints-traceroute-test-percentiles.response.200.result.packetLossPct.p90`; number, optional, nullable) — p90 observed in the time period.
    - `p95` (`dex-endpoints-traceroute-test-percentiles.response.200.result.packetLossPct.p95`; number, optional, nullable) — p95 observed in the time period.
    - `p99` (`dex-endpoints-traceroute-test-percentiles.response.200.result.packetLossPct.p99`; number, optional, nullable) — p99 observed in the time period.
  - `roundTripTimeMs` (`dex-endpoints-traceroute-test-percentiles.response.200.result.roundTripTimeMs`; object, optional)
    - `p50` (`dex-endpoints-traceroute-test-percentiles.response.200.result.roundTripTimeMs.p50`; number, optional, nullable) — p50 observed in the time period.
    - `p90` (`dex-endpoints-traceroute-test-percentiles.response.200.result.roundTripTimeMs.p90`; number, optional, nullable) — p90 observed in the time period.
    - `p95` (`dex-endpoints-traceroute-test-percentiles.response.200.result.roundTripTimeMs.p95`; number, optional, nullable) — p95 observed in the time period.
    - `p99` (`dex-endpoints-traceroute-test-percentiles.response.200.result.roundTripTimeMs.p99`; number, optional, nullable) — p99 observed in the time period.

### 4XX

DEX Traceroute test percentiles failure response.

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

- `errors` (`dex-endpoints-traceroute-test-percentiles.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dex-endpoints-traceroute-test-percentiles.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dex-endpoints-traceroute-test-percentiles.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dex-endpoints-traceroute-test-percentiles.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dex/test-results/traceroute/percentiles/methods/get/index.md
