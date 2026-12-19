---
title: "Update flag"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update flag

Path: API Reference › Flagship › Apps › Flags

`PUT /accounts/{account_id}/flagship/apps/{app_id}/flags/{flag_key}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/flagship/apps/{app_id}/flags/{flag_key}`

Replaces the entire flag definition. Omitted fields are cleared, not preserved — read before writing. The path key identifies the flag and cannot be renamed by changing the body `key`. A changelog entry is appended when the flag content actually changes; identical updates are no-ops.

Accepted token permissions (at least one required): `Flagship Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`flagship_update_flag.path.account_id`; string, required) — Cloudflare account ID that owns the Flagship app.
- `app_id` (`flagship_update_flag.path.app_id`; string, required) — Flagship app ID returned when the app was created.
- `flag_key` (`flagship_update_flag.path.flag_key`; string, required) — Case-sensitive key identifying the flag within the app.

## Request body

_Required._

- `default_variation` (`flagship_update_flag.default_variation`; string, required) — Variation the API serves when the flag is off, or when it's on but no rule matches the context. Must be a key in `variations`.
  - minLength: `1`
- `enabled` (`flagship_update_flag.enabled`; boolean, required) — When false, the flag bypasses all rules and always serves `default_variation`.
- `key` (`flagship_update_flag.key`; string, required) — Unique identifier for the flag within an app. Used in all evaluation and SDK calls.
  - maxLength: `64` · minLength: `1` · pattern: `^[a-zA-Z0-9_-]+$`
- `rules` (`flagship_update_flag.rules`; array of object, required) — Targeting rules evaluated in ascending `priority`; the first matching rule wins. An empty array means the flag always serves `default_variation`.
  - `conditions` (`flagship_update_flag.rules.conditions`; array of flagship\_Condition, required) — Conditions the context must satisfy for this rule to match. An empty array matches all contexts.
    - any of the following:
      - `flagship_BaseCondition`
        - `attribute` (`flagship_BaseCondition.attribute`; string, required)
          - maxLength: `64` · minLength: `1`
        - `operator` (`flagship_BaseCondition.operator`; string, required)
          - one of `"equals"`, `"not_equals"`, `"greater_than"`, `"less_than"`, `"greater_than_or_equals"`, `"less_than_or_equals"`, `"contains"`, `"starts_with"`, `"ends_with"`, `"in"`, `"not_in"`, `"has"`, `"not_has"`
        - `value` (`flagship_BaseCondition.value`; flagship\_JsonValue, required)
          - one of the following:
            - `string`
            - `number`
            - `boolean`
            - `map<unknown>`
            - `array<unknown>`
              - one of the following:
                - `string`
                - `number`
                - `boolean`
                - `map<unknown>`
                - `array<unknown>`
        - `case_sensitive` (`flagship_BaseCondition.case_sensitive`; boolean, optional) — Whether this condition compares strings case-sensitively. Defaults to true; flag responses always include it. When false, `equals`, `not_equals`, `contains`, `starts_with`, `ends_with`, `in`, `not_in`, `has`, and `not_has` lowercase both sides before comparing, but only when both the context value and the compared condition value are strings; numbers and booleans still compare exactly. Lowercasing uses locale-independent `toLowerCase()`, not full Unicode case folding (for example, `ß` does not match `SS`). Cannot be false for the ordering operators.
      - `flagship_LogicalCondition`
        - `clauses` (`flagship_LogicalCondition.clauses`; array of flagship\_Condition1, required)
          - any of the following: `flagship_BaseCondition`, `flagship_LogicalCondition1`
        - `logical_operator` (`flagship_LogicalCondition.logical_operator`; string, required)
          - one of `"AND"`, `"OR"`
  - `priority` (`flagship_update_flag.rules.priority`; integer, required) — Evaluation order: the API evaluates rules with lower numbers first. Must be unique across the flag's rules.
    - minimum: `1`
  - `serve_variation` (`flagship_update_flag.rules.serve_variation`; string, required) — Variation the API serves when this rule matches. Must be a key in `variations`.
    - minLength: `1`
  - `rollout` (`flagship_update_flag.rules.rollout`; object, optional)
    - `percentage` (`flagship_update_flag.rules.rollout.percentage`; number, required) — Percentage of matching traffic (0–100, up to 2 decimal places) served this variation. For multi-way splits, use cumulative upper bounds across rules (e.g. 30, 70, 100).
      - maximum: `100` · minimum: `0`
    - `attribute` (`flagship_update_flag.rules.rollout.attribute`; string, optional) — Context attribute used for sticky bucketing. Defaults to `targetingKey`. If absent at evaluation time, bucketing is random per request.
      - maxLength: `64` · minLength: `1`
- `variations` (`flagship_update_flag.variations`; map of flagship\_JsonValue, required) — Map of variation name to value. All values share the same type (boolean, string, number, or JSON object/array), and each serialized value stays within 10KB.
- `description` (`flagship_update_flag.description`; string, optional, nullable) — Optional operator-facing description. It does not affect flag evaluation.
  - maxLength: `512`
- `metadata` (`flagship_update_flag.metadata`; map of any of, optional, nullable) — Key-value metadata associated with the flag. `null` or an empty object clears existing metadata; omission semantics depend on the endpoint (PUT clears it, PATCH preserves it).
- `public` (`flagship_update_flag.public`; boolean, optional) — When true, anyone who knows the account, app, and flag key can evaluate this flag without credentials, including from a browser, on the `/public/evaluate` and `/public/ofrep` routes. The regular `/evaluate` routes still require auth. Only the evaluation result and flag metadata are exposed; rules stay private. Defaults to false; omission semantics depend on the endpoint (PUT makes the flag private, PATCH preserves it).
- `type` (`flagship_update_flag.type`; string, optional, deprecated) — Deprecated compatibility field. Omit it; the API ignores this value and infers the type from the flag's variations.
  - one of `"boolean"`, `"string"`, `"number"`, `"json"`

## Example request

```json
{
  "default_variation": "string",
  "description": "string",
  "enabled": true,
  "key": "string",
  "metadata": {
    "property1": true,
    "property2": true
  },
  "public": true,
  "rules": [
    {
      "conditions": [
        {
          "attribute": "string",
          "case_sensitive": true,
          "operator": "equals",
          "value": "string"
        }
      ],
      "priority": 1,
      "rollout": {
        "attribute": "string",
        "percentage": 100
      },
      "serve_variation": "string"
    }
  ],
  "type": "boolean",
  "variations": {
    "property1": "string",
    "property2": "string"
  }
}
```

## Code samples

### cf CLI

```cf
cf flagship apps flags update <flag-key> \
    --app-id <app-id> \
    --default-variation <default-variation> \
    --enabled \
    --key <key> \
    --rules <rules> \
    --variations <variations>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/flagship/apps/$APP_ID/flags/$FLAG_KEY \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"default_variation":"<default_variation>","enabled":true,"key":"<key>","rules":[{"conditions":[{"attribute":"<attribute>","operator":"equals","value":"<value>"}],"priority":0,"serve_variation":"<serve_variation>"}],"variations":{}}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const flag = await client.flagship.apps.flags.update('flag_key', {
  account_id: 'account_id',
  app_id: 'app_id',
  default_variation: 'x',
  enabled: true,
  key: 'x',
  rules: [
    {
      conditions: [
        {
          attribute: 'x',
          operator: 'equals',
          value: 'string',
        },
      ],
      priority: 1,
      serve_variation: 'x',
    },
  ],
  variations: { foo: 'string' },
});

console.log(flag.default_variation);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
flag = client.flagship.apps.flags.update(
    flag_key="flag_key",
    account_id="account_id",
    app_id="app_id",
    default_variation="x",
    enabled=True,
    key="x",
    rules=[{
        "conditions": [{
            "attribute": "x",
            "operator": "equals",
            "value": "string",
        }],
        "priority": 1,
        "serve_variation": "x",
    }],
    variations={
        "foo": "string"
    },
)
print(flag.default_variation)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/flagship"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/shared"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  flag, err := client.Flagship.Apps.Flags.Update(
    context.TODO(),
    "app_id",
    "flag_key",
    flagship.AppFlagUpdateParams{
      AccountID: cloudflare.F("account_id"),
      DefaultVariation: cloudflare.F("x"),
      Enabled: cloudflare.F(true),
      Key: cloudflare.F("x"),
      Rules: cloudflare.F([]flagship.AppFlagUpdateParamsRule{flagship.AppFlagUpdateParamsRule{
        Conditions: cloudflare.F([]flagship.AppFlagUpdateParamsRulesConditionUnion{flagship.AppFlagUpdateParamsRulesConditionsFlagshipBaseCondition{
          Attribute: cloudflare.F("x"),
          Operator: cloudflare.F(flagship.AppFlagUpdateParamsRulesConditionsFlagshipBaseConditionOperatorEquals),
          Value: cloudflare.F[flagship.AppFlagUpdateParamsRulesConditionsFlagshipBaseConditionValueUnion](shared.UnionString("string")),
        }}),
        Priority: cloudflare.F(int64(1)),
        ServeVariation: cloudflare.F("x"),
      }}),
      Variations: cloudflare.F(map[string]flagship.AppFlagUpdateParamsVariationsUnion{
      "foo": shared.UnionString("string"),
      }),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", flag.DefaultVariation)
}

```

### Terraform

```terraform
resource "cloudflare_flagship_flag" "example_flagship_flag" {
  account_id = "account_id"
  app_id = "app_id"
  default_variation = "x"
  enabled = true
  key = "x"
  rules = [{
    conditions = [{
      attribute = "x"
      operator = "equals"
      value = "string"
    }]
    priority = 1
    serve_variation = "x"
    rollout = {
      percentage = 0
      attribute = "x"
    }
  }]
  variations = {
    foo = "string"
  }
  description = "description"
  metadata = {
    foo = true
  }
  type = "boolean"
}

# Import an existing cloudflare_flagship_flag:
# terraform import cloudflare_flagship_flag.example '<account_id>/<app_id>/<flag_key>'
```

## Responses

### 200

Updated flag.

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "result": {
    "default_variation": "string",
    "description": "string",
    "enabled": true,
    "key": "string",
    "metadata": {
      "property1": true,
      "property2": true
    },
    "public": true,
    "rules": [
      {
        "conditions": [
          {
            "attribute": "string",
            "case_sensitive": true,
            "operator": "equals",
            "value": "string"
          }
        ],
        "priority": 1,
        "rollout": {
          "attribute": "string",
          "percentage": 100
        },
        "serve_variation": "string"
      }
    ],
    "type": "boolean",
    "updated_at": "string",
    "updated_by": "string",
    "variations": {
      "property1": "string",
      "property2": "string"
    }
  },
  "success": true
}
```

- `errors` (`flagship_update_flag.response.200.errors`; array of object, required)
  - `message` (`flagship_update_flag.response.200.errors.message`; string, required)
- `messages` (`flagship_update_flag.response.200.messages`; array of object, required)
  - `message` (`flagship_update_flag.response.200.messages.message`; string, required)
- `result` (`flagship_update_flag.response.200.result`; object, required)
  - `default_variation` (`flagship_update_flag.response.200.result.default_variation`; string, required) — Variation the API serves when the flag is off, or when it's on but no rule matches the context. Must be a key in `variations`.
    - minLength: `1`
  - `enabled` (`flagship_update_flag.response.200.result.enabled`; boolean, required) — When false, the flag bypasses all rules and always serves `default_variation`.
  - `key` (`flagship_update_flag.response.200.result.key`; string, required) — Unique identifier for the flag within an app. Used in all evaluation and SDK calls.
    - maxLength: `64` · minLength: `1` · pattern: `^[a-zA-Z0-9_-]+$`
  - `public` (`flagship_update_flag.response.200.result.public`; boolean, required) — Whether the flag can be evaluated without credentials.
  - `rules` (`flagship_update_flag.response.200.result.rules`; array of object, required) — Targeting rules evaluated in ascending `priority`; the first matching rule wins. An empty array means the flag always serves `default_variation`.
    - `conditions` (`flagship_update_flag.response.200.result.rules.conditions`; array of flagship\_Condition, required) — Conditions the context must satisfy for this rule to match. An empty array matches all contexts.
      - any of the following:
        - `flagship_BaseCondition`
          - `attribute` (`flagship_BaseCondition.attribute`; string, required)
            - maxLength: `64` · minLength: `1`
          - `operator` (`flagship_BaseCondition.operator`; string, required)
            - one of `"equals"`, `"not_equals"`, `"greater_than"`, `"less_than"`, `"greater_than_or_equals"`, `"less_than_or_equals"`, `"contains"`, `"starts_with"`, `"ends_with"`, `"in"`, `"not_in"`, `"has"`, `"not_has"`
          - `value` (`flagship_BaseCondition.value`; flagship\_JsonValue, required)
            - one of the following:
              - `string`
              - `number`
              - `boolean`
              - `map<unknown>`
              - `array<unknown>`
                - one of the following:
                  - `string`
                  - `number`
                  - `boolean`
                  - `map<unknown>`
                  - `array<unknown>`
          - `case_sensitive` (`flagship_BaseCondition.case_sensitive`; boolean, optional) — Whether this condition compares strings case-sensitively. Defaults to true; flag responses always include it. When false, `equals`, `not_equals`, `contains`, `starts_with`, `ends_with`, `in`, `not_in`, `has`, and `not_has` lowercase both sides before comparing, but only when both the context value and the compared condition value are strings; numbers and booleans still compare exactly. Lowercasing uses locale-independent `toLowerCase()`, not full Unicode case folding (for example, `ß` does not match `SS`). Cannot be false for the ordering operators.
        - `flagship_LogicalCondition`
          - `clauses` (`flagship_LogicalCondition.clauses`; array of flagship\_Condition1, required)
            - any of the following: `flagship_BaseCondition`, `flagship_LogicalCondition1`
          - `logical_operator` (`flagship_LogicalCondition.logical_operator`; string, required)
            - one of `"AND"`, `"OR"`
    - `priority` (`flagship_update_flag.response.200.result.rules.priority`; integer, required) — Evaluation order: the API evaluates rules with lower numbers first. Must be unique across the flag's rules.
      - minimum: `1`
    - `serve_variation` (`flagship_update_flag.response.200.result.rules.serve_variation`; string, required) — Variation the API serves when this rule matches. Must be a key in `variations`.
      - minLength: `1`
    - `rollout` (`flagship_update_flag.response.200.result.rules.rollout`; object, optional)
      - `percentage` (`flagship_update_flag.response.200.result.rules.rollout.percentage`; number, required) — Percentage of matching traffic (0–100, up to 2 decimal places) served this variation. For multi-way splits, use cumulative upper bounds across rules (e.g. 30, 70, 100).
        - maximum: `100` · minimum: `0`
      - `attribute` (`flagship_update_flag.response.200.result.rules.rollout.attribute`; string, optional) — Context attribute used for sticky bucketing. Defaults to `targetingKey`. If absent at evaluation time, bucketing is random per request.
        - maxLength: `64` · minLength: `1`
  - `type` (`flagship_update_flag.response.200.result.type`; string, required) — Server-inferred value type shared by all of the flag's variations.
    - one of `"boolean"`, `"string"`, `"number"`, `"json"`
  - `variations` (`flagship_update_flag.response.200.result.variations`; map of flagship\_JsonValue, required) — Map of variation name to value. All values share the same type (boolean, string, number, or JSON object/array), and each serialized value stays within 10KB.
  - `description` (`flagship_update_flag.response.200.result.description`; string, optional, nullable) — Optional operator-facing description. It does not affect flag evaluation.
    - maxLength: `512`
  - `metadata` (`flagship_update_flag.response.200.result.metadata`; map of any of, optional) — Key-value metadata associated with the flag. Returned only when the flag has metadata.
  - `updated_at` (`flagship_update_flag.response.200.result.updated_at`; string, optional)
  - `updated_by` (`flagship_update_flag.response.200.result.updated_by`; string, optional)
- `success` (`flagship_update_flag.response.200.success`; boolean, required)

### 400

Bad request.

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "result": null,
  "success": true
}
```

- `errors` (`flagship_update_flag.response.400.errors`; array of object, required)
  - `message` (`flagship_update_flag.response.400.errors.message`; string, required)
- `messages` (`flagship_update_flag.response.400.messages`; array of object, required)
  - `message` (`flagship_update_flag.response.400.messages.message`; string, required)
- `result` (`flagship_update_flag.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_update_flag.response.400.success`; boolean, required)

### 401

Unauthorized.

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "result": null,
  "success": true
}
```

- `errors` (`flagship_update_flag.response.401.errors`; array of object, required)
  - `message` (`flagship_update_flag.response.401.errors.message`; string, required)
- `messages` (`flagship_update_flag.response.401.messages`; array of object, required)
  - `message` (`flagship_update_flag.response.401.messages.message`; string, required)
- `result` (`flagship_update_flag.response.401.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_update_flag.response.401.success`; boolean, required)

### 403

Forbidden.

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "result": null,
  "success": true
}
```

- `errors` (`flagship_update_flag.response.403.errors`; array of object, required)
  - `message` (`flagship_update_flag.response.403.errors.message`; string, required)
- `messages` (`flagship_update_flag.response.403.messages`; array of object, required)
  - `message` (`flagship_update_flag.response.403.messages.message`; string, required)
- `result` (`flagship_update_flag.response.403.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_update_flag.response.403.success`; boolean, required)

### 404

Not found.

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "result": null,
  "success": true
}
```

- `errors` (`flagship_update_flag.response.404.errors`; array of object, required)
  - `message` (`flagship_update_flag.response.404.errors.message`; string, required)
- `messages` (`flagship_update_flag.response.404.messages`; array of object, required)
  - `message` (`flagship_update_flag.response.404.messages.message`; string, required)
- `result` (`flagship_update_flag.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_update_flag.response.404.success`; boolean, required)

### 429

Too many requests.

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "result": null,
  "success": true
}
```

- `errors` (`flagship_update_flag.response.429.errors`; array of object, required)
  - `message` (`flagship_update_flag.response.429.errors.message`; string, required)
- `messages` (`flagship_update_flag.response.429.messages`; array of object, required)
  - `message` (`flagship_update_flag.response.429.messages.message`; string, required)
- `result` (`flagship_update_flag.response.429.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_update_flag.response.429.success`; boolean, required)

### 500

Internal server error.

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "result": null,
  "success": true
}
```

- `errors` (`flagship_update_flag.response.500.errors`; array of object, required)
  - `message` (`flagship_update_flag.response.500.errors.message`; string, required)
- `messages` (`flagship_update_flag.response.500.messages`; array of object, required)
  - `message` (`flagship_update_flag.response.500.messages.message`; string, required)
- `result` (`flagship_update_flag.response.500.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_update_flag.response.500.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/flagship/apps/flags/methods/update/index.md
