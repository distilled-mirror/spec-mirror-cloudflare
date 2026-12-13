---
title: "Get a User Agent Blocking rule"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a User Agent Blocking rule

Path: API Reference › Firewall › Ua Rules

`GET /zones/{zone_id}/firewall/ua_rules/{ua_rule_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/firewall/ua_rules/{ua_rule_id}`

Fetches the details of a User Agent Blocking rule.

Accepted token permissions (at least one required): `Firewall Services Write`, `Firewall Services Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `ua_rule_id` (`user-agent-blocking-rules-get-a-user-agent-blocking-rule.path.ua_rule_id`; string, required) — The unique identifier of the User Agent Blocking rule.
  - maxLength: `32` · example: `"372e67954025e0ba6aaa6d586b9e0b59"`
- `zone_id` (`user-agent-blocking-rules-get-a-user-agent-blocking-rule.path.zone_id`; string, required) — Defines an identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf firewall ua-rules get <ua-rule-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/firewall/ua_rules/$UA_RULE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const uaRule = await client.firewall.uaRules.get('372e67954025e0ba6aaa6d586b9e0b59', {
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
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
ua_rule = client.firewall.ua_rules.get(
    ua_rule_id="372e67954025e0ba6aaa6d586b9e0b59",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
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
  uaRule, err := client.Firewall.UARules.Get(
    context.TODO(),
    "372e67954025e0ba6aaa6d586b9e0b59",
    firewall.UARuleGetParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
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

data "cloudflare_user_agent_blocking_rule" "example_user_agent_blocking_rule" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  ua_rule_id = "372e67954025e0ba6aaa6d586b9e0b59"
}
```

## Responses

### 200

Get a User Agent Blocking rule response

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

- `result` (`user-agent-blocking-rules-get-a-user-agent-blocking-rule.response.200.result`; any of, required)
  - any of the following: `object`, `string`
- `errors` (`user-agent-blocking-rules-get-a-user-agent-blocking-rule.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`user-agent-blocking-rules-get-a-user-agent-blocking-rule.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`user-agent-blocking-rules-get-a-user-agent-blocking-rule.response.200.errors.message`; string, required)
- `messages` (`user-agent-blocking-rules-get-a-user-agent-blocking-rule.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`user-agent-blocking-rules-get-a-user-agent-blocking-rule.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`user-agent-blocking-rules-get-a-user-agent-blocking-rule.response.200.messages.message`; string, required)
- `success` (`user-agent-blocking-rules-get-a-user-agent-blocking-rule.response.200.success`; boolean, required) — Defines whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Get a User Agent Blocking rule response failure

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

- `errors` (`user-agent-blocking-rules-get-a-user-agent-blocking-rule.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`user-agent-blocking-rules-get-a-user-agent-blocking-rule.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`user-agent-blocking-rules-get-a-user-agent-blocking-rule.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`user-agent-blocking-rules-get-a-user-agent-blocking-rule.response.4XX.success`; boolean, required) — Defines whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/firewall/ua-rules/methods/get/index.md
