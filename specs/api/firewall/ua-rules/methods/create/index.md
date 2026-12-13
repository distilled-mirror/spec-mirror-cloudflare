---
title: "Create a User Agent Blocking rule"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a User Agent Blocking rule

Path: API Reference › Firewall › Ua Rules

`POST /zones/{zone_id}/firewall/ua_rules`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/firewall/ua_rules`

Creates a new User Agent Blocking rule in a zone.

Accepted token permissions (at least one required): `Firewall Services Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`user-agent-blocking-rules-create-a-user-agent-blocking-rule.path.zone_id`; string, required) — Defines an identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `configuration` (`user-agent-blocking-rules-create-a-user-agent-blocking-rule.configuration`; object, required)
  - `target` (`user-agent-blocking-rules-create-a-user-agent-blocking-rule.configuration.target`; string, optional) — The configuration target. You must set the target to `ua` when specifying a user agent in the rule.
    - one of `"ua"` · example: `"ua"`
  - `value` (`user-agent-blocking-rules-create-a-user-agent-blocking-rule.configuration.value`; string, optional) — the user agent to exactly match
    - example: `"Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1; SV1)"`
- `mode` (`user-agent-blocking-rules-create-a-user-agent-blocking-rule.mode`; string, required) — The action to apply to a matched request.
  - one of `"block"`, `"challenge"`, `"whitelist"`, `"js_challenge"`, `"managed_challenge"` · example: `"challenge"`
- `description` (`user-agent-blocking-rules-create-a-user-agent-blocking-rule.description`; string, optional) — An informative summary of the rule. This value is sanitized and any tags will be removed.
  - maxLength: `1024` · example: `"Prevent multiple login failures to mitigate brute force attacks"`
- `paused` (`user-agent-blocking-rules-create-a-user-agent-blocking-rule.paused`; boolean, optional) — When true, indicates that the rule is currently paused.
  - example: `false`

## Example request

```json
{
  "configuration": {
    "target": "ua",
    "value": "Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1; SV1)"
  },
  "description": "Prevent multiple login failures to mitigate brute force attacks",
  "mode": "challenge",
  "paused": false
}
```

## Code samples

### cf CLI

```cf
cf firewall ua-rules create \
    --access-rule-mode <access-rule-mode>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/zones/$ZONE_ID/firewall/ua_rules \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"configuration":{},"mode":"challenge"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const uaRule = await client.firewall.uaRules.create({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  configuration: {},
  mode: 'challenge',
});

console.log(uaRule.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
ua_rule = client.firewall.ua_rules.create(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    configuration={},
    mode="challenge",
)
print(ua_rule.id)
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
  uaRule, err := client.Firewall.UARules.New(context.TODO(), firewall.UARuleNewParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Configuration: cloudflare.F(firewall.UARuleNewParamsConfiguration{

    }),
    Mode: cloudflare.F(firewall.UARuleNewParamsModeChallenge),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", uaRule.ID)
}

```

### Terraform

```terraform
resource "cloudflare_user_agent_blocking_rule" "example_user_agent_blocking_rule" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  configuration = {
    target = "ua"
    value = "Mozilla/4.0 (compatible; MSIE 6.0; Windows NT 5.1; SV1)"
  }
  mode = "challenge"
  description = "Prevent multiple login failures to mitigate brute force attacks"
  paused = false
}

# Import an existing cloudflare_user_agent_blocking_rule:
# terraform import cloudflare_user_agent_blocking_rule.example '<zone_id>/<ua_rule_id>'
```

## Responses

### 200

Create a User Agent Blocking rule response

#### Example

```json
{
  "result": {
    "configuration": {
      "target": "ua",
      "value": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_12_5) AppleWebKit/603.2.4 (KHTML, like Gecko) Version/10.1.1 Safari/603.2.4"
    },
    "description": "Prevent access from abusive clients identified by this User Agent to mitigate a DDoS attack",
    "id": "372e67954025e0ba6aaa6d586b9e0b59",
    "mode": "js_challenge",
    "paused": false
  },
  "errors": [],
  "messages": [],
  "success": true
}
```

- `result` (`user-agent-blocking-rules-create-a-user-agent-blocking-rule.response.200.result`; any of, required)
  - any of the following: `object`, `string`
- `errors` (`user-agent-blocking-rules-create-a-user-agent-blocking-rule.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`user-agent-blocking-rules-create-a-user-agent-blocking-rule.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`user-agent-blocking-rules-create-a-user-agent-blocking-rule.response.200.errors.message`; string, required)
- `messages` (`user-agent-blocking-rules-create-a-user-agent-blocking-rule.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`user-agent-blocking-rules-create-a-user-agent-blocking-rule.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`user-agent-blocking-rules-create-a-user-agent-blocking-rule.response.200.messages.message`; string, required)
- `success` (`user-agent-blocking-rules-create-a-user-agent-blocking-rule.response.200.success`; boolean, required) — Defines whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Create a User Agent Blocking rule response failure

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

- `errors` (`user-agent-blocking-rules-create-a-user-agent-blocking-rule.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`user-agent-blocking-rules-create-a-user-agent-blocking-rule.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`user-agent-blocking-rules-create-a-user-agent-blocking-rule.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`user-agent-blocking-rules-create-a-user-agent-blocking-rule.response.4XX.success`; boolean, required) — Defines whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/firewall/ua-rules/methods/create/index.md
