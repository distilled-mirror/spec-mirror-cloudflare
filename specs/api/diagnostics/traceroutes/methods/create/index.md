---
title: "Traceroute"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Traceroute

Path: API Reference › Diagnostics › Traceroutes

`POST /accounts/{account_id}/diagnostics/traceroute`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/diagnostics/traceroute`

Run traceroutes from Cloudflare colos.

Accepted token permissions (at least one required): `Magic Transit Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`diagnostics-traceroute.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `targets` (`diagnostics-traceroute.targets`; array of string, required)
  - example: `["203.0.113.1","cloudflare.com"]`
- `colos` (`diagnostics-traceroute.colos`; array of string, optional) — If no source colo names specified, all colos will be used. China colos are unavailable for traceroutes.
  - example: `["den","sin"]`
- `options` (`diagnostics-traceroute.options`; object, optional)
  - example: `{"max_ttl":15,"packet_type":"icmp"}`
  - `max_ttl` (`diagnostics-traceroute.options.max_ttl`; integer, optional) — Max TTL.
    - maximum: `64` · minimum: `0` · default: `15`
  - `packet_type` (`diagnostics-traceroute.options.packet_type`; string, optional) — Type of packet sent.
    - one of `"icmp"`, `"tcp"`, `"udp"`, `"gre"`, `"gre+icmp"` · default: `"icmp"` · example: `"icmp"`
  - `packets_per_ttl` (`diagnostics-traceroute.options.packets_per_ttl`; integer, optional) — Number of packets sent at each TTL.
    - maximum: `10` · minimum: `0` · default: `3`
  - `port` (`diagnostics-traceroute.options.port`; integer, optional) — For UDP and TCP, specifies the destination port. For ICMP, specifies the initial ICMP sequence value. Default value 0 will choose the best value to use for each protocol.
    - maximum: `65535` · minimum: `0` · default: `0`
  - `wait_time` (`diagnostics-traceroute.options.wait_time`; integer, optional) — Set the time (in seconds) to wait for a response to a probe.
    - maximum: `5` · minimum: `1` · default: `1`

## Example request

```json
{
  "colos": [
    "den",
    "sin"
  ],
  "options": {
    "max_ttl": 15,
    "packet_type": "icmp"
  },
  "targets": [
    "203.0.113.1",
    "cloudflare.com"
  ]
}
```

## Code samples

### cf CLI

```cf
cf diagnostics traceroutes create \
    --targets <targets>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/diagnostics/traceroute \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"targets":["203.0.113.1","cloudflare.com"]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const traceroute of client.diagnostics.traceroutes.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  targets: ['203.0.113.1', 'cloudflare.com'],
})) {
  console.log(traceroute.colos);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.diagnostics.traceroutes.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    targets=["203.0.113.1", "cloudflare.com"],
)
page = page.result[0]
print(page.colos)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/diagnostics"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Diagnostics.Traceroutes.New(context.TODO(), diagnostics.TracerouteNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Targets: cloudflare.F([]string{"203.0.113.1", "cloudflare.com"}),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Traceroute response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "colos": [
        {
          "colo": {
            "city": "Denver, CO, US",
            "name": "den01"
          },
          "error": "",
          "hops": [
            {
              "nodes": [
                {}
              ],
              "packets_lost": 0,
              "packets_sent": 0,
              "packets_ttl": 0
            }
          ],
          "target_summary": {
            "asn": "",
            "ip": "1.1.1.1",
            "max_latency_ms": 0.034,
            "mean_latency_ms": 0.021,
            "min_latency_ms": 0.014,
            "name": "1.1.1.1",
            "packet_count": 3,
            "std_dev_latency_ms": 0.011269427669584648
          },
          "traceroute_time_ms": 0
        }
      ],
      "target": "1.1.1.1"
    }
  ]
}
```

- `errors` (`diagnostics-traceroute.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`diagnostics-traceroute.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`diagnostics-traceroute.response.200.errors.message`; string, required)
  - `documentation_url` (`diagnostics-traceroute.response.200.errors.documentation_url`; string, optional)
  - `source` (`diagnostics-traceroute.response.200.errors.source`; object, optional)
    - `pointer` (`diagnostics-traceroute.response.200.errors.source.pointer`; string, optional)
- `messages` (`diagnostics-traceroute.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`diagnostics-traceroute.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`diagnostics-traceroute.response.200.messages.message`; string, required)
  - `documentation_url` (`diagnostics-traceroute.response.200.messages.documentation_url`; string, optional)
  - `source` (`diagnostics-traceroute.response.200.messages.source`; object, optional)
    - `pointer` (`diagnostics-traceroute.response.200.messages.source.pointer`; string, optional)
- `success` (`diagnostics-traceroute.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`diagnostics-traceroute.response.200.result`; array of object, optional)
  - `colos` (`diagnostics-traceroute.response.200.result.colos`; array of object, optional)
    - `colo` (`diagnostics-traceroute.response.200.result.colos.colo`; object, optional)
      - `city` (`diagnostics-traceroute.response.200.result.colos.colo.city`; string, optional) — Source colo city.
        - example: `"Denver, CO, US"`
      - `name` (`diagnostics-traceroute.response.200.result.colos.colo.name`; string, optional) — Source colo name.
        - example: `"den01"`
    - `error` (`diagnostics-traceroute.response.200.result.colos.error`; string, optional) — Errors resulting from collecting traceroute from colo to target.
      - one of `""`, `"Could not gather traceroute data: Code 1"`, `"Could not gather traceroute data: Code 2"`, `"Could not gather traceroute data: Code 3"`, `"Could not gather traceroute data: Code 4"` · example: `""`
    - `hops` (`diagnostics-traceroute.response.200.result.colos.hops`; array of object, optional)
      - `nodes` (`diagnostics-traceroute.response.200.result.colos.hops.nodes`; array of object, optional) — An array of node objects.
        - `asn` (`diagnostics-traceroute.response.200.result.colos.hops.nodes.asn`; string, optional) — AS number associated with the node object.
        - `ip` (`diagnostics-traceroute.response.200.result.colos.hops.nodes.ip`; string, optional) — IP address of the node.
        - `labels` (`diagnostics-traceroute.response.200.result.colos.hops.nodes.labels`; array of string, optional) — Field appears if there is an additional annotation printed when the probe returns. Field also appears when running a GRE+ICMP traceroute to denote which traceroute a node comes from.
        - `max_rtt_ms` (`diagnostics-traceroute.response.200.result.colos.hops.nodes.max_rtt_ms`; number, optional) — Maximum RTT in ms.
        - `mean_rtt_ms` (`diagnostics-traceroute.response.200.result.colos.hops.nodes.mean_rtt_ms`; number, optional) — Mean RTT in ms.
        - `min_rtt_ms` (`diagnostics-traceroute.response.200.result.colos.hops.nodes.min_rtt_ms`; number, optional) — Minimum RTT in ms.
        - `name` (`diagnostics-traceroute.response.200.result.colos.hops.nodes.name`; string, optional) — Host name of the address, this may be the same as the IP address.
        - `packet_count` (`diagnostics-traceroute.response.200.result.colos.hops.nodes.packet_count`; integer, optional) — Number of packets with a response from this node.
        - `std_dev_rtt_ms` (`diagnostics-traceroute.response.200.result.colos.hops.nodes.std_dev_rtt_ms`; number, optional) — Standard deviation of the RTTs in ms.
      - `packets_lost` (`diagnostics-traceroute.response.200.result.colos.hops.packets_lost`; integer, optional) — Number of packets where no response was received.
      - `packets_sent` (`diagnostics-traceroute.response.200.result.colos.hops.packets_sent`; integer, optional) — Number of packets sent with specified TTL.
      - `packets_ttl` (`diagnostics-traceroute.response.200.result.colos.hops.packets_ttl`; integer, optional) — The time to live (TTL).
    - `target_summary` (`diagnostics-traceroute.response.200.result.colos.target_summary`; object, optional) — Aggregated statistics from all hops about the target.
      - example: `{"asn":"","ip":"1.1.1.1","max_latency_ms":0.034,"mean_latency_ms":0.021,"min_latency_ms":0.014,"name":"1.1.1.1","packet_count":3,"std_dev_latency_ms":0.011269427669584648}`
    - `traceroute_time_ms` (`diagnostics-traceroute.response.200.result.colos.traceroute_time_ms`; integer, optional) — Total time of traceroute in ms.
  - `target` (`diagnostics-traceroute.response.200.result.target`; string, optional) — The target hostname, IPv6, or IPv6 address.
    - example: `"1.1.1.1"`

### 4XX

Traceroute response failure.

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
  "result": {},
  "success": false
}
```

- `errors` (`diagnostics-traceroute.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`diagnostics-traceroute.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`diagnostics-traceroute.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`diagnostics-traceroute.response.4XX.messages.message`; string, required)
  - `documentation_url` (`diagnostics-traceroute.response.4XX.messages.documentation_url`; string, optional)
  - `source` (`diagnostics-traceroute.response.4XX.messages.source`; object, optional)
    - `pointer` (`diagnostics-traceroute.response.4XX.messages.source.pointer`; string, optional)
- `result` (`diagnostics-traceroute.response.4XX.result`; object, required, nullable)
- `success` (`diagnostics-traceroute.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/diagnostics/traceroutes/methods/create/index.md
