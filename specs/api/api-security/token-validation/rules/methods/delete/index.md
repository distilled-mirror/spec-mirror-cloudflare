---
title: "Delete a token validation rule"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a token validation rule

Path: API Reference › API Security › Token Validation › Rules

`DELETE /zones/{zone_id}/token_validation/rules/{rule_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/token_validation/rules/{rule_id}`

Deletes a token validation rule from the zone.

Accepted token permissions (at least one required): `Account API Gateway`, `Domain API Gateway`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`token-validation-rules-delete.path.zone_id`; string, required) — Identifier.
  - maxLength: `32`
- `rule_id` (`token-validation-rules-delete.path.rule_id`; string, required) — Token Validation Rule ID
  - maxLength: `36` · minLength: `36` · example: `"4a7ee8d3-dd63-4ceb-9d5f-c27831854ce7"`

## Code samples

### cf CLI

```cf
cf api-security token-validation rules delete <rule-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/zones/$ZONE_ID/token_validation/rules/$RULE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const rule = await client.tokenValidation.rules.delete('4a7ee8d3-dd63-4ceb-9d5f-c27831854ce7', {
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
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
rule = client.token_validation.rules.delete(
    rule_id="4a7ee8d3-dd63-4ceb-9d5f-c27831854ce7",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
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
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/token_validation"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  rule, err := client.TokenValidation.Rules.Delete(
    context.TODO(),
    "4a7ee8d3-dd63-4ceb-9d5f-c27831854ce7",
    token_validation.RuleDeleteParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", rule)
}

```

### Terraform

```terraform
resource "cloudflare_token_validation_rules" "example_token_validation_rules" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  action = "log"
  description = "Long description for Token Validation Rule"
  enabled = true
  expression = "is_jwt_valid(\"52973293-cb04-4a97-8f55-e7d2ad1107dd\") or is_jwt_valid(\"46eab8d1-6376-45e3-968f-2c649d77d423\")"
  selector = {
    exclude = [{
      operation_ids = ["f9c5615e-fe15-48ce-bec6-cfc1946f1bec", "56828eae-035a-4396-ba07-51c66d680a04"]
    }]
    include = [{
      host = ["v1.example.com", "v2.example.com"]
    }]
  }
  title = "Example Token Validation Rule"
}

# Import an existing cloudflare_token_validation_rules:
# terraform import cloudflare_token_validation_rules.example '<zone_id>/<rule_id>'
```

## Responses

### 200

OK

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {}
}
```

- `errors` (`token-validation-rules-delete.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`token-validation-rules-delete.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`token-validation-rules-delete.response.200.errors.message`; string, required)
  - `documentation_url` (`token-validation-rules-delete.response.200.errors.documentation_url`; string, optional)
  - `source` (`token-validation-rules-delete.response.200.errors.source`; object, optional)
    - `pointer` (`token-validation-rules-delete.response.200.errors.source.pointer`; string, optional)
- `messages` (`token-validation-rules-delete.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`token-validation-rules-delete.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`token-validation-rules-delete.response.200.messages.message`; string, required)
  - `documentation_url` (`token-validation-rules-delete.response.200.messages.documentation_url`; string, optional)
  - `source` (`token-validation-rules-delete.response.200.messages.source`; object, optional)
    - `pointer` (`token-validation-rules-delete.response.200.messages.source.pointer`; string, optional)
- `success` (`token-validation-rules-delete.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`token-validation-rules-delete.response.200.result`; object, optional)

### 4XX

Failure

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

- `errors` (`token-validation-rules-delete.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`token-validation-rules-delete.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`token-validation-rules-delete.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`token-validation-rules-delete.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/api-security/token-validation/rules/methods/delete/index.md
