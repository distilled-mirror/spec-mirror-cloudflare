---
title: "Delete DNS Protection rule."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete DNS Protection rule.

Path: API Reference › Magic Transit › Advanced DNS Protection › Configs › DNS › Protection › Rules

`DELETE /accounts/{account_id}/magic/advanced_dns_protection/configs/dns_protection/rules/{rule_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/advanced_dns_protection/configs/dns_protection/rules/{rule_id}`

Delete a DNS Protection rule specified by the given UUID.

Accepted token permissions (at least one required): `DDoS Protection Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`deleteDnsProtectionRule.path.account_id`; string, required) — The ID of the account.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `rule_id` (`deleteDnsProtectionRule.path.rule_id`; string, required) — The UUID of the DNS Protection rule to delete.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Code samples

### cf CLI

```cf
cf magic-transit advanced-dns-protection configs dns protection rules delete <rule-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/advanced_dns_protection/configs/dns_protection/rules/$RULE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Delete DNS Protection rule response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true
}
```

- `errors` (`deleteDnsProtectionRule.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`deleteDnsProtectionRule.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`deleteDnsProtectionRule.response.200.errors.message`; string, required)
  - `documentation_url` (`deleteDnsProtectionRule.response.200.errors.documentation_url`; string, optional)
  - `source` (`deleteDnsProtectionRule.response.200.errors.source`; object, optional)
    - `pointer` (`deleteDnsProtectionRule.response.200.errors.source.pointer`; string, optional)
- `messages` (`deleteDnsProtectionRule.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`deleteDnsProtectionRule.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`deleteDnsProtectionRule.response.200.messages.message`; string, required)
  - `documentation_url` (`deleteDnsProtectionRule.response.200.messages.documentation_url`; string, optional)
  - `source` (`deleteDnsProtectionRule.response.200.messages.source`; object, optional)
    - `pointer` (`deleteDnsProtectionRule.response.200.messages.source.pointer`; string, optional)
- `success` (`deleteDnsProtectionRule.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Delete DNS Protection rule failure.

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

- `errors` (`deleteDnsProtectionRule.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`deleteDnsProtectionRule.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`deleteDnsProtectionRule.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`deleteDnsProtectionRule.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/advanced-dns-protection/configs/dns/protection/rules/methods/delete/index.md
