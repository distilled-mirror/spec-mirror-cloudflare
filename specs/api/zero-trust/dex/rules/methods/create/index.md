---
title: "Create a DEX Rule"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a DEX Rule

Path: API Reference › Zero Trust › DEX › Rules

`POST /accounts/{account_id}/dex/rules`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dex/rules`

Create a DEX Rule.

Accepted token permissions (at least one required): `Cloudflare DEX Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`create-dex-rule.path.account_id`; string, required) — Unique Cloudflare account ID.
  - maxLength: `32` · example: `"01a7362d577a6c3019a474fd6f485823"`

## Request body

_Required._

- `match` (`create-dex-rule.match`; string, required) — The wirefilter expression to match.
- `name` (`create-dex-rule.name`; string, required) — The name of the Rule.
- `description` (`create-dex-rule.description`; string, optional)

## Example request

```json
{
  "description": "string",
  "match": "string",
  "name": "string"
}
```

## Code samples

### cf CLI

```cf
cf zero-trust dex rules create \
    --match <match> \
    --name <name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dex/rules \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"match":"<match>","name":"<name>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const rule = await client.zeroTrust.dex.rules.create({
  account_id: '01a7362d577a6c3019a474fd6f485823',
  match: 'match',
  name: 'name',
});

console.log(rule.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
rule = client.zero_trust.dex.rules.create(
    account_id="01a7362d577a6c3019a474fd6f485823",
    match="match",
    name="name",
)
print(rule.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  rule, err := client.ZeroTrust.DEX.Rules.New(context.TODO(), zero_trust.DEXRuleNewParams{
    AccountID: cloudflare.F("01a7362d577a6c3019a474fd6f485823"),
    Match: cloudflare.F("match"),
    Name: cloudflare.F("name"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", rule.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_dex_rule" "example_zero_trust_dex_rule" {
  account_id = "01a7362d577a6c3019a474fd6f485823"
  match = "match"
  name = "name"
  description = "description"
}

# Import an existing cloudflare_zero_trust_dex_rule:
# terraform import cloudflare_zero_trust_dex_rule.example '<account_id>/<rule_id>'
```

## Responses

### 200

Success response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created_at": "2023-07-16 15:00:00+00",
    "description": "string",
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "match": "string",
    "name": "string",
    "targeted_tests": [
      {
        "data": {
          "host": "https://dash.cloudflare.com",
          "kind": "http",
          "method": "GET"
        },
        "enabled": true,
        "name": "string",
        "test_id": "string"
      }
    ],
    "updated_at": "2023-07-16 15:00:00+00"
  }
}
```

- `errors` (`create-dex-rule.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`create-dex-rule.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`create-dex-rule.response.200.errors.message`; string, required)
  - `documentation_url` (`create-dex-rule.response.200.errors.documentation_url`; string, optional)
  - `source` (`create-dex-rule.response.200.errors.source`; object, optional)
    - `pointer` (`create-dex-rule.response.200.errors.source.pointer`; string, optional)
- `messages` (`create-dex-rule.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`create-dex-rule.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`create-dex-rule.response.200.messages.message`; string, required)
  - `documentation_url` (`create-dex-rule.response.200.messages.documentation_url`; string, optional)
  - `source` (`create-dex-rule.response.200.messages.source`; object, optional)
    - `pointer` (`create-dex-rule.response.200.messages.source.pointer`; string, optional)
- `success` (`create-dex-rule.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`create-dex-rule.response.200.result`; object, optional)
  - `created_at` (`create-dex-rule.response.200.result.created_at`; string, required)
    - example: `"2023-07-16 15:00:00+00"`
  - `id` (`create-dex-rule.response.200.result.id`; string, required) — API Resource UUID tag.
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `match` (`create-dex-rule.response.200.result.match`; string, required)
  - `name` (`create-dex-rule.response.200.result.name`; string, required)
  - `description` (`create-dex-rule.response.200.result.description`; string, optional)
  - `targeted_tests` (`create-dex-rule.response.200.result.targeted_tests`; array of object, optional)
    - `data` (`create-dex-rule.response.200.result.targeted_tests.data`; object, required) — The configuration object which contains the details for the WARP client to conduct the test.
      - example: `{"host":"https://dash.cloudflare.com","kind":"http","method":"GET"}`
      - `host` (`create-dex-rule.response.200.result.targeted_tests.data.host`; string, required) — The desired endpoint to test.
        - example: `"https://dash.cloudflare.com"`
      - `kind` (`create-dex-rule.response.200.result.targeted_tests.data.kind`; string, required) — The type of test.
        - one of `"http"`, `"traceroute"` · example: `"http"`
      - `method` (`create-dex-rule.response.200.result.targeted_tests.data.method`; string, optional) — The HTTP request method type.
        - one of `"GET"` · example: `"GET"`
    - `enabled` (`create-dex-rule.response.200.result.targeted_tests.enabled`; boolean, required)
    - `name` (`create-dex-rule.response.200.result.targeted_tests.name`; string, required)
    - `test_id` (`create-dex-rule.response.200.result.targeted_tests.test_id`; string, required)
  - `updated_at` (`create-dex-rule.response.200.result.updated_at`; string, optional)
    - example: `"2023-07-16 15:00:00+00"`

### 4XX

Create DEX Rule failure response.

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

- `errors` (`create-dex-rule.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`create-dex-rule.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`create-dex-rule.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`create-dex-rule.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dex/rules/methods/create/index.md
