---
title: "Update Web Analytics rules"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Web Analytics rules

Path: API Reference › RUM › Rules

`POST /accounts/{account_id}/rum/v2/{ruleset_id}/rules`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/rum/v2/{ruleset_id}/rules`

Modifies one or more rules in a Web Analytics ruleset with a single request.

Accepted token permissions (at least one required): `Account Settings Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`web-analytics-modify-rules.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `ruleset_id` (`web-analytics-modify-rules.path.ruleset_id`; string, required) — The Web Analytics ruleset identifier.
  - example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Request body

_Required._

- `delete_rules` (`web-analytics-modify-rules.delete_rules`; array of string, optional) — A list of rule identifiers to delete.
- `rules` (`web-analytics-modify-rules.rules`; array of object, optional) — A list of rules to create or update.
  - `host` (`web-analytics-modify-rules.rules.host`; string, optional)
    - example: `"example.com"`
  - `id` (`web-analytics-modify-rules.rules.id`; string, optional) — The Web Analytics rule identifier.
    - example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `inclusive` (`web-analytics-modify-rules.rules.inclusive`; boolean, optional)
    - example: `true`
  - `is_paused` (`web-analytics-modify-rules.rules.is_paused`; boolean, optional)
    - example: `false`
  - `paths` (`web-analytics-modify-rules.rules.paths`; array of string, optional)
    - example: `["*"]`

## Example request

```json
{
  "delete_rules": [
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
  ],
  "rules": [
    {
      "host": "example.com",
      "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
      "inclusive": true,
      "is_paused": false,
      "paths": [
        "*"
      ]
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf rum rules bulk-create \
    --ruleset-id <ruleset-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/rum/v2/$RULESET_ID/rules \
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

const response = await client.rum.rules.bulkCreate('f174e90a-fafe-4643-bbbc-4a0ed4fc8415', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(response.rules);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.rum.rules.bulk_create(
    ruleset_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response.rules)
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
  response, err := client.RUM.Rules.BulkNew(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    rum.RuleBulkNewParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Rules)
}

```

## Responses

### 200

List of modified Web Analytics rules.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "rules": [
      {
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
    ],
    "ruleset": {
      "enabled": true,
      "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
      "zone_name": "example.com",
      "zone_tag": "023e105f4ecef8ad9ca31a8372d0c353"
    }
  }
}
```

- `errors` (`web-analytics-modify-rules.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`web-analytics-modify-rules.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`web-analytics-modify-rules.response.200.errors.message`; string, required)
- `messages` (`web-analytics-modify-rules.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`web-analytics-modify-rules.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`web-analytics-modify-rules.response.200.messages.message`; string, required)
- `success` (`web-analytics-modify-rules.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`web-analytics-modify-rules.response.200.result`; object, optional)
  - `rules` (`web-analytics-modify-rules.response.200.result.rules`; array of object, optional) — A list of rules.
    - `created` (`web-analytics-modify-rules.response.200.result.rules.created`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `host` (`web-analytics-modify-rules.response.200.result.rules.host`; string, optional) — The hostname the rule will be applied to.
      - example: `"example.com"`
    - `id` (`web-analytics-modify-rules.response.200.result.rules.id`; string, optional) — The Web Analytics rule identifier.
      - example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `inclusive` (`web-analytics-modify-rules.response.200.result.rules.inclusive`; boolean, optional) — Whether the rule includes or excludes traffic from being measured.
      - example: `true`
    - `is_paused` (`web-analytics-modify-rules.response.200.result.rules.is_paused`; boolean, optional) — Whether the rule is paused or not.
      - example: `false`
    - `paths` (`web-analytics-modify-rules.response.200.result.rules.paths`; array of string, optional) — The paths the rule will be applied to.
      - example: `["*"]`
    - `priority` (`web-analytics-modify-rules.response.200.result.rules.priority`; number, optional)
      - example: `1000`
  - `ruleset` (`web-analytics-modify-rules.response.200.result.ruleset`; object, optional)
    - `enabled` (`web-analytics-modify-rules.response.200.result.ruleset.enabled`; boolean, optional) — Whether the ruleset is enabled.
      - example: `true`
    - `id` (`web-analytics-modify-rules.response.200.result.ruleset.id`; string, optional) — The Web Analytics ruleset identifier.
      - example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `zone_name` (`web-analytics-modify-rules.response.200.result.ruleset.zone_name`; string, optional)
      - example: `"example.com"`
    - `zone_tag` (`web-analytics-modify-rules.response.200.result.ruleset.zone_tag`; string, optional) — The zone identifier.
      - example: `"023e105f4ecef8ad9ca31a8372d0c353"`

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

- `errors` (`web-analytics-modify-rules.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`web-analytics-modify-rules.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`web-analytics-modify-rules.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`web-analytics-modify-rules.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/rum/rules/methods/bulk-create/index.md
