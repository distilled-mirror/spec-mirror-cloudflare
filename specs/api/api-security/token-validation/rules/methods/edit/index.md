---
title: "Edit a token validation rule"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Edit a token validation rule

Path: API Reference › API Security › Token Validation › Rules

`PATCH /zones/{zone_id}/token_validation/rules/{rule_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/token_validation/rules/{rule_id}`

Updates only the supplied fields on a token validation rule.

Accepted token permissions (at least one required): `Account API Gateway`, `Domain API Gateway`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`token-validation-rules-edit.path.zone_id`; string, required) — Identifier.
  - maxLength: `32`
- `rule_id` (`token-validation-rules-edit.path.rule_id`; string, required) — Token Validation Rule ID
  - maxLength: `36` · minLength: `36` · example: `"4a7ee8d3-dd63-4ceb-9d5f-c27831854ce7"`

## Request body

_Required._

- `action` (`token-validation-rules-edit.action`; string, optional) — Action to take on requests that match operations included in `selector` and fail `expression`.
  - one of `"log"`, `"block"` · example: `"log"`
- `description` (`token-validation-rules-edit.description`; string, optional) — A human-readable description that gives more details than `title`.
  - maxLength: `500` · example: `"Long description for Token Validation Rule"`
- `enabled` (`token-validation-rules-edit.enabled`; boolean, optional) — Toggle rule on or off.
  - example: `true`
- `expression` (`token-validation-rules-edit.expression`; string, optional) — Rule expression. Requests that fail to match this expression will be subject to `action`. For details on expressions, see the [Cloudflare Docs](https://developers.cloudflare.com/api-shield/security/jwt-validation/).
  - example: `"is_jwt_valid(\"52973293-cb04-4a97-8f55-e7d2ad1107dd\") or is_jwt_valid(\"46eab8d1-6376-45e3-968f-2c649d77d423\")"`
- `selector` (`token-validation-rules-edit.selector`; object, optional) — Select operations covered by this rule. For details on selectors, see the [Cloudflare Docs](https://developers.cloudflare.com/api-shield/security/jwt-validation/).
  - `exclude` (`token-validation-rules-edit.selector.exclude`; array of object, optional, nullable) — Ignore operations that were otherwise included by `include`.
    - `operation_ids` (`token-validation-rules-edit.selector.exclude.operation_ids`; array of unknown, optional) — Excluded operation IDs.
      - maxLength: `36` · minLength: `36` · example: `["f9c5615e-fe15-48ce-bec6-cfc1946f1bec","56828eae-035a-4396-ba07-51c66d680a04"]`
  - `include` (`token-validation-rules-edit.selector.include`; array of object, optional, nullable) — Select all matching operations.
    - `host` (`token-validation-rules-edit.selector.include.host`; array of string, optional) — Included hostnames.
      - format: `hostname` · maxLength: `255` · example: `["v1.example.com","v2.example.com"]`
- `title` (`token-validation-rules-edit.title`; string, optional) — A human-readable name for the rule.
  - maxLength: `50` · example: `"Example Token Validation Rule"`
- `position` (`token-validation-rules-edit.position`; api-shield\_position, optional) — Update rule order among zone rules.
  - one of the following:
    - `api-shield_index`
      - `index` (`api-shield_index.index`; integer, required) — Move rule to this position
        - minimum: `1` · example: `2`
    - `api-shield_before`
      - `before` (`api-shield_before.before`; string, optional) — Move rule to before rule with this ID.
        - format: `uuid` · maxLength: `36` · example: `"0d9bf70c-92e1-4bb3-9411-34a3bcc59003"`
    - `api-shield_after`
      - `after` (`api-shield_after.after`; string, optional) — Move rule to after rule with this ID.
        - format: `uuid` · maxLength: `36` · example: `"0d9bf70c-92e1-4bb3-9411-34a3bcc59003"`

## Example request

```json
{
  "action": "log",
  "description": "Long description for Token Validation Rule",
  "enabled": true,
  "expression": "is_jwt_valid(\"52973293-cb04-4a97-8f55-e7d2ad1107dd\") or is_jwt_valid(\"46eab8d1-6376-45e3-968f-2c649d77d423\")",
  "selector": {
    "exclude": [
      {
        "operation_ids": [
          "f9c5615e-fe15-48ce-bec6-cfc1946f1bec",
          "56828eae-035a-4396-ba07-51c66d680a04"
        ]
      }
    ],
    "include": [
      {
        "host": [
          "v1.example.com",
          "v2.example.com"
        ]
      }
    ]
  },
  "title": "Example Token Validation Rule",
  "position": {
    "index": 2
  }
}
```

## Code samples

### cf CLI

```cf
cf api-security token-validation rules edit <rule-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/zones/$ZONE_ID/token_validation/rules/$RULE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"action":"log","description":"Long description for Token Validation Rule","enabled":true,"expression":"is_jwt_valid(\"52973293-cb04-4a97-8f55-e7d2ad1107dd\") or is_jwt_valid(\"46eab8d1-6376-45e3-968f-2c649d77d423\")","title":"Example Token Validation Rule"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const tokenValidationRule = await client.tokenValidation.rules.edit(
  '4a7ee8d3-dd63-4ceb-9d5f-c27831854ce7',
  { zone_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(tokenValidationRule.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
token_validation_rule = client.token_validation.rules.edit(
    rule_id="4a7ee8d3-dd63-4ceb-9d5f-c27831854ce7",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(token_validation_rule.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/token_validation"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  tokenValidationRule, err := client.TokenValidation.Rules.Edit(
    context.TODO(),
    "4a7ee8d3-dd63-4ceb-9d5f-c27831854ce7",
    token_validation.RuleEditParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", tokenValidationRule.ID)
}

```

### Terraform

```terraform
resource "cloudflare_token_validation_rules" "example_token_validation_rules" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  action = "log"
  description = "Long description for Token Validation Rule"
  enabled = true
  expression = "is_jwt_valid(\"52973293-cb04-4a97-8f55-e7d2ad1107dd\") or is_jwt_valid(\"46eab8d1-6376-45e3-968f-2c649d77d423\")"
  selector = {
    exclude = [{
      operation_ids = ["f9c5615e-fe15-48ce-bec6-cfc1946f1bec", "56828eae-035a-4396-ba07-51c66d680a04"]
    }]
    include = [{
      host = ["v1.example.com", "v2.example.com"]
    }]
  }
  title = "Example Token Validation Rule"
}

# Import an existing cloudflare_token_validation_rules:
# terraform import cloudflare_token_validation_rules.example '<zone_id>/<rule_id>'
```

## Responses

### 200

OK

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "action": "log",
    "created_at": "string",
    "description": "Long description for Token Validation Rule",
    "enabled": true,
    "expression": "is_jwt_valid(\"52973293-cb04-4a97-8f55-e7d2ad1107dd\") or is_jwt_valid(\"46eab8d1-6376-45e3-968f-2c649d77d423\")",
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "last_updated": "string",
    "selector": {
      "exclude": [
        {
          "operation_ids": [
            "f9c5615e-fe15-48ce-bec6-cfc1946f1bec",
            "56828eae-035a-4396-ba07-51c66d680a04"
          ]
        }
      ],
      "include": [
        {
          "host": [
            "v1.example.com",
            "v2.example.com"
          ]
        }
      ]
    },
    "title": "Example Token Validation Rule"
  }
}
```

- `errors` (`token-validation-rules-edit.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`token-validation-rules-edit.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`token-validation-rules-edit.response.200.errors.message`; string, required)
  - `documentation_url` (`token-validation-rules-edit.response.200.errors.documentation_url`; string, optional)
  - `source` (`token-validation-rules-edit.response.200.errors.source`; object, optional)
    - `pointer` (`token-validation-rules-edit.response.200.errors.source.pointer`; string, optional)
- `messages` (`token-validation-rules-edit.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`token-validation-rules-edit.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`token-validation-rules-edit.response.200.messages.message`; string, required)
  - `documentation_url` (`token-validation-rules-edit.response.200.messages.documentation_url`; string, optional)
  - `source` (`token-validation-rules-edit.response.200.messages.source`; object, optional)
    - `pointer` (`token-validation-rules-edit.response.200.messages.source.pointer`; string, optional)
- `success` (`token-validation-rules-edit.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`token-validation-rules-edit.response.200.result`; object, required) — A Token Validation rule that can enforce security policies using JWT Tokens.
  - `action` (`token-validation-rules-edit.response.200.result.action`; string, required) — Action to take on requests that match operations included in `selector` and fail `expression`.
    - one of `"log"`, `"block"` · example: `"log"`
  - `description` (`token-validation-rules-edit.response.200.result.description`; string, required) — A human-readable description that gives more details than `title`.
    - maxLength: `500` · example: `"Long description for Token Validation Rule"`
  - `enabled` (`token-validation-rules-edit.response.200.result.enabled`; boolean, required) — Toggle rule on or off.
    - example: `true`
  - `expression` (`token-validation-rules-edit.response.200.result.expression`; string, required) — Rule expression. Requests that fail to match this expression will be subject to `action`. For details on expressions, see the [Cloudflare Docs](https://developers.cloudflare.com/api-shield/security/jwt-validation/).
    - example: `"is_jwt_valid(\"52973293-cb04-4a97-8f55-e7d2ad1107dd\") or is_jwt_valid(\"46eab8d1-6376-45e3-968f-2c649d77d423\")"`
  - `selector` (`token-validation-rules-edit.response.200.result.selector`; object, required) — Select operations covered by this rule. For details on selectors, see the [Cloudflare Docs](https://developers.cloudflare.com/api-shield/security/jwt-validation/).
    - `exclude` (`token-validation-rules-edit.response.200.result.selector.exclude`; array of object, optional, nullable) — Ignore operations that were otherwise included by `include`.
      - `operation_ids` (`token-validation-rules-edit.response.200.result.selector.exclude.operation_ids`; array of unknown, optional) — Excluded operation IDs.
        - maxLength: `36` · minLength: `36` · example: `["f9c5615e-fe15-48ce-bec6-cfc1946f1bec","56828eae-035a-4396-ba07-51c66d680a04"]`
    - `include` (`token-validation-rules-edit.response.200.result.selector.include`; array of object, optional, nullable) — Select all matching operations.
      - `host` (`token-validation-rules-edit.response.200.result.selector.include.host`; array of string, optional) — Included hostnames.
        - format: `hostname` · maxLength: `255` · example: `["v1.example.com","v2.example.com"]`
  - `title` (`token-validation-rules-edit.response.200.result.title`; string, required) — A human-readable name for the rule.
    - maxLength: `50` · example: `"Example Token Validation Rule"`
  - `created_at` (`token-validation-rules-edit.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `id` (`token-validation-rules-edit.response.200.result.id`; string, optional) — UUID.
    - maxLength: `36` · minLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `last_updated` (`token-validation-rules-edit.response.200.result.last_updated`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`

### 4XX

Failure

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

- `errors` (`token-validation-rules-edit.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`token-validation-rules-edit.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`token-validation-rules-edit.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`token-validation-rules-edit.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/api-security/token-validation/rules/methods/edit/index.md
