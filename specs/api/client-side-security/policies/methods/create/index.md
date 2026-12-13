---
title: "Create a content security rule"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a content security rule

Path: API Reference › Client Side Security › Policies

`POST /zones/{zone_id}/page_shield/policies`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/page_shield/policies`

Creates a rule that applies a client-side security action when its filter expression matches.

Accepted token permissions (at least one required): `Page Shield`, `Domain Page Shield`, `Zone Settings Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`page-shield-create-policy.path.zone_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `action` (`page-shield-create-policy.action`; string, required) — The action to take if the expression matches
  - one of `"allow"`, `"log"`, `"add_reporting_directives"` · example: `"allow"`
- `description` (`page-shield-create-policy.description`; string, required) — A description for the policy
  - example: `"Checkout page CSP policy"`
- `enabled` (`page-shield-create-policy.enabled`; boolean, required) — Whether the policy is enabled
  - example: `true`
- `expression` (`page-shield-create-policy.expression`; string, required) — The expression which must match for the policy to be applied, using the Cloudflare Firewall rule expression syntax
  - example: `"ends_with(http.request.uri.path, \"/checkout\")"`
- `value` (`page-shield-create-policy.value`; string, required) — The policy which will be applied
  - example: `"script-src 'none';"`

## Example request

```json
{
  "action": "allow",
  "description": "Checkout page CSP policy",
  "enabled": true,
  "expression": "ends_with(http.request.uri.path, \"/checkout\")",
  "value": "script-src 'none';"
}
```

## Code samples

### cf CLI

```cf
cf client-side-security policies create \
    --action <action> \
    --description <description> \
    --enabled \
    --expression <expression> \
    --value <value>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/zones/$ZONE_ID/page_shield/policies \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"action":"allow","description":"Checkout page CSP policy","enabled":true,"expression":"ends_with(http.request.uri.path, \"/checkout\")","value":"script-src '"'"'none'"'"';"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const policy = await client.pageShield.policies.create({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  action: 'allow',
  description: 'Checkout page CSP policy',
  enabled: true,
  expression: 'ends_with(http.request.uri.path, "/checkout")',
  value: "script-src 'none';",
});

console.log(policy.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
policy = client.page_shield.policies.create(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    action="allow",
    description="Checkout page CSP policy",
    enabled=True,
    expression="ends_with(http.request.uri.path, \"/checkout\")",
    value="script-src 'none';",
)
print(policy.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/page_shield"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  policy, err := client.PageShield.Policies.New(context.TODO(), page_shield.PolicyNewParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Action: cloudflare.F(page_shield.PolicyNewParamsActionAllow),
    Description: cloudflare.F("Checkout page CSP policy"),
    Enabled: cloudflare.F(true),
    Expression: cloudflare.F(`ends_with(http.request.uri.path, "/checkout")`),
    Value: cloudflare.F("script-src 'none';"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", policy.ID)
}

```

### Terraform

```terraform
resource "cloudflare_page_shield_policy" "example_page_shield_policy" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  action = "allow"
  description = "Checkout page CSP policy"
  enabled = true
  expression = "ends_with(http.request.uri.path, \"/checkout\")"
  value = "script-src \'none\';"
}

# Import an existing cloudflare_page_shield_policy:
# terraform import cloudflare_page_shield_policy.example '<zone_id>/<policy_id>'
```

## Responses

### 200

Create a Client-Side Security policy response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "action": "allow",
    "description": "Checkout page CSP policy",
    "enabled": true,
    "expression": "ends_with(http.request.uri.path, \"/checkout\")",
    "value": "script-src 'none';",
    "id": "023e105f4ecef8ad9ca31a8372d0c353"
  }
}
```

- `success` (`page-shield-create-policy.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result` (`page-shield-create-policy.response.200.result`; object, required)
  - `action` (`page-shield-create-policy.response.200.result.action`; string, required) — The action to take if the expression matches
    - one of `"allow"`, `"log"`, `"add_reporting_directives"` · example: `"allow"`
  - `description` (`page-shield-create-policy.response.200.result.description`; string, required) — A description for the policy
    - example: `"Checkout page CSP policy"`
  - `enabled` (`page-shield-create-policy.response.200.result.enabled`; boolean, required) — Whether the policy is enabled
    - example: `true`
  - `expression` (`page-shield-create-policy.response.200.result.expression`; string, required) — The expression which must match for the policy to be applied, using the Cloudflare Firewall rule expression syntax
    - example: `"ends_with(http.request.uri.path, \"/checkout\")"`
  - `value` (`page-shield-create-policy.response.200.result.value`; string, required) — The policy which will be applied
    - example: `"script-src 'none';"`
  - `id` (`page-shield-create-policy.response.200.result.id`; string, required) — Identifier
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `errors` (`page-shield-create-policy.response.200.errors`; array of object, optional)
  - example: `[]`
  - `code` (`page-shield-create-policy.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`page-shield-create-policy.response.200.errors.message`; string, required)
- `messages` (`page-shield-create-policy.response.200.messages`; array of object, optional)
  - example: `[]`
  - `code` (`page-shield-create-policy.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`page-shield-create-policy.response.200.messages.message`; string, required)

### 4XX

Create a Client-Side Security policy response failure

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

- `errors` (`page-shield-create-policy.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `success` (`page-shield-create-policy.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`
- `messages` (`page-shield-create-policy.response.4XX.messages`; array of object, optional)
  - example: `[]`
- `result` (`page-shield-create-policy.response.4XX.result`; object, optional, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/client-side-security/policies/methods/create/index.md
