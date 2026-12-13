---
title: "Create an IP Access rule"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create an IP Access rule

Path: API Reference › User › Firewall › Access Rules

`POST /user/firewall/access_rules/rules`

URL: `https://api.cloudflare.com/client/v4/user/firewall/access_rules/rules`

Creates a new IP Access rule for all zones owned by the current user.

Note: To create an IP Access rule that applies to a specific zone, refer to the [IP Access rules for a zone](#ip-access-rules-for-a-zone) endpoints.

Accepted token permissions (at least one required): `Account Firewall Access Rules Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Request body

_Required._

- `configuration` (`ip-access-rules-for-a-user-create-an-ip-access-rule.configuration`; firewall\_configuration, required) — The rule configuration.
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
- `mode` (`ip-access-rules-for-a-user-create-an-ip-access-rule.mode`; string, required) — The action to apply to a matched request.
  - one of `"block"`, `"challenge"`, `"whitelist"`, `"js_challenge"`, `"managed_challenge"` · example: `"challenge"`
- `notes` (`ip-access-rules-for-a-user-create-an-ip-access-rule.notes`; any of, optional)
  - default: `""`
  - any of the following: `firewall_notes`

## Example request

```json
{
  "configuration": {
    "target": "ip",
    "value": "198.51.100.4"
  },
  "mode": "challenge",
  "notes": ""
}
```

## Code samples

### cf CLI

```cf
cf user firewall access-rules create \
    --access-rule-mode <access-rule-mode>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/user/firewall/access_rules/rules \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"configuration":{},"mode":"challenge"}'
```

## Responses

### 200

Create an IP Access rule response.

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
    "notes": "This rule is enabled because of an event that occurred on date X."
  },
  "success": true
}
```

- `errors` (`ip-access-rules-for-a-user-create-an-ip-access-rule.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`ip-access-rules-for-a-user-create-an-ip-access-rule.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`ip-access-rules-for-a-user-create-an-ip-access-rule.response.200.errors.message`; string, required)
- `messages` (`ip-access-rules-for-a-user-create-an-ip-access-rule.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`ip-access-rules-for-a-user-create-an-ip-access-rule.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ip-access-rules-for-a-user-create-an-ip-access-rule.response.200.messages.message`; string, required)
- `result` (`ip-access-rules-for-a-user-create-an-ip-access-rule.response.200.result`; object, required)
  - `allowed_modes` (`ip-access-rules-for-a-user-create-an-ip-access-rule.response.200.result.allowed_modes`; array of string, required) — The available actions that a rule can apply to a matched request.
    - one of `"block"`, `"challenge"`, `"whitelist"`, `"js_challenge"`, `"managed_challenge"` · example: `["whitelist","block","challenge","js_challenge","managed_challenge"]`
  - `configuration` (`ip-access-rules-for-a-user-create-an-ip-access-rule.response.200.result.configuration`; firewall\_configuration, required) — The rule configuration.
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
  - `id` (`ip-access-rules-for-a-user-create-an-ip-access-rule.response.200.result.id`; string, required) — The unique identifier of the IP Access rule.
    - maxLength: `32` · example: `"92f17202ed8bd63d69a66b86a49a8f6b"`
  - `mode` (`ip-access-rules-for-a-user-create-an-ip-access-rule.response.200.result.mode`; string, required) — The action to apply to a matched request.
    - one of `"block"`, `"challenge"`, `"whitelist"`, `"js_challenge"`, `"managed_challenge"` · example: `"challenge"`
  - `created_on` (`ip-access-rules-for-a-user-create-an-ip-access-rule.response.200.result.created_on`; string, optional) — The timestamp of when the rule was created.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `modified_on` (`ip-access-rules-for-a-user-create-an-ip-access-rule.response.200.result.modified_on`; string, optional) — The timestamp of when the rule was last modified.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `notes` (`ip-access-rules-for-a-user-create-an-ip-access-rule.response.200.result.notes`; string, optional) — An informative summary of the rule, typically used as a reminder or explanation.
    - example: `"This rule is enabled because of an event that occurred on date X."`
- `success` (`ip-access-rules-for-a-user-create-an-ip-access-rule.response.200.success`; boolean, required) — Defines whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Create an IP Access rule response failure.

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

- `errors` (`ip-access-rules-for-a-user-create-an-ip-access-rule.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`ip-access-rules-for-a-user-create-an-ip-access-rule.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`ip-access-rules-for-a-user-create-an-ip-access-rule.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`ip-access-rules-for-a-user-create-an-ip-access-rule.response.4XX.success`; boolean, required) — Defines whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/user/firewall/access-rules/methods/create/index.md
