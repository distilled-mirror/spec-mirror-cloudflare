---
title: "Delete an account or zone ruleset"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete an account or zone ruleset

Path: API Reference › Rulesets

`DELETE /{account_or_zone}/{account_or_zone_id}/rulesets/{ruleset_id}`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/rulesets/{ruleset_id}`

Deletes all versions of an existing account or zone ruleset.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_or_zone` (`deleteAccountRuleset.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `ruleset_id` (`deleteAccountRuleset.path.ruleset_id`; string, required) — The unique ID of the ruleset.
  - pattern: `^[0-9a-f]{32}$` · example: `"2f2feab2026849078ba485f918791bdc"`
- `account_or_zone_id` (`deleteAccountRuleset.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - pattern: `^[0-9a-f]{32}$` · example: `"abf9b32d38c5f572afde3336ec0ce302"`

## Query parameters

- `dry_run` (`deleteAccountRuleset.query.dry_run`; boolean, optional) — Validates the request without persisting changes when set to `true`. Responses that normally return 200 return `result: null`; endpoints that normally return 204 continue to return 204.
  - default: `false`

## Code samples

### cf CLI

```cf
cf rulesets delete <id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/rulesets/$RULESET_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

await client.rulesets.delete('2f2feab2026849078ba485f918791bdc', { account_id: 'account_id' });
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
client.rulesets.delete(
    ruleset_id="2f2feab2026849078ba485f918791bdc",
    account_id="account_id",
)
```

### Go

```go
package main

import (
  "context"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/rulesets"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  err := client.Rulesets.Delete(
    context.TODO(),
    "2f2feab2026849078ba485f918791bdc",
    rulesets.RulesetDeleteParams{

    },
  )
  if err != nil {
    panic(err.Error())
  }
}

```

### Terraform

```terraform
resource "cloudflare_ruleset" "example_ruleset" {
  zone_id     = "9f1839b6152d298aca64c4e906b6d074"
  name        = "My ruleset"
  phase       = "http_request_firewall_custom"
  kind        = "root"
  description = "A description for my ruleset."
  rules = [
    {
      description = "Block the request."
      expression  = "ip.src ne 1.1.1.1"
      action      = "block"
      ref         = "my_rule"
    }
  ]
}

# Import an existing cloudflare_ruleset:
# terraform import cloudflare_ruleset.example '<{accounts|zones}/{account_id|zone_id}>/<ruleset_id>'
```

## Responses

### 204

An empty response.

### 4XX

A failure response.

#### Example

```json
{
  "errors": [
    {
      "code": 10000,
      "message": "something bad happened",
      "source": {
        "pointer": "/rules/0/action"
      }
    }
  ],
  "messages": [
    {
      "code": 10000,
      "message": "something bad happened",
      "source": {
        "pointer": "/rules/0/action"
      }
    }
  ],
  "result": null,
  "success": false
}
```

- `errors` (`deleteAccountRuleset.response.4XX.errors`; array of object, required) — A list of error messages.
  - `message` (`deleteAccountRuleset.response.4XX.errors.message`; string, required) — A text description of this message.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`deleteAccountRuleset.response.4XX.errors.code`; integer, optional) — A unique code for this message.
    - example: `10000`
  - `source` (`deleteAccountRuleset.response.4XX.errors.source`; object, optional) — The source of this message.
    - `pointer` (`deleteAccountRuleset.response.4XX.errors.source.pointer`; string, required) — A JSON pointer to the field that is the source of the message.
      - minLength: `1` · example: `"/rules/0/action"`
- `messages` (`deleteAccountRuleset.response.4XX.messages`; array of object, required) — A list of warning messages.
  - `message` (`deleteAccountRuleset.response.4XX.messages.message`; string, required) — A text description of this message.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`deleteAccountRuleset.response.4XX.messages.code`; integer, optional) — A unique code for this message.
    - example: `10000`
  - `source` (`deleteAccountRuleset.response.4XX.messages.source`; object, optional) — The source of this message.
    - `pointer` (`deleteAccountRuleset.response.4XX.messages.source.pointer`; string, required) — A JSON pointer to the field that is the source of the message.
      - minLength: `1` · example: `"/rules/0/action"`
- `result` (`deleteAccountRuleset.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`deleteAccountRuleset.response.4XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/rulesets/methods/delete/index.md
