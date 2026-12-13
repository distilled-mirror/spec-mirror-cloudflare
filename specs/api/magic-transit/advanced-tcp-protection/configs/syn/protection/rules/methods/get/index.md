---
title: "Get SYN Protection rule."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get SYN Protection rule.

Path: API Reference › Magic Transit › Advanced TCP Protection › Configs › SYN › Protection › Rules

`GET /accounts/{account_id}/magic/advanced_tcp_protection/configs/syn_protection/rules/{rule_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/advanced_tcp_protection/configs/syn_protection/rules/{rule_id}`

Get a SYN Protection rule specified by the given UUID.

Accepted token permissions (at least one required): `DDoS Protection Write`, `DDoS Protection Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`getSynProtectionRule.path.account_id`; string, required) — The ID of the account.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `rule_id` (`getSynProtectionRule.path.rule_id`; string, required) — The UUID of the SYN Protection rule.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Code samples

### cf CLI

```cf
cf magic-transit advanced-tcp-protection configs syn protection rules get <rule-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/advanced_tcp_protection/configs/syn_protection/rules/$RULE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const item = await client.DDoSProtection.advancedTCPProtection.synProtection.rules.items.get(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(item.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
item = client.ddos_protection.advanced_tcp_protection.syn_protection.rules.items.get(
    rule_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(item.id)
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
  item, err := client.DDoSProtection.AdvancedTCPProtection.SynProtection.Rules.Items.Get(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    ddos_protection.AdvancedTCPProtectionSynProtectionRuleItemGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", item.ID)
}

```

## Responses

### 200

Get SYN Protection rule response.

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

- `errors` (`getSynProtectionRule.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`getSynProtectionRule.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`getSynProtectionRule.response.200.errors.message`; string, required)
  - `documentation_url` (`getSynProtectionRule.response.200.errors.documentation_url`; string, optional)
  - `source` (`getSynProtectionRule.response.200.errors.source`; object, optional)
    - `pointer` (`getSynProtectionRule.response.200.errors.source.pointer`; string, optional)
- `messages` (`getSynProtectionRule.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`getSynProtectionRule.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`getSynProtectionRule.response.200.messages.message`; string, required)
  - `documentation_url` (`getSynProtectionRule.response.200.messages.documentation_url`; string, optional)
  - `source` (`getSynProtectionRule.response.200.messages.source`; object, optional)
    - `pointer` (`getSynProtectionRule.response.200.messages.source.pointer`; string, optional)
- `success` (`getSynProtectionRule.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`getSynProtectionRule.response.200.result`; object, optional)
  - `burst_sensitivity` (`getSynProtectionRule.response.200.result.burst_sensitivity`; string, required) — The burst sensitivity. Must be one of 'low', 'medium', 'high'.
  - `created_on` (`getSynProtectionRule.response.200.result.created_on`; string, required) — The creation timestamp of the SYN Protection rule.
    - format: `date-time`
  - `id` (`getSynProtectionRule.response.200.result.id`; string, required) — The unique ID of the SYN Protection rule.
  - `mitigation_type` (`getSynProtectionRule.response.200.result.mitigation_type`; string, required) — The type of mitigation for SYN Protection. Must be one of 'challenge' or 'retransmit'.
  - `mode` (`getSynProtectionRule.response.200.result.mode`; string, required) — The mode for SYN Protection. Must be one of 'enabled', 'disabled', 'monitoring'.
  - `modified_on` (`getSynProtectionRule.response.200.result.modified_on`; string, required) — The last modification timestamp of the SYN Protection rule.
    - format: `date-time`
  - `name` (`getSynProtectionRule.response.200.result.name`; string, required) — The name of the SYN Protection rule. Value is relative to the 'scope' setting. For 'global' scope, name should be 'global'. For either the 'region' or 'datacenter' scope, name should be the actual name of the region or datacenter, e.g., 'wnam' or 'lax'.
  - `rate_sensitivity` (`getSynProtectionRule.response.200.result.rate_sensitivity`; string, required) — The rate sensitivity. Must be one of 'low', 'medium', 'high'.
  - `scope` (`getSynProtectionRule.response.200.result.scope`; string, required) — The scope for the SYN Protection rule. Must be one of 'global', 'region', or 'datacenter'.

### 4XX

Get SYN Protection rule failure.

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

- `errors` (`getSynProtectionRule.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`getSynProtectionRule.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`getSynProtectionRule.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`getSynProtectionRule.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/advanced-tcp-protection/configs/syn/protection/rules/methods/get/index.md
