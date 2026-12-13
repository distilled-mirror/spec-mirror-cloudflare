---
title: "Update an IP Access rule"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update an IP Access rule

Path: API Reference › Firewall › Access Rules

`PATCH /{account_or_zone}/{account_or_zone_id}/firewall/access_rules/rules/{rule_id}`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/firewall/access_rules/rules/{rule_id}`

Updates an IP Access rule defined.

Note: This operation will affect all zones in the account or zone.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_or_zone` (`ip-access-rules-for-an-account-update-an-ip-access-rule.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `rule_id` (`ip-access-rules-for-an-account-update-an-ip-access-rule.path.rule_id`; string, required) — Unique identifier for a rule.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `account_or_zone_id` (`ip-access-rules-for-an-account-update-an-ip-access-rule.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `configuration` (`ip-access-rules-for-an-account-update-an-ip-access-rule.configuration`; firewall\_configuration, required) — The rule configuration.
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
- `mode` (`ip-access-rules-for-an-account-update-an-ip-access-rule.mode`; string, required) — The action to apply to a matched request.
  - one of `"block"`, `"challenge"`, `"whitelist"`, `"js_challenge"`, `"managed_challenge"` · example: `"challenge"`
- `notes` (`ip-access-rules-for-an-account-update-an-ip-access-rule.notes`; string, optional) — An informative summary of the rule, typically used as a reminder or explanation.
  - example: `"This rule is enabled because of an event that occurred on date X."`

## Example request

```json
{
  "configuration": {
    "target": "ip",
    "value": "198.51.100.4"
  },
  "mode": "challenge",
  "notes": "This rule is enabled because of an event that occurred on date X."
}
```

## Code samples

### cf CLI

```cf
cf firewall access-rules edit <rule-id> \
    --access-rule-mode <access-rule-mode>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/firewall/access_rules/rules/$RULE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"allowed_modes":["whitelist","block","challenge","js_challenge","managed_challenge"],"configuration":{},"id":"92f17202ed8bd63d69a66b86a49a8f6b","mode":"challenge","scope":{}}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.firewall.accessRules.edit('023e105f4ecef8ad9ca31a8372d0c353', {
  configuration: {},
  mode: 'challenge',
  account_id: 'account_id',
});

console.log(response.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.firewall.access_rules.edit(
    rule_id="023e105f4ecef8ad9ca31a8372d0c353",
    configuration={},
    mode="challenge",
    account_id="account_id",
)
print(response.id)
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
  response, err := client.Firewall.AccessRules.Edit(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    firewall.AccessRuleEditParams{
      Configuration: cloudflare.F[firewall.AccessRuleEditParamsConfigurationUnion](firewall.AccessRuleIPConfigurationParam{

      }),
      Mode: cloudflare.F(firewall.AccessRuleEditParamsModeChallenge),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ID)
}

```

### Terraform

```terraform
resource "cloudflare_access_rule" "example_access_rule" {
  configuration = {
    target = "ip"
    value = "198.51.100.4"
  }
  mode = "challenge"
  zone_id = "zone_id"
  notes = "This rule is enabled because of an event that occurred on date X."
}

# Import an existing cloudflare_access_rule:
# terraform import cloudflare_access_rule.example '<{accounts|zones}/{account_id|zone_id}>/<rule_id>'
```

## Responses

### 200

Update an IP Access rule response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "allowed_modes": [
      "whitelist",
      "block",
      "challenge",
      "js_challenge",
      "managed_challenge"
    ],
    "configuration": {
      "target": "ip",
      "value": "198.51.100.4"
    },
    "created_on": "2014-01-01T05:20:00.12345Z",
    "id": "92f17202ed8bd63d69a66b86a49a8f6b",
    "mode": "challenge",
    "modified_on": "2014-01-01T05:20:00.12345Z",
    "notes": "This rule is enabled because of an event that occurred on date X.",
    "scope": {
      "email": "user@example.com",
      "id": "023e105f4ecef8ad9ca31a8372d0c353",
      "type": "user"
    }
  },
  "success": true
}
```

- `errors` (`ip-access-rules-for-an-account-update-an-ip-access-rule.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`ip-access-rules-for-an-account-update-an-ip-access-rule.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`ip-access-rules-for-an-account-update-an-ip-access-rule.response.200.errors.message`; string, required)
- `messages` (`ip-access-rules-for-an-account-update-an-ip-access-rule.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`ip-access-rules-for-an-account-update-an-ip-access-rule.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ip-access-rules-for-an-account-update-an-ip-access-rule.response.200.messages.message`; string, required)
- `result` (`ip-access-rules-for-an-account-update-an-ip-access-rule.response.200.result`; object, required)
  - `allowed_modes` (`ip-access-rules-for-an-account-update-an-ip-access-rule.response.200.result.allowed_modes`; array of string, required) — The available actions that a rule can apply to a matched request.
    - one of `"block"`, `"challenge"`, `"whitelist"`, `"js_challenge"`, `"managed_challenge"` · example: `["whitelist","block","challenge","js_challenge","managed_challenge"]`
  - `configuration` (`ip-access-rules-for-an-account-update-an-ip-access-rule.response.200.result.configuration`; firewall\_configuration, required) — The rule configuration.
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
  - `id` (`ip-access-rules-for-an-account-update-an-ip-access-rule.response.200.result.id`; string, required) — The unique identifier of the IP Access rule.
    - maxLength: `32` · example: `"92f17202ed8bd63d69a66b86a49a8f6b"`
  - `mode` (`ip-access-rules-for-an-account-update-an-ip-access-rule.response.200.result.mode`; string, required) — The action to apply to a matched request.
    - one of `"block"`, `"challenge"`, `"whitelist"`, `"js_challenge"`, `"managed_challenge"` · example: `"challenge"`
  - `scope` (`ip-access-rules-for-an-account-update-an-ip-access-rule.response.200.result.scope`; object, required) — All zones owned by the user will have the rule applied.
    - `email` (`ip-access-rules-for-an-account-update-an-ip-access-rule.response.200.result.scope.email`; string, optional) — The contact email address of the user.
      - maxLength: `90` · example: `"user@example.com"`
    - `id` (`ip-access-rules-for-an-account-update-an-ip-access-rule.response.200.result.scope.id`; string, optional) — Defines an identifier.
      - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `type` (`ip-access-rules-for-an-account-update-an-ip-access-rule.response.200.result.scope.type`; string, optional) — Defines the scope of the rule.
      - one of `"user"`, `"organization"` · example: `"user"`
  - `created_on` (`ip-access-rules-for-an-account-update-an-ip-access-rule.response.200.result.created_on`; string, optional) — The timestamp of when the rule was created.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `modified_on` (`ip-access-rules-for-an-account-update-an-ip-access-rule.response.200.result.modified_on`; string, optional) — The timestamp of when the rule was last modified.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `notes` (`ip-access-rules-for-an-account-update-an-ip-access-rule.response.200.result.notes`; string, optional) — An informative summary of the rule, typically used as a reminder or explanation.
    - example: `"This rule is enabled because of an event that occurred on date X."`
- `success` (`ip-access-rules-for-an-account-update-an-ip-access-rule.response.200.success`; boolean, required) — Defines whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Update an IP Access rule response failure.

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

- `errors` (`ip-access-rules-for-an-account-update-an-ip-access-rule.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`ip-access-rules-for-an-account-update-an-ip-access-rule.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`ip-access-rules-for-an-account-update-an-ip-access-rule.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`ip-access-rules-for-an-account-update-an-ip-access-rule.response.4XX.success`; boolean, required) — Defines whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/firewall/access-rules/methods/edit/index.md
