---
title: "Create TCP Flow Protection rule."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create TCP Flow Protection rule.

Path: API Reference › Magic Transit › Advanced TCP Protection › Configs › TCP › Flow › Protection › Rules

`POST /accounts/{account_id}/magic/advanced_tcp_protection/configs/tcp_flow_protection/rules`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/advanced_tcp_protection/configs/tcp_flow_protection/rules`

Create a TCP Flow Protection rule for an account.

Accepted token permissions (at least one required): `DDoS Protection Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`createTcpFlowProtectionRule.path.account_id`; string, required) — The ID of the account.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

The new TCP Flow Protection rule.

- `burst_sensitivity` (`createTcpFlowProtectionRule.burst_sensitivity`; string, required) — The burst sensitivity. Must be one of 'low', 'medium', 'high'.
- `mode` (`createTcpFlowProtectionRule.mode`; string, required) — The mode for the TCP Flow Protection. Must be one of 'enabled', 'disabled', 'monitoring'.
- `name` (`createTcpFlowProtectionRule.name`; string, required) — The name of the TCP Flow Protection rule. Value is relative to the 'scope' setting. For 'global' scope, name should be 'global'. For either the 'region' or 'datacenter' scope, name should be the actual name of the region or datacenter, e.g., 'wnam' or 'lax'.
- `rate_sensitivity` (`createTcpFlowProtectionRule.rate_sensitivity`; string, required) — The rate sensitivity. Must be one of 'low', 'medium', 'high'.
- `scope` (`createTcpFlowProtectionRule.scope`; string, required) — The scope for the TCP Flow Protection rule.

## Example request

```json
{
  "burst_sensitivity": "string",
  "mode": "string",
  "name": "string",
  "rate_sensitivity": "string",
  "scope": "string"
}
```

## Code samples

### cf CLI

```cf
cf magic-transit advanced-tcp-protection configs tcp flow protection rules create \
    --burst-sensitivity <burst-sensitivity> \
    --protection-mode <protection-mode> \
    --name <name> \
    --rate-sensitivity <rate-sensitivity> \
    --scope <scope>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/advanced_tcp_protection/configs/tcp_flow_protection/rules \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"burst_sensitivity":"<burst_sensitivity>","mode":"<mode>","name":"<name>","rate_sensitivity":"<rate_sensitivity>","scope":"<scope>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const rule = await client.DDoSProtection.advancedTCPProtection.tcpFlowProtection.rules.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  burst_sensitivity: 'burst_sensitivity',
  mode: 'mode',
  name: 'name',
  rate_sensitivity: 'rate_sensitivity',
  scope: 'scope',
});

console.log(rule.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
rule = client.ddos_protection.advanced_tcp_protection.tcp_flow_protection.rules.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    burst_sensitivity="burst_sensitivity",
    mode="mode",
    name="name",
    rate_sensitivity="rate_sensitivity",
    scope="scope",
)
print(rule.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/ddos_protection"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  rule, err := client.DDoSProtection.AdvancedTCPProtection.TCPFlowProtection.Rules.New(context.TODO(), ddos_protection.AdvancedTCPProtectionTCPFlowProtectionRuleNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    BurstSensitivity: cloudflare.F("burst_sensitivity"),
    Mode: cloudflare.F("mode"),
    Name: cloudflare.F("name"),
    RateSensitivity: cloudflare.F("rate_sensitivity"),
    Scope: cloudflare.F("scope"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", rule.ID)
}

```

## Responses

### 200

Create TCP Flow Protection rule response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "burst_sensitivity": "string",
    "created_on": "2019-08-24T14:15:22Z",
    "id": "string",
    "mode": "string",
    "modified_on": "2019-08-24T14:15:22Z",
    "name": "string",
    "rate_sensitivity": "string",
    "scope": "string"
  }
}
```

- `errors` (`createTcpFlowProtectionRule.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`createTcpFlowProtectionRule.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`createTcpFlowProtectionRule.response.200.errors.message`; string, required)
  - `documentation_url` (`createTcpFlowProtectionRule.response.200.errors.documentation_url`; string, optional)
  - `source` (`createTcpFlowProtectionRule.response.200.errors.source`; object, optional)
    - `pointer` (`createTcpFlowProtectionRule.response.200.errors.source.pointer`; string, optional)
- `messages` (`createTcpFlowProtectionRule.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`createTcpFlowProtectionRule.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`createTcpFlowProtectionRule.response.200.messages.message`; string, required)
  - `documentation_url` (`createTcpFlowProtectionRule.response.200.messages.documentation_url`; string, optional)
  - `source` (`createTcpFlowProtectionRule.response.200.messages.source`; object, optional)
    - `pointer` (`createTcpFlowProtectionRule.response.200.messages.source.pointer`; string, optional)
- `success` (`createTcpFlowProtectionRule.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`createTcpFlowProtectionRule.response.200.result`; object, optional)
  - `burst_sensitivity` (`createTcpFlowProtectionRule.response.200.result.burst_sensitivity`; string, required) — The burst sensitivity. Must be one of 'low', 'medium', 'high'.
  - `created_on` (`createTcpFlowProtectionRule.response.200.result.created_on`; string, required) — The creation timestamp of the TCP Flow Protection rule.
    - format: `date-time`
  - `id` (`createTcpFlowProtectionRule.response.200.result.id`; string, required) — The unique ID of the TCP Flow Protection rule.
  - `mode` (`createTcpFlowProtectionRule.response.200.result.mode`; string, required) — The mode for TCP Flow Protection. Must be one of 'enabled', 'disabled', 'monitoring'.
  - `modified_on` (`createTcpFlowProtectionRule.response.200.result.modified_on`; string, required) — The last modification timestamp of the TCP Flow Protection rule.
    - format: `date-time`
  - `name` (`createTcpFlowProtectionRule.response.200.result.name`; string, required) — The name of the TCP Flow Protection rule. Value is relative to the 'scope' setting. For 'global' scope, name should be 'global'. For either the 'region' or 'datacenter' scope, name should be the actual name of the region or datacenter, e.g., 'wnam' or 'lax'.
  - `rate_sensitivity` (`createTcpFlowProtectionRule.response.200.result.rate_sensitivity`; string, required) — The rate sensitivity. Must be one of 'low', 'medium', 'high'.
  - `scope` (`createTcpFlowProtectionRule.response.200.result.scope`; string, required) — The scope for the TCP Flow Protection rule. Must be one of 'global', 'region', or 'datacenter'.

### 4XX

Create TCP Flow Protection rule failure.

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

- `errors` (`createTcpFlowProtectionRule.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`createTcpFlowProtectionRule.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`createTcpFlowProtectionRule.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`createTcpFlowProtectionRule.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/advanced-tcp-protection/configs/tcp/flow/protection/rules/methods/create/index.md
