---
title: "Update catch-all rule"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update catch-all rule

Path: API Reference › Email Routing › Rules › Catch All

`PUT /zones/{zone_id}/email/routing/rules/catch_all`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/email/routing/rules/catch_all`

Enable or disable catch-all routing rule, or change action to forward to a specific destination address. Forward actions require exactly one verified destination address.

Accepted token permissions (at least one required): `Email Routing Rules Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`email-routing-routing-rules-update-catch-all-rule.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `actions` (`email-routing-routing-rules-update-catch-all-rule.actions`; array of object, required) — List actions for the catch-all routing rule.
  - `type` (`email-routing-routing-rules-update-catch-all-rule.actions.type`; string, required) — Type of action for catch-all rule.
    - one of `"drop"`, `"forward"`, `"worker"` · example: `"forward"`
  - `value` (`email-routing-routing-rules-update-catch-all-rule.actions.value`; array of string, optional) — List of values for the action. Currently limited to a single value.
    - maxLength: `90`
- `matchers` (`email-routing-routing-rules-update-catch-all-rule.matchers`; array of object, required) — List of matchers for the catch-all routing rule.
  - `type` (`email-routing-routing-rules-update-catch-all-rule.matchers.type`; string, required) — Type of matcher. Default is 'all'.
    - one of `"all"` · example: `"all"`
- `enabled` (`email-routing-routing-rules-update-catch-all-rule.enabled`; boolean, optional) — Routing rule status.
  - one of `true`, `false` · default: `true` · example: `true`
- `name` (`email-routing-routing-rules-update-catch-all-rule.name`; string, optional) — Routing rule name.
  - maxLength: `256` · example: `"Send to user@example.net rule."`
- `owner_worker_tag` (`email-routing-routing-rules-update-catch-all-rule.owner_worker_tag`; string, optional) — Public tag (script_tag) of the Worker that owns this rule. Required when `source` is `wrangler`.
  - maxLength: `32` · example: `"a7e6fb77503c41d8a7f3113c6918f10c"`
- `source` (`email-routing-routing-rules-update-catch-all-rule.source`; string, optional) — Who manages the rule. `api` covers dashboard, generic API, and Terraform; `wrangler` means the rule is managed by a Worker's wrangler.jsonc. Defaults to `api` when omitted on write.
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
      "type": "all"
    }
  ],
  "name": "Send to user@example.net rule.",
  "owner_worker_tag": "a7e6fb77503c41d8a7f3113c6918f10c",
  "source": "api"
}
```

## Code samples

### cf CLI

```cf
cf email-routing rules catch-all update \
    --actions <actions> \
    --matchers <matchers>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/zones/$ZONE_ID/email/routing/rules/catch_all \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"actions":[{"type":"forward"}],"matchers":[{"type":"all"}]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const catchAll = await client.emailRouting.rules.catchAlls.update({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  actions: [{ type: 'forward' }],
  matchers: [{ type: 'all' }],
});

console.log(catchAll.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
catch_all = client.email_routing.rules.catch_alls.update(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    actions=[{
        "type": "forward"
    }],
    matchers=[{
        "type": "all"
    }],
)
print(catch_all.id)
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
  catchAll, err := client.EmailRouting.Rules.CatchAlls.Update(context.TODO(), email_routing.RuleCatchAllUpdateParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Actions: cloudflare.F([]email_routing.CatchAllActionParam{email_routing.CatchAllActionParam{
      Type: cloudflare.F(email_routing.CatchAllActionTypeForward),
    }}),
    Matchers: cloudflare.F([]email_routing.CatchAllMatcherParam{email_routing.CatchAllMatcherParam{
      Type: cloudflare.F(email_routing.CatchAllMatcherTypeAll),
    }}),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", catchAll.ID)
}

```

### Terraform

```terraform
resource "cloudflare_email_routing_catch_all" "example_email_routing_catch_all" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  actions = [{
    type = "forward"
    value = ["destinationaddress@example.net"]
  }]
  matchers = [{
    type = "all"
  }]
  enabled = true
  name = "Send to user@example.net rule."
  owner_worker_tag = "a7e6fb77503c41d8a7f3113c6918f10c"
  source = "api"
}

# Import an existing cloudflare_email_routing_catch_all:
# terraform import cloudflare_email_routing_catch_all.example '<zone_id>'
```

## Responses

### 200

Update catch-all rule response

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
        "type": "all"
      }
    ],
    "name": "Send to user@example.net rule.",
    "source": "api",
    "tag": "a7e6fb77503c41d8a7f3113c6918f10c"
  }
}
```

- `errors` (`email-routing-routing-rules-update-catch-all-rule.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email-routing-routing-rules-update-catch-all-rule.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email-routing-routing-rules-update-catch-all-rule.response.200.errors.message`; string, required)
  - `documentation_url` (`email-routing-routing-rules-update-catch-all-rule.response.200.errors.documentation_url`; string, optional)
  - `source` (`email-routing-routing-rules-update-catch-all-rule.response.200.errors.source`; object, optional)
    - `pointer` (`email-routing-routing-rules-update-catch-all-rule.response.200.errors.source.pointer`; string, optional)
- `messages` (`email-routing-routing-rules-update-catch-all-rule.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email-routing-routing-rules-update-catch-all-rule.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email-routing-routing-rules-update-catch-all-rule.response.200.messages.message`; string, required)
  - `documentation_url` (`email-routing-routing-rules-update-catch-all-rule.response.200.messages.documentation_url`; string, optional)
  - `source` (`email-routing-routing-rules-update-catch-all-rule.response.200.messages.source`; object, optional)
    - `pointer` (`email-routing-routing-rules-update-catch-all-rule.response.200.messages.source.pointer`; string, optional)
- `success` (`email-routing-routing-rules-update-catch-all-rule.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email-routing-routing-rules-update-catch-all-rule.response.200.result`; object, optional)
  - `actions` (`email-routing-routing-rules-update-catch-all-rule.response.200.result.actions`; array of object, optional) — List actions for the catch-all routing rule.
    - `type` (`email-routing-routing-rules-update-catch-all-rule.response.200.result.actions.type`; string, required) — Type of action for catch-all rule.
      - one of `"drop"`, `"forward"`, `"worker"` · example: `"forward"`
    - `value` (`email-routing-routing-rules-update-catch-all-rule.response.200.result.actions.value`; array of string, optional) — List of values for the action. Currently limited to a single value.
      - maxLength: `90`
  - `enabled` (`email-routing-routing-rules-update-catch-all-rule.response.200.result.enabled`; boolean, optional) — Routing rule status.
    - one of `true`, `false` · default: `true` · example: `true`
  - `id` (`email-routing-routing-rules-update-catch-all-rule.response.200.result.id`; string, optional) — Routing rule identifier.
    - maxLength: `32` · example: `"a7e6fb77503c41d8a7f3113c6918f10c"`
  - `matchers` (`email-routing-routing-rules-update-catch-all-rule.response.200.result.matchers`; array of object, optional) — List of matchers for the catch-all routing rule.
    - `type` (`email-routing-routing-rules-update-catch-all-rule.response.200.result.matchers.type`; string, required) — Type of matcher. Default is 'all'.
      - one of `"all"` · example: `"all"`
  - `name` (`email-routing-routing-rules-update-catch-all-rule.response.200.result.name`; string, optional) — Routing rule name.
    - maxLength: `256` · example: `"Send to user@example.net rule."`
  - `source` (`email-routing-routing-rules-update-catch-all-rule.response.200.result.source`; string, optional) — Who manages the rule. `api` covers dashboard, generic API, and Terraform; `wrangler` means the rule is managed by a Worker's wrangler.jsonc. Defaults to `api` when omitted on write.
    - one of `"api"`, `"wrangler"` · default: `"api"` · example: `"api"`
  - `tag` (`email-routing-routing-rules-update-catch-all-rule.response.200.result.tag`; string, optional, deprecated) — Routing rule tag. (Deprecated, replaced by routing rule identifier)
    - maxLength: `32` · example: `"a7e6fb77503c41d8a7f3113c6918f10c"`

### 400

Error 2054: Destination address is not verified. A forward action destination address must be verified before it can be used in a rule.

### 422

Error 2007: Invalid Input. Forward actions must contain exactly one destination address.


Source: https://docs.cf-api-docs.workers.dev/api/email-routing/rules/catch-all/methods/update/index.md
