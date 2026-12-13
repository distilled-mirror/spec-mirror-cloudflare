---
title: "Delete a Web Analytics rule"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a Web Analytics rule

Path: API Reference › RUM › Rules

`DELETE /accounts/{account_id}/rum/v2/{ruleset_id}/rule/{rule_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/rum/v2/{ruleset_id}/rule/{rule_id}`

Deletes an existing rule from a Web Analytics ruleset.

Accepted token permissions (at least one required): `Account Settings Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`web-analytics-delete-rule.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `ruleset_id` (`web-analytics-delete-rule.path.ruleset_id`; string, required) — The Web Analytics ruleset identifier.
  - example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `rule_id` (`web-analytics-delete-rule.path.rule_id`; string, required) — The Web Analytics rule identifier.
  - example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Code samples

### cf CLI

```cf
cf rum rules delete <rule-id> \
    --ruleset-id <ruleset-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/rum/v2/$RULESET_ID/rule/$RULE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const rule = await client.rum.rules.delete('f174e90a-fafe-4643-bbbc-4a0ed4fc8415', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  ruleset_id: 'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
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
rule = client.rum.rules.delete(
    rule_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    ruleset_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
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
  "github.com/cloudflare/cloudflare-go/rum"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  rule, err := client.RUM.Rules.Delete(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    rum.RuleDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", rule.ID)
}

```

### Terraform

```terraform
resource "cloudflare_web_analytics_rule" "example_web_analytics_rule" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  ruleset_id = "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
  host = "example.com"
  inclusive = true
  is_paused = false
  paths = ["*"]
}
```

## Responses

### 200

Deleted Web Analytics rule identifier.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
  }
}
```

- `errors` (`web-analytics-delete-rule.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`web-analytics-delete-rule.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`web-analytics-delete-rule.response.200.errors.message`; string, required)
- `messages` (`web-analytics-delete-rule.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`web-analytics-delete-rule.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`web-analytics-delete-rule.response.200.messages.message`; string, required)
- `success` (`web-analytics-delete-rule.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`web-analytics-delete-rule.response.200.result`; object, optional)
  - `id` (`web-analytics-delete-rule.response.200.result.id`; string, optional) — The Web Analytics rule identifier.
    - example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

### 4XX

Failure response.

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

- `errors` (`web-analytics-delete-rule.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`web-analytics-delete-rule.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`web-analytics-delete-rule.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`web-analytics-delete-rule.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/rum/rules/methods/delete/index.md
