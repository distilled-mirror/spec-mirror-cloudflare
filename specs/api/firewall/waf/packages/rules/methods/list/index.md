---
title: "List WAF rules"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List WAF rules

> **Deprecated.**

Path: API Reference › Firewall › WAF › Packages › Rules

`GET /zones/{zone_id}/firewall/waf/packages/{package_id}/rules`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/firewall/waf/packages/{package_id}/rules`

Fetches WAF rules in a WAF package.

**Note:** Applies only to the [previous version of WAF managed rules](https://developers.cloudflare.com/support/firewall/managed-rules-web-application-firewall-waf/understanding-waf-managed-rules-web-application-firewall/).

Accepted token permissions (at least one required): `Firewall Services Write`, `Firewall Services Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `package_id` (`waf-rules-list-waf-rules.path.package_id`; string, required) — Defines the unique identifier of a WAF package.
  - maxLength: `32` · example: `"a25a9a7e9c00afc1fb2e0245519d725b"`
- `zone_id` (`waf-rules-list-waf-rules.path.zone_id`; string, required) — Defines an identifier of a schema.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `mode` (`waf-rules-list-waf-rules.query.mode`; string, optional) — Defines the action/mode a rule has been overridden to perform.
  - one of `"DIS"`, `"CHL"`, `"BLK"`, `"SIM"` · example: `"CHL"`
- `group_id` (`waf-rules-list-waf-rules.query.group_id`; string, optional) — Defines the unique identifier of the rule group.
  - maxLength: `32`
- `page` (`waf-rules-list-waf-rules.query.page`; number, optional) — Defines the page number of paginated results.
  - minimum: `1` · default: `1`
- `per_page` (`waf-rules-list-waf-rules.query.per_page`; number, optional) — Defines the number of rules per page.
  - maximum: `100` · minimum: `5` · default: `50`
- `order` (`waf-rules-list-waf-rules.query.order`; string, optional) — Defines the field used to sort returned rules.
  - one of `"priority"`, `"group_id"`, `"description"` · example: `"status"`
- `direction` (`waf-rules-list-waf-rules.query.direction`; string, optional) — Defines the direction used to sort returned rules.
  - one of `"asc"`, `"desc"` · example: `"desc"`
- `match` (`waf-rules-list-waf-rules.query.match`; string, optional) — Defines the search requirements. When set to `all`, all the search requirements must match. When set to `any`, only one of the search requirements has to match.
  - one of `"any"`, `"all"` · default: `"all"`
- `description` (`waf-rules-list-waf-rules.query.description`; string, optional) — Defines the public description of the WAF rule.
  - example: `"SQL injection prevention for SELECT statements"`
- `priority` (`waf-rules-list-waf-rules.query.priority`; string, optional) — Defines the order in which the individual WAF rule is executed within its rule group.

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/firewall/waf/packages/$PACKAGE_ID/rules \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const ruleListResponse of client.firewall.waf.packages.rules.list(
  'a25a9a7e9c00afc1fb2e0245519d725b',
  { zone_id: '023e105f4ecef8ad9ca31a8372d0c353' },
)) {
  console.log(ruleListResponse);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.firewall.waf.packages.rules.list(
    package_id="a25a9a7e9c00afc1fb2e0245519d725b",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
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
  "github.com/cloudflare/cloudflare-go/firewall"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Firewall.WAF.Packages.Rules.List(
    context.TODO(),
    "a25a9a7e9c00afc1fb2e0245519d725b",
    firewall.WAFPackageRuleListParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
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

List WAF rules response.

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
    "total_count": 2000
  },
  "result": [
    {
      "description": "SQL injection prevention for SELECT statements",
      "group": {
        "id": "de677e5818985db1285d0e80225f06e5",
        "name": "Project Honey Pot"
      },
      "id": "f939de3be84e66e757adcdcb87908023",
      "package_id": "a25a9a7e9c00afc1fb2e0245519d725b",
      "priority": "string",
      "allowed_modes": [
        "on",
        "off"
      ],
      "mode": "on"
    }
  ]
}
```

- `errors` (`waf-rules-list-waf-rules.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`waf-rules-list-waf-rules.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`waf-rules-list-waf-rules.response.200.errors.message`; string, required)
- `messages` (`waf-rules-list-waf-rules.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`waf-rules-list-waf-rules.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`waf-rules-list-waf-rules.response.200.messages.message`; string, required)
- `success` (`waf-rules-list-waf-rules.response.200.success`; boolean, required) — Defines whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`waf-rules-list-waf-rules.response.200.result`; array of waf-managed-rules\_rule, required)
  - every option has:
    - `description` (`<option>.description`; string, required) — Defines the public description of the WAF rule.
      - example: `"SQL injection prevention for SELECT statements"`
    - `group` (`<option>.group`; object, required) — Defines the rule group to which the current WAF rule belongs.
      - `id` (`<option>.group.id`; string, optional) — Defines the unique identifier of the rule group.
        - maxLength: `32` · example: `"de677e5818985db1285d0e80225f06e5"`
      - `name` (`<option>.group.name`; string, optional) — Defines the name of the rule group.
        - example: `"Project Honey Pot"`
    - `id` (`<option>.id`; string, required) — Defines the unique identifier of the WAF rule.
      - maxLength: `32` · example: `"f939de3be84e66e757adcdcb87908023"`
    - `package_id` (`<option>.package_id`; string, required) — Defines the unique identifier of a WAF package.
      - maxLength: `32` · example: `"a25a9a7e9c00afc1fb2e0245519d725b"`
    - `priority` (`<option>.priority`; string, required) — Defines the order in which the individual WAF rule is executed within its rule group.
  - one of the following, each adding:
    - `waf-managed-rules_anomaly_rule`
      - `allowed_modes` (`waf-managed-rules_anomaly_rule.allowed_modes`; array of string, required) — Defines the available modes for the current WAF rule. Applies to anomaly detection WAF rules.
        - one of `"on"`, `"off"` · example: `["on","off"]`
      - `mode` (`waf-managed-rules_anomaly_rule.mode`; string, required) — Defines the mode anomaly. When set to `on`, the current WAF rule will be used when evaluating the request. Applies to anomaly detection WAF rules.
        - one of `"on"`, `"off"` · example: `"on"`
    - `waf-managed-rules_traditional_deny_rule`
      - `allowed_modes` (`waf-managed-rules_traditional_deny_rule.allowed_modes`; array of string, required) — Defines the list of possible actions of the WAF rule when it is triggered.
        - one of `"default"`, `"disable"`, `"simulate"`, `"block"`, `"challenge"` · example: `["default","disable","simulate","block","challenge"]`
      - `default_mode` (`waf-managed-rules_traditional_deny_rule.default_mode`; unknown, required) — Defines the default action/mode of a rule.
        - one of `"disable"`, `"simulate"`, `"block"`, `"challenge"` · example: `"block"`
      - `mode` (`waf-managed-rules_traditional_deny_rule.mode`; string, required) — Defines the action that the current WAF rule will perform when triggered. Applies to traditional (deny) WAF rules.
        - one of `"default"`, `"disable"`, `"simulate"`, `"block"`, `"challenge"` · example: `"block"`
    - `waf-managed-rules_traditional_allow_rule`
      - `allowed_modes` (`waf-managed-rules_traditional_allow_rule.allowed_modes`; array of string, required) — Defines the available modes for the current WAF rule.
        - one of `"on"`, `"off"` · example: `["on","off"]`
      - `mode` (`waf-managed-rules_traditional_allow_rule.mode`; string, required) — When set to `on`, the current rule will be used when evaluating the request. Applies to traditional (allow) WAF rules.
        - one of `"on"`, `"off"` · example: `"on"`
- `result_info` (`waf-rules-list-waf-rules.response.200.result_info`; object, optional)
  - `count` (`waf-rules-list-waf-rules.response.200.result_info.count`; number, optional) — Defines the total number of results for the requested service.
    - example: `1`
  - `page` (`waf-rules-list-waf-rules.response.200.result_info.page`; number, optional) — Defines the current page within paginated list of results.
    - example: `1`
  - `per_page` (`waf-rules-list-waf-rules.response.200.result_info.per_page`; number, optional) — Defines the number of results per page of results.
    - example: `20`
  - `total_count` (`waf-rules-list-waf-rules.response.200.result_info.total_count`; number, optional) — Defines the total results available without any search parameters.
    - example: `2000`

### 4XX

List WAF rules response failure.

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

- `errors` (`waf-rules-list-waf-rules.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`waf-rules-list-waf-rules.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`waf-rules-list-waf-rules.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`waf-rules-list-waf-rules.response.4XX.success`; boolean, required) — Defines whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/firewall/waf/packages/rules/methods/list/index.md
