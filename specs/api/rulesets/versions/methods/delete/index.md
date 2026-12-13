---
title: "Delete an account or zone ruleset version"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete an account or zone ruleset version

Path: API Reference › Rulesets › Versions

`DELETE /{account_or_zone}/{account_or_zone_id}/rulesets/{ruleset_id}/versions/{ruleset_version}`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/rulesets/{ruleset_id}/versions/{ruleset_version}`

Deletes an existing version of an account or zone ruleset.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_or_zone` (`deleteAccountRulesetVersion.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `ruleset_version` (`deleteAccountRulesetVersion.path.ruleset_version`; string, required) — The version of the ruleset.
  - pattern: `^[0-9]+$` · example: `"1"`
- `ruleset_id` (`deleteAccountRulesetVersion.path.ruleset_id`; string, required) — The unique ID of the ruleset.
  - pattern: `^[0-9a-f]{32}$` · example: `"2f2feab2026849078ba485f918791bdc"`
- `account_or_zone_id` (`deleteAccountRulesetVersion.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - pattern: `^[0-9a-f]{32}$` · example: `"abf9b32d38c5f572afde3336ec0ce302"`

## Query parameters

- `dry_run` (`deleteAccountRulesetVersion.query.dry_run`; boolean, optional) — Validates the request without persisting changes when set to `true`. Responses that normally return 200 return `result: null`; endpoints that normally return 204 continue to return 204.
  - default: `false`

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/rulesets/$RULESET_ID/versions/$RULESET_VERSION \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

await client.rulesets.versions.delete('1', {
  ruleset_id: '2f2feab2026849078ba485f918791bdc',
  account_id: 'account_id',
});
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
client.rulesets.versions.delete(
    ruleset_version="1",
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
  err := client.Rulesets.Versions.Delete(
    context.TODO(),
    "2f2feab2026849078ba485f918791bdc",
    "1",
    rulesets.VersionDeleteParams{

    },
  )
  if err != nil {
    panic(err.Error())
  }
}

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

- `errors` (`deleteAccountRulesetVersion.response.4XX.errors`; array of object, required) — A list of error messages.
  - `message` (`deleteAccountRulesetVersion.response.4XX.errors.message`; string, required) — A text description of this message.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`deleteAccountRulesetVersion.response.4XX.errors.code`; integer, optional) — A unique code for this message.
    - example: `10000`
  - `source` (`deleteAccountRulesetVersion.response.4XX.errors.source`; object, optional) — The source of this message.
    - `pointer` (`deleteAccountRulesetVersion.response.4XX.errors.source.pointer`; string, required) — A JSON pointer to the field that is the source of the message.
      - minLength: `1` · example: `"/rules/0/action"`
- `messages` (`deleteAccountRulesetVersion.response.4XX.messages`; array of object, required) — A list of warning messages.
  - `message` (`deleteAccountRulesetVersion.response.4XX.messages.message`; string, required) — A text description of this message.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`deleteAccountRulesetVersion.response.4XX.messages.code`; integer, optional) — A unique code for this message.
    - example: `10000`
  - `source` (`deleteAccountRulesetVersion.response.4XX.messages.source`; object, optional) — The source of this message.
    - `pointer` (`deleteAccountRulesetVersion.response.4XX.messages.source.pointer`; string, required) — A JSON pointer to the field that is the source of the message.
      - minLength: `1` · example: `"/rules/0/action"`
- `result` (`deleteAccountRulesetVersion.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`deleteAccountRulesetVersion.response.4XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/rulesets/versions/methods/delete/index.md
