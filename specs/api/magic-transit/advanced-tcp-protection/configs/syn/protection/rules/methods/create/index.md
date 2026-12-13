---
title: "Create SYN Protection rule."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create SYN Protection rule.

Path: API Reference › Magic Transit › Advanced TCP Protection › Configs › SYN › Protection › Rules

`POST /accounts/{account_id}/magic/advanced_tcp_protection/configs/syn_protection/rules`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/advanced_tcp_protection/configs/syn_protection/rules`

Create a SYN Protection rule for an account.

Accepted token permissions (at least one required): `DDoS Protection Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`createSynProtectionRule.path.account_id`; string, required) — The ID of the account.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

The new SYN Protection rule to add.

- `burst_sensitivity` (`createSynProtectionRule.burst_sensitivity`; string, required) — The burst sensitivity. Must be one of 'low', 'medium', 'high'.
- `mode` (`createSynProtectionRule.mode`; string, required) — The mode for SYN Protection. Must be one of 'enabled', 'disabled', 'monitoring'.
- `name` (`createSynProtectionRule.name`; string, required) — The name of the SYN Protection rule. Value is relative to the 'scope' setting. For 'global' scope, name should be 'global'. For either the 'region' or 'datacenter' scope, name should be the actual name of the region or datacenter, e.g., 'wnam' or 'lax'.
- `rate_sensitivity` (`createSynProtectionRule.rate_sensitivity`; string, required) — The rate sensitivity. Must be one of 'low', 'medium', 'high'.
- `scope` (`createSynProtectionRule.scope`; string, required) — The scope for the SYN Protection rule. Must be one of 'global', 'region', or 'datacenter'.
- `mitigation_type` (`createSynProtectionRule.mitigation_type`; string, optional) — The type of mitigation. Must be one of 'challenge' or 'retransmit'. Optional. Defaults to 'challenge'.

## Example request

```json
{
  "burst_sensitivity": "string",
  "mitigation_type": "string",
  "mode": "string",
  "name": "string",
  "rate_sensitivity": "string",
  "scope": "string"
}
```

## Code samples

### cf CLI

```cf
cf magic-transit advanced-tcp-protection configs syn protection rules create \
    --burst-sensitivity <burst-sensitivity> \
    --protection-mode <protection-mode> \
    --name <name> \
    --rate-sensitivity <rate-sensitivity> \
    --scope <scope>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/advanced_tcp_protection/configs/syn_protection/rules \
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

const rule = await client.DDoSProtection.advancedTCPProtection.synProtection.rules.create({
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
rule = client.ddos_protection.advanced_tcp_protection.syn_protection.rules.create(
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
  rule, err := client.DDoSProtection.AdvancedTCPProtection.SynProtection.Rules.New(context.TODO(), ddos_protection.AdvancedTCPProtectionSynProtectionRuleNewParams{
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

Create SYN Protection rule response.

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

- `errors` (`createSynProtectionRule.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`createSynProtectionRule.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`createSynProtectionRule.response.200.errors.message`; string, required)
  - `documentation_url` (`createSynProtectionRule.response.200.errors.documentation_url`; string, optional)
  - `source` (`createSynProtectionRule.response.200.errors.source`; object, optional)
    - `pointer` (`createSynProtectionRule.response.200.errors.source.pointer`; string, optional)
- `messages` (`createSynProtectionRule.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`createSynProtectionRule.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`createSynProtectionRule.response.200.messages.message`; string, required)
  - `documentation_url` (`createSynProtectionRule.response.200.messages.documentation_url`; string, optional)
  - `source` (`createSynProtectionRule.response.200.messages.source`; object, optional)
    - `pointer` (`createSynProtectionRule.response.200.messages.source.pointer`; string, optional)
- `success` (`createSynProtectionRule.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`createSynProtectionRule.response.200.result`; object, optional)
  - `burst_sensitivity` (`createSynProtectionRule.response.200.result.burst_sensitivity`; string, required) — The burst sensitivity. Must be one of 'low', 'medium', 'high'.
  - `created_on` (`createSynProtectionRule.response.200.result.created_on`; string, required) — The creation timestamp of the SYN Protection rule.
    - format: `date-time`
  - `id` (`createSynProtectionRule.response.200.result.id`; string, required) — The unique ID of the SYN Protection rule.
  - `mitigation_type` (`createSynProtectionRule.response.200.result.mitigation_type`; string, required) — The type of mitigation for SYN Protection. Must be one of 'challenge' or 'retransmit'.
  - `mode` (`createSynProtectionRule.response.200.result.mode`; string, required) — The mode for SYN Protection. Must be one of 'enabled', 'disabled', 'monitoring'.
  - `modified_on` (`createSynProtectionRule.response.200.result.modified_on`; string, required) — The last modification timestamp of the SYN Protection rule.
    - format: `date-time`
  - `name` (`createSynProtectionRule.response.200.result.name`; string, required) — The name of the SYN Protection rule. Value is relative to the 'scope' setting. For 'global' scope, name should be 'global'. For either the 'region' or 'datacenter' scope, name should be the actual name of the region or datacenter, e.g., 'wnam' or 'lax'.
  - `rate_sensitivity` (`createSynProtectionRule.response.200.result.rate_sensitivity`; string, required) — The rate sensitivity. Must be one of 'low', 'medium', 'high'.
  - `scope` (`createSynProtectionRule.response.200.result.scope`; string, required) — The scope for the SYN Protection rule. Must be one of 'global', 'region', or 'datacenter'.

### 4XX

Create SYN Protection rule failure.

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

- `errors` (`createSynProtectionRule.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`createSynProtectionRule.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`createSynProtectionRule.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`createSynProtectionRule.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/advanced-tcp-protection/configs/syn/protection/rules/methods/create/index.md
