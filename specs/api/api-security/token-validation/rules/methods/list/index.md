---
title: "List token validation rules"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List token validation rules

Path: API Reference › API Security › Token Validation › Rules

`GET /zones/{zone_id}/token_validation/rules`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/token_validation/rules`

Lists token validation rules for the zone, with filters for configuration, action, state, ID, and host.

Accepted token permissions (at least one required): `Account API Gateway`, `Account API Gateway Read`, `Domain API Gateway`, `Domain API Gateway Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`token-validation-rules-list.path.zone_id`; string, required) — Identifier.
  - maxLength: `32`

## Query parameters

- `per_page` (`token-validation-rules-list.query.per_page`; integer, optional) — Maximum number of results per page.
  - maximum: `50` · minimum: `5` · default: `20`
- `page` (`token-validation-rules-list.query.page`; integer, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `token_configuration` (`token-validation-rules-list.query.token_configuration`; array of unknown, optional) — Select rules using any of these token configurations.
  - example: `["f0963ed4-f3a1-4599-8a61-9e5658c865e0,3aad66bb-059d-4b3d-87e1-cdf4d406f412"]`
- `action` (`token-validation-rules-list.query.action`; string, optional) — Action to take on requests that match operations included in `selector` and fail `expression`.
  - one of `"log"`, `"block"` · example: `"log"`
- `enabled` (`token-validation-rules-list.query.enabled`; boolean, optional) — Toggle rule on or off.
  - example: `true`
- `id` (`token-validation-rules-list.query.id`; string, optional) — Select rules with these IDs.
  - maxLength: `36` · minLength: `36`
- `rule_id` (`token-validation-rules-list.query.rule_id`; string, optional) — Select rules with these IDs.
  - maxLength: `36` · minLength: `36`
- `host` (`token-validation-rules-list.query.host`; string, optional) — Select rules with this host in `include`.
  - format: `hostname` · maxLength: `255` · example: `"www.example.com"`
- `hostname` (`token-validation-rules-list.query.hostname`; string, optional) — Select rules with this host in `include`.
  - format: `hostname` · maxLength: `255` · example: `"www.example.com"`

## Code samples

### cf CLI

```cf
cf api-security token-validation rules list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/token_validation/rules \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const tokenValidationRule of client.tokenValidation.rules.list({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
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
page = client.token_validation.rules.list(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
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
  page, err := client.TokenValidation.Rules.List(context.TODO(), token_validation.RuleListParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_token_validation_rules" "example_token_validation_rules" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  rule_id = "4a7ee8d3-dd63-4ceb-9d5f-c27831854ce7"
}

data "cloudflare_token_validation_rules_list" "example_token_validation_rules_list" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  id = "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
  action = "log"
  enabled = true
  host = "www.example.com"
  hostname = "www.example.com"
  rule_id = "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
  token_configuration = ["f174e90a-fafe-4643-bbbc-4a0ed4fc8415"]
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

- `errors` (`token-validation-rules-list.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`token-validation-rules-list.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`token-validation-rules-list.response.200.errors.message`; string, required)
  - `documentation_url` (`token-validation-rules-list.response.200.errors.documentation_url`; string, optional)
  - `source` (`token-validation-rules-list.response.200.errors.source`; object, optional)
    - `pointer` (`token-validation-rules-list.response.200.errors.source.pointer`; string, optional)
- `messages` (`token-validation-rules-list.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`token-validation-rules-list.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`token-validation-rules-list.response.200.messages.message`; string, required)
  - `documentation_url` (`token-validation-rules-list.response.200.messages.documentation_url`; string, optional)
  - `source` (`token-validation-rules-list.response.200.messages.source`; object, optional)
    - `pointer` (`token-validation-rules-list.response.200.messages.source.pointer`; string, optional)
- `success` (`token-validation-rules-list.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`token-validation-rules-list.response.200.result`; array of object, required)
  - `action` (`token-validation-rules-list.response.200.result.action`; string, required) — Action to take on requests that match operations included in `selector` and fail `expression`.
    - one of `"log"`, `"block"` · example: `"log"`
  - `description` (`token-validation-rules-list.response.200.result.description`; string, required) — A human-readable description that gives more details than `title`.
    - maxLength: `500` · example: `"Long description for Token Validation Rule"`
  - `enabled` (`token-validation-rules-list.response.200.result.enabled`; boolean, required) — Toggle rule on or off.
    - example: `true`
  - `expression` (`token-validation-rules-list.response.200.result.expression`; string, required) — Rule expression. Requests that fail to match this expression will be subject to `action`. For details on expressions, see the [Cloudflare Docs](https://developers.cloudflare.com/api-shield/security/jwt-validation/).
    - example: `"is_jwt_valid(\"52973293-cb04-4a97-8f55-e7d2ad1107dd\") or is_jwt_valid(\"46eab8d1-6376-45e3-968f-2c649d77d423\")"`
  - `selector` (`token-validation-rules-list.response.200.result.selector`; object, required) — Select operations covered by this rule. For details on selectors, see the [Cloudflare Docs](https://developers.cloudflare.com/api-shield/security/jwt-validation/).
    - `exclude` (`token-validation-rules-list.response.200.result.selector.exclude`; array of object, optional, nullable) — Ignore operations that were otherwise included by `include`.
      - `operation_ids` (`token-validation-rules-list.response.200.result.selector.exclude.operation_ids`; array of unknown, optional) — Excluded operation IDs.
        - maxLength: `36` · minLength: `36` · example: `["f9c5615e-fe15-48ce-bec6-cfc1946f1bec","56828eae-035a-4396-ba07-51c66d680a04"]`
    - `include` (`token-validation-rules-list.response.200.result.selector.include`; array of object, optional, nullable) — Select all matching operations.
      - `host` (`token-validation-rules-list.response.200.result.selector.include.host`; array of string, optional) — Included hostnames.
        - format: `hostname` · maxLength: `255` · example: `["v1.example.com","v2.example.com"]`
  - `title` (`token-validation-rules-list.response.200.result.title`; string, required) — A human-readable name for the rule.
    - maxLength: `50` · example: `"Example Token Validation Rule"`
  - `created_at` (`token-validation-rules-list.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `id` (`token-validation-rules-list.response.200.result.id`; string, optional) — UUID.
    - maxLength: `36` · minLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `last_updated` (`token-validation-rules-list.response.200.result.last_updated`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
- `result_info` (`token-validation-rules-list.response.200.result_info`; object, optional)
  - `count` (`token-validation-rules-list.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`token-validation-rules-list.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`token-validation-rules-list.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`token-validation-rules-list.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`token-validation-rules-list.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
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

- `errors` (`token-validation-rules-list.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`token-validation-rules-list.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`token-validation-rules-list.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`token-validation-rules-list.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/api-security/token-validation/rules/methods/list/index.md
