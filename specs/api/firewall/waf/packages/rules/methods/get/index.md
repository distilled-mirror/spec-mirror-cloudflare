---
title: "Get a WAF rule"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a WAF rule

> **Deprecated.**

Path: API Reference › Firewall › WAF › Packages › Rules

`GET /zones/{zone_id}/firewall/waf/packages/{package_id}/rules/{rule_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/firewall/waf/packages/{package_id}/rules/{rule_id}`

Fetches the details of a WAF rule in a WAF package.

**Note:** Applies only to the [previous version of WAF managed rules](https://developers.cloudflare.com/support/firewall/managed-rules-web-application-firewall-waf/understanding-waf-managed-rules-web-application-firewall/).

Accepted token permissions (at least one required): `Firewall Services Write`, `Firewall Services Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `rule_id` (`waf-rules-get-a-waf-rule.path.rule_id`; string, required) — Defines the unique identifier of a WAF package.
  - maxLength: `32` · example: `"a25a9a7e9c00afc1fb2e0245519d725b"`
- `package_id` (`waf-rules-get-a-waf-rule.path.package_id`; string, required) — Defines the unique identifier of a WAF package.
  - maxLength: `32` · example: `"a25a9a7e9c00afc1fb2e0245519d725b"`
- `zone_id` (`waf-rules-get-a-waf-rule.path.zone_id`; string, required) — Defines an identifier of a schema.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/firewall/waf/packages/$PACKAGE_ID/rules/$RULE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const rule = await client.firewall.waf.packages.rules.get('a25a9a7e9c00afc1fb2e0245519d725b', {
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  package_id: 'a25a9a7e9c00afc1fb2e0245519d725b',
});

console.log(rule);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
rule = client.firewall.waf.packages.rules.get(
    rule_id="a25a9a7e9c00afc1fb2e0245519d725b",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    package_id="a25a9a7e9c00afc1fb2e0245519d725b",
)
print(rule)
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
  rule, err := client.Firewall.WAF.Packages.Rules.Get(
    context.TODO(),
    "a25a9a7e9c00afc1fb2e0245519d725b",
    "a25a9a7e9c00afc1fb2e0245519d725b",
    firewall.WAFPackageRuleGetParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", rule)
}

```

## Responses

### 200

Get a WAF rule response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {}
}
```

- `errors` (`waf-rules-get-a-waf-rule.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`waf-rules-get-a-waf-rule.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`waf-rules-get-a-waf-rule.response.200.errors.message`; string, required)
- `messages` (`waf-rules-get-a-waf-rule.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`waf-rules-get-a-waf-rule.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`waf-rules-get-a-waf-rule.response.200.messages.message`; string, required)
- `success` (`waf-rules-get-a-waf-rule.response.200.success`; boolean, required) — Defines whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`waf-rules-get-a-waf-rule.response.200.result`; object, required)

### 4XX

Get a WAF rule response failure.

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

- `errors` (`waf-rules-get-a-waf-rule.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`waf-rules-get-a-waf-rule.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`waf-rules-get-a-waf-rule.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`waf-rules-get-a-waf-rule.response.4XX.success`; boolean, required) — Defines whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/firewall/waf/packages/rules/methods/get/index.md
