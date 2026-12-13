---
title: "Update TCP Flow Protection rule."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update TCP Flow Protection rule.

Path: API Reference › Magic Transit › Advanced TCP Protection › Configs › TCP › Flow › Protection › Rules

`PATCH /accounts/{account_id}/magic/advanced_tcp_protection/configs/tcp_flow_protection/rules/{rule_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/advanced_tcp_protection/configs/tcp_flow_protection/rules/{rule_id}`

Update a TCP Flow Protection rule specified by the given UUID.

Accepted token permissions (at least one required): `DDoS Protection Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`updateTcpFlowProtectionRule.path.account_id`; string, required) — The ID of the account.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `rule_id` (`updateTcpFlowProtectionRule.path.rule_id`; string, required) — The UUID of the TCP Flow Protection rule to update.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Request body

_Required._

The updates to apply to the TCP Flow Protection rule.

- `burst_sensitivity` (`updateTcpFlowProtectionRule.burst_sensitivity`; string, optional) — The new burst sensitivity. Optional. Must be one of 'low', 'medium', 'high'.
- `mode` (`updateTcpFlowProtectionRule.mode`; string, optional) — The new mode for TCP Flow Protection. Optional. Must be one of 'enabled', 'disabled', 'monitoring'.
- `rate_sensitivity` (`updateTcpFlowProtectionRule.rate_sensitivity`; string, optional) — The new rate sensitivity. Optional. Must be one of 'low', 'medium', 'high'.

## Example request

```json
{
  "burst_sensitivity": "string",
  "mode": "string",
  "rate_sensitivity": "string"
}
```

## Code samples

### cf CLI

```cf
cf magic-transit advanced-tcp-protection configs tcp flow protection rules update <rule-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/advanced_tcp_protection/configs/tcp_flow_protection/rules/$RULE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response =
  await client.DDoSProtection.advancedTCPProtection.tcpFlowProtection.rules.items.edit(
    'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
    { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
  );

console.log(response.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.ddos_protection.advanced_tcp_protection.tcp_flow_protection.rules.items.edit(
    rule_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response.id)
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
  response, err := client.DDoSProtection.AdvancedTCPProtection.TCPFlowProtection.Rules.Items.Edit(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    ddos_protection.AdvancedTCPProtectionTCPFlowProtectionRuleItemEditParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ID)
}

```

## Responses

### 200

Update TCP Flow Protection rule response.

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

- `errors` (`updateTcpFlowProtectionRule.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`updateTcpFlowProtectionRule.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`updateTcpFlowProtectionRule.response.200.errors.message`; string, required)
  - `documentation_url` (`updateTcpFlowProtectionRule.response.200.errors.documentation_url`; string, optional)
  - `source` (`updateTcpFlowProtectionRule.response.200.errors.source`; object, optional)
    - `pointer` (`updateTcpFlowProtectionRule.response.200.errors.source.pointer`; string, optional)
- `messages` (`updateTcpFlowProtectionRule.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`updateTcpFlowProtectionRule.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`updateTcpFlowProtectionRule.response.200.messages.message`; string, required)
  - `documentation_url` (`updateTcpFlowProtectionRule.response.200.messages.documentation_url`; string, optional)
  - `source` (`updateTcpFlowProtectionRule.response.200.messages.source`; object, optional)
    - `pointer` (`updateTcpFlowProtectionRule.response.200.messages.source.pointer`; string, optional)
- `success` (`updateTcpFlowProtectionRule.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`updateTcpFlowProtectionRule.response.200.result`; object, optional)
  - `burst_sensitivity` (`updateTcpFlowProtectionRule.response.200.result.burst_sensitivity`; string, required) — The burst sensitivity. Must be one of 'low', 'medium', 'high'.
  - `created_on` (`updateTcpFlowProtectionRule.response.200.result.created_on`; string, required) — The creation timestamp of the TCP Flow Protection rule.
    - format: `date-time`
  - `id` (`updateTcpFlowProtectionRule.response.200.result.id`; string, required) — The unique ID of the TCP Flow Protection rule.
  - `mode` (`updateTcpFlowProtectionRule.response.200.result.mode`; string, required) — The mode for TCP Flow Protection. Must be one of 'enabled', 'disabled', 'monitoring'.
  - `modified_on` (`updateTcpFlowProtectionRule.response.200.result.modified_on`; string, required) — The last modification timestamp of the TCP Flow Protection rule.
    - format: `date-time`
  - `name` (`updateTcpFlowProtectionRule.response.200.result.name`; string, required) — The name of the TCP Flow Protection rule. Value is relative to the 'scope' setting. For 'global' scope, name should be 'global'. For either the 'region' or 'datacenter' scope, name should be the actual name of the region or datacenter, e.g., 'wnam' or 'lax'.
  - `rate_sensitivity` (`updateTcpFlowProtectionRule.response.200.result.rate_sensitivity`; string, required) — The rate sensitivity. Must be one of 'low', 'medium', 'high'.
  - `scope` (`updateTcpFlowProtectionRule.response.200.result.scope`; string, required) — The scope for the TCP Flow Protection rule. Must be one of 'global', 'region', or 'datacenter'.

### 4XX

Update TCP Flow Protection rule failure.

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

- `errors` (`updateTcpFlowProtectionRule.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`updateTcpFlowProtectionRule.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`updateTcpFlowProtectionRule.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`updateTcpFlowProtectionRule.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/advanced-tcp-protection/configs/tcp/flow/protection/rules/methods/update/index.md
