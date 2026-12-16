---
title: "List zone snippet rules"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List zone snippet rules

Path: API Reference › Snippets › Rules

`GET /zones/{zone_id}/snippets/snippet_rules`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/snippets/snippet_rules`

Fetches all snippet rules belonging to the zone.

Accepted token permissions (at least one required): `Snippets Write`, `Snippets Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`listZoneSnippetRules.path.zone_id`; string, required) — Use this field to specify the unique ID of the zone.
  - pattern: `^[0-9a-f]{32}$` · example: `"9f1839b6152d298aca64c4e906b6d074"`

## Code samples

### cf CLI

```cf
cf snippets rules list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/snippets/snippet_rules \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const ruleGetResponse of client.snippets.rules.get({
  zone_id: '9f1839b6152d298aca64c4e906b6d074',
})) {
  console.log(ruleGetResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.snippets.rules.get(
    zone_id="9f1839b6152d298aca64c4e906b6d074",
)
page = page.result[0]
print(page.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/snippets"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Snippets.Rules.Get(context.TODO(), snippets.RuleGetParams{
    ZoneID: cloudflare.F("9f1839b6152d298aca64c4e906b6d074"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
resource "cloudflare_snippet_rules" "example_snippet_rules" {
  zone_id = "9f1839b6152d298aca64c4e906b6d074"
  rules = [{
    expression = "ip.src eq 1.1.1.1"
    snippet_name = "my_snippet"
    description = "Execute my_snippet when IP address is 1.1.1.1."
    enabled = true
  }]
}

# Import an existing cloudflare_snippet_rules:
# terraform import cloudflare_snippet_rules.example '<zone_id>'

data "cloudflare_snippet_rules" "example_snippet_rules" {
  zone_id = "9f1839b6152d298aca64c4e906b6d074"
}

data "cloudflare_snippet_rules_list" "example_snippet_rules_list" {
  zone_id = "9f1839b6152d298aca64c4e906b6d074"
}
```

## Responses

### 200

A snippet rules response.

#### Example

```json
{
  "errors": [
    {
      "code": 10000,
      "message": "something bad happened"
    }
  ],
  "messages": [
    {
      "code": 10000,
      "message": "something bad happened"
    }
  ],
  "success": true,
  "result": [
    {
      "description": "Execute my_snippet when IP address is 1.1.1.1.",
      "enabled": true,
      "expression": "ip.src eq 1.1.1.1",
      "id": "3a03d665bac047339bb530ecb439a90d",
      "last_updated": "2000-01-01T00:00:00.000000Z",
      "snippet_name": "my_snippet"
    }
  ]
}
```

- `errors` (`listZoneSnippetRules.response.200.errors`; array of object, required)
  - one of `[]`
- `messages` (`listZoneSnippetRules.response.200.messages`; array of object, required) — Contain warning messages.
  - `message` (`listZoneSnippetRules.response.200.messages.message`; string, required) — Describes the message text.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`listZoneSnippetRules.response.200.messages.code`; integer, optional) — Identify the message code.
    - example: `10000`
- `success` (`listZoneSnippetRules.response.200.success`; boolean, required)
  - one of `true`
- `result` (`listZoneSnippetRules.response.200.result`; array of object, required) — Lists snippet rules.
  - `expression` (`listZoneSnippetRules.response.200.result.expression`; string, required) — Define the expression that determines which traffic matches the rule.
    - minLength: `1` · example: `"ip.src eq 1.1.1.1"`
  - `id` (`listZoneSnippetRules.response.200.result.id`; string, required) — Specify the unique ID of the rule.
    - pattern: `^[0-9a-f]{32}$` · example: `"3a03d665bac047339bb530ecb439a90d"`
  - `last_updated` (`listZoneSnippetRules.response.200.result.last_updated`; string, required) — Specify the timestamp of when the rule was last modified.
    - format: `date-time` · example: `"2000-01-01T00:00:00.000000Z"`
  - `snippet_name` (`listZoneSnippetRules.response.200.result.snippet_name`; string, required) — Identify the snippet.
    - pattern: `^[A-Za-z0-9_]+$` · example: `"my_snippet"`
  - `description` (`listZoneSnippetRules.response.200.result.description`; string, optional) — Provide an informative description of the rule.
    - default: `""` · example: `"Execute my_snippet when IP address is 1.1.1.1."`
  - `enabled` (`listZoneSnippetRules.response.200.result.enabled`; boolean, optional) — Indicate whether to execute the rule.
    - default: `false` · example: `true`

### 4XX

Return a failure response.

#### Example

```json
{
  "errors": [
    {
      "code": 10000,
      "message": "something bad happened"
    }
  ],
  "messages": [
    {
      "code": 10000,
      "message": "something bad happened"
    }
  ],
  "success": false,
  "result": null
}
```

- `errors` (`listZoneSnippetRules.response.4XX.errors`; array of object, required) — Lists error messages.
  - `message` (`listZoneSnippetRules.response.4XX.errors.message`; string, required) — Describes the message text.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`listZoneSnippetRules.response.4XX.errors.code`; integer, optional) — Identify the message code.
    - example: `10000`
- `messages` (`listZoneSnippetRules.response.4XX.messages`; array of object, required) — Contain warning messages.
  - `message` (`listZoneSnippetRules.response.4XX.messages.message`; string, required) — Describes the message text.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`listZoneSnippetRules.response.4XX.messages.code`; integer, optional) — Identify the message code.
    - example: `10000`
- `success` (`listZoneSnippetRules.response.4XX.success`; boolean, required)
  - one of `false`
- `result` (`listZoneSnippetRules.response.4XX.result`; object, required, nullable)
  - one of `null`

### 5XX

Return a failure response.

#### Example

```json
{
  "errors": [
    {
      "code": 10000,
      "message": "something bad happened"
    }
  ],
  "messages": [
    {
      "code": 10000,
      "message": "something bad happened"
    }
  ],
  "success": false,
  "result": null
}
```

- `errors` (`listZoneSnippetRules.response.5XX.errors`; array of object, required) — Lists error messages.
  - `message` (`listZoneSnippetRules.response.5XX.errors.message`; string, required) — Describes the message text.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`listZoneSnippetRules.response.5XX.errors.code`; integer, optional) — Identify the message code.
    - example: `10000`
- `messages` (`listZoneSnippetRules.response.5XX.messages`; array of object, required) — Contain warning messages.
  - `message` (`listZoneSnippetRules.response.5XX.messages.message`; string, required) — Describes the message text.
    - minLength: `1` · example: `"something bad happened"`
  - `code` (`listZoneSnippetRules.response.5XX.messages.code`; integer, optional) — Identify the message code.
    - example: `10000`
- `success` (`listZoneSnippetRules.response.5XX.success`; boolean, required)
  - one of `false`
- `result` (`listZoneSnippetRules.response.5XX.result`; object, required, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/snippets/rules/methods/list/index.md
