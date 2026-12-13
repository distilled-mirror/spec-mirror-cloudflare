---
title: "Delete a firewall rule"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a firewall rule

> **Deprecated.**

Path: API Reference › Firewall › Rules

`DELETE /zones/{zone_id}/firewall/rules/{rule_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/firewall/rules/{rule_id}`

**This endpoint has been deprecated and returns 410 Gone. Please use the [Rulesets API](https://developers.cloudflare.com/ruleset-engine/) instead.**

Deletes an existing firewall rule.

Accepted token permissions (at least one required): `Firewall Services Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `rule_id` (`firewall-rules-delete-a-firewall-rule.path.rule_id`; string, required) — The unique identifier of the firewall rule.
  - maxLength: `32` · example: `"372e67954025e0ba6aaa6d586b9e0b60"`
- `zone_id` (`firewall-rules-delete-a-firewall-rule.path.zone_id`; string, required) — Defines an identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `delete_filter_if_unused` (`firewall-rules-delete-a-firewall-rule.delete_filter_if_unused`; boolean, optional) — When true, indicates that Cloudflare should also delete the associated filter if there are no other firewall rules referencing the filter.

## Example request

```json
{
  "delete_filter_if_unused": true
}
```

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/zones/$ZONE_ID/firewall/rules/$RULE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const firewallRule = await client.firewall.rules.delete('372e67954025e0ba6aaa6d586b9e0b60', {
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(firewallRule.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
firewall_rule = client.firewall.rules.delete(
    rule_id="372e67954025e0ba6aaa6d586b9e0b60",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(firewall_rule.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/firewall"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  firewallRule, err := client.Firewall.Rules.Delete(
    context.TODO(),
    "372e67954025e0ba6aaa6d586b9e0b60",
    firewall.RuleDeleteParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", firewallRule.ID)
}

```

### Terraform

```terraform
resource "cloudflare_firewall_rule" "example_firewall_rule" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  action = {
    mode = "challenge"
    response = {
      body = "<error>This request has been rate-limited.</error>"
      content_type = "text/xml"
    }
    timeout = 86400
  }
  filter = {
    description = "Restrict access from these browsers on this address range."
    expression = "(http.request.uri.path ~ \".*wp-login.php\" or http.request.uri.path ~ \".*xmlrpc.php\") and ip.addr ne 172.16.22.155"
    paused = false
    ref = "FIL-100"
  }
}

# Import an existing cloudflare_firewall_rule:
# terraform import cloudflare_firewall_rule.example '<zone_id>/<rule_id>'
```

## Responses

### 200

Delete a firewall rule response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "action": "block",
    "description": "Blocks traffic identified during investigation for MIR-31",
    "id": "372e67954025e0ba6aaa6d586b9e0b60",
    "paused": false,
    "priority": 50,
    "products": [
      "waf"
    ],
    "ref": "MIR-31",
    "filter": {
      "description": "Restrict access from these browsers on this address range.",
      "expression": "(http.request.uri.path ~ \".*wp-login.php\" or http.request.uri.path ~ \".*xmlrpc.php\") and ip.addr ne 172.16.22.155",
      "id": "372e67954025e0ba6aaa6d586b9e0b61",
      "paused": false,
      "ref": "FIL-100"
    }
  },
  "success": true
}
```

- `errors` (`firewall-rules-delete-a-firewall-rule.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`firewall-rules-delete-a-firewall-rule.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`firewall-rules-delete-a-firewall-rule.response.200.errors.message`; string, required)
- `messages` (`firewall-rules-delete-a-firewall-rule.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`firewall-rules-delete-a-firewall-rule.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`firewall-rules-delete-a-firewall-rule.response.200.messages.message`; string, required)
- `result` (`firewall-rules-delete-a-firewall-rule.response.200.result`; object, required)
  - `action` (`firewall-rules-delete-a-firewall-rule.response.200.result.action`; string, optional) — The action to apply to a matched request. The `log` action is only available on an Enterprise plan.
    - one of `"block"`, `"challenge"`, `"js_challenge"`, `"managed_challenge"`, `"allow"`, `"log"`, `"bypass"` · example: `"block"`
  - `description` (`firewall-rules-delete-a-firewall-rule.response.200.result.description`; string, optional) — An informative summary of the firewall rule.
    - maxLength: `500` · example: `"Blocks traffic identified during investigation for MIR-31"`
  - `id` (`firewall-rules-delete-a-firewall-rule.response.200.result.id`; string, optional) — The unique identifier of the firewall rule.
    - maxLength: `32` · example: `"372e67954025e0ba6aaa6d586b9e0b60"`
  - `paused` (`firewall-rules-delete-a-firewall-rule.response.200.result.paused`; boolean, optional) — When true, indicates that the firewall rule is currently paused.
    - example: `false`
  - `priority` (`firewall-rules-delete-a-firewall-rule.response.200.result.priority`; number, optional) — The priority of the rule. Optional value used to define the processing order. A lower number indicates a higher priority. If not provided, rules with a defined priority will be processed before rules without a priority.
    - maximum: `2147483647` · minimum: `0` · example: `50`
  - `products` (`firewall-rules-delete-a-firewall-rule.response.200.result.products`; array of string, optional)
    - one of `"zoneLockdown"`, `"uaBlock"`, `"bic"`, `"hot"`, `"securityLevel"`, `"rateLimit"`, `"waf"`
  - `ref` (`firewall-rules-delete-a-firewall-rule.response.200.result.ref`; string, optional) — A short reference tag. Allows you to select related firewall rules.
    - maxLength: `50` · example: `"MIR-31"`
  - `filter` (`firewall-rules-delete-a-firewall-rule.response.200.result.filter`; one of, optional)
    - one of the following:
      - `firewall_filter`
        - `description` (`firewall_filter.description`; string, optional) — An informative summary of the filter.
          - maxLength: `500` · example: `"Restrict access from these browsers on this address range."`
        - `expression` (`firewall_filter.expression`; string, optional) — The filter expression. For more information, refer to [Expressions](https://developers.cloudflare.com/ruleset-engine/rules-language/expressions/).
          - example: `"(http.request.uri.path ~ \".*wp-login.php\" or http.request.uri.path ~ \".*xmlrpc.php\") and ip.addr ne 172.16.22.155"`
        - `id` (`firewall_filter.id`; string, optional) — The unique identifier of the filter.
          - maxLength: `32` · minLength: `32` · example: `"372e67954025e0ba6aaa6d586b9e0b61"`
        - `paused` (`firewall_filter.paused`; boolean, optional) — When true, indicates that the filter is currently paused.
          - example: `false`
        - `ref` (`firewall_filter.ref`; string, optional) — A short reference tag. Allows you to select related filters.
          - maxLength: `50` · example: `"FIL-100"`
      - `firewall_deleted-filter`
        - `deleted` (`firewall_deleted-filter.deleted`; boolean, required) — When true, indicates that the firewall rule was deleted.
          - example: `true`
        - `id` (`firewall_deleted-filter.id`; string, required) — The unique identifier of the filter.
          - maxLength: `32` · minLength: `32` · example: `"372e67954025e0ba6aaa6d586b9e0b61"`
- `success` (`firewall-rules-delete-a-firewall-rule.response.200.success`; boolean, required) — Defines whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Delete a firewall rule response failure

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

- `errors` (`firewall-rules-delete-a-firewall-rule.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`firewall-rules-delete-a-firewall-rule.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`firewall-rules-delete-a-firewall-rule.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`firewall-rules-delete-a-firewall-rule.response.4XX.success`; boolean, required) — Defines whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/firewall/rules/methods/delete/index.md
