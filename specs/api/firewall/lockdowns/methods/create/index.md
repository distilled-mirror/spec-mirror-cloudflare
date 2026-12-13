---
title: "Create a Zone Lockdown rule"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a Zone Lockdown rule

Path: API Reference › Firewall › Lockdowns

`POST /zones/{zone_id}/firewall/lockdowns`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/firewall/lockdowns`

Creates a new Zone Lockdown rule.

Accepted token permissions (at least one required): `Firewall Services Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`zone-lockdown-create-a-zone-lockdown-rule.path.zone_id`; string, required) — Defines an identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `configurations` (`zone-lockdown-create-a-zone-lockdown-rule.configurations`; firewall\_configurations (array), required) — A list of IP addresses or CIDR ranges that will be allowed to access the URLs specified in the Zone Lockdown rule. You can include any number of `ip` or `ip_range` configurations.
  - any of the following:
    - `firewall_schemas-ip_configuration`
      - `target` (`firewall_schemas-ip_configuration.target`; string, optional) — The configuration target. You must set the target to `ip` when specifying an IP address in the Zone Lockdown rule.
        - one of `"ip"` · example: `"ip"`
      - `value` (`firewall_schemas-ip_configuration.value`; string, optional) — The IP address to match. This address will be compared to the IP address of incoming requests.
        - example: `"198.51.100.4"`
    - `firewall_schemas-cidr_configuration`
      - `target` (`firewall_schemas-cidr_configuration.target`; string, optional) — The configuration target. You must set the target to `ip_range` when specifying an IP address range in the Zone Lockdown rule.
        - one of `"ip_range"` · example: `"ip_range"`
      - `value` (`firewall_schemas-cidr_configuration.value`; string, optional) — The IP address range to match. You can only use prefix lengths `/16` and `/24`.
        - example: `"198.51.100.4/16"`
- `urls` (`zone-lockdown-create-a-zone-lockdown-rule.urls`; array of string, required) — The URLs to include in the current WAF override. You can use wildcards. Each entered URL will be escaped before use, which means you can only use simple wildcard patterns.
- `description` (`zone-lockdown-create-a-zone-lockdown-rule.description`; string, optional) — An informative summary of the rule. This value is sanitized and any tags will be removed.
  - maxLength: `1024` · example: `"Prevent multiple login failures to mitigate brute force attacks"`
- `paused` (`zone-lockdown-create-a-zone-lockdown-rule.paused`; boolean, optional) — When true, indicates that the rule is currently paused.
  - example: `false`
- `priority` (`zone-lockdown-create-a-zone-lockdown-rule.priority`; number, optional) — The priority of the rule to control the processing order. A lower number indicates higher priority. If not provided, any rules with a configured priority will be processed before rules without a priority.
  - example: `5`

## Example request

```json
{
  "configurations": [
    {
      "target": "ip",
      "value": "198.51.100.4"
    }
  ],
  "description": "Prevent multiple login failures to mitigate brute force attacks",
  "paused": false,
  "priority": 5,
  "urls": [
    "shop.example.com/*"
  ]
}
```

## Code samples

### cf CLI

```cf
cf firewall lockdowns create \
    --configurations <configurations> \
    --urls <urls>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/zones/$ZONE_ID/firewall/lockdowns \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"configurations":[{}],"urls":["shop.example.com/*"]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const lockdown = await client.firewall.lockdowns.create({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  configurations: [{}],
  urls: ['shop.example.com/*'],
});

console.log(lockdown.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
lockdown = client.firewall.lockdowns.create(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    configurations=[{}],
    urls=["shop.example.com/*"],
)
print(lockdown.id)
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
  lockdown, err := client.Firewall.Lockdowns.New(context.TODO(), firewall.LockdownNewParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Configurations: cloudflare.F(firewall.ConfigurationParam{firewall.LockdownIPConfigurationParam{

    }}),
    URLs: cloudflare.F([]firewall.OverrideURLParam{"shop.example.com/*"}),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", lockdown.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zone_lockdown" "example_zone_lockdown" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  configurations = [{
    target = "ip"
    value = "198.51.100.4"
  }]
  urls = ["shop.example.com/*"]
  description = "Prevent multiple login failures to mitigate brute force attacks"
  paused = false
  priority = 5
}

# Import an existing cloudflare_zone_lockdown:
# terraform import cloudflare_zone_lockdown.example '<zone_id>/<lock_downs_id>'
```

## Responses

### 200

Create a Zone Lockdown rule response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "configurations": [
      {
        "target": "ip",
        "value": "198.51.100.4"
      }
    ],
    "created_on": "2014-01-01T05:20:00.12345Z",
    "description": "Restrict access to these endpoints to requests from a known IP address",
    "id": "372e67954025e0ba6aaa6d586b9e0b59",
    "modified_on": "2014-01-01T05:20:00.12345Z",
    "paused": false,
    "urls": [
      "api.mysite.com/some/endpoint*"
    ]
  },
  "success": true
}
```

- `errors` (`zone-lockdown-create-a-zone-lockdown-rule.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zone-lockdown-create-a-zone-lockdown-rule.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-lockdown-create-a-zone-lockdown-rule.response.200.errors.message`; string, required)
- `messages` (`zone-lockdown-create-a-zone-lockdown-rule.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zone-lockdown-create-a-zone-lockdown-rule.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-lockdown-create-a-zone-lockdown-rule.response.200.messages.message`; string, required)
- `result` (`zone-lockdown-create-a-zone-lockdown-rule.response.200.result`; object, required)
  - `configurations` (`zone-lockdown-create-a-zone-lockdown-rule.response.200.result.configurations`; firewall\_configurations (array), required) — A list of IP addresses or CIDR ranges that will be allowed to access the URLs specified in the Zone Lockdown rule. You can include any number of `ip` or `ip_range` configurations.
    - any of the following:
      - `firewall_schemas-ip_configuration`
        - `target` (`firewall_schemas-ip_configuration.target`; string, optional) — The configuration target. You must set the target to `ip` when specifying an IP address in the Zone Lockdown rule.
          - one of `"ip"` · example: `"ip"`
        - `value` (`firewall_schemas-ip_configuration.value`; string, optional) — The IP address to match. This address will be compared to the IP address of incoming requests.
          - example: `"198.51.100.4"`
      - `firewall_schemas-cidr_configuration`
        - `target` (`firewall_schemas-cidr_configuration.target`; string, optional) — The configuration target. You must set the target to `ip_range` when specifying an IP address range in the Zone Lockdown rule.
          - one of `"ip_range"` · example: `"ip_range"`
        - `value` (`firewall_schemas-cidr_configuration.value`; string, optional) — The IP address range to match. You can only use prefix lengths `/16` and `/24`.
          - example: `"198.51.100.4/16"`
  - `created_on` (`zone-lockdown-create-a-zone-lockdown-rule.response.200.result.created_on`; string, required) — The timestamp of when the rule was created.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `description` (`zone-lockdown-create-a-zone-lockdown-rule.response.200.result.description`; string, required) — An informative summary of the rule.
    - maxLength: `1024` · example: `"Restrict access to these endpoints to requests from a known IP address"`
  - `id` (`zone-lockdown-create-a-zone-lockdown-rule.response.200.result.id`; string, required) — The unique identifier of the Zone Lockdown rule.
    - maxLength: `32` · example: `"372e67954025e0ba6aaa6d586b9e0b59"`
  - `modified_on` (`zone-lockdown-create-a-zone-lockdown-rule.response.200.result.modified_on`; string, required) — The timestamp of when the rule was last modified.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `paused` (`zone-lockdown-create-a-zone-lockdown-rule.response.200.result.paused`; boolean, required) — When true, indicates that the rule is currently paused.
    - example: `false`
  - `urls` (`zone-lockdown-create-a-zone-lockdown-rule.response.200.result.urls`; array of string, required) — The URLs to include in the rule definition. You can use wildcards. Each entered URL will be escaped before use, which means you can only use simple wildcard patterns.
- `success` (`zone-lockdown-create-a-zone-lockdown-rule.response.200.success`; boolean, required) — Defines whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Create a Zone Lockdown rule response failure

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

- `errors` (`zone-lockdown-create-a-zone-lockdown-rule.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zone-lockdown-create-a-zone-lockdown-rule.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zone-lockdown-create-a-zone-lockdown-rule.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zone-lockdown-create-a-zone-lockdown-rule.response.4XX.success`; boolean, required) — Defines whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/firewall/lockdowns/methods/create/index.md
