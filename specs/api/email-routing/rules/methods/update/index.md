---
title: "Update routing rule"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update routing rule

Path: API Reference › Email Routing › Rules

`PUT /zones/{zone_id}/email/routing/rules/{rule_identifier}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/email/routing/rules/{rule_identifier}`

Update actions and matches, or enable/disable specific routing rules. Forward actions require exactly one verified destination address.

Accepted token permissions (at least one required): `Email Routing Rules Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `rule_identifier` (`email-routing-routing-rules-update-routing-rule.path.rule_identifier`; string, required) — Routing rule identifier.
  - maxLength: `32` · example: `"a7e6fb77503c41d8a7f3113c6918f10c"`
- `zone_id` (`email-routing-routing-rules-update-routing-rule.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `actions` (`email-routing-routing-rules-update-routing-rule.actions`; array of object, required) — List actions patterns.
  - `type` (`email-routing-routing-rules-update-routing-rule.actions.type`; string, required) — Type of supported action.
    - one of `"drop"`, `"forward"`, `"worker"` · example: `"forward"`
  - `value` (`email-routing-routing-rules-update-routing-rule.actions.value`; array of string, optional) — List of values for the action. Currently limited to a single value.
    - maxLength: `90`
- `matchers` (`email-routing-routing-rules-update-routing-rule.matchers`; array of object, required) — Matching patterns to forward to your actions. Creating or updating a rule requires exactly one matcher.
  - `type` (`email-routing-routing-rules-update-routing-rule.matchers.type`; string, required) — Type of matcher.
    - one of `"all"`, `"literal"` · example: `"literal"`
  - `field` (`email-routing-routing-rules-update-routing-rule.matchers.field`; string, optional) — Field for type matcher. Required for `literal` matchers, and must be `to`.
    - one of `"to"` · example: `"to"`
  - `value` (`email-routing-routing-rules-update-routing-rule.matchers.value`; string, optional) — Value for matcher.
    - maxLength: `90` · example: `"test@example.com"`
- `enabled` (`email-routing-routing-rules-update-routing-rule.enabled`; boolean, optional) — Routing rule status.
  - one of `true`, `false` · default: `true` · example: `true`
- `name` (`email-routing-routing-rules-update-routing-rule.name`; string, optional) — Routing rule name.
  - maxLength: `256` · example: `"Send to user@example.net rule."`
- `owner_worker_tag` (`email-routing-routing-rules-update-routing-rule.owner_worker_tag`; string, optional) — Public tag (script_tag) of the Worker that owns this rule. Required when `source` is `wrangler`.
  - maxLength: `32` · example: `"a7e6fb77503c41d8a7f3113c6918f10c"`
- `priority` (`email-routing-routing-rules-update-routing-rule.priority`; number, optional) — Priority of the routing rule.
  - minimum: `0` · default: `0`
- `source` (`email-routing-routing-rules-update-routing-rule.source`; string, optional) — Who manages the rule. `api` covers dashboard, generic API, and Terraform; `wrangler` means the rule is managed by a Worker's wrangler.jsonc. Defaults to `api` when omitted on write.
  - one of `"api"`, `"wrangler"` · default: `"api"` · example: `"api"`

## Example request

```json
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
  "matchers": [
    {
      "field": "to",
      "type": "literal",
      "value": "test@example.com"
    }
  ],
  "name": "Send to user@example.net rule.",
  "owner_worker_tag": "a7e6fb77503c41d8a7f3113c6918f10c",
  "priority": 0,
  "source": "api"
}
```

## Code samples

### cf CLI

```cf
cf email-routing rules update <rule-identifier> \
    --actions <actions> \
    --matchers <matchers>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/zones/$ZONE_ID/email/routing/rules/$RULE_IDENTIFIER \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"actions":[{"type":"forward"}],"matchers":[{"type":"literal"}]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const emailRoutingRule = await client.emailRouting.rules.update(
  'a7e6fb77503c41d8a7f3113c6918f10c',
  {
    zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
    actions: [{ type: 'forward' }],
    matchers: [{ type: 'literal' }],
  },
);

console.log(emailRoutingRule.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
email_routing_rule = client.email_routing.rules.update(
    rule_identifier="a7e6fb77503c41d8a7f3113c6918f10c",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    actions=[{
        "type": "forward"
    }],
    matchers=[{
        "type": "literal"
    }],
)
print(email_routing_rule.id)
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
  emailRoutingRule, err := client.EmailRouting.Rules.Update(
    context.TODO(),
    "a7e6fb77503c41d8a7f3113c6918f10c",
    email_routing.RuleUpdateParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Actions: cloudflare.F([]email_routing.ActionParam{email_routing.ActionParam{
        Type: cloudflare.F(email_routing.ActionTypeForward),
      }}),
      Matchers: cloudflare.F([]email_routing.MatcherParam{email_routing.MatcherParam{
        Type: cloudflare.F(email_routing.MatcherTypeLiteral),
      }}),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", emailRoutingRule.ID)
}

```

### Terraform

```terraform
resource "cloudflare_email_routing_rule" "example_email_routing_rule" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  actions = [{
    type = "forward"
    value = ["destinationaddress@example.net"]
  }]
  matchers = [{
    type = "literal"
    field = "to"
    value = "test@example.com"
  }]
  enabled = true
  name = "Send to user@example.net rule."
  owner_worker_tag = "a7e6fb77503c41d8a7f3113c6918f10c"
  priority = 0
  source = "api"
}

# Import an existing cloudflare_email_routing_rule:
# terraform import cloudflare_email_routing_rule.example '<zone_id>/<rule_identifier>'
```

## Responses

### 200

Update routing rule response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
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
    "tag": "a7e6fb77503c41d8a7f3113c6918f10c"
  }
}
```

- `errors` (`email-routing-routing-rules-update-routing-rule.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email-routing-routing-rules-update-routing-rule.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email-routing-routing-rules-update-routing-rule.response.200.errors.message`; string, required)
  - `documentation_url` (`email-routing-routing-rules-update-routing-rule.response.200.errors.documentation_url`; string, optional)
  - `source` (`email-routing-routing-rules-update-routing-rule.response.200.errors.source`; object, optional)
    - `pointer` (`email-routing-routing-rules-update-routing-rule.response.200.errors.source.pointer`; string, optional)
- `messages` (`email-routing-routing-rules-update-routing-rule.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email-routing-routing-rules-update-routing-rule.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email-routing-routing-rules-update-routing-rule.response.200.messages.message`; string, required)
  - `documentation_url` (`email-routing-routing-rules-update-routing-rule.response.200.messages.documentation_url`; string, optional)
  - `source` (`email-routing-routing-rules-update-routing-rule.response.200.messages.source`; object, optional)
    - `pointer` (`email-routing-routing-rules-update-routing-rule.response.200.messages.source.pointer`; string, optional)
- `success` (`email-routing-routing-rules-update-routing-rule.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email-routing-routing-rules-update-routing-rule.response.200.result`; object, optional)
  - `actions` (`email-routing-routing-rules-update-routing-rule.response.200.result.actions`; array of object, optional) — List actions patterns.
    - `type` (`email-routing-routing-rules-update-routing-rule.response.200.result.actions.type`; string, required) — Type of supported action.
      - one of `"drop"`, `"forward"`, `"worker"` · example: `"forward"`
    - `value` (`email-routing-routing-rules-update-routing-rule.response.200.result.actions.value`; array of string, optional) — List of values for the action. Currently limited to a single value.
      - maxLength: `90`
  - `enabled` (`email-routing-routing-rules-update-routing-rule.response.200.result.enabled`; boolean, optional) — Routing rule status.
    - one of `true`, `false` · default: `true` · example: `true`
  - `id` (`email-routing-routing-rules-update-routing-rule.response.200.result.id`; string, optional) — Routing rule identifier.
    - maxLength: `32` · example: `"a7e6fb77503c41d8a7f3113c6918f10c"`
  - `matchers` (`email-routing-routing-rules-update-routing-rule.response.200.result.matchers`; array of object, optional) — Matching patterns to forward to your actions. Creating or updating a rule requires exactly one matcher.
    - `type` (`email-routing-routing-rules-update-routing-rule.response.200.result.matchers.type`; string, required) — Type of matcher.
      - one of `"all"`, `"literal"` · example: `"literal"`
    - `field` (`email-routing-routing-rules-update-routing-rule.response.200.result.matchers.field`; string, optional) — Field for type matcher. Required for `literal` matchers, and must be `to`.
      - one of `"to"` · example: `"to"`
    - `value` (`email-routing-routing-rules-update-routing-rule.response.200.result.matchers.value`; string, optional) — Value for matcher.
      - maxLength: `90` · example: `"test@example.com"`
  - `name` (`email-routing-routing-rules-update-routing-rule.response.200.result.name`; string, optional) — Routing rule name.
    - maxLength: `256` · example: `"Send to user@example.net rule."`
  - `priority` (`email-routing-routing-rules-update-routing-rule.response.200.result.priority`; number, optional) — Priority of the routing rule.
    - minimum: `0` · default: `0`
  - `source` (`email-routing-routing-rules-update-routing-rule.response.200.result.source`; string, optional) — Who manages the rule. `api` covers dashboard, generic API, and Terraform; `wrangler` means the rule is managed by a Worker's wrangler.jsonc. Defaults to `api` when omitted on write.
    - one of `"api"`, `"wrangler"` · default: `"api"` · example: `"api"`
  - `tag` (`email-routing-routing-rules-update-routing-rule.response.200.result.tag`; string, optional, deprecated) — Routing rule tag. (Deprecated, replaced by routing rule identifier)
    - maxLength: `32` · example: `"a7e6fb77503c41d8a7f3113c6918f10c"`

### 400

Error 2054: Destination address is not verified. A forward action destination address must be verified before it can be used in a rule.

### 422

Error 2007: Invalid Input. Forward actions must contain exactly one destination address.


Source: https://docs.cf-api-docs.workers.dev/api/email-routing/rules/methods/update/index.md
