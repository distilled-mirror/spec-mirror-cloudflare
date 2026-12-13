---
title: "List firewall rules"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List firewall rules

> **Deprecated.**

Path: API Reference › Firewall › Rules

`GET /zones/{zone_id}/firewall/rules`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/firewall/rules`

**This endpoint has been deprecated and returns 410 Gone. Please use the [Rulesets API](https://developers.cloudflare.com/ruleset-engine/) instead.**

Fetches firewall rules in a zone. You can filter the results using several optional parameters.

Accepted token permissions (at least one required): `Firewall Services Write`, `Firewall Services Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`firewall-rules-list-firewall-rules.path.zone_id`; string, required) — Defines an identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `description` (`firewall-rules-list-firewall-rules.query.description`; string, optional) — A case-insensitive string to find in the description.
  - example: `"mir"`
- `action` (`firewall-rules-list-firewall-rules.query.action`; string, optional) — The action to search for. Must be an exact match.
  - example: `"block"`
- `page` (`firewall-rules-list-firewall-rules.query.page`; number, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `per_page` (`firewall-rules-list-firewall-rules.query.per_page`; number, optional) — Number of firewall rules per page.
  - maximum: `100` · minimum: `5` · default: `25`
- `id` (`firewall-rules-list-firewall-rules.query.id`; string, optional) — The unique identifier of the firewall rule.
  - maxLength: `32` · example: `"372e67954025e0ba6aaa6d586b9e0b60"`
- `paused` (`firewall-rules-list-firewall-rules.query.paused`; boolean, optional) — When true, indicates that the firewall rule is currently paused.
  - example: `false`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/firewall/rules \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const firewallRule of client.firewall.rules.list({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(firewallRule.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.firewall.rules.list(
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
  "github.com/cloudflare/cloudflare-go/firewall"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Firewall.Rules.List(context.TODO(), firewall.RuleListParams{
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
data "cloudflare_firewall_rules" "example_firewall_rules" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  id = "372e67954025e0ba6aaa6d586b9e0b60"
  action = "block"
  description = "mir"
  paused = false
}
```

## Responses

### 200

List firewall rules response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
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
    }
  ],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000
  }
}
```

- `errors` (`firewall-rules-list-firewall-rules.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`firewall-rules-list-firewall-rules.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`firewall-rules-list-firewall-rules.response.200.errors.message`; string, required)
- `messages` (`firewall-rules-list-firewall-rules.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`firewall-rules-list-firewall-rules.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`firewall-rules-list-firewall-rules.response.200.messages.message`; string, required)
- `result` (`firewall-rules-list-firewall-rules.response.200.result`; array of object, required)
  - `action` (`firewall-rules-list-firewall-rules.response.200.result.action`; string, optional) — The action to apply to a matched request. The `log` action is only available on an Enterprise plan.
    - one of `"block"`, `"challenge"`, `"js_challenge"`, `"managed_challenge"`, `"allow"`, `"log"`, `"bypass"` · example: `"block"`
  - `description` (`firewall-rules-list-firewall-rules.response.200.result.description`; string, optional) — An informative summary of the firewall rule.
    - maxLength: `500` · example: `"Blocks traffic identified during investigation for MIR-31"`
  - `id` (`firewall-rules-list-firewall-rules.response.200.result.id`; string, optional) — The unique identifier of the firewall rule.
    - maxLength: `32` · example: `"372e67954025e0ba6aaa6d586b9e0b60"`
  - `paused` (`firewall-rules-list-firewall-rules.response.200.result.paused`; boolean, optional) — When true, indicates that the firewall rule is currently paused.
    - example: `false`
  - `priority` (`firewall-rules-list-firewall-rules.response.200.result.priority`; number, optional) — The priority of the rule. Optional value used to define the processing order. A lower number indicates a higher priority. If not provided, rules with a defined priority will be processed before rules without a priority.
    - maximum: `2147483647` · minimum: `0` · example: `50`
  - `products` (`firewall-rules-list-firewall-rules.response.200.result.products`; array of string, optional)
    - one of `"zoneLockdown"`, `"uaBlock"`, `"bic"`, `"hot"`, `"securityLevel"`, `"rateLimit"`, `"waf"`
  - `ref` (`firewall-rules-list-firewall-rules.response.200.result.ref`; string, optional) — A short reference tag. Allows you to select related firewall rules.
    - maxLength: `50` · example: `"MIR-31"`
  - `filter` (`firewall-rules-list-firewall-rules.response.200.result.filter`; one of, optional)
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
- `success` (`firewall-rules-list-firewall-rules.response.200.success`; boolean, required) — Defines whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`firewall-rules-list-firewall-rules.response.200.result_info`; object, optional)
  - `count` (`firewall-rules-list-firewall-rules.response.200.result_info.count`; number, optional) — Defines the total number of results for the requested service.
    - example: `1`
  - `page` (`firewall-rules-list-firewall-rules.response.200.result_info.page`; number, optional) — Defines the current page within paginated list of results.
    - example: `1`
  - `per_page` (`firewall-rules-list-firewall-rules.response.200.result_info.per_page`; number, optional) — Defines the number of results per page of results.
    - example: `20`
  - `total_count` (`firewall-rules-list-firewall-rules.response.200.result_info.total_count`; number, optional) — Defines the total results available without any search parameters.
    - example: `2000`

### 4XX

List firewall rules response failure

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

- `errors` (`firewall-rules-list-firewall-rules.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`firewall-rules-list-firewall-rules.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`firewall-rules-list-firewall-rules.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`firewall-rules-list-firewall-rules.response.4XX.success`; boolean, required) — Defines whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/firewall/rules/methods/list/index.md
