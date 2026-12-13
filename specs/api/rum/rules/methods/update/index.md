---
title: "Update a Web Analytics rule"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a Web Analytics rule

Path: API Reference › RUM › Rules

`PUT /accounts/{account_id}/rum/v2/{ruleset_id}/rule/{rule_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/rum/v2/{ruleset_id}/rule/{rule_id}`

Updates a rule in a Web Analytics ruleset.

Accepted token permissions (at least one required): `Account Settings Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`web-analytics-update-rule.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `ruleset_id` (`web-analytics-update-rule.path.ruleset_id`; string, required) — The Web Analytics ruleset identifier.
  - example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `rule_id` (`web-analytics-update-rule.path.rule_id`; string, required) — The Web Analytics rule identifier.
  - example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Request body

_Required._

- `host` (`web-analytics-update-rule.host`; string, optional)
  - example: `"example.com"`
- `inclusive` (`web-analytics-update-rule.inclusive`; boolean, optional) — Whether the rule includes or excludes traffic from being measured.
  - example: `true`
- `is_paused` (`web-analytics-update-rule.is_paused`; boolean, optional) — Whether the rule is paused or not.
  - example: `false`
- `paths` (`web-analytics-update-rule.paths`; array of string, optional)
  - example: `["*"]`

## Example request

```json
{
  "host": "example.com",
  "inclusive": true,
  "is_paused": false,
  "paths": [
    "*"
  ]
}
```

## Code samples

### cf CLI

```cf
cf rum rules update <rule-id> \
    --ruleset-id <ruleset-id>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/rum/v2/$RULESET_ID/rule/$RULE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"host":"example.com","inclusive":true,"is_paused":false,"paths":["*"]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const rumRule = await client.rum.rules.update('f174e90a-fafe-4643-bbbc-4a0ed4fc8415', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  ruleset_id: 'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
});

console.log(rumRule.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
rum_rule = client.rum.rules.update(
    rule_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    ruleset_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
)
print(rum_rule.id)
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
  rumRule, err := client.RUM.Rules.Update(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    rum.RuleUpdateParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", rumRule.ID)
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

Updated Web Analytics rule.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created": "2014-01-01T05:20:00.12345Z",
    "host": "example.com",
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "inclusive": true,
    "is_paused": false,
    "paths": [
      "*"
    ],
    "priority": 1000
  }
}
```

- `errors` (`web-analytics-update-rule.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`web-analytics-update-rule.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`web-analytics-update-rule.response.200.errors.message`; string, required)
- `messages` (`web-analytics-update-rule.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`web-analytics-update-rule.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`web-analytics-update-rule.response.200.messages.message`; string, required)
- `success` (`web-analytics-update-rule.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`web-analytics-update-rule.response.200.result`; object, optional)
  - `created` (`web-analytics-update-rule.response.200.result.created`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `host` (`web-analytics-update-rule.response.200.result.host`; string, optional) — The hostname the rule will be applied to.
    - example: `"example.com"`
  - `id` (`web-analytics-update-rule.response.200.result.id`; string, optional) — The Web Analytics rule identifier.
    - example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `inclusive` (`web-analytics-update-rule.response.200.result.inclusive`; boolean, optional) — Whether the rule includes or excludes traffic from being measured.
    - example: `true`
  - `is_paused` (`web-analytics-update-rule.response.200.result.is_paused`; boolean, optional) — Whether the rule is paused or not.
    - example: `false`
  - `paths` (`web-analytics-update-rule.response.200.result.paths`; array of string, optional) — The paths the rule will be applied to.
    - example: `["*"]`
  - `priority` (`web-analytics-update-rule.response.200.result.priority`; number, optional)
    - example: `1000`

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

- `errors` (`web-analytics-update-rule.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`web-analytics-update-rule.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`web-analytics-update-rule.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`web-analytics-update-rule.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/rum/rules/methods/update/index.md
