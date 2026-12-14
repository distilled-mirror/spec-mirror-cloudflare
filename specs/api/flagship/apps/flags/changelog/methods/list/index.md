---
title: "List flag changelog entries"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List flag changelog entries

Path: API Reference › Flagship › Apps › Flags › Changelog

`GET /accounts/{account_id}/flagship/apps/{app_id}/flags/{flag_key}/changelog`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/flagship/apps/{app_id}/flags/{flag_key}/changelog`

Returns the audit history for a flag, newest first. Each entry includes the event type and full flag state after the change; `update` entries include a field-level diff. Capped at 200 entries per flag.

Accepted token permissions (at least one required): `Flagship Read`, `Flagship Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`flagship_get_flag_changelog.path.account_id`; string, required) — Cloudflare account ID that owns the Flagship app.
- `app_id` (`flagship_get_flag_changelog.path.app_id`; string, required) — Flagship app ID returned when the app was created.
- `flag_key` (`flagship_get_flag_changelog.path.flag_key`; string, required) — Case-sensitive key identifying the flag within the app.

## Query parameters

- `limit` (`flagship_get_flag_changelog.query.limit`; integer, optional) — Max items to return (1–200).
  - maximum: `200` · minimum: `1`
- `cursor` (`flagship_get_flag_changelog.query.cursor`; string, optional) — Pagination cursor from a previous response.

## Code samples

### cf CLI

```cf
cf flagship apps flags changelog list \
    --app-id <app-id> \
    --flag-key <flag-key>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/flagship/apps/$APP_ID/flags/$FLAG_KEY/changelog \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const changelogListResponse of client.flagship.apps.flags.changelog.list('flag_key', {
  account_id: 'account_id',
  app_id: 'app_id',
})) {
  console.log(changelogListResponse);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.flagship.apps.flags.changelog.list(
    flag_key="flag_key",
    account_id="account_id",
    app_id="app_id",
)
page = page.result[0]
print(page)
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
  page, err := client.Flagship.Apps.Flags.Changelog.List(
    context.TODO(),
    "app_id",
    "flag_key",
    flagship.AppFlagChangelogListParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Paginated flag changelog.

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
      "after": {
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
              {}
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
      "event": "create",
      "flag_key": "string"
    }
  ],
  "result_info": {
    "count": 0,
    "cursor": "string"
  },
  "success": true
}
```

- `errors` (`flagship_get_flag_changelog.response.200.errors`; array of object, required)
  - `message` (`flagship_get_flag_changelog.response.200.errors.message`; string, required)
- `messages` (`flagship_get_flag_changelog.response.200.messages`; array of object, required)
  - `message` (`flagship_get_flag_changelog.response.200.messages.message`; string, required)
- `result` (`flagship_get_flag_changelog.response.200.result`; flagship\_ChangelogPage (array), required)
  - every option has:
    - `after` (`<option>.after`; object, required)
      - `default_variation` (`<option>.after.default_variation`; string, required) — Variation the API serves when the flag is off, or when it's on but no rule matches the context. Must be a key in `variations`.
        - minLength: `1`
      - `enabled` (`<option>.after.enabled`; boolean, required) — When false, the flag bypasses all rules and always serves `default_variation`.
      - `key` (`<option>.after.key`; string, required) — Unique identifier for the flag within an app. Used in all evaluation and SDK calls.
        - maxLength: `64` · minLength: `1` · pattern: `^[a-zA-Z0-9_-]+$`
      - `public` (`<option>.after.public`; boolean, required) — Whether the flag can be evaluated without credentials.
      - `rules` (`<option>.after.rules`; array of object, required) — Targeting rules evaluated in ascending `priority`; the first matching rule wins. An empty array means the flag always serves `default_variation`.
        - `conditions` (`<option>.after.rules.conditions`; array of flagship\_Condition, required) — Conditions the context must satisfy for this rule to match. An empty array matches all contexts.
          - any of the following: `flagship_BaseCondition`, `flagship_LogicalCondition`
        - `priority` (`<option>.after.rules.priority`; integer, required) — Evaluation order: the API evaluates rules with lower numbers first. Must be unique across the flag's rules.
          - minimum: `1`
        - `serve_variation` (`<option>.after.rules.serve_variation`; string, required) — Variation the API serves when this rule matches. Must be a key in `variations`.
          - minLength: `1`
        - `rollout` (`<option>.after.rules.rollout`; object, optional)
          - `percentage` (`<option>.after.rules.rollout.percentage`; number, required) — Percentage of matching traffic (0–100, up to 2 decimal places) served this variation. For multi-way splits, use cumulative upper bounds across rules (e.g. 30, 70, 100).
            - maximum: `100` · minimum: `0`
          - `attribute` (`<option>.after.rules.rollout.attribute`; string, optional) — Context attribute used for sticky bucketing. Defaults to `targetingKey`. If absent at evaluation time, bucketing is random per request.
            - maxLength: `64` · minLength: `1`
      - `type` (`<option>.after.type`; string, required) — Server-inferred value type shared by all of the flag's variations.
        - one of `"boolean"`, `"string"`, `"number"`, `"json"`
      - `variations` (`<option>.after.variations`; map of flagship\_JsonValue, required) — Map of variation name to value. All values share the same type (boolean, string, number, or JSON object/array), and each serialized value stays within 10KB.
      - `description` (`<option>.after.description`; string, optional, nullable) — Optional operator-facing description. It does not affect flag evaluation.
        - maxLength: `512`
      - `metadata` (`<option>.after.metadata`; map of any of, optional) — Key-value metadata associated with the flag. Returned only when the flag has metadata.
      - `updated_at` (`<option>.after.updated_at`; string, optional)
      - `updated_by` (`<option>.after.updated_by`; string, optional)
    - `flag_key` (`<option>.flag_key`; string, required)
  - one of the following, each adding:
    - `object` (`flagship_get_flag_changelog.response.200.result.1`)
      - `event` (`flagship_get_flag_changelog.response.200.result.1.event`; string, required)
        - one of `"create"`
    - `object` (`flagship_get_flag_changelog.response.200.result.2`)
      - `event` (`flagship_get_flag_changelog.response.200.result.2.event`; string, required)
        - one of `"delete"`
    - `object` (`flagship_get_flag_changelog.response.200.result.3`)
      - `diff` (`flagship_get_flag_changelog.response.200.result.3.diff`; map of object, required)
      - `event` (`flagship_get_flag_changelog.response.200.result.3.event`; string, required)
        - one of `"update"`
- `result_info` (`flagship_get_flag_changelog.response.200.result_info`; object, required)
  - `count` (`flagship_get_flag_changelog.response.200.result_info.count`; integer, required) — Number of items returned in this page.
    - minimum: `0`
  - `cursor` (`flagship_get_flag_changelog.response.200.result_info.cursor`; string, required, nullable) — Cursor to pass back to fetch the next page, or null when this is the last page.
- `success` (`flagship_get_flag_changelog.response.200.success`; boolean, required)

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

- `errors` (`flagship_get_flag_changelog.response.400.errors`; array of object, required)
  - `message` (`flagship_get_flag_changelog.response.400.errors.message`; string, required)
- `messages` (`flagship_get_flag_changelog.response.400.messages`; array of object, required)
  - `message` (`flagship_get_flag_changelog.response.400.messages.message`; string, required)
- `result` (`flagship_get_flag_changelog.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_get_flag_changelog.response.400.success`; boolean, required)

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

- `errors` (`flagship_get_flag_changelog.response.401.errors`; array of object, required)
  - `message` (`flagship_get_flag_changelog.response.401.errors.message`; string, required)
- `messages` (`flagship_get_flag_changelog.response.401.messages`; array of object, required)
  - `message` (`flagship_get_flag_changelog.response.401.messages.message`; string, required)
- `result` (`flagship_get_flag_changelog.response.401.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_get_flag_changelog.response.401.success`; boolean, required)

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

- `errors` (`flagship_get_flag_changelog.response.403.errors`; array of object, required)
  - `message` (`flagship_get_flag_changelog.response.403.errors.message`; string, required)
- `messages` (`flagship_get_flag_changelog.response.403.messages`; array of object, required)
  - `message` (`flagship_get_flag_changelog.response.403.messages.message`; string, required)
- `result` (`flagship_get_flag_changelog.response.403.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_get_flag_changelog.response.403.success`; boolean, required)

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

- `errors` (`flagship_get_flag_changelog.response.404.errors`; array of object, required)
  - `message` (`flagship_get_flag_changelog.response.404.errors.message`; string, required)
- `messages` (`flagship_get_flag_changelog.response.404.messages`; array of object, required)
  - `message` (`flagship_get_flag_changelog.response.404.messages.message`; string, required)
- `result` (`flagship_get_flag_changelog.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_get_flag_changelog.response.404.success`; boolean, required)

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

- `errors` (`flagship_get_flag_changelog.response.429.errors`; array of object, required)
  - `message` (`flagship_get_flag_changelog.response.429.errors.message`; string, required)
- `messages` (`flagship_get_flag_changelog.response.429.messages`; array of object, required)
  - `message` (`flagship_get_flag_changelog.response.429.messages.message`; string, required)
- `result` (`flagship_get_flag_changelog.response.429.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_get_flag_changelog.response.429.success`; boolean, required)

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

- `errors` (`flagship_get_flag_changelog.response.500.errors`; array of object, required)
  - `message` (`flagship_get_flag_changelog.response.500.errors.message`; string, required)
- `messages` (`flagship_get_flag_changelog.response.500.messages`; array of object, required)
  - `message` (`flagship_get_flag_changelog.response.500.messages.message`; string, required)
- `result` (`flagship_get_flag_changelog.response.500.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_get_flag_changelog.response.500.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/flagship/apps/flags/changelog/methods/list/index.md
