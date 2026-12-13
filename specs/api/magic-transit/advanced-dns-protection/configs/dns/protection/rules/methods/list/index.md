---
title: "List all DNS Protection rules."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List all DNS Protection rules.

Path: API Reference › Magic Transit › Advanced DNS Protection › Configs › DNS › Protection › Rules

`GET /accounts/{account_id}/magic/advanced_dns_protection/configs/dns_protection/rules`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/advanced_dns_protection/configs/dns_protection/rules`

List all DNS Protection rules for an account.

Accepted token permissions (at least one required): `DDoS Protection Write`, `DDoS Protection Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`listDnsProtectionRulesForAccount.path.account_id`; string, required) — The ID of the account.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `page` (`listDnsProtectionRulesForAccount.query.page`; integer, optional) — The page number for pagination. Defaults to 1.
  - format: `int64`
- `per_page` (`listDnsProtectionRulesForAccount.query.per_page`; integer, optional) — The number of items per page. Must be between 10 and 1000. Defaults to 25.
  - format: `int64`
- `order` (`listDnsProtectionRulesForAccount.query.order`; string, optional) — The field to order by. Defaults to 'prefix'.
- `direction` (`listDnsProtectionRulesForAccount.query.direction`; string, optional) — The direction of ordering (ASC or DESC). Defaults to 'ASC'.

## Code samples

### cf CLI

```cf
cf magic-transit advanced-dns-protection configs dns protection rules list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/advanced_dns_protection/configs/dns_protection/rules \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List all DNS Protection rules response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000,
    "total_pages": 100
  },
  "result": [
    {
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
  ]
}
```

- `errors` (`listDnsProtectionRulesForAccount.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`listDnsProtectionRulesForAccount.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`listDnsProtectionRulesForAccount.response.200.errors.message`; string, required)
  - `documentation_url` (`listDnsProtectionRulesForAccount.response.200.errors.documentation_url`; string, optional)
  - `source` (`listDnsProtectionRulesForAccount.response.200.errors.source`; object, optional)
    - `pointer` (`listDnsProtectionRulesForAccount.response.200.errors.source.pointer`; string, optional)
- `messages` (`listDnsProtectionRulesForAccount.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`listDnsProtectionRulesForAccount.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`listDnsProtectionRulesForAccount.response.200.messages.message`; string, required)
  - `documentation_url` (`listDnsProtectionRulesForAccount.response.200.messages.documentation_url`; string, optional)
  - `source` (`listDnsProtectionRulesForAccount.response.200.messages.source`; object, optional)
    - `pointer` (`listDnsProtectionRulesForAccount.response.200.messages.source.pointer`; string, optional)
- `success` (`listDnsProtectionRulesForAccount.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`listDnsProtectionRulesForAccount.response.200.result_info`; object, optional)
  - `count` (`listDnsProtectionRulesForAccount.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`listDnsProtectionRulesForAccount.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`listDnsProtectionRulesForAccount.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`listDnsProtectionRulesForAccount.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`listDnsProtectionRulesForAccount.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`listDnsProtectionRulesForAccount.response.200.result`; array of object, optional)
  - `block_any_queries` (`listDnsProtectionRulesForAccount.response.200.result.block_any_queries`; boolean, required) — Whether to block DNS ANY queries. Defaults to true.
  - `burst_sensitivity` (`listDnsProtectionRulesForAccount.response.200.result.burst_sensitivity`; string, required) — The burst sensitivity. Must be one of 'low', 'medium', 'high'.
  - `created_on` (`listDnsProtectionRulesForAccount.response.200.result.created_on`; string, required) — The creation timestamp of the DNS Protection rule.
    - format: `date-time`
  - `id` (`listDnsProtectionRulesForAccount.response.200.result.id`; string, required) — The unique ID of the DNS Protection rule.
  - `mode` (`listDnsProtectionRulesForAccount.response.200.result.mode`; string, required) — The mode for DNS Protection. Must be one of 'enabled', 'disabled', 'monitoring'.
  - `modified_on` (`listDnsProtectionRulesForAccount.response.200.result.modified_on`; string, required) — The last modification timestamp of the DNS Protection rule.
    - format: `date-time`
  - `name` (`listDnsProtectionRulesForAccount.response.200.result.name`; string, required) — The name of the DNS Protection rule. Value is relative to the 'scope' setting. For 'global' scope, name should be 'global'. For either the 'region' or 'datacenter' scope, name should be the actual name of the region or datacenter, e.g., 'wnam' or 'lax'.
  - `profile_sensitivity` (`listDnsProtectionRulesForAccount.response.200.result.profile_sensitivity`; string, required) — The profile sensitivity. Recommended setting is 'low'. Must be one of 'low', 'medium', 'high', or 'very_high'.
  - `rate_sensitivity` (`listDnsProtectionRulesForAccount.response.200.result.rate_sensitivity`; string, required) — The rate sensitivity. Must be one of 'low', 'medium', 'high'.
  - `scope` (`listDnsProtectionRulesForAccount.response.200.result.scope`; string, required) — The scope for the DNS Protection rule. Must be one of 'global', 'region', or 'datacenter'.

### 4XX

List all DNS Protection rules failure.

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

- `errors` (`listDnsProtectionRulesForAccount.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`listDnsProtectionRulesForAccount.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`listDnsProtectionRulesForAccount.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`listDnsProtectionRulesForAccount.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/advanced-dns-protection/configs/dns/protection/rules/methods/list/index.md
