---
title: "Create DNS Protection rule."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create DNS Protection rule.

Path: API Reference › Magic Transit › Advanced DNS Protection › Configs › DNS › Protection › Rules

`POST /accounts/{account_id}/magic/advanced_dns_protection/configs/dns_protection/rules`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/advanced_dns_protection/configs/dns_protection/rules`

Create a DNS Protection rule for an account.

Accepted token permissions (at least one required): `DDoS Protection Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`createDnsProtectionRule.path.account_id`; string, required) — The ID of the account.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

The new DNS Protection rule to add.

- `burst_sensitivity` (`createDnsProtectionRule.burst_sensitivity`; string, required) — The burst sensitivity. Must be one of 'low', 'medium', 'high'.
- `mode` (`createDnsProtectionRule.mode`; string, required) — The mode for DNS Protection. Must be one of 'enabled', 'disabled', 'monitoring'.
- `name` (`createDnsProtectionRule.name`; string, required) — The name of the DNS Protection rule. Value is relative to the 'scope' setting. For 'global' scope, name should be 'global'. For either the 'region' or 'datacenter' scope, name should be the actual name of the region or datacenter, e.g., 'wnam' or 'lax'.
- `profile_sensitivity` (`createDnsProtectionRule.profile_sensitivity`; string, required) — The profile sensitivity. Recommended setting is 'low'. Must be one of 'low', 'medium', 'high', or 'very_high'.
- `rate_sensitivity` (`createDnsProtectionRule.rate_sensitivity`; string, required) — The rate sensitivity. Must be one of 'low', 'medium', 'high'.
- `scope` (`createDnsProtectionRule.scope`; string, required) — The scope for the DNS Protection rule. Must be one of 'global', 'region', or 'datacenter'.
- `block_any_queries` (`createDnsProtectionRule.block_any_queries`; boolean, optional) — Whether to block DNS ANY queries. Optional. Defaults to true.

## Example request

```json
{
  "block_any_queries": true,
  "burst_sensitivity": "string",
  "mode": "string",
  "name": "string",
  "profile_sensitivity": "string",
  "rate_sensitivity": "string",
  "scope": "string"
}
```

## Code samples

### cf CLI

```cf
cf magic-transit advanced-dns-protection configs dns protection rules create \
    --burst-sensitivity <burst-sensitivity> \
    --protection-mode <protection-mode> \
    --name <name> \
    --profile-sensitivity <profile-sensitivity> \
    --rate-sensitivity <rate-sensitivity> \
    --scope <scope>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/advanced_dns_protection/configs/dns_protection/rules \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"burst_sensitivity":"<burst_sensitivity>","mode":"<mode>","name":"<name>","profile_sensitivity":"<profile_sensitivity>","rate_sensitivity":"<rate_sensitivity>","scope":"<scope>"}'
```

## Responses

### 200

Create DNS Protection rule response.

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

- `errors` (`createDnsProtectionRule.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`createDnsProtectionRule.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`createDnsProtectionRule.response.200.errors.message`; string, required)
  - `documentation_url` (`createDnsProtectionRule.response.200.errors.documentation_url`; string, optional)
  - `source` (`createDnsProtectionRule.response.200.errors.source`; object, optional)
    - `pointer` (`createDnsProtectionRule.response.200.errors.source.pointer`; string, optional)
- `messages` (`createDnsProtectionRule.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`createDnsProtectionRule.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`createDnsProtectionRule.response.200.messages.message`; string, required)
  - `documentation_url` (`createDnsProtectionRule.response.200.messages.documentation_url`; string, optional)
  - `source` (`createDnsProtectionRule.response.200.messages.source`; object, optional)
    - `pointer` (`createDnsProtectionRule.response.200.messages.source.pointer`; string, optional)
- `success` (`createDnsProtectionRule.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`createDnsProtectionRule.response.200.result`; object, optional)
  - `block_any_queries` (`createDnsProtectionRule.response.200.result.block_any_queries`; boolean, required) — Whether to block DNS ANY queries. Defaults to true.
  - `burst_sensitivity` (`createDnsProtectionRule.response.200.result.burst_sensitivity`; string, required) — The burst sensitivity. Must be one of 'low', 'medium', 'high'.
  - `created_on` (`createDnsProtectionRule.response.200.result.created_on`; string, required) — The creation timestamp of the DNS Protection rule.
    - format: `date-time`
  - `id` (`createDnsProtectionRule.response.200.result.id`; string, required) — The unique ID of the DNS Protection rule.
  - `mode` (`createDnsProtectionRule.response.200.result.mode`; string, required) — The mode for DNS Protection. Must be one of 'enabled', 'disabled', 'monitoring'.
  - `modified_on` (`createDnsProtectionRule.response.200.result.modified_on`; string, required) — The last modification timestamp of the DNS Protection rule.
    - format: `date-time`
  - `name` (`createDnsProtectionRule.response.200.result.name`; string, required) — The name of the DNS Protection rule. Value is relative to the 'scope' setting. For 'global' scope, name should be 'global'. For either the 'region' or 'datacenter' scope, name should be the actual name of the region or datacenter, e.g., 'wnam' or 'lax'.
  - `profile_sensitivity` (`createDnsProtectionRule.response.200.result.profile_sensitivity`; string, required) — The profile sensitivity. Recommended setting is 'low'. Must be one of 'low', 'medium', 'high', or 'very_high'.
  - `rate_sensitivity` (`createDnsProtectionRule.response.200.result.rate_sensitivity`; string, required) — The rate sensitivity. Must be one of 'low', 'medium', 'high'.
  - `scope` (`createDnsProtectionRule.response.200.result.scope`; string, required) — The scope for the DNS Protection rule. Must be one of 'global', 'region', or 'datacenter'.

### 4XX

Create DNS Protection rule failure.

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

- `errors` (`createDnsProtectionRule.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`createDnsProtectionRule.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`createDnsProtectionRule.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`createDnsProtectionRule.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/advanced-dns-protection/configs/dns/protection/rules/methods/create/index.md
