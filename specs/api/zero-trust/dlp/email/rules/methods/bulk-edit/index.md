---
title: "Update email scanner rule priorities"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update email scanner rule priorities

Path: API Reference › Zero Trust › DLP › Email › Rules

`PATCH /accounts/{account_id}/dlp/email/rules`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/email/rules`

Reorders DLP email scanning rules by updating their priority values. Higher priority rules are evaluated first.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-email-scanner-update-rule-priorities.path.account_id`; string, required)

## Request body

_Required._

Rule priorities.

- `new_priorities` (`dlp-email-scanner-update-rule-priorities.new_priorities`; map of integer, required)

## Example request

```json
{
  "new_priorities": {
    "property1": 0,
    "property2": 0
  }
}
```

## Code samples

### cf CLI

```cf
cf zero-trust dlp email rules bulk-edit \
    --new-priorities <new-priorities>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/email/rules \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"new_priorities":{}}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.zeroTrust.dlp.email.rules.bulkEdit({
  account_id: 'account_id',
  new_priorities: { foo: 0 },
});

console.log(response.rule_id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.zero_trust.dlp.email.rules.bulk_edit(
    account_id="account_id",
    new_priorities={
        "foo": 0
    },
)
print(response.rule_id)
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
  response, err := client.ZeroTrust.DLP.Email.Rules.BulkEdit(context.TODO(), zero_trust.DLPEmailRuleBulkEditParams{
    AccountID: cloudflare.F("account_id"),
    NewPriorities: cloudflare.F(map[string]int64{
    "foo": int64(0),
    }),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.RuleID)
}

```

## Responses

### 200

Update Email Scanner Rule priorities response.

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

- `errors` (`dlp-email-scanner-update-rule-priorities.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-email-scanner-update-rule-priorities.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-email-scanner-update-rule-priorities.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-email-scanner-update-rule-priorities.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-email-scanner-update-rule-priorities.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-email-scanner-update-rule-priorities.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-email-scanner-update-rule-priorities.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-email-scanner-update-rule-priorities.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-email-scanner-update-rule-priorities.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-email-scanner-update-rule-priorities.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-email-scanner-update-rule-priorities.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-email-scanner-update-rule-priorities.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-email-scanner-update-rule-priorities.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-email-scanner-update-rule-priorities.response.200.result`; object, optional)
  - `action` (`dlp-email-scanner-update-rule-priorities.response.200.result.action`; dlp\_EmailRuleAction, required)
    - one of the following:
      - `object`
        - `action` (`dlp-email-scanner-update-rule-priorities.response.200.result.action.1.action`; string, required)
          - one of `"Block"`
        - `message` (`dlp-email-scanner-update-rule-priorities.response.200.result.action.1.message`; string, optional, nullable)
  - `conditions` (`dlp-email-scanner-update-rule-priorities.response.200.result.conditions`; array of object, required) — Triggered if all conditions match.
    - `operator` (`dlp-email-scanner-update-rule-priorities.response.200.result.conditions.operator`; string, required)
      - one of `"InList"`, `"NotInList"`, `"MatchRegex"`, `"NotMatchRegex"`
    - `selector` (`dlp-email-scanner-update-rule-priorities.response.200.result.conditions.selector`; string, required)
      - one of `"Recipients"`, `"Sender"`, `"DLPProfiles"`
    - `value` (`dlp-email-scanner-update-rule-priorities.response.200.result.conditions.value`; dlp\_EmailRuleValue, required)
      - one of the following: `array<string>`, `string`
  - `created_at` (`dlp-email-scanner-update-rule-priorities.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `enabled` (`dlp-email-scanner-update-rule-priorities.response.200.result.enabled`; boolean, required)
  - `name` (`dlp-email-scanner-update-rule-priorities.response.200.result.name`; string, required)
  - `priority` (`dlp-email-scanner-update-rule-priorities.response.200.result.priority`; integer, required)
    - format: `int32` · minimum: `0`
  - `rule_id` (`dlp-email-scanner-update-rule-priorities.response.200.result.rule_id`; string, required)
    - format: `uuid`
  - `updated_at` (`dlp-email-scanner-update-rule-priorities.response.200.result.updated_at`; string, required)
    - format: `date-time`
  - `description` (`dlp-email-scanner-update-rule-priorities.response.200.result.description`; string, optional, nullable)

### 4XX

Update Email Scanner Rule priorities failure response.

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

- `errors` (`dlp-email-scanner-update-rule-priorities.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-email-scanner-update-rule-priorities.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-email-scanner-update-rule-priorities.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-email-scanner-update-rule-priorities.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/email/rules/methods/bulk-edit/index.md
