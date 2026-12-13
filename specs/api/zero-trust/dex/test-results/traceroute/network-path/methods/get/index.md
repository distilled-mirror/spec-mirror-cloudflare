---
title: "Get details for a specific traceroute test run"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get details for a specific traceroute test run

Path: API Reference › Zero Trust › DEX › Test Results › Traceroute › Network Path

`GET /accounts/{account_id}/dex/traceroute-test-results/{test_result_id}/network-path`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dex/traceroute-test-results/{test_result_id}/network-path`

Get a breakdown of hops and performance metrics for a specific traceroute test run

Accepted token permissions (at least one required): `Cloudflare DEX Write`, `Cloudflare DEX Read`, `Zero Trust Report`, `Zero Trust Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`dex-endpoints-traceroute-test-result-network-path.path.account_id`; string, required) — Unique Cloudflare account ID.
  - maxLength: `32` · example: `"01a7362d577a6c3019a474fd6f485823"`
- `test_result_id` (`dex-endpoints-traceroute-test-result-network-path.path.test_result_id`; string, required) — Unique identifier for a specific traceroute test.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Code samples

### cf CLI

```cf
cf zero-trust dex test-results traceroute network-path get <test-result-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dex/traceroute-test-results/$TEST_RESULT_ID/network-path \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const networkPath = await client.zeroTrust.dex.tracerouteTestResults.networkPath.get(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { account_id: '01a7362d577a6c3019a474fd6f485823' },
);

console.log(networkPath.hops);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
network_path = client.zero_trust.dex.traceroute_test_results.network_path.get(
    test_result_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="01a7362d577a6c3019a474fd6f485823",
)
print(network_path.hops)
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
  networkPath, err := client.ZeroTrust.DEX.TracerouteTestResults.NetworkPath.Get(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.DEXTracerouteTestResultNetworkPathGetParams{
      AccountID: cloudflare.F("01a7362d577a6c3019a474fd6f485823"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", networkPath.Hops)
}

```

## Responses

### 200

DEX traceroute test result network path response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "colo": "SJC",
    "deviceName": "string",
    "execution_context": "EXECUTION_CONTEXT_INVALID",
    "hops": [
      {
        "asn": 0,
        "aso": "string",
        "ipAddress": "string",
        "location": {
          "city": "string",
          "state": "string",
          "zip": "string"
        },
        "mile": "client-to-app",
        "name": "string",
        "packetLossPct": 0.1,
        "rttMs": 0,
        "ttl": 0
      }
    ],
    "resultId": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "testId": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "testName": "string",
    "time_start": "2023-07-16 15:00:00+00",
    "tunnel_type": "string"
  }
}
```

- `errors` (`dex-endpoints-traceroute-test-result-network-path.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dex-endpoints-traceroute-test-result-network-path.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dex-endpoints-traceroute-test-result-network-path.response.200.errors.message`; string, required)
  - `documentation_url` (`dex-endpoints-traceroute-test-result-network-path.response.200.errors.documentation_url`; string, optional)
  - `source` (`dex-endpoints-traceroute-test-result-network-path.response.200.errors.source`; object, optional)
    - `pointer` (`dex-endpoints-traceroute-test-result-network-path.response.200.errors.source.pointer`; string, optional)
- `messages` (`dex-endpoints-traceroute-test-result-network-path.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dex-endpoints-traceroute-test-result-network-path.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dex-endpoints-traceroute-test-result-network-path.response.200.messages.message`; string, required)
  - `documentation_url` (`dex-endpoints-traceroute-test-result-network-path.response.200.messages.documentation_url`; string, optional)
  - `source` (`dex-endpoints-traceroute-test-result-network-path.response.200.messages.source`; object, optional)
    - `pointer` (`dex-endpoints-traceroute-test-result-network-path.response.200.messages.source.pointer`; string, optional)
- `success` (`dex-endpoints-traceroute-test-result-network-path.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dex-endpoints-traceroute-test-result-network-path.response.200.result`; object, optional)
  - `hops` (`dex-endpoints-traceroute-test-result-network-path.response.200.result.hops`; array of object, required) — An array of the hops taken by the device to reach the end destination.
    - `ttl` (`dex-endpoints-traceroute-test-result-network-path.response.200.result.hops.ttl`; integer, required)
    - `asn` (`dex-endpoints-traceroute-test-result-network-path.response.200.result.hops.asn`; integer, optional, nullable)
    - `aso` (`dex-endpoints-traceroute-test-result-network-path.response.200.result.hops.aso`; string, optional, nullable)
    - `ipAddress` (`dex-endpoints-traceroute-test-result-network-path.response.200.result.hops.ipAddress`; string, optional, nullable)
    - `location` (`dex-endpoints-traceroute-test-result-network-path.response.200.result.hops.location`; object, optional, nullable)
      - `city` (`dex-endpoints-traceroute-test-result-network-path.response.200.result.hops.location.city`; string, optional, nullable)
      - `state` (`dex-endpoints-traceroute-test-result-network-path.response.200.result.hops.location.state`; string, optional, nullable)
      - `zip` (`dex-endpoints-traceroute-test-result-network-path.response.200.result.hops.location.zip`; string, optional, nullable)
    - `mile` (`dex-endpoints-traceroute-test-result-network-path.response.200.result.hops.mile`; string, optional, nullable)
      - one of `"client-to-app"`, `"client-to-cf-egress"`, `"client-to-cf-ingress"`, `"client-to-isp"`
    - `name` (`dex-endpoints-traceroute-test-result-network-path.response.200.result.hops.name`; string, optional, nullable)
    - `packetLossPct` (`dex-endpoints-traceroute-test-result-network-path.response.200.result.hops.packetLossPct`; number, optional, nullable)
      - format: `float`
    - `rttMs` (`dex-endpoints-traceroute-test-result-network-path.response.200.result.hops.rttMs`; integer, optional, nullable)
  - `resultId` (`dex-endpoints-traceroute-test-result-network-path.response.200.result.resultId`; string, required) — API Resource UUID tag.
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `colo` (`dex-endpoints-traceroute-test-result-network-path.response.200.result.colo`; string, optional) — Cloudflare colo airport code.
    - example: `"SJC"`
  - `deviceName` (`dex-endpoints-traceroute-test-result-network-path.response.200.result.deviceName`; string, optional) — Name of the device associated with this network path response.
  - `execution_context` (`dex-endpoints-traceroute-test-result-network-path.response.200.result.execution_context`; string, optional) — Whether the test was run inside or outside of the WARP tunnel.
    - one of `"EXECUTION_CONTEXT_INVALID"`, `"OUT_OF_TUNNEL"`, `"IN_TUNNEL"`
  - `testId` (`dex-endpoints-traceroute-test-result-network-path.response.200.result.testId`; string, optional) — API Resource UUID tag.
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `testName` (`dex-endpoints-traceroute-test-result-network-path.response.200.result.testName`; string, optional) — Name of the traceroute test.
  - `time_start` (`dex-endpoints-traceroute-test-result-network-path.response.200.result.time_start`; string, optional) — Timestamp indicating when the traceroute test execution began.
    - example: `"2023-07-16 15:00:00+00"`
  - `tunnel_type` (`dex-endpoints-traceroute-test-result-network-path.response.200.result.tunnel_type`; string, optional, nullable)

### 4XX

DEX traceroute test result network path failure response.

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

- `errors` (`dex-endpoints-traceroute-test-result-network-path.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dex-endpoints-traceroute-test-result-network-path.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dex-endpoints-traceroute-test-result-network-path.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dex-endpoints-traceroute-test-result-network-path.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dex/test-results/traceroute/network-path/methods/get/index.md
