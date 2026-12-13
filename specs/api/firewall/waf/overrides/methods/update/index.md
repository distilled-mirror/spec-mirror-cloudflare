---
title: "Update WAF override"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update WAF override

> **Deprecated.**

Path: API Reference › Firewall › WAF › Overrides

`PUT /zones/{zone_id}/firewall/waf/overrides/{overrides_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/firewall/waf/overrides/{overrides_id}`

**This endpoint has been deprecated and returns 410 Gone. Please use the [Rulesets API](https://developers.cloudflare.com/ruleset-engine/) instead.**

Previously updated an existing URI-based WAF override.

Accepted token permissions (at least one required): `Zone Settings Write`, `Workers Routes Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `overrides_id` (`waf-overrides-update-waf-override.path.overrides_id`; string, required) — The unique identifier of the WAF override.
  - maxLength: `32` · example: `"de677e5818985db1285d0e80225f06e5"`
- `zone_id` (`waf-overrides-update-waf-override.path.zone_id`; string, required) — Defines an identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `rewrite_action` (`waf-overrides-update-waf-override.rewrite_action`; object, required) — Specifies that, when a WAF rule matches, its configured action will be replaced by the action configured in this object.
  - `block` (`waf-overrides-update-waf-override.rewrite_action.block`; unknown, optional) — The WAF rule action to apply.
    - one of `"challenge"`, `"block"`, `"simulate"`, `"disable"`, `"default"`
  - `challenge` (`waf-overrides-update-waf-override.rewrite_action.challenge`; unknown, optional) — The WAF rule action to apply.
    - one of `"challenge"`, `"block"`, `"simulate"`, `"disable"`, `"default"`
  - `default` (`waf-overrides-update-waf-override.rewrite_action.default`; unknown, optional) — The WAF rule action to apply.
    - one of `"challenge"`, `"block"`, `"simulate"`, `"disable"`, `"default"`
  - `disable` (`waf-overrides-update-waf-override.rewrite_action.disable`; unknown, optional) — The WAF rule action to apply.
    - one of `"challenge"`, `"block"`, `"simulate"`, `"disable"`, `"default"`
  - `simulate` (`waf-overrides-update-waf-override.rewrite_action.simulate`; unknown, optional) — The WAF rule action to apply.
    - one of `"challenge"`, `"block"`, `"simulate"`, `"disable"`, `"default"`
- `rules` (`waf-overrides-update-waf-override.rules`; map of unknown, required) — An object that allows you to override the action of specific WAF rules. Each key of this object must be the ID of a WAF rule, and each value must be a valid WAF action. Unless you are disabling a rule, ensure that you also enable the rule group that this WAF rule belongs to. When creating a new URI-based WAF override, you must provide a `groups` object or a `rules` object.
  - example: `{"100015":"disable"}`
- `urls` (`waf-overrides-update-waf-override.urls`; array of string, required) — The URLs to include in the current WAF override. You can use wildcards. Each entered URL will be escaped before use, which means you can only use simple wildcard patterns.

## Example request

```json
{
  "rewrite_action": {
    "block": "challenge",
    "challenge": "challenge",
    "default": "challenge",
    "disable": "challenge",
    "simulate": "challenge"
  },
  "rules": {
    "100015": "disable"
  },
  "urls": [
    "shop.example.com/*"
  ]
}
```

## Code samples

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/zones/$ZONE_ID/firewall/waf/overrides/$OVERRIDES_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"id":"023e105f4ecef8ad9ca31a8372d0c353","rewrite_action":{},"rules":{"100015":"disable"},"urls":["shop.example.com/*"]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

await client.firewall.waf.overrides.update('de677e5818985db1285d0e80225f06e5', {
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  id: '023e105f4ecef8ad9ca31a8372d0c353',
  rewrite_action: {},
  rules: { '100015': 'disable' },
  urls: ['shop.example.com/*'],
});
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
client.firewall.waf.overrides.update(
    overrides_id="de677e5818985db1285d0e80225f06e5",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    id="023e105f4ecef8ad9ca31a8372d0c353",
    rewrite_action={},
    rules={
        "100015": "disable"
    },
    urls=["shop.example.com/*"],
)
```

### Go

```go
package main

import (
  "context"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/firewall"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  err := client.Firewall.WAF.Overrides.Update(
    context.TODO(),
    "de677e5818985db1285d0e80225f06e5",
    firewall.WAFOverrideUpdateParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      ID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      RewriteAction: cloudflare.F(firewall.RewriteActionParam{

      }),
      Rules: cloudflare.F(firewall.WAFRuleParam{
      "100015": firewall.WAFRuleItemDisable,
      }),
      URLs: cloudflare.F([]firewall.OverrideURLParam{"shop.example.com/*"}),
    },
  )
  if err != nil {
    panic(err.Error())
  }
}

```

## Responses

### 410

This API has been deprecated.

#### Example

```json
{
  "message": "This API has been deprecated. Please use the Rulesets API instead."
}
```

- `message` (`waf-overrides-update-waf-override.response.410.message`; string, required)
  - one of `"This API has been deprecated. Please use the Rulesets API instead."` · example: `"This API has been deprecated. Please use the Rulesets API instead."`


Source: https://docs.cf-api-docs.workers.dev/api/firewall/waf/overrides/methods/update/index.md
