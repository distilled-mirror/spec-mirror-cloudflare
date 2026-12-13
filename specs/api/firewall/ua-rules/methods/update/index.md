---
title: "Update a User Agent Blocking rule"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a User Agent Blocking rule

Path: API Reference › Firewall › Ua Rules

`PUT /zones/{zone_id}/firewall/ua_rules/{ua_rule_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/firewall/ua_rules/{ua_rule_id}`

Updates an existing User Agent Blocking rule.

Accepted token permissions (at least one required): `Firewall Services Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `ua_rule_id` (`user-agent-blocking-rules-update-a-user-agent-blocking-rule.path.ua_rule_id`; string, required) — The unique identifier of the User Agent Blocking rule.
  - maxLength: `32` · example: `"372e67954025e0ba6aaa6d586b9e0b59"`
- `zone_id` (`user-agent-blocking-rules-update-a-user-agent-blocking-rule.path.zone_id`; string, required) — Defines an identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `configuration` (`user-agent-blocking-rules-update-a-user-agent-blocking-rule.configuration`; firewall\_configuration, required) — The rule configuration.
  - one of the following:
    - `firewall_ip_configuration`
      - `target` (`firewall_ip_configuration.target`; string, optional) — The configuration target. You must set the target to `ip` when specifying an IP address in the rule.
        - one of `"ip"` · example: `"ip"`
      - `value` (`firewall_ip_configuration.value`; string, optional) — The IP address to match. This address will be compared to the IP address of incoming requests.
        - example: `"198.51.100.4"`
    - `firewall_ipv6_configuration`
      - `target` (`firewall_ipv6_configuration.target`; string, optional) — The configuration target. You must set the target to `ip6` when specifying an IPv6 address in the rule.
        - one of `"ip6"` · example: `"ip6"`
      - `value` (`firewall_ipv6_configuration.value`; string, optional) — The IPv6 address to match.
        - example: `"2001:DB8:100::CF"`
    - `firewall_cidr_configuration`
      - `target` (`firewall_cidr_configuration.target`; string, optional) — The configuration target. You must set the target to `ip_range` when specifying an IP address range in the rule.
        - one of `"ip_range"` · example: `"ip_range"`
      - `value` (`firewall_cidr_configuration.value`; string, optional) — The IP address range to match. You can only use prefix lengths `/16` and `/24` for IPv4 ranges, and prefix lengths `/32`, `/48`, and `/64` for IPv6 ranges.
        - example: `"198.51.100.4/16"`
    - `firewall_asn_configuration`
      - `target` (`firewall_asn_configuration.target`; string, optional) — The configuration target. You must set the target to `asn` when specifying an Autonomous System Number (ASN) in the rule.
        - one of `"asn"` · example: `"asn"`
      - `value` (`firewall_asn_configuration.value`; string, optional) — The AS number to match.
        - example: `"AS12345"`
    - `firewall_country_configuration`
      - `target` (`firewall_country_configuration.target`; string, optional) — The configuration target. You must set the target to `country` when specifying a country code in the rule.
        - one of `"country"` · example: `"country"`
      - `value` (`firewall_country_configuration.value`; string, optional) — The two-letter ISO-3166-1 alpha-2 code to match. For more information, refer to [IP Access rules: Parameters](https://developers.cloudflare.com/waf/tools/ip-access-rules/parameters/#country).
        - example: `"US"`
- `mode` (`user-agent-blocking-rules-update-a-user-agent-blocking-rule.mode`; string, required) — The action to apply to a matched request.
  - one of `"block"`, `"challenge"`, `"whitelist"`, `"js_challenge"`, `"managed_challenge"` · example: `"challenge"`
- `description` (`user-agent-blocking-rules-update-a-user-agent-blocking-rule.description`; string, optional) — An informative summary of the rule. This value is sanitized and any tags will be removed.
  - maxLength: `1024` · example: `"Prevent multiple login failures to mitigate brute force attacks"`
- `paused` (`user-agent-blocking-rules-update-a-user-agent-blocking-rule.paused`; boolean, optional) — When true, indicates that the rule is currently paused.
  - example: `false`

## Example request

```json
{
  "configuration": {
    "target": "ip",
    "value": "198.51.100.4"
  },
  "description": "Prevent multiple login failures to mitigate brute force attacks",
  "mode": "challenge",
  "paused": false
}
```

## Code samples

### cf CLI

```cf
cf firewall ua-rules update <ua-rule-id> \
    --access-rule-mode <access-rule-mode>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/zones/$ZONE_ID/firewall/ua_rules/$UA_RULE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"configuration":{},"id":"de677e5818985db1285d0e80225f06e5","mode":"challenge"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const uaRule = await client.firewall.uaRules.update('372e67954025e0ba6aaa6d586b9e0b59', {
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
ua_rule = client.firewall.ua_rules.update(
    ua_rule_id="372e67954025e0ba6aaa6d586b9e0b59",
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
  uaRule, err := client.Firewall.UARules.Update(
    context.TODO(),
    "372e67954025e0ba6aaa6d586b9e0b59",
    firewall.UARuleUpdateParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Configuration: cloudflare.F[firewall.UARuleUpdateParamsConfigurationUnion](firewall.AccessRuleIPConfigurationParam{

      }),
      Mode: cloudflare.F(firewall.UARuleUpdateParamsModeChallenge),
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
```

## Responses

### 200

Update a User Agent Blocking rule response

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

- `result` (`user-agent-blocking-rules-update-a-user-agent-blocking-rule.response.200.result`; any of, required)
  - any of the following: `object`, `string`
- `errors` (`user-agent-blocking-rules-update-a-user-agent-blocking-rule.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`user-agent-blocking-rules-update-a-user-agent-blocking-rule.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`user-agent-blocking-rules-update-a-user-agent-blocking-rule.response.200.errors.message`; string, required)
- `messages` (`user-agent-blocking-rules-update-a-user-agent-blocking-rule.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`user-agent-blocking-rules-update-a-user-agent-blocking-rule.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`user-agent-blocking-rules-update-a-user-agent-blocking-rule.response.200.messages.message`; string, required)
- `success` (`user-agent-blocking-rules-update-a-user-agent-blocking-rule.response.200.success`; boolean, required) — Defines whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Update a User Agent Blocking rule response failure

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

- `errors` (`user-agent-blocking-rules-update-a-user-agent-blocking-rule.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`user-agent-blocking-rules-update-a-user-agent-blocking-rule.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`user-agent-blocking-rules-update-a-user-agent-blocking-rule.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`user-agent-blocking-rules-update-a-user-agent-blocking-rule.response.4XX.success`; boolean, required) — Defines whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/firewall/ua-rules/methods/update/index.md
