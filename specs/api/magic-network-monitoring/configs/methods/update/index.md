---
title: "Update an entire account configuration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update an entire account configuration

Path: API Reference › Magic Network Monitoring › Configs

`PUT /accounts/{account_id}/mnm/config`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/mnm/config`

Update an existing network monitoring configuration, requires the entire configuration to be updated at once.

Accepted token permissions (at least one required): `Magic Network Monitoring Admin`, `Magic Network Monitoring Config Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`magic-network-monitoring-configuration-update-an-entire-account-configuration.path.account_id`; string, required)
  - example: `"6f91088a406011ed95aed352566e8d4c"`

## Request body

_Required._

- `default_sampling` (`magic-network-monitoring-configuration-update-an-entire-account-configuration.default_sampling`; number, required) — Fallback sampling rate of flow messages being sent in packets per second. This should match the packet sampling rate configured on the router.
  - minimum: `1` · default: `1`
- `name` (`magic-network-monitoring-configuration-update-an-entire-account-configuration.name`; string, required) — The account name.
  - example: `"cloudflare user's account"`
- `router_ips` (`magic-network-monitoring-configuration-update-an-entire-account-configuration.router_ips`; array of string, optional)
- `warp_devices` (`magic-network-monitoring-configuration-update-an-entire-account-configuration.warp_devices`; array of object, optional)
  - `id` (`magic-network-monitoring-configuration-update-an-entire-account-configuration.warp_devices.id`; string, required) — Unique identifier for the warp device.
    - example: `"5360368d-b351-4791-abe1-93550dabd351"`
  - `name` (`magic-network-monitoring-configuration-update-an-entire-account-configuration.warp_devices.name`; string, required) — Name of the warp device.
    - example: `"My warp device"`
  - `router_ip` (`magic-network-monitoring-configuration-update-an-entire-account-configuration.warp_devices.router_ip`; string, required) — IPv4 CIDR of the router sourcing flow data associated with this warp device. Only /32 addresses are currently supported.
    - example: `"203.0.113.1"`

## Example request

```json
{
  "default_sampling": 1,
  "name": "cloudflare user's account",
  "router_ips": [
    "203.0.113.1"
  ],
  "warp_devices": [
    {
      "id": "5360368d-b351-4791-abe1-93550dabd351",
      "name": "My warp device",
      "router_ip": "203.0.113.1"
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf magic-network-monitoring configs update \
    --default-sampling <default-sampling> \
    --name <name>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/mnm/config \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"default_sampling":1,"name":"cloudflare user'"'"'s account"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const configuration = await client.magicNetworkMonitoring.configs.update({
  account_id: '6f91088a406011ed95aed352566e8d4c',
  default_sampling: 1,
  name: "cloudflare user's account",
});

console.log(configuration.default_sampling);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
configuration = client.magic_network_monitoring.configs.update(
    account_id="6f91088a406011ed95aed352566e8d4c",
    default_sampling=1,
    name="cloudflare user's account",
)
print(configuration.default_sampling)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/magic_network_monitoring"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIKey("144c9defac04969c7bfad8efaa8ea194"),
    option.WithAPIEmail("user@example.com"),
  )
  configuration, err := client.MagicNetworkMonitoring.Configs.Update(context.TODO(), magic_network_monitoring.ConfigUpdateParams{
    AccountID: cloudflare.F("6f91088a406011ed95aed352566e8d4c"),
    DefaultSampling: cloudflare.F(1.000000),
    Name: cloudflare.F("cloudflare user's account"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", configuration.DefaultSampling)
}

```

### Terraform

```terraform
resource "cloudflare_magic_network_monitoring_configuration" "example_magic_network_monitoring_configuration" {
  account_id = "6f91088a406011ed95aed352566e8d4c"
  default_sampling = 1
  name = "cloudflare user\'s account"
  router_ips = ["203.0.113.1"]
  warp_devices = [{
    id = "5360368d-b351-4791-abe1-93550dabd351"
    name = "My warp device"
    router_ip = "203.0.113.1"
  }]
}
```

## Responses

### 200

Update an entire account configuration response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "default_sampling": 1,
    "name": "cloudflare user's account",
    "router_ips": [
      "203.0.113.1"
    ],
    "warp_devices": [
      {
        "id": "5360368d-b351-4791-abe1-93550dabd351",
        "name": "My warp device",
        "router_ip": "203.0.113.1"
      }
    ]
  },
  "success": true
}
```

- `errors` (`magic-network-monitoring-configuration-update-an-entire-account-configuration.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`magic-network-monitoring-configuration-update-an-entire-account-configuration.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-network-monitoring-configuration-update-an-entire-account-configuration.response.200.errors.message`; string, required)
- `messages` (`magic-network-monitoring-configuration-update-an-entire-account-configuration.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`magic-network-monitoring-configuration-update-an-entire-account-configuration.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-network-monitoring-configuration-update-an-entire-account-configuration.response.200.messages.message`; string, required)
- `result` (`magic-network-monitoring-configuration-update-an-entire-account-configuration.response.200.result`; object, required)
  - `default_sampling` (`magic-network-monitoring-configuration-update-an-entire-account-configuration.response.200.result.default_sampling`; number, required) — Fallback sampling rate of flow messages being sent in packets per second. This should match the packet sampling rate configured on the router.
    - minimum: `1` · default: `1`
  - `name` (`magic-network-monitoring-configuration-update-an-entire-account-configuration.response.200.result.name`; string, required) — The account name.
    - example: `"cloudflare user's account"`
  - `router_ips` (`magic-network-monitoring-configuration-update-an-entire-account-configuration.response.200.result.router_ips`; array of string, required)
  - `warp_devices` (`magic-network-monitoring-configuration-update-an-entire-account-configuration.response.200.result.warp_devices`; array of object, required)
    - `id` (`magic-network-monitoring-configuration-update-an-entire-account-configuration.response.200.result.warp_devices.id`; string, required) — Unique identifier for the warp device.
      - example: `"5360368d-b351-4791-abe1-93550dabd351"`
    - `name` (`magic-network-monitoring-configuration-update-an-entire-account-configuration.response.200.result.warp_devices.name`; string, required) — Name of the warp device.
      - example: `"My warp device"`
    - `router_ip` (`magic-network-monitoring-configuration-update-an-entire-account-configuration.response.200.result.warp_devices.router_ip`; string, required) — IPv4 CIDR of the router sourcing flow data associated with this warp device. Only /32 addresses are currently supported.
      - example: `"203.0.113.1"`
- `success` (`magic-network-monitoring-configuration-update-an-entire-account-configuration.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Update an entire account configuration response failure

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

- `errors` (`magic-network-monitoring-configuration-update-an-entire-account-configuration.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`magic-network-monitoring-configuration-update-an-entire-account-configuration.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`magic-network-monitoring-configuration-update-an-entire-account-configuration.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`magic-network-monitoring-configuration-update-an-entire-account-configuration.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-network-monitoring/configs/methods/update/index.md
