---
title: "Update a WAF rule group"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a WAF rule group

> **Deprecated.**

Path: API Reference › Firewall › WAF › Packages › Groups

`PATCH /zones/{zone_id}/firewall/waf/packages/{package_id}/groups/{group_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/firewall/waf/packages/{package_id}/groups/{group_id}`

Updates a WAF rule group. You can update the state (`mode` parameter) of a rule group.

**Note:** Applies only to the [previous version of WAF managed rules](https://developers.cloudflare.com/support/firewall/managed-rules-web-application-firewall-waf/understanding-waf-managed-rules-web-application-firewall/).

Accepted token permissions (at least one required): `Firewall Services Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `group_id` (`waf-rule-groups-update-a-waf-rule-group.path.group_id`; string, required) — Defines the unique identifier of a WAF package.
  - maxLength: `32` · example: `"a25a9a7e9c00afc1fb2e0245519d725b"`
- `package_id` (`waf-rule-groups-update-a-waf-rule-group.path.package_id`; string, required) — Defines the unique identifier of a WAF package.
  - maxLength: `32` · example: `"a25a9a7e9c00afc1fb2e0245519d725b"`
- `zone_id` (`waf-rule-groups-update-a-waf-rule-group.path.zone_id`; string, required) — Defines an identifier of a schema.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `mode` (`waf-rule-groups-update-a-waf-rule-group.mode`; string, optional) — Defines the state of the rules contained in the rule group. When `on`, the rules in the group are configurable/usable.
  - one of `"on"`, `"off"` · default: `"on"`

## Example request

```json
{
  "mode": "on"
}
```

## Code samples

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/zones/$ZONE_ID/firewall/waf/packages/$PACKAGE_ID/groups/$GROUP_ID \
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

const response = await client.firewall.waf.packages.groups.edit(
  'a25a9a7e9c00afc1fb2e0245519d725b',
  { zone_id: '023e105f4ecef8ad9ca31a8372d0c353', package_id: 'a25a9a7e9c00afc1fb2e0245519d725b' },
);

console.log(response);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.firewall.waf.packages.groups.edit(
    group_id="a25a9a7e9c00afc1fb2e0245519d725b",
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
  response, err := client.Firewall.WAF.Packages.Groups.Edit(
    context.TODO(),
    "a25a9a7e9c00afc1fb2e0245519d725b",
    "a25a9a7e9c00afc1fb2e0245519d725b",
    firewall.WAFPackageGroupEditParams{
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

Update a WAF rule group response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {}
}
```

- `errors` (`waf-rule-groups-update-a-waf-rule-group.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`waf-rule-groups-update-a-waf-rule-group.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`waf-rule-groups-update-a-waf-rule-group.response.200.errors.message`; string, required)
- `messages` (`waf-rule-groups-update-a-waf-rule-group.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`waf-rule-groups-update-a-waf-rule-group.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`waf-rule-groups-update-a-waf-rule-group.response.200.messages.message`; string, required)
- `success` (`waf-rule-groups-update-a-waf-rule-group.response.200.success`; boolean, required) — Defines whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`waf-rule-groups-update-a-waf-rule-group.response.200.result`; object, required)

### 4XX

Update a WAF rule group response failure.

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

- `errors` (`waf-rule-groups-update-a-waf-rule-group.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`waf-rule-groups-update-a-waf-rule-group.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`waf-rule-groups-update-a-waf-rule-group.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`waf-rule-groups-update-a-waf-rule-group.response.4XX.success`; boolean, required) — Defines whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/firewall/waf/packages/groups/methods/edit/index.md
