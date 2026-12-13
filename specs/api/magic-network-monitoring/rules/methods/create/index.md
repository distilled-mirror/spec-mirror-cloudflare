---
title: "Create rules"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create rules

Path: API Reference › Magic Network Monitoring › Rules

`POST /accounts/{account_id}/mnm/rules`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/mnm/rules`

Create network monitoring rules for account. Currently only supports creating a single rule per API request.

Accepted token permissions (at least one required): `Magic Network Monitoring Admin`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`magic-network-monitoring-rules-create-rules.path.account_id`; string, required)
  - example: `"6f91088a406011ed95aed352566e8d4c"`

## Request body

_Required._

- `automatic_advertisement` (`magic-network-monitoring-rules-create-rules.automatic_advertisement`; boolean, required, nullable) — Toggle on if you would like Cloudflare to automatically advertise the IP Prefixes within the rule via Magic Transit when the rule is triggered. Only available for users of Magic Transit.
  - example: `"false"`
- `name` (`magic-network-monitoring-rules-create-rules.name`; string, required) — The name of the rule. Must be unique. Supports characters A-Z, a-z, 0-9, underscore (_), dash (-), period (.), and tilde (~). You can’t have a space in the rule name. Max 256 characters.
  - example: `"my_rule_1"`
- `prefixes` (`magic-network-monitoring-rules-create-rules.prefixes`; array of string, required)
- `type` (`magic-network-monitoring-rules-create-rules.type`; string, required) — MNM rule type.
  - one of `"threshold"`, `"zscore"`, `"advanced_ddos"` · example: `"zscore"`
- `bandwidth_threshold` (`magic-network-monitoring-rules-create-rules.bandwidth_threshold`; number, optional) — The number of bits per second for the rule. When this value is exceeded for the set duration, an alert notification is sent. Minimum of 1 and no maximum.
  - minimum: `1` · example: `1000`
- `duration` (`magic-network-monitoring-rules-create-rules.duration`; string, optional) — The amount of time that the rule threshold must be exceeded to send an alert notification. The final value must be equivalent to one of the following 8 values ["1m","5m","10m","15m","20m","30m","45m","60m"].
  - one of `"1m"`, `"5m"`, `"10m"`, `"15m"`, `"20m"`, `"30m"`, `"45m"`, `"60m"` · default: `"1m"` · example: `"300s"`
- `packet_threshold` (`magic-network-monitoring-rules-create-rules.packet_threshold`; number, optional) — The number of packets per second for the rule. When this value is exceeded for the set duration, an alert notification is sent. Minimum of 1 and no maximum.
  - minimum: `1` · example: `10000`
- `prefix_match` (`magic-network-monitoring-rules-create-rules.prefix_match`; string, optional, nullable) — Prefix match type to be applied for a prefix auto advertisement when using an advanced_ddos rule.
  - one of `"exact"`, `"subnet"`, `"supernet"` · example: `"exact"`
- `zscore_sensitivity` (`magic-network-monitoring-rules-create-rules.zscore_sensitivity`; string, optional, nullable) — Level of sensitivity set for zscore rules.
  - one of `"low"`, `"medium"`, `"high"` · example: `"high"`
- `zscore_target` (`magic-network-monitoring-rules-create-rules.zscore_target`; string, optional, nullable) — Target of the zscore rule analysis.
  - one of `"bits"`, `"packets"` · example: `"bits"`

## Example request

```json
{
  "automatic_advertisement": "false",
  "bandwidth_threshold": 1000,
  "duration": "300s",
  "name": "my_rule_1",
  "packet_threshold": 10000,
  "prefix_match": "exact",
  "prefixes": [
    "203.0.113.1/32"
  ],
  "type": "zscore",
  "zscore_sensitivity": "high",
  "zscore_target": "bits"
}
```

## Code samples

### cf CLI

```cf
cf magic-network-monitoring rules create \
    --automatic-advertisement \
    --name <name> \
    --prefixes <prefixes> \
    --type <type>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/mnm/rules \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"automatic_advertisement":"false","name":"my_rule_1","prefixes":["203.0.113.1/32"],"type":"zscore"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const magicNetworkMonitoringRule = await client.magicNetworkMonitoring.rules.create({
  account_id: '6f91088a406011ed95aed352566e8d4c',
  automatic_advertisement: true,
  name: 'my_rule_1',
  prefixes: ['203.0.113.1/32'],
  type: 'zscore',
});

console.log(magicNetworkMonitoringRule.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
magic_network_monitoring_rule = client.magic_network_monitoring.rules.create(
    account_id="6f91088a406011ed95aed352566e8d4c",
    automatic_advertisement=True,
    name="my_rule_1",
    prefixes=["203.0.113.1/32"],
    type="zscore",
)
print(magic_network_monitoring_rule.id)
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
  magicNetworkMonitoringRule, err := client.MagicNetworkMonitoring.Rules.New(context.TODO(), magic_network_monitoring.RuleNewParams{
    AccountID: cloudflare.F("6f91088a406011ed95aed352566e8d4c"),
    AutomaticAdvertisement: cloudflare.F(true),
    Name: cloudflare.F("my_rule_1"),
    Prefixes: cloudflare.F([]string{"203.0.113.1/32"}),
    Type: cloudflare.F(magic_network_monitoring.RuleNewParamsTypeZscore),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", magicNetworkMonitoringRule.ID)
}

```

### Terraform

```terraform
resource "cloudflare_magic_network_monitoring_rule" "example_magic_network_monitoring_rule" {
  account_id = "6f91088a406011ed95aed352566e8d4c"
  automatic_advertisement = true
  name = "my_rule_1"
  prefixes = ["203.0.113.1/32"]
  type = "zscore"
  bandwidth_threshold = 1000
  duration = "1m"
  packet_threshold = 10000
  prefix_match = "exact"
  zscore_sensitivity = "high"
  zscore_target = "bits"
}

# Import an existing cloudflare_magic_network_monitoring_rule:
# terraform import cloudflare_magic_network_monitoring_rule.example '<account_id>/<rule_id>'
```

## Responses

### 200

Create rules response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "automatic_advertisement": "false",
    "bandwidth_threshold": 1000,
    "duration": "300s",
    "id": "2890e6fa406311ed9b5a23f70f6fb8cf",
    "name": "my_rule_1",
    "packet_threshold": 10000,
    "prefix_match": "exact",
    "prefixes": [
      "203.0.113.1/32"
    ],
    "type": "zscore",
    "zscore_sensitivity": "high",
    "zscore_target": "bits"
  },
  "success": true
}
```

- `errors` (`magic-network-monitoring-rules-create-rules.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`magic-network-monitoring-rules-create-rules.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-network-monitoring-rules-create-rules.response.200.errors.message`; string, required)
- `messages` (`magic-network-monitoring-rules-create-rules.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`magic-network-monitoring-rules-create-rules.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-network-monitoring-rules-create-rules.response.200.messages.message`; string, required)
- `result` (`magic-network-monitoring-rules-create-rules.response.200.result`; object, required, nullable)
  - `automatic_advertisement` (`magic-network-monitoring-rules-create-rules.response.200.result.automatic_advertisement`; boolean, required, nullable) — Toggle on if you would like Cloudflare to automatically advertise the IP Prefixes within the rule via Magic Transit when the rule is triggered. Only available for users of Magic Transit.
    - example: `"false"`
  - `id` (`magic-network-monitoring-rules-create-rules.response.200.result.id`; string, required) — The id of the rule. Must be unique.
    - example: `"2890e6fa406311ed9b5a23f70f6fb8cf"`
  - `name` (`magic-network-monitoring-rules-create-rules.response.200.result.name`; string, required) — The name of the rule. Must be unique. Supports characters A-Z, a-z, 0-9, underscore (_), dash (-), period (.), and tilde (~). You can’t have a space in the rule name. Max 256 characters.
    - example: `"my_rule_1"`
  - `prefixes` (`magic-network-monitoring-rules-create-rules.response.200.result.prefixes`; array of string, required)
  - `type` (`magic-network-monitoring-rules-create-rules.response.200.result.type`; string, required) — MNM rule type.
    - one of `"threshold"`, `"zscore"`, `"advanced_ddos"` · example: `"zscore"`
  - `bandwidth_threshold` (`magic-network-monitoring-rules-create-rules.response.200.result.bandwidth_threshold`; number, optional) — The number of bits per second for the rule. When this value is exceeded for the set duration, an alert notification is sent. Minimum of 1 and no maximum.
    - minimum: `1` · example: `1000`
  - `duration` (`magic-network-monitoring-rules-create-rules.response.200.result.duration`; string, optional) — The amount of time that the rule threshold must be exceeded to send an alert notification. The final value must be equivalent to one of the following 8 values ["1m","5m","10m","15m","20m","30m","45m","60m"].
    - one of `"1m"`, `"5m"`, `"10m"`, `"15m"`, `"20m"`, `"30m"`, `"45m"`, `"60m"` · default: `"1m"` · example: `"300s"`
  - `packet_threshold` (`magic-network-monitoring-rules-create-rules.response.200.result.packet_threshold`; number, optional) — The number of packets per second for the rule. When this value is exceeded for the set duration, an alert notification is sent. Minimum of 1 and no maximum.
    - minimum: `1` · example: `10000`
  - `prefix_match` (`magic-network-monitoring-rules-create-rules.response.200.result.prefix_match`; string, optional, nullable) — Prefix match type to be applied for a prefix auto advertisement when using an advanced_ddos rule.
    - one of `"exact"`, `"subnet"`, `"supernet"` · example: `"exact"`
  - `zscore_sensitivity` (`magic-network-monitoring-rules-create-rules.response.200.result.zscore_sensitivity`; string, optional, nullable) — Level of sensitivity set for zscore rules.
    - one of `"low"`, `"medium"`, `"high"` · example: `"high"`
  - `zscore_target` (`magic-network-monitoring-rules-create-rules.response.200.result.zscore_target`; string, optional, nullable) — Target of the zscore rule analysis.
    - one of `"bits"`, `"packets"` · example: `"bits"`
- `success` (`magic-network-monitoring-rules-create-rules.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Create rules response failure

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

- `errors` (`magic-network-monitoring-rules-create-rules.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`magic-network-monitoring-rules-create-rules.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`magic-network-monitoring-rules-create-rules.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`magic-network-monitoring-rules-create-rules.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-network-monitoring/rules/methods/create/index.md
