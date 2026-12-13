---
title: "Create email scanner rule"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create email scanner rule

Path: API Reference › Zero Trust › DLP › Email › Rules

`POST /accounts/{account_id}/dlp/email/rules`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/email/rules`

Creates a new DLP email scanning rule that defines what content patterns to detect in email messages and what actions to take.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-email-scanner-create-rule.path.account_id`; string, required)

## Request body

_Required._

Rule description.

- `action` (`dlp-email-scanner-create-rule.action`; dlp\_EmailRuleAction, required)
  - one of the following:
    - `object`
      - `action` (`dlp-email-scanner-create-rule.action.1.action`; string, required)
        - one of `"Block"`
      - `message` (`dlp-email-scanner-create-rule.action.1.message`; string, optional, nullable)
- `conditions` (`dlp-email-scanner-create-rule.conditions`; array of object, required) — Triggered if all conditions match.
  - `operator` (`dlp-email-scanner-create-rule.conditions.operator`; string, required)
    - one of `"InList"`, `"NotInList"`, `"MatchRegex"`, `"NotMatchRegex"`
  - `selector` (`dlp-email-scanner-create-rule.conditions.selector`; string, required)
    - one of `"Recipients"`, `"Sender"`, `"DLPProfiles"`
  - `value` (`dlp-email-scanner-create-rule.conditions.value`; dlp\_EmailRuleValue, required)
    - one of the following: `array<string>`, `string`
- `enabled` (`dlp-email-scanner-create-rule.enabled`; boolean, required)
- `name` (`dlp-email-scanner-create-rule.name`; string, required)
- `description` (`dlp-email-scanner-create-rule.description`; string, optional, nullable)

## Example request

```json
{
  "action": {
    "action": "Block",
    "message": "string"
  },
  "conditions": [
    {
      "operator": "InList",
      "selector": "Recipients",
      "value": [
        "string"
      ]
    }
  ],
  "description": "string",
  "enabled": true,
  "name": "string"
}
```

## Code samples

### cf CLI

```cf
cf zero-trust dlp email rules create \
    --action-action <action-action> \
    --conditions <conditions> \
    --enabled \
    --name <name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/email/rules \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"action":{"action":"Block"},"conditions":[{"operator":"InList","selector":"Recipients","value":["<value>"]}],"enabled":true,"name":"<name>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const rule = await client.zeroTrust.dlp.email.rules.create({
  account_id: 'account_id',
  action: { action: 'Block' },
  conditions: [
    {
      operator: 'InList',
      selector: 'Recipients',
      value: ['string'],
    },
  ],
  enabled: true,
  name: 'name',
});

console.log(rule.rule_id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
rule = client.zero_trust.dlp.email.rules.create(
    account_id="account_id",
    action={
        "action": "Block"
    },
    conditions=[{
        "operator": "InList",
        "selector": "Recipients",
        "value": ["string"],
    }],
    enabled=True,
    name="name",
)
print(rule.rule_id)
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
  rule, err := client.ZeroTrust.DLP.Email.Rules.New(context.TODO(), zero_trust.DLPEmailRuleNewParams{
    AccountID: cloudflare.F("account_id"),
    Action: cloudflare.F(zero_trust.DLPEmailRuleNewParamsAction{
      Action: cloudflare.F(zero_trust.DLPEmailRuleNewParamsActionActionBlock),
    }),
    Conditions: cloudflare.F([]zero_trust.DLPEmailRuleNewParamsCondition{zero_trust.DLPEmailRuleNewParamsCondition{
      Operator: cloudflare.F(zero_trust.DLPEmailRuleNewParamsConditionsOperatorInList),
      Selector: cloudflare.F(zero_trust.DLPEmailRuleNewParamsConditionsSelectorRecipients),
      Value: cloudflare.F[zero_trust.DLPEmailRuleNewParamsConditionsValueUnion](zero_trust.DLPEmailRuleNewParamsConditionsValueArray([]string{"string"})),
    }}),
    Enabled: cloudflare.F(true),
    Name: cloudflare.F("name"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", rule.RuleID)
}

```

## Responses

### 200

New Email Scanner Rule response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "action": {
      "action": "Block",
      "message": "string"
    },
    "conditions": [
      {
        "operator": "InList",
        "selector": "Recipients",
        "value": [
          "string"
        ]
      }
    ],
    "created_at": "2019-08-24T14:15:22Z",
    "description": "string",
    "enabled": true,
    "name": "string",
    "priority": 0,
    "rule_id": "728c1541-d6d1-4290-9a53-cdf01dd32d60",
    "updated_at": "2019-08-24T14:15:22Z"
  }
}
```

- `errors` (`dlp-email-scanner-create-rule.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-email-scanner-create-rule.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-email-scanner-create-rule.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-email-scanner-create-rule.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-email-scanner-create-rule.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-email-scanner-create-rule.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-email-scanner-create-rule.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-email-scanner-create-rule.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-email-scanner-create-rule.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-email-scanner-create-rule.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-email-scanner-create-rule.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-email-scanner-create-rule.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-email-scanner-create-rule.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-email-scanner-create-rule.response.200.result`; object, optional)
  - `action` (`dlp-email-scanner-create-rule.response.200.result.action`; dlp\_EmailRuleAction, required)
    - one of the following:
      - `object`
        - `action` (`dlp-email-scanner-create-rule.response.200.result.action.1.action`; string, required)
          - one of `"Block"`
        - `message` (`dlp-email-scanner-create-rule.response.200.result.action.1.message`; string, optional, nullable)
  - `conditions` (`dlp-email-scanner-create-rule.response.200.result.conditions`; array of object, required) — Triggered if all conditions match.
    - `operator` (`dlp-email-scanner-create-rule.response.200.result.conditions.operator`; string, required)
      - one of `"InList"`, `"NotInList"`, `"MatchRegex"`, `"NotMatchRegex"`
    - `selector` (`dlp-email-scanner-create-rule.response.200.result.conditions.selector`; string, required)
      - one of `"Recipients"`, `"Sender"`, `"DLPProfiles"`
    - `value` (`dlp-email-scanner-create-rule.response.200.result.conditions.value`; dlp\_EmailRuleValue, required)
      - one of the following: `array<string>`, `string`
  - `created_at` (`dlp-email-scanner-create-rule.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `enabled` (`dlp-email-scanner-create-rule.response.200.result.enabled`; boolean, required)
  - `name` (`dlp-email-scanner-create-rule.response.200.result.name`; string, required)
  - `priority` (`dlp-email-scanner-create-rule.response.200.result.priority`; integer, required)
    - format: `int32` · minimum: `0`
  - `rule_id` (`dlp-email-scanner-create-rule.response.200.result.rule_id`; string, required)
    - format: `uuid`
  - `updated_at` (`dlp-email-scanner-create-rule.response.200.result.updated_at`; string, required)
    - format: `date-time`
  - `description` (`dlp-email-scanner-create-rule.response.200.result.description`; string, optional, nullable)

### 4XX

New Email Scanner Rule failure response.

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

- `errors` (`dlp-email-scanner-create-rule.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-email-scanner-create-rule.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-email-scanner-create-rule.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-email-scanner-create-rule.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/email/rules/methods/create/index.md
