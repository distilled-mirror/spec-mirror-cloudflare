---
title: "Create token validation rules"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create token validation rules

Path: API Reference › API Security › Token Validation › Rules

`POST /zones/{zone_id}/token_validation/rules/bulk`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/token_validation/rules/bulk`

Creates multiple token validation rules for the zone in one request.

Accepted token permissions (at least one required): `Account API Gateway`, `Domain API Gateway`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`token-validation-rules-bulk-create.path.zone_id`; string, required) — Identifier.
  - maxLength: `32`

## Request body

_Required._

- `action` (`token-validation-rules-bulk-create.action`; string, required) — Action to take on requests that match operations included in `selector` and fail `expression`.
  - one of `"log"`, `"block"` · example: `"log"`
- `description` (`token-validation-rules-bulk-create.description`; string, required) — A human-readable description that gives more details than `title`.
  - maxLength: `500` · example: `"Long description for Token Validation Rule"`
- `enabled` (`token-validation-rules-bulk-create.enabled`; boolean, required) — Toggle rule on or off.
  - example: `true`
- `expression` (`token-validation-rules-bulk-create.expression`; string, required) — Rule expression. Requests that fail to match this expression will be subject to `action`. For details on expressions, see the [Cloudflare Docs](https://developers.cloudflare.com/api-shield/security/jwt-validation/).
  - example: `"is_jwt_valid(\"52973293-cb04-4a97-8f55-e7d2ad1107dd\") or is_jwt_valid(\"46eab8d1-6376-45e3-968f-2c649d77d423\")"`
- `selector` (`token-validation-rules-bulk-create.selector`; object, required) — Select operations covered by this rule. For details on selectors, see the [Cloudflare Docs](https://developers.cloudflare.com/api-shield/security/jwt-validation/).
  - `exclude` (`token-validation-rules-bulk-create.selector.exclude`; array of object, optional, nullable) — Ignore operations that were otherwise included by `include`.
    - `operation_ids` (`token-validation-rules-bulk-create.selector.exclude.operation_ids`; array of unknown, optional) — Excluded operation IDs.
      - maxLength: `36` · minLength: `36` · example: `["f9c5615e-fe15-48ce-bec6-cfc1946f1bec","56828eae-035a-4396-ba07-51c66d680a04"]`
  - `include` (`token-validation-rules-bulk-create.selector.include`; array of object, optional, nullable) — Select all matching operations.
    - `host` (`token-validation-rules-bulk-create.selector.include.host`; array of string, optional) — Included hostnames.
      - format: `hostname` · maxLength: `255` · example: `["v1.example.com","v2.example.com"]`
- `title` (`token-validation-rules-bulk-create.title`; string, required) — A human-readable name for the rule.
  - maxLength: `50` · example: `"Example Token Validation Rule"`

## Example request

```json
[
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
    "title": "Example Token Validation Rule"
  }
]
```

## Code samples

### cf CLI

```cf
cf api-security token-validation rules bulk-create
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/zones/$ZONE_ID/token_validation/rules/bulk \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '[{"action":"log","description":"Long description for Token Validation Rule","enabled":true,"expression":"is_jwt_valid(\"52973293-cb04-4a97-8f55-e7d2ad1107dd\") or is_jwt_valid(\"46eab8d1-6376-45e3-968f-2c649d77d423\")","selector":{},"title":"Example Token Validation Rule"}]'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const tokenValidationRule of client.tokenValidation.rules.bulkCreate({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  body: [
    {
      action: 'log',
      description: 'Long description for Token Validation Rule',
      enabled: true,
      expression:
        'is_jwt_valid("52973293-cb04-4a97-8f55-e7d2ad1107dd") or is_jwt_valid("46eab8d1-6376-45e3-968f-2c649d77d423")',
      selector: {},
      title: 'Example Token Validation Rule',
    },
  ],
})) {
  console.log(tokenValidationRule.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.token_validation.rules.bulk_create(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    body=[{
        "action": "log",
        "description": "Long description for Token Validation Rule",
        "enabled": True,
        "expression": "is_jwt_valid(\"52973293-cb04-4a97-8f55-e7d2ad1107dd\") or is_jwt_valid(\"46eab8d1-6376-45e3-968f-2c649d77d423\")",
        "selector": {},
        "title": "Example Token Validation Rule",
    }],
)
page = page.result[0]
print(page.id)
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
  page, err := client.TokenValidation.Rules.BulkNew(context.TODO(), token_validation.RuleBulkNewParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Body: []token_validation.RuleBulkNewParamsBody{token_validation.RuleBulkNewParamsBody{
      Action: cloudflare.F(token_validation.RuleBulkNewParamsBodyActionLog),
      Description: cloudflare.F("Long description for Token Validation Rule"),
      Enabled: cloudflare.F(true),
      Expression: cloudflare.F(`is_jwt_valid("52973293-cb04-4a97-8f55-e7d2ad1107dd") or is_jwt_valid("46eab8d1-6376-45e3-968f-2c649d77d423")`),
      Selector: cloudflare.F(token_validation.RuleBulkNewParamsBodySelector{

      }),
      Title: cloudflare.F("Example Token Validation Rule"),
    }},
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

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
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000,
    "total_pages": 100
  },
  "result": [
    {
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
  ]
}
```

- `errors` (`token-validation-rules-bulk-create.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`token-validation-rules-bulk-create.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`token-validation-rules-bulk-create.response.200.errors.message`; string, required)
  - `documentation_url` (`token-validation-rules-bulk-create.response.200.errors.documentation_url`; string, optional)
  - `source` (`token-validation-rules-bulk-create.response.200.errors.source`; object, optional)
    - `pointer` (`token-validation-rules-bulk-create.response.200.errors.source.pointer`; string, optional)
- `messages` (`token-validation-rules-bulk-create.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`token-validation-rules-bulk-create.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`token-validation-rules-bulk-create.response.200.messages.message`; string, required)
  - `documentation_url` (`token-validation-rules-bulk-create.response.200.messages.documentation_url`; string, optional)
  - `source` (`token-validation-rules-bulk-create.response.200.messages.source`; object, optional)
    - `pointer` (`token-validation-rules-bulk-create.response.200.messages.source.pointer`; string, optional)
- `success` (`token-validation-rules-bulk-create.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`token-validation-rules-bulk-create.response.200.result`; array of object, required)
  - `action` (`token-validation-rules-bulk-create.response.200.result.action`; string, required) — Action to take on requests that match operations included in `selector` and fail `expression`.
    - one of `"log"`, `"block"` · example: `"log"`
  - `description` (`token-validation-rules-bulk-create.response.200.result.description`; string, required) — A human-readable description that gives more details than `title`.
    - maxLength: `500` · example: `"Long description for Token Validation Rule"`
  - `enabled` (`token-validation-rules-bulk-create.response.200.result.enabled`; boolean, required) — Toggle rule on or off.
    - example: `true`
  - `expression` (`token-validation-rules-bulk-create.response.200.result.expression`; string, required) — Rule expression. Requests that fail to match this expression will be subject to `action`. For details on expressions, see the [Cloudflare Docs](https://developers.cloudflare.com/api-shield/security/jwt-validation/).
    - example: `"is_jwt_valid(\"52973293-cb04-4a97-8f55-e7d2ad1107dd\") or is_jwt_valid(\"46eab8d1-6376-45e3-968f-2c649d77d423\")"`
  - `selector` (`token-validation-rules-bulk-create.response.200.result.selector`; object, required) — Select operations covered by this rule. For details on selectors, see the [Cloudflare Docs](https://developers.cloudflare.com/api-shield/security/jwt-validation/).
    - `exclude` (`token-validation-rules-bulk-create.response.200.result.selector.exclude`; array of object, optional, nullable) — Ignore operations that were otherwise included by `include`.
      - `operation_ids` (`token-validation-rules-bulk-create.response.200.result.selector.exclude.operation_ids`; array of unknown, optional) — Excluded operation IDs.
        - maxLength: `36` · minLength: `36` · example: `["f9c5615e-fe15-48ce-bec6-cfc1946f1bec","56828eae-035a-4396-ba07-51c66d680a04"]`
    - `include` (`token-validation-rules-bulk-create.response.200.result.selector.include`; array of object, optional, nullable) — Select all matching operations.
      - `host` (`token-validation-rules-bulk-create.response.200.result.selector.include.host`; array of string, optional) — Included hostnames.
        - format: `hostname` · maxLength: `255` · example: `["v1.example.com","v2.example.com"]`
  - `title` (`token-validation-rules-bulk-create.response.200.result.title`; string, required) — A human-readable name for the rule.
    - maxLength: `50` · example: `"Example Token Validation Rule"`
  - `created_at` (`token-validation-rules-bulk-create.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `id` (`token-validation-rules-bulk-create.response.200.result.id`; string, optional) — UUID.
    - maxLength: `36` · minLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `last_updated` (`token-validation-rules-bulk-create.response.200.result.last_updated`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
- `result_info` (`token-validation-rules-bulk-create.response.200.result_info`; object, optional)
  - `count` (`token-validation-rules-bulk-create.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`token-validation-rules-bulk-create.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`token-validation-rules-bulk-create.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`token-validation-rules-bulk-create.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`token-validation-rules-bulk-create.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`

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

- `errors` (`token-validation-rules-bulk-create.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`token-validation-rules-bulk-create.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`token-validation-rules-bulk-create.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`token-validation-rules-bulk-create.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/api-security/token-validation/rules/methods/bulk-create/index.md
