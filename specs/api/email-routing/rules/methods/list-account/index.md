---
title: "List account or zone routing rules"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List account or zone routing rules

Path: API Reference › Email Routing › Rules

`GET /{account_or_zone}/{account_or_zone_id}/email/routing/rules`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/email/routing/rules`

Lists existing routing rules across all zones in the account or zone.

Accepted token permissions (at least one required): `Email Routing Account Rules Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_or_zone` (`email-routing-routing-rules-list-account-routing-rules.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `account_or_zone_id` (`email-routing-routing-rules-list-account-routing-rules.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `page` (`email-routing-routing-rules-list-account-routing-rules.query.page`; number, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `per_page` (`email-routing-routing-rules-list-account-routing-rules.query.per_page`; number, optional) — Maximum number of results per page.
  - maximum: `50` · minimum: `5` · default: `20`
- `enabled` (`email-routing-routing-rules-list-account-routing-rules.query.enabled`; boolean, optional) — Filter by enabled routing rules.
  - one of `true`, `false` · example: `true`

## Code samples

### cf CLI

```cf
cf email-routing rules list-account
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/email/routing/rules \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const accountRule of client.emailRouting.accountRules.list({
  account_id: 'account_id',
})) {
  console.log(accountRule.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.email_routing.account_rules.list(
    account_id="account_id",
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
  "github.com/cloudflare/cloudflare-go/email_routing"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.EmailRouting.AccountRules.List(context.TODO(), email_routing.AccountRuleListParams{

  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_email_routing_rule" "example_email_routing_rule" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  rule_identifier = "a7e6fb77503c41d8a7f3113c6918f10c"
}

data "cloudflare_email_routing_rules" "example_email_routing_rules" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  enabled = true
}
```

## Responses

### 200

List account or zone routing rules response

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
    "total_count": 1,
    "total_pages": 100
  },
  "result": [
    {
      "actions": [
        {
          "type": "forward",
          "value": [
            "destinationaddress@example.net"
          ]
        }
      ],
      "enabled": true,
      "id": "a7e6fb77503c41d8a7f3113c6918f10c",
      "matchers": [
        {
          "field": "to",
          "type": "literal",
          "value": "test@example.com"
        }
      ],
      "name": "Send to user@example.net rule.",
      "priority": 0,
      "source": "api",
      "tag": "a7e6fb77503c41d8a7f3113c6918f10c",
      "zone": {
        "name": "example.com",
        "tag": "023e105f4ecef8ad9ca31a8372d0c353"
      }
    }
  ]
}
```

- `errors` (`email-routing-routing-rules-list-account-routing-rules.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email-routing-routing-rules-list-account-routing-rules.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email-routing-routing-rules-list-account-routing-rules.response.200.errors.message`; string, required)
  - `documentation_url` (`email-routing-routing-rules-list-account-routing-rules.response.200.errors.documentation_url`; string, optional)
  - `source` (`email-routing-routing-rules-list-account-routing-rules.response.200.errors.source`; object, optional)
    - `pointer` (`email-routing-routing-rules-list-account-routing-rules.response.200.errors.source.pointer`; string, optional)
- `messages` (`email-routing-routing-rules-list-account-routing-rules.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email-routing-routing-rules-list-account-routing-rules.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email-routing-routing-rules-list-account-routing-rules.response.200.messages.message`; string, required)
  - `documentation_url` (`email-routing-routing-rules-list-account-routing-rules.response.200.messages.documentation_url`; string, optional)
  - `source` (`email-routing-routing-rules-list-account-routing-rules.response.200.messages.source`; object, optional)
    - `pointer` (`email-routing-routing-rules-list-account-routing-rules.response.200.messages.source.pointer`; string, optional)
- `success` (`email-routing-routing-rules-list-account-routing-rules.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`email-routing-routing-rules-list-account-routing-rules.response.200.result_info`; object, optional)
  - `count` (`email-routing-routing-rules-list-account-routing-rules.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`email-routing-routing-rules-list-account-routing-rules.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`email-routing-routing-rules-list-account-routing-rules.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`email-routing-routing-rules-list-account-routing-rules.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `1`
- `result` (`email-routing-routing-rules-list-account-routing-rules.response.200.result`; array of object, optional)
  - `actions` (`email-routing-routing-rules-list-account-routing-rules.response.200.result.actions`; array of object, optional) — List actions patterns.
    - `type` (`email-routing-routing-rules-list-account-routing-rules.response.200.result.actions.type`; string, required) — Type of supported action.
      - one of `"drop"`, `"forward"`, `"worker"` · example: `"forward"`
    - `value` (`email-routing-routing-rules-list-account-routing-rules.response.200.result.actions.value`; array of string, optional) — List of values for the action. Currently limited to a single value.
      - maxLength: `90`
  - `enabled` (`email-routing-routing-rules-list-account-routing-rules.response.200.result.enabled`; boolean, optional) — Routing rule status.
    - one of `true`, `false` · default: `true` · example: `true`
  - `id` (`email-routing-routing-rules-list-account-routing-rules.response.200.result.id`; string, optional) — Routing rule identifier.
    - maxLength: `32` · example: `"a7e6fb77503c41d8a7f3113c6918f10c"`
  - `matchers` (`email-routing-routing-rules-list-account-routing-rules.response.200.result.matchers`; array of object, optional) — Matching patterns to forward to your actions. Creating or updating a rule requires exactly one matcher.
    - `type` (`email-routing-routing-rules-list-account-routing-rules.response.200.result.matchers.type`; string, required) — Type of matcher.
      - one of `"all"`, `"literal"` · example: `"literal"`
    - `field` (`email-routing-routing-rules-list-account-routing-rules.response.200.result.matchers.field`; string, optional) — Field for type matcher. Required for `literal` matchers, and must be `to`.
      - one of `"to"` · example: `"to"`
    - `value` (`email-routing-routing-rules-list-account-routing-rules.response.200.result.matchers.value`; string, optional) — Value for matcher.
      - maxLength: `90` · example: `"test@example.com"`
  - `name` (`email-routing-routing-rules-list-account-routing-rules.response.200.result.name`; string, optional) — Routing rule name.
    - maxLength: `256` · example: `"Send to user@example.net rule."`
  - `priority` (`email-routing-routing-rules-list-account-routing-rules.response.200.result.priority`; number, optional) — Priority of the routing rule.
    - minimum: `0` · default: `0`
  - `source` (`email-routing-routing-rules-list-account-routing-rules.response.200.result.source`; string, optional) — Who manages the rule. `api` covers dashboard, generic API, and Terraform; `wrangler` means the rule is managed by a Worker's wrangler.jsonc. Defaults to `api` when omitted on write.
    - one of `"api"`, `"wrangler"` · default: `"api"` · example: `"api"`
  - `tag` (`email-routing-routing-rules-list-account-routing-rules.response.200.result.tag`; string, optional, deprecated) — Routing rule tag. (Deprecated, replaced by routing rule identifier)
    - maxLength: `32` · example: `"a7e6fb77503c41d8a7f3113c6918f10c"`
  - `zone` (`email-routing-routing-rules-list-account-routing-rules.response.200.result.zone`; object, optional) — Zone information for the routing rule.
    - `name` (`email-routing-routing-rules-list-account-routing-rules.response.200.result.zone.name`; string, optional) — Zone name.
      - example: `"example.com"`
    - `tag` (`email-routing-routing-rules-list-account-routing-rules.response.200.result.zone.tag`; string, optional) — Zone tag.
      - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

### 403

Authentication error or missing account or zone rule list permission.


Source: https://docs.cf-api-docs.workers.dev/api/email-routing/rules/methods/list-account/index.md
