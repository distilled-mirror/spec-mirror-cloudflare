---
title: "Get network path breakdown for a traceroute test"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get network path breakdown for a traceroute test

Path: API Reference › Zero Trust › DEX › Tests › Network Path

`GET /accounts/{account_id}/dex/traceroute-tests/{test_id}/network-path`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dex/traceroute-tests/{test_id}/network-path`

Get a breakdown of metrics by hop for individual traceroute test runs.

Accepted token permissions (at least one required): `Cloudflare DEX Write`, `Cloudflare DEX Read`, `Zero Trust Report`, `Zero Trust Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`dex-endpoints-traceroute-test-network-path.path.account_id`; string, required) — Unique Cloudflare account ID.
  - maxLength: `32` · example: `"01a7362d577a6c3019a474fd6f485823"`
- `test_id` (`dex-endpoints-traceroute-test-network-path.path.test_id`; string, required) — Unique identifier for a specific test.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Query parameters

- `deviceId` (`dex-endpoints-traceroute-test-network-path.query.deviceId`; string, required) — Device to filter traceroute result runs to.
- `from` (`dex-endpoints-traceroute-test-network-path.query.from`; string, required) — Start time for aggregate metrics in ISO ms.
  - example: `1689520412000`
- `to` (`dex-endpoints-traceroute-test-network-path.query.to`; string, required) — End time for aggregate metrics in ISO ms.
  - example: `1689606812000`
- `interval` (`dex-endpoints-traceroute-test-network-path.query.interval`; string, required) — Time interval for aggregate time slots.
  - one of `"minute"`, `"hour"`

## Code samples

### cf CLI

```cf
cf zero-trust dex tests network-path get <test-id> \
    --device-id <device-id> \
    --from <from> \
    --to <to> \
    --interval <interval>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dex/traceroute-tests/$TEST_ID/network-path \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "deviceId=$DEVICEID" \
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

const networkPathResponse = await client.zeroTrust.dex.tracerouteTests.networkPath(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  {
    account_id: '01a7362d577a6c3019a474fd6f485823',
    deviceId: 'deviceId',
    from: '1689520412000',
    interval: 'minute',
    to: '1689606812000',
  },
);

console.log(networkPathResponse.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
network_path_response = client.zero_trust.dex.traceroute_tests.network_path(
    test_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="01a7362d577a6c3019a474fd6f485823",
    device_id="deviceId",
    from_="1689520412000",
    interval="minute",
    to="1689606812000",
)
print(network_path_response.id)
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
  networkPathResponse, err := client.ZeroTrust.DEX.TracerouteTests.NetworkPath(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.DEXTracerouteTestNetworkPathParams{
      AccountID: cloudflare.F("01a7362d577a6c3019a474fd6f485823"),
      DeviceID: cloudflare.F("deviceId"),
      From: cloudflare.F("1689520412000"),
      Interval: cloudflare.F(zero_trust.DEXTracerouteTestNetworkPathParamsIntervalMinute),
      To: cloudflare.F("1689606812000"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", networkPathResponse.ID)
}

```

## Responses

### 200

DEX traceroute test network path response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "deviceName": "string",
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "interval": "0h5m0s",
    "kind": "traceroute",
    "name": "string",
    "networkPath": {
      "sampling": {
        "unit": "hours",
        "value": 0
      },
      "slots": [
        {
          "clientToAppRttMs": 0,
          "clientToCfEgressRttMs": 0,
          "clientToCfIngressRttMs": 0,
          "clientToIspRttMs": 0,
          "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
          "timestamp": "2023-07-16 15:00:00+00"
        }
      ]
    },
    "url": "1.1.1.1"
  }
}
```

- `errors` (`dex-endpoints-traceroute-test-network-path.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dex-endpoints-traceroute-test-network-path.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dex-endpoints-traceroute-test-network-path.response.200.errors.message`; string, required)
  - `documentation_url` (`dex-endpoints-traceroute-test-network-path.response.200.errors.documentation_url`; string, optional)
  - `source` (`dex-endpoints-traceroute-test-network-path.response.200.errors.source`; object, optional)
    - `pointer` (`dex-endpoints-traceroute-test-network-path.response.200.errors.source.pointer`; string, optional)
- `messages` (`dex-endpoints-traceroute-test-network-path.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dex-endpoints-traceroute-test-network-path.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dex-endpoints-traceroute-test-network-path.response.200.messages.message`; string, required)
  - `documentation_url` (`dex-endpoints-traceroute-test-network-path.response.200.messages.documentation_url`; string, optional)
  - `source` (`dex-endpoints-traceroute-test-network-path.response.200.messages.source`; object, optional)
    - `pointer` (`dex-endpoints-traceroute-test-network-path.response.200.messages.source.pointer`; string, optional)
- `success` (`dex-endpoints-traceroute-test-network-path.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dex-endpoints-traceroute-test-network-path.response.200.result`; object, optional)
  - `id` (`dex-endpoints-traceroute-test-network-path.response.200.result.id`; string, required) — API Resource UUID tag.
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `deviceName` (`dex-endpoints-traceroute-test-network-path.response.200.result.deviceName`; string, optional) — Name of the device that ran the test.
  - `interval` (`dex-endpoints-traceroute-test-network-path.response.200.result.interval`; string, optional) — The interval at which the Traceroute synthetic application test is set to run.
    - example: `"0h5m0s"`
  - `kind` (`dex-endpoints-traceroute-test-network-path.response.200.result.kind`; string, optional)
    - one of `"traceroute"`
  - `name` (`dex-endpoints-traceroute-test-network-path.response.200.result.name`; string, optional)
  - `networkPath` (`dex-endpoints-traceroute-test-network-path.response.200.result.networkPath`; object, optional, nullable)
    - `slots` (`dex-endpoints-traceroute-test-network-path.response.200.result.networkPath.slots`; array of object, required)
      - `clientToAppRttMs` (`dex-endpoints-traceroute-test-network-path.response.200.result.networkPath.slots.clientToAppRttMs`; integer, required, nullable) — Round trip time in ms of the client to app mile
      - `clientToCfEgressRttMs` (`dex-endpoints-traceroute-test-network-path.response.200.result.networkPath.slots.clientToCfEgressRttMs`; integer, required, nullable) — Round trip time in ms of the client to Cloudflare egress mile
      - `clientToCfIngressRttMs` (`dex-endpoints-traceroute-test-network-path.response.200.result.networkPath.slots.clientToCfIngressRttMs`; integer, required, nullable) — Round trip time in ms of the client to Cloudflare ingress mile
      - `id` (`dex-endpoints-traceroute-test-network-path.response.200.result.networkPath.slots.id`; string, required) — API Resource UUID tag.
        - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
      - `timestamp` (`dex-endpoints-traceroute-test-network-path.response.200.result.networkPath.slots.timestamp`; string, required)
        - example: `"2023-07-16 15:00:00+00"`
      - `clientToIspRttMs` (`dex-endpoints-traceroute-test-network-path.response.200.result.networkPath.slots.clientToIspRttMs`; integer, optional, nullable) — Round trip time in ms of the client to ISP mile
    - `sampling` (`dex-endpoints-traceroute-test-network-path.response.200.result.networkPath.sampling`; object, optional, nullable) — Specifies the sampling applied, if any, to the slots response. When sampled, results shown represent the first test run to the start of each sampling interval.
      - `unit` (`dex-endpoints-traceroute-test-network-path.response.200.result.networkPath.sampling.unit`; string, required)
        - one of `"hours"`
      - `value` (`dex-endpoints-traceroute-test-network-path.response.200.result.networkPath.sampling.value`; integer, required)
  - `url` (`dex-endpoints-traceroute-test-network-path.response.200.result.url`; string, optional) — The host of the Traceroute synthetic application test.
    - example: `"1.1.1.1"`

### 4XX

DEX traceroute test network path failure response.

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

- `errors` (`dex-endpoints-traceroute-test-network-path.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dex-endpoints-traceroute-test-network-path.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dex-endpoints-traceroute-test-network-path.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dex-endpoints-traceroute-test-network-path.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dex/tests/network-path/methods/get/index.md
