---
title: "Get DNS Protection rule."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get DNS Protection rule.

Path: API Reference › Magic Transit › Advanced DNS Protection › Configs › DNS › Protection › Rules

`GET /accounts/{account_id}/magic/advanced_dns_protection/configs/dns_protection/rules/{rule_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/advanced_dns_protection/configs/dns_protection/rules/{rule_id}`

Get a DNS Protection rule specified by the given UUID.

Accepted token permissions (at least one required): `DDoS Protection Write`, `DDoS Protection Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`getDnsProtectionRule.path.account_id`; string, required) — The ID of the account.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `rule_id` (`getDnsProtectionRule.path.rule_id`; string, required) — The UUID of the DNS Protection rule.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Code samples

### cf CLI

```cf
cf magic-transit advanced-dns-protection configs dns protection rules get <rule-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/advanced_dns_protection/configs/dns_protection/rules/$RULE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Get DNS Protection rule response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "block_any_queries": true,
    "burst_sensitivity": "string",
    "created_on": "2019-08-24T14:15:22Z",
    "id": "string",
    "mode": "string",
    "modified_on": "2019-08-24T14:15:22Z",
    "name": "string",
    "profile_sensitivity": "string",
    "rate_sensitivity": "string",
    "scope": "string"
  }
}
```

- `errors` (`getDnsProtectionRule.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`getDnsProtectionRule.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`getDnsProtectionRule.response.200.errors.message`; string, required)
  - `documentation_url` (`getDnsProtectionRule.response.200.errors.documentation_url`; string, optional)
  - `source` (`getDnsProtectionRule.response.200.errors.source`; object, optional)
    - `pointer` (`getDnsProtectionRule.response.200.errors.source.pointer`; string, optional)
- `messages` (`getDnsProtectionRule.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`getDnsProtectionRule.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`getDnsProtectionRule.response.200.messages.message`; string, required)
  - `documentation_url` (`getDnsProtectionRule.response.200.messages.documentation_url`; string, optional)
  - `source` (`getDnsProtectionRule.response.200.messages.source`; object, optional)
    - `pointer` (`getDnsProtectionRule.response.200.messages.source.pointer`; string, optional)
- `success` (`getDnsProtectionRule.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`getDnsProtectionRule.response.200.result`; object, optional)
  - `block_any_queries` (`getDnsProtectionRule.response.200.result.block_any_queries`; boolean, required) — Whether to block DNS ANY queries. Defaults to true.
  - `burst_sensitivity` (`getDnsProtectionRule.response.200.result.burst_sensitivity`; string, required) — The burst sensitivity. Must be one of 'low', 'medium', 'high'.
  - `created_on` (`getDnsProtectionRule.response.200.result.created_on`; string, required) — The creation timestamp of the DNS Protection rule.
    - format: `date-time`
  - `id` (`getDnsProtectionRule.response.200.result.id`; string, required) — The unique ID of the DNS Protection rule.
  - `mode` (`getDnsProtectionRule.response.200.result.mode`; string, required) — The mode for DNS Protection. Must be one of 'enabled', 'disabled', 'monitoring'.
  - `modified_on` (`getDnsProtectionRule.response.200.result.modified_on`; string, required) — The last modification timestamp of the DNS Protection rule.
    - format: `date-time`
  - `name` (`getDnsProtectionRule.response.200.result.name`; string, required) — The name of the DNS Protection rule. Value is relative to the 'scope' setting. For 'global' scope, name should be 'global'. For either the 'region' or 'datacenter' scope, name should be the actual name of the region or datacenter, e.g., 'wnam' or 'lax'.
  - `profile_sensitivity` (`getDnsProtectionRule.response.200.result.profile_sensitivity`; string, required) — The profile sensitivity. Recommended setting is 'low'. Must be one of 'low', 'medium', 'high', or 'very_high'.
  - `rate_sensitivity` (`getDnsProtectionRule.response.200.result.rate_sensitivity`; string, required) — The rate sensitivity. Must be one of 'low', 'medium', 'high'.
  - `scope` (`getDnsProtectionRule.response.200.result.scope`; string, required) — The scope for the DNS Protection rule. Must be one of 'global', 'region', or 'datacenter'.

### 4XX

Get DNS Protection rule failure.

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

- `errors` (`getDnsProtectionRule.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`getDnsProtectionRule.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`getDnsProtectionRule.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`getDnsProtectionRule.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/advanced-dns-protection/configs/dns/protection/rules/methods/get/index.md
