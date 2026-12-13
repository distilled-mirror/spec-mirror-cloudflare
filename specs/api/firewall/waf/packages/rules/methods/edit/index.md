---
title: "Update a WAF rule"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a WAF rule

> **Deprecated.**

Path: API Reference › Firewall › WAF › Packages › Rules

`PATCH /zones/{zone_id}/firewall/waf/packages/{package_id}/rules/{rule_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/firewall/waf/packages/{package_id}/rules/{rule_id}`

Updates a WAF rule. You can only update the mode/action of the rule.

**Note:** Applies only to the [previous version of WAF managed rules](https://developers.cloudflare.com/support/firewall/managed-rules-web-application-firewall-waf/understanding-waf-managed-rules-web-application-firewall/).

Accepted token permissions (at least one required): `Firewall Services Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `rule_id` (`waf-rules-update-a-waf-rule.path.rule_id`; string, required) — Defines the unique identifier of a WAF package.
  - maxLength: `32` · example: `"a25a9a7e9c00afc1fb2e0245519d725b"`
- `package_id` (`waf-rules-update-a-waf-rule.path.package_id`; string, required) — Defines the unique identifier of a WAF package.
  - maxLength: `32` · example: `"a25a9a7e9c00afc1fb2e0245519d725b"`
- `zone_id` (`waf-rules-update-a-waf-rule.path.zone_id`; string, required) — Defines an identifier of a schema.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `mode` (`waf-rules-update-a-waf-rule.mode`; string, optional) — Defines the mode/action of the rule when triggered. You must use a value from the `allowed_modes` array of the current rule.
  - one of `"default"`, `"disable"`, `"simulate"`, `"block"`, `"challenge"`, `"on"`, `"off"` · example: `"on"`

## Example request

```json
{
  "mode": "on"
}
```

## Code samples

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/zones/$ZONE_ID/firewall/waf/packages/$PACKAGE_ID/rules/$RULE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"mode":"on"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.firewall.waf.packages.rules.edit('a25a9a7e9c00afc1fb2e0245519d725b', {
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  package_id: 'a25a9a7e9c00afc1fb2e0245519d725b',
});

console.log(response);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.firewall.waf.packages.rules.edit(
    rule_id="a25a9a7e9c00afc1fb2e0245519d725b",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    package_id="a25a9a7e9c00afc1fb2e0245519d725b",
)
print(response)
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
  response, err := client.Firewall.WAF.Packages.Rules.Edit(
    context.TODO(),
    "a25a9a7e9c00afc1fb2e0245519d725b",
    "a25a9a7e9c00afc1fb2e0245519d725b",
    firewall.WAFPackageRuleEditParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response)
}

```

## Responses

### 200

Update a WAF rule response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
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
}
```

- `errors` (`waf-rules-update-a-waf-rule.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`waf-rules-update-a-waf-rule.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`waf-rules-update-a-waf-rule.response.200.errors.message`; string, required)
- `messages` (`waf-rules-update-a-waf-rule.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`waf-rules-update-a-waf-rule.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`waf-rules-update-a-waf-rule.response.200.messages.message`; string, required)
- `success` (`waf-rules-update-a-waf-rule.response.200.success`; boolean, required) — Defines whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`waf-rules-update-a-waf-rule.response.200.result`; one of, required)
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

### 4XX

Update a WAF rule response failure.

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

- `errors` (`waf-rules-update-a-waf-rule.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`waf-rules-update-a-waf-rule.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`waf-rules-update-a-waf-rule.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`waf-rules-update-a-waf-rule.response.4XX.success`; boolean, required) — Defines whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/firewall/waf/packages/rules/methods/edit/index.md
