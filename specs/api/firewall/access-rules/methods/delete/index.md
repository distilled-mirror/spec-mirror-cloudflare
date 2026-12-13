---
title: "Delete an IP Access rule"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete an IP Access rule

Path: API Reference › Firewall › Access Rules

`DELETE /{account_or_zone}/{account_or_zone_id}/firewall/access_rules/rules/{rule_id}`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/firewall/access_rules/rules/{rule_id}`

Deletes an existing IP Access rule defined.

Note: This operation will affect all zones in the account or zone.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_or_zone` (`ip-access-rules-for-an-account-delete-an-ip-access-rule.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `rule_id` (`ip-access-rules-for-an-account-delete-an-ip-access-rule.path.rule_id`; string, required) — Unique identifier for a rule.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `account_or_zone_id` (`ip-access-rules-for-an-account-delete-an-ip-access-rule.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf firewall access-rules delete <rule-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/firewall/access_rules/rules/$RULE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const accessRule = await client.firewall.accessRules.delete('023e105f4ecef8ad9ca31a8372d0c353', {
  account_id: 'account_id',
});

console.log(accessRule.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
access_rule = client.firewall.access_rules.delete(
    rule_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="account_id",
)
print(access_rule.id)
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
  accessRule, err := client.Firewall.AccessRules.Delete(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    firewall.AccessRuleDeleteParams{

    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", accessRule.ID)
}

```

### Terraform

```terraform
resource "cloudflare_access_rule" "example_access_rule" {
  configuration = {
    target = "ip"
    value = "198.51.100.4"
  }
  mode = "challenge"
  zone_id = "zone_id"
  notes = "This rule is enabled because of an event that occurred on date X."
}

# Import an existing cloudflare_access_rule:
# terraform import cloudflare_access_rule.example '<{accounts|zones}/{account_id|zone_id}>/<rule_id>'
```

## Responses

### 200

Delete an IP Access rule response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "id": "023e105f4ecef8ad9ca31a8372d0c353"
  },
  "success": true
}
```

- `errors` (`ip-access-rules-for-an-account-delete-an-ip-access-rule.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`ip-access-rules-for-an-account-delete-an-ip-access-rule.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`ip-access-rules-for-an-account-delete-an-ip-access-rule.response.200.errors.message`; string, required)
- `messages` (`ip-access-rules-for-an-account-delete-an-ip-access-rule.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`ip-access-rules-for-an-account-delete-an-ip-access-rule.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ip-access-rules-for-an-account-delete-an-ip-access-rule.response.200.messages.message`; string, required)
- `result` (`ip-access-rules-for-an-account-delete-an-ip-access-rule.response.200.result`; object, required, nullable)
  - `id` (`ip-access-rules-for-an-account-delete-an-ip-access-rule.response.200.result.id`; string, required) — Defines an identifier.
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `success` (`ip-access-rules-for-an-account-delete-an-ip-access-rule.response.200.success`; boolean, required) — Defines whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Delete an IP Access rule response failure.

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

- `errors` (`ip-access-rules-for-an-account-delete-an-ip-access-rule.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`ip-access-rules-for-an-account-delete-an-ip-access-rule.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`ip-access-rules-for-an-account-delete-an-ip-access-rule.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`ip-access-rules-for-an-account-delete-an-ip-access-rule.response.4XX.success`; boolean, required) — Defines whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/firewall/access-rules/methods/delete/index.md
