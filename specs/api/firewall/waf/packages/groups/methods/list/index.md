---
title: "List WAF rule groups"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List WAF rule groups

> **Deprecated.**

Path: API Reference › Firewall › WAF › Packages › Groups

`GET /zones/{zone_id}/firewall/waf/packages/{package_id}/groups`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/firewall/waf/packages/{package_id}/groups`

Fetches the WAF rule groups in a WAF package.

**Note:** Applies only to the [previous version of WAF managed rules](https://developers.cloudflare.com/support/firewall/managed-rules-web-application-firewall-waf/understanding-waf-managed-rules-web-application-firewall/).

Accepted token permissions (at least one required): `Firewall Services Write`, `Firewall Services Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `package_id` (`waf-rule-groups-list-waf-rule-groups.path.package_id`; string, required) — Defines the unique identifier of a WAF package.
  - maxLength: `32` · example: `"a25a9a7e9c00afc1fb2e0245519d725b"`
- `zone_id` (`waf-rule-groups-list-waf-rule-groups.path.zone_id`; string, required) — Defines an identifier of a schema.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `mode` (`waf-rule-groups-list-waf-rule-groups.query.mode`; string, optional) — Defines the state of the rules contained in the rule group. When `on`, the rules in the group are configurable/usable.
  - one of `"on"`, `"off"` · default: `"on"`
- `page` (`waf-rule-groups-list-waf-rule-groups.query.page`; number, optional) — Defines the page number of paginated results.
  - minimum: `1` · default: `1`
- `per_page` (`waf-rule-groups-list-waf-rule-groups.query.per_page`; number, optional) — Defines the number of rule groups per page.
  - maximum: `100` · minimum: `5` · default: `50`
- `order` (`waf-rule-groups-list-waf-rule-groups.query.order`; string, optional) — Defines the field used to sort returned rule groups.
  - one of `"mode"`, `"rules_count"` · example: `"mode"`
- `direction` (`waf-rule-groups-list-waf-rule-groups.query.direction`; string, optional) — Defines the direction used to sort returned rule groups.
  - one of `"asc"`, `"desc"` · example: `"desc"`
- `match` (`waf-rule-groups-list-waf-rule-groups.query.match`; string, optional) — Defines the condition for search requirements. When set to `all`, all the search requirements must match. When set to `any`, only one of the search requirements has to match.
  - one of `"any"`, `"all"` · default: `"all"`
- `name` (`waf-rule-groups-list-waf-rule-groups.query.name`; string, optional) — Defines the name of the rule group.
  - example: `"Project Honey Pot"`
- `rules_count` (`waf-rule-groups-list-waf-rule-groups.query.rules_count`; number, optional) — Defines the number of rules in the current rule group.
  - default: `0` · example: `10`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/firewall/waf/packages/$PACKAGE_ID/groups \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const group of client.firewall.waf.packages.groups.list(
  'a25a9a7e9c00afc1fb2e0245519d725b',
  { zone_id: '023e105f4ecef8ad9ca31a8372d0c353' },
)) {
  console.log(group.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.firewall.waf.packages.groups.list(
    package_id="a25a9a7e9c00afc1fb2e0245519d725b",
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
  page, err := client.Firewall.WAF.Packages.Groups.List(
    context.TODO(),
    "a25a9a7e9c00afc1fb2e0245519d725b",
    firewall.WAFPackageGroupListParams{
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

Defines the list WAF rule groups response.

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
      "description": "Group designed to protect against IP addresses that are a threat and typically used to launch DDoS attacks",
      "id": "de677e5818985db1285d0e80225f06e5",
      "modified_rules_count": 2,
      "name": "Project Honey Pot",
      "package_id": "a25a9a7e9c00afc1fb2e0245519d725b",
      "rules_count": 10,
      "allowed_modes": [
        "on",
        "off"
      ],
      "mode": "on"
    }
  ]
}
```

- `errors` (`waf-rule-groups-list-waf-rule-groups.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`waf-rule-groups-list-waf-rule-groups.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`waf-rule-groups-list-waf-rule-groups.response.200.errors.message`; string, required)
- `messages` (`waf-rule-groups-list-waf-rule-groups.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`waf-rule-groups-list-waf-rule-groups.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`waf-rule-groups-list-waf-rule-groups.response.200.messages.message`; string, required)
- `success` (`waf-rule-groups-list-waf-rule-groups.response.200.success`; boolean, required) — Defines whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`waf-rule-groups-list-waf-rule-groups.response.200.result`; array of object, required)
  - `description` (`waf-rule-groups-list-waf-rule-groups.response.200.result.description`; string, required, nullable) — Defines an informative summary of what the rule group does.
    - example: `"Group designed to protect against IP addresses that are a threat and typically used to launch DDoS attacks"`
  - `id` (`waf-rule-groups-list-waf-rule-groups.response.200.result.id`; string, required) — Defines the unique identifier of the rule group.
    - maxLength: `32` · example: `"de677e5818985db1285d0e80225f06e5"`
  - `name` (`waf-rule-groups-list-waf-rule-groups.response.200.result.name`; string, required) — Defines the name of the rule group.
    - example: `"Project Honey Pot"`
  - `rules_count` (`waf-rule-groups-list-waf-rule-groups.response.200.result.rules_count`; number, required) — Defines the number of rules in the current rule group.
    - default: `0` · example: `10`
  - `mode` (`waf-rule-groups-list-waf-rule-groups.response.200.result.mode`; string, required) — Defines the state of the rules contained in the rule group. When `on`, the rules in the group are configurable/usable.
    - one of `"on"`, `"off"` · default: `"on"`
  - `modified_rules_count` (`waf-rule-groups-list-waf-rule-groups.response.200.result.modified_rules_count`; number, optional) — Defines the number of rules within the group that have been modified from their default configuration.
    - default: `0` · example: `2`
  - `package_id` (`waf-rule-groups-list-waf-rule-groups.response.200.result.package_id`; string, optional) — Defines the unique identifier of a WAF package.
    - maxLength: `32` · example: `"a25a9a7e9c00afc1fb2e0245519d725b"`
  - `allowed_modes` (`waf-rule-groups-list-waf-rule-groups.response.200.result.allowed_modes`; array of string, optional) — Defines the available states for the rule group.
    - one of `"on"`, `"off"` · example: `["on","off"]`
- `result_info` (`waf-rule-groups-list-waf-rule-groups.response.200.result_info`; object, optional)
  - `count` (`waf-rule-groups-list-waf-rule-groups.response.200.result_info.count`; number, optional) — Defines the total number of results for the requested service.
    - example: `1`
  - `page` (`waf-rule-groups-list-waf-rule-groups.response.200.result_info.page`; number, optional) — Defines the current page within paginated list of results.
    - example: `1`
  - `per_page` (`waf-rule-groups-list-waf-rule-groups.response.200.result_info.per_page`; number, optional) — Defines the number of results per page of results.
    - example: `20`
  - `total_count` (`waf-rule-groups-list-waf-rule-groups.response.200.result_info.total_count`; number, optional) — Defines the total results available without any search parameters.
    - example: `2000`

### 4XX

Defines the list WAF rule groups response failure.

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

- `errors` (`waf-rule-groups-list-waf-rule-groups.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`waf-rule-groups-list-waf-rule-groups.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`waf-rule-groups-list-waf-rule-groups.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`waf-rule-groups-list-waf-rule-groups.response.4XX.success`; boolean, required) — Defines whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/firewall/waf/packages/groups/methods/list/index.md
