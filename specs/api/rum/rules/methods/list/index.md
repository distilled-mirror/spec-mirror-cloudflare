---
title: "List rules in Web Analytics ruleset"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List rules in Web Analytics ruleset

Path: API Reference › RUM › Rules

`GET /accounts/{account_id}/rum/v2/{ruleset_id}/rules`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/rum/v2/{ruleset_id}/rules`

Lists all the rules in a Web Analytics ruleset.

Accepted token permissions (at least one required): `Account Settings Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`web-analytics-list-rules.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `ruleset_id` (`web-analytics-list-rules.path.ruleset_id`; string, required) — The Web Analytics ruleset identifier.
  - example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Code samples

### cf CLI

```cf
cf rum rules list \
    --ruleset-id <ruleset-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/rum/v2/$RULESET_ID/rules \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const rules = await client.rum.rules.list('f174e90a-fafe-4643-bbbc-4a0ed4fc8415', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(rules.rules);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
rules = client.rum.rules.list(
    ruleset_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(rules.rules)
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
  rules, err := client.RUM.Rules.List(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    rum.RuleListParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", rules.Rules)
}

```

## Responses

### 200

List of Web Analytics rules in the ruleset.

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

- `errors` (`web-analytics-list-rules.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`web-analytics-list-rules.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`web-analytics-list-rules.response.200.errors.message`; string, required)
- `messages` (`web-analytics-list-rules.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`web-analytics-list-rules.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`web-analytics-list-rules.response.200.messages.message`; string, required)
- `success` (`web-analytics-list-rules.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`web-analytics-list-rules.response.200.result`; object, optional)
  - `rules` (`web-analytics-list-rules.response.200.result.rules`; array of object, optional) — A list of rules.
    - `created` (`web-analytics-list-rules.response.200.result.rules.created`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `host` (`web-analytics-list-rules.response.200.result.rules.host`; string, optional) — The hostname the rule will be applied to.
      - example: `"example.com"`
    - `id` (`web-analytics-list-rules.response.200.result.rules.id`; string, optional) — The Web Analytics rule identifier.
      - example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `inclusive` (`web-analytics-list-rules.response.200.result.rules.inclusive`; boolean, optional) — Whether the rule includes or excludes traffic from being measured.
      - example: `true`
    - `is_paused` (`web-analytics-list-rules.response.200.result.rules.is_paused`; boolean, optional) — Whether the rule is paused or not.
      - example: `false`
    - `paths` (`web-analytics-list-rules.response.200.result.rules.paths`; array of string, optional) — The paths the rule will be applied to.
      - example: `["*"]`
    - `priority` (`web-analytics-list-rules.response.200.result.rules.priority`; number, optional)
      - example: `1000`
  - `ruleset` (`web-analytics-list-rules.response.200.result.ruleset`; object, optional)
    - `enabled` (`web-analytics-list-rules.response.200.result.ruleset.enabled`; boolean, optional) — Whether the ruleset is enabled.
      - example: `true`
    - `id` (`web-analytics-list-rules.response.200.result.ruleset.id`; string, optional) — The Web Analytics ruleset identifier.
      - example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `zone_name` (`web-analytics-list-rules.response.200.result.ruleset.zone_name`; string, optional)
      - example: `"example.com"`
    - `zone_tag` (`web-analytics-list-rules.response.200.result.ruleset.zone_tag`; string, optional) — The zone identifier.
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

- `errors` (`web-analytics-list-rules.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`web-analytics-list-rules.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`web-analytics-list-rules.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`web-analytics-list-rules.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/rum/rules/methods/list/index.md
