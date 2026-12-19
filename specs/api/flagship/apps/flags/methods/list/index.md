---
title: "List flags"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List flags

Path: API Reference › Flagship › Apps › Flags

`GET /accounts/{account_id}/flagship/apps/{app_id}/flags`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/flagship/apps/{app_id}/flags`

Lists an app's flags ordered by key. Pass `cursor` from `result_info` to page forward; a null cursor indicates the last page.

Accepted token permissions (at least one required): `Flagship Read`, `Flagship Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`flagship_list_flags.path.account_id`; string, required) — Cloudflare account ID that owns the Flagship app.
- `app_id` (`flagship_list_flags.path.app_id`; string, required) — Flagship app ID returned when the app was created.

## Query parameters

- `limit` (`flagship_list_flags.query.limit`; integer, optional) — Max items to return (1–200).
  - maximum: `200` · minimum: `1`
- `cursor` (`flagship_list_flags.query.cursor`; string, optional) — Pagination cursor from a previous response.

## Code samples

### cf CLI

```cf
cf flagship apps flags list \
    --app-id <app-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/flagship/apps/$APP_ID/flags \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const flagListResponse of client.flagship.apps.flags.list('app_id', {
  account_id: 'account_id',
})) {
  console.log(flagListResponse.default_variation);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.flagship.apps.flags.list(
    app_id="app_id",
    account_id="account_id",
)
page = page.result[0]
print(page.default_variation)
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
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Flagship.Apps.Flags.List(
    context.TODO(),
    "app_id",
    flagship.AppFlagListParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_flagship_flag" "example_flagship_flag" {
  account_id = "account_id"
  app_id = "app_id"
  flag_key = "flag_key"
}

data "cloudflare_flagship_flags" "example_flagship_flags" {
  account_id = "account_id"
  app_id = "app_id"
  limit = 1
}
```

## Responses

### 200

Paginated list of flags.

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
  "result": [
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
      "updated_at": "string",
      "updated_by": "string",
      "variations": {
        "property1": "string",
        "property2": "string"
      }
    }
  ],
  "result_info": {
    "count": 0,
    "cursor": "string"
  },
  "success": true
}
```

- `errors` (`flagship_list_flags.response.200.errors`; array of object, required)
  - `message` (`flagship_list_flags.response.200.errors.message`; string, required)
- `messages` (`flagship_list_flags.response.200.messages`; array of object, required)
  - `message` (`flagship_list_flags.response.200.messages.message`; string, required)
- `result` (`flagship_list_flags.response.200.result`; array of object, required)
  - `default_variation` (`flagship_list_flags.response.200.result.default_variation`; string, required) — Variation the API serves when the flag is off, or when it's on but no rule matches the context. Must be a key in `variations`.
    - minLength: `1`
  - `enabled` (`flagship_list_flags.response.200.result.enabled`; boolean, required) — When false, the flag bypasses all rules and always serves `default_variation`.
  - `key` (`flagship_list_flags.response.200.result.key`; string, required) — Unique identifier for the flag within an app. Used in all evaluation and SDK calls.
    - maxLength: `64` · minLength: `1` · pattern: `^[a-zA-Z0-9_-]+$`
  - `public` (`flagship_list_flags.response.200.result.public`; boolean, required) — Whether the flag can be evaluated without credentials.
  - `rules` (`flagship_list_flags.response.200.result.rules`; array of object, required) — Targeting rules evaluated in ascending `priority`; the first matching rule wins. An empty array means the flag always serves `default_variation`.
    - `conditions` (`flagship_list_flags.response.200.result.rules.conditions`; array of flagship\_Condition, required) — Conditions the context must satisfy for this rule to match. An empty array matches all contexts.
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
    - `priority` (`flagship_list_flags.response.200.result.rules.priority`; integer, required) — Evaluation order: the API evaluates rules with lower numbers first. Must be unique across the flag's rules.
      - minimum: `1`
    - `serve_variation` (`flagship_list_flags.response.200.result.rules.serve_variation`; string, required) — Variation the API serves when this rule matches. Must be a key in `variations`.
      - minLength: `1`
    - `rollout` (`flagship_list_flags.response.200.result.rules.rollout`; object, optional)
      - `percentage` (`flagship_list_flags.response.200.result.rules.rollout.percentage`; number, required) — Percentage of matching traffic (0–100, up to 2 decimal places) served this variation. For multi-way splits, use cumulative upper bounds across rules (e.g. 30, 70, 100).
        - maximum: `100` · minimum: `0`
      - `attribute` (`flagship_list_flags.response.200.result.rules.rollout.attribute`; string, optional) — Context attribute used for sticky bucketing. Defaults to `targetingKey`. If absent at evaluation time, bucketing is random per request.
        - maxLength: `64` · minLength: `1`
  - `type` (`flagship_list_flags.response.200.result.type`; string, required) — Server-inferred value type shared by all of the flag's variations.
    - one of `"boolean"`, `"string"`, `"number"`, `"json"`
  - `variations` (`flagship_list_flags.response.200.result.variations`; map of flagship\_JsonValue, required) — Map of variation name to value. All values share the same type (boolean, string, number, or JSON object/array), and each serialized value stays within 10KB.
  - `description` (`flagship_list_flags.response.200.result.description`; string, optional, nullable) — Optional operator-facing description. It does not affect flag evaluation.
    - maxLength: `512`
  - `metadata` (`flagship_list_flags.response.200.result.metadata`; map of any of, optional) — Key-value metadata associated with the flag. Returned only when the flag has metadata.
  - `updated_at` (`flagship_list_flags.response.200.result.updated_at`; string, optional)
  - `updated_by` (`flagship_list_flags.response.200.result.updated_by`; string, optional)
- `result_info` (`flagship_list_flags.response.200.result_info`; object, required)
  - `count` (`flagship_list_flags.response.200.result_info.count`; integer, required) — Number of items returned in this page.
    - minimum: `0`
  - `cursor` (`flagship_list_flags.response.200.result_info.cursor`; string, required, nullable) — Cursor to pass back to fetch the next page, or null when this is the last page.
- `success` (`flagship_list_flags.response.200.success`; boolean, required)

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

- `errors` (`flagship_list_flags.response.400.errors`; array of object, required)
  - `message` (`flagship_list_flags.response.400.errors.message`; string, required)
- `messages` (`flagship_list_flags.response.400.messages`; array of object, required)
  - `message` (`flagship_list_flags.response.400.messages.message`; string, required)
- `result` (`flagship_list_flags.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_list_flags.response.400.success`; boolean, required)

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

- `errors` (`flagship_list_flags.response.401.errors`; array of object, required)
  - `message` (`flagship_list_flags.response.401.errors.message`; string, required)
- `messages` (`flagship_list_flags.response.401.messages`; array of object, required)
  - `message` (`flagship_list_flags.response.401.messages.message`; string, required)
- `result` (`flagship_list_flags.response.401.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_list_flags.response.401.success`; boolean, required)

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

- `errors` (`flagship_list_flags.response.403.errors`; array of object, required)
  - `message` (`flagship_list_flags.response.403.errors.message`; string, required)
- `messages` (`flagship_list_flags.response.403.messages`; array of object, required)
  - `message` (`flagship_list_flags.response.403.messages.message`; string, required)
- `result` (`flagship_list_flags.response.403.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_list_flags.response.403.success`; boolean, required)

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

- `errors` (`flagship_list_flags.response.404.errors`; array of object, required)
  - `message` (`flagship_list_flags.response.404.errors.message`; string, required)
- `messages` (`flagship_list_flags.response.404.messages`; array of object, required)
  - `message` (`flagship_list_flags.response.404.messages.message`; string, required)
- `result` (`flagship_list_flags.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_list_flags.response.404.success`; boolean, required)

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

- `errors` (`flagship_list_flags.response.429.errors`; array of object, required)
  - `message` (`flagship_list_flags.response.429.errors.message`; string, required)
- `messages` (`flagship_list_flags.response.429.messages`; array of object, required)
  - `message` (`flagship_list_flags.response.429.messages.message`; string, required)
- `result` (`flagship_list_flags.response.429.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_list_flags.response.429.success`; boolean, required)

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

- `errors` (`flagship_list_flags.response.500.errors`; array of object, required)
  - `message` (`flagship_list_flags.response.500.errors.message`; string, required)
- `messages` (`flagship_list_flags.response.500.messages`; array of object, required)
  - `message` (`flagship_list_flags.response.500.messages.message`; string, required)
- `result` (`flagship_list_flags.response.500.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_list_flags.response.500.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/flagship/apps/flags/methods/list/index.md
