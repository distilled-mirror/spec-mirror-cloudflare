---
title: "List User Agent Blocking rules"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List User Agent Blocking rules

Path: API Reference › Firewall › Ua Rules

`GET /zones/{zone_id}/firewall/ua_rules`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/firewall/ua_rules`

Fetches User Agent Blocking rules in a zone. You can filter the results using several optional parameters.

Accepted token permissions (at least one required): `Firewall Services Write`, `Firewall Services Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`user-agent-blocking-rules-list-user-agent-blocking-rules.path.zone_id`; string, required) — Defines an identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `page` (`user-agent-blocking-rules-list-user-agent-blocking-rules.query.page`; number, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `description` (`user-agent-blocking-rules-list-user-agent-blocking-rules.query.description`; string, optional) — A string to search for in the description of existing rules.
- `per_page` (`user-agent-blocking-rules-list-user-agent-blocking-rules.query.per_page`; number, optional) — The maximum number of results per page. You can only set the value to `1` or to a multiple of 5 such as `5`, `10`, `15`, or `20`.
  - maximum: `1000` · minimum: `1` · default: `20`
- `user_agent` (`user-agent-blocking-rules-list-user-agent-blocking-rules.query.user_agent`; string, optional) — A string to search for in the user agent values of existing rules.
  - example: `"Safari"`
- `paused` (`user-agent-blocking-rules-list-user-agent-blocking-rules.query.paused`; boolean, optional) — When true, indicates that the rule is currently paused.
  - example: `false`

## Code samples

### cf CLI

```cf
cf firewall ua-rules list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/firewall/ua_rules \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const uaRuleListResponse of client.firewall.uaRules.list({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(uaRuleListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.firewall.ua_rules.list(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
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
  "github.com/cloudflare/cloudflare-go/firewall"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Firewall.UARules.List(context.TODO(), firewall.UARuleListParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_user_agent_blocking_rule" "example_user_agent_blocking_rule" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  ua_rule_id = "372e67954025e0ba6aaa6d586b9e0b59"
}

data "cloudflare_user_agent_blocking_rules" "example_user_agent_blocking_rules" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  description = "abusive"
  paused = false
  user_agent = "Safari"
}
```

## Responses

### 200

List User Agent Blocking rules response

#### Example

```json
{
  "result": [
    {
      "configuration": {
        "target": "ua",
        "value": "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_12_5) AppleWebKit/603.2.4 (KHTML, like Gecko) Version/10.1.1 Safari/603.2.4"
      },
      "description": "Prevent access from abusive clients identified by this User Agent to mitigate a DDoS attack",
      "id": "372e67954025e0ba6aaa6d586b9e0b59",
      "mode": "js_challenge",
      "paused": false
    }
  ],
  "errors": [],
  "messages": [],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000
  }
}
```

- `result` (`user-agent-blocking-rules-list-user-agent-blocking-rules.response.200.result`; array of object, required, nullable)
- `errors` (`user-agent-blocking-rules-list-user-agent-blocking-rules.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`user-agent-blocking-rules-list-user-agent-blocking-rules.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`user-agent-blocking-rules-list-user-agent-blocking-rules.response.200.errors.message`; string, required)
- `messages` (`user-agent-blocking-rules-list-user-agent-blocking-rules.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`user-agent-blocking-rules-list-user-agent-blocking-rules.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`user-agent-blocking-rules-list-user-agent-blocking-rules.response.200.messages.message`; string, required)
- `success` (`user-agent-blocking-rules-list-user-agent-blocking-rules.response.200.success`; boolean, required) — Defines whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`user-agent-blocking-rules-list-user-agent-blocking-rules.response.200.result_info`; object, optional)
  - `count` (`user-agent-blocking-rules-list-user-agent-blocking-rules.response.200.result_info.count`; number, optional) — Defines the total number of results for the requested service.
    - example: `1`
  - `page` (`user-agent-blocking-rules-list-user-agent-blocking-rules.response.200.result_info.page`; number, optional) — Defines the current page within paginated list of results.
    - example: `1`
  - `per_page` (`user-agent-blocking-rules-list-user-agent-blocking-rules.response.200.result_info.per_page`; number, optional) — Defines the number of results per page of results.
    - example: `20`
  - `total_count` (`user-agent-blocking-rules-list-user-agent-blocking-rules.response.200.result_info.total_count`; number, optional) — Defines the total results available without any search parameters.
    - example: `2000`

### 4XX

List User Agent Blocking rules response failure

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

- `errors` (`user-agent-blocking-rules-list-user-agent-blocking-rules.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`user-agent-blocking-rules-list-user-agent-blocking-rules.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`user-agent-blocking-rules-list-user-agent-blocking-rules.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`user-agent-blocking-rules-list-user-agent-blocking-rules.response.4XX.success`; boolean, required) — Defines whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/firewall/ua-rules/methods/list/index.md
