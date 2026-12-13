---
title: "Update SYN Protection rule."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update SYN Protection rule.

Path: API Reference › Magic Transit › Advanced TCP Protection › Configs › SYN › Protection › Rules

`PATCH /accounts/{account_id}/magic/advanced_tcp_protection/configs/syn_protection/rules/{rule_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/advanced_tcp_protection/configs/syn_protection/rules/{rule_id}`

Update a SYN Protection rule specified by the given UUID.

Accepted token permissions (at least one required): `DDoS Protection Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`updateSynProtectionRule.path.account_id`; string, required) — The ID of the account.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `rule_id` (`updateSynProtectionRule.path.rule_id`; string, required) — The UUID of the SYN Protection rule to update.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Request body

_Required._

The fields to update on the SYN Protection rule.

- `burst_sensitivity` (`updateSynProtectionRule.burst_sensitivity`; string, optional) — The new burst sensitivity. Optional. Must be one of 'low', 'medium', 'high'.
- `mitigation_type` (`updateSynProtectionRule.mitigation_type`; string, optional) — The new mitigation type. Optional. Must be one of 'challenge' or 'retransmit'.
- `mode` (`updateSynProtectionRule.mode`; string, optional) — The new mode for SYN Protection. Optional. Must be one of 'enabled', 'disabled', 'monitoring'.
- `rate_sensitivity` (`updateSynProtectionRule.rate_sensitivity`; string, optional) — The new rate sensitivity. Optional. Must be one of 'low', 'medium', 'high'.

## Example request

```json
{
  "burst_sensitivity": "string",
  "mitigation_type": "string",
  "mode": "string",
  "rate_sensitivity": "string"
}
```

## Code samples

### cf CLI

```cf
cf magic-transit advanced-tcp-protection configs syn protection rules update <rule-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/advanced_tcp_protection/configs/syn_protection/rules/$RULE_ID \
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

const response = await client.DDoSProtection.advancedTCPProtection.synProtection.rules.items.edit(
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
response = client.ddos_protection.advanced_tcp_protection.syn_protection.rules.items.edit(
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
  response, err := client.DDoSProtection.AdvancedTCPProtection.SynProtection.Rules.Items.Edit(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    ddos_protection.AdvancedTCPProtectionSynProtectionRuleItemEditParams{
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

Update SYN Protection rule response.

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
    "mitigation_type": "string",
    "mode": "string",
    "modified_on": "2019-08-24T14:15:22Z",
    "name": "string",
    "rate_sensitivity": "string",
    "scope": "string"
  }
}
```

- `errors` (`updateSynProtectionRule.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`updateSynProtectionRule.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`updateSynProtectionRule.response.200.errors.message`; string, required)
  - `documentation_url` (`updateSynProtectionRule.response.200.errors.documentation_url`; string, optional)
  - `source` (`updateSynProtectionRule.response.200.errors.source`; object, optional)
    - `pointer` (`updateSynProtectionRule.response.200.errors.source.pointer`; string, optional)
- `messages` (`updateSynProtectionRule.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`updateSynProtectionRule.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`updateSynProtectionRule.response.200.messages.message`; string, required)
  - `documentation_url` (`updateSynProtectionRule.response.200.messages.documentation_url`; string, optional)
  - `source` (`updateSynProtectionRule.response.200.messages.source`; object, optional)
    - `pointer` (`updateSynProtectionRule.response.200.messages.source.pointer`; string, optional)
- `success` (`updateSynProtectionRule.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`updateSynProtectionRule.response.200.result`; object, optional)
  - `burst_sensitivity` (`updateSynProtectionRule.response.200.result.burst_sensitivity`; string, required) — The burst sensitivity. Must be one of 'low', 'medium', 'high'.
  - `created_on` (`updateSynProtectionRule.response.200.result.created_on`; string, required) — The creation timestamp of the SYN Protection rule.
    - format: `date-time`
  - `id` (`updateSynProtectionRule.response.200.result.id`; string, required) — The unique ID of the SYN Protection rule.
  - `mitigation_type` (`updateSynProtectionRule.response.200.result.mitigation_type`; string, required) — The type of mitigation for SYN Protection. Must be one of 'challenge' or 'retransmit'.
  - `mode` (`updateSynProtectionRule.response.200.result.mode`; string, required) — The mode for SYN Protection. Must be one of 'enabled', 'disabled', 'monitoring'.
  - `modified_on` (`updateSynProtectionRule.response.200.result.modified_on`; string, required) — The last modification timestamp of the SYN Protection rule.
    - format: `date-time`
  - `name` (`updateSynProtectionRule.response.200.result.name`; string, required) — The name of the SYN Protection rule. Value is relative to the 'scope' setting. For 'global' scope, name should be 'global'. For either the 'region' or 'datacenter' scope, name should be the actual name of the region or datacenter, e.g., 'wnam' or 'lax'.
  - `rate_sensitivity` (`updateSynProtectionRule.response.200.result.rate_sensitivity`; string, required) — The rate sensitivity. Must be one of 'low', 'medium', 'high'.
  - `scope` (`updateSynProtectionRule.response.200.result.scope`; string, required) — The scope for the SYN Protection rule. Must be one of 'global', 'region', or 'datacenter'.

### 4XX

Update SYN Protection rule failure.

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

- `errors` (`updateSynProtectionRule.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`updateSynProtectionRule.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`updateSynProtectionRule.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`updateSynProtectionRule.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/advanced-tcp-protection/configs/syn/protection/rules/methods/update/index.md
