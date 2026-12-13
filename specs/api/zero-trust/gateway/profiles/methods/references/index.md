---
title: "List Zero Trust Gateway profile references"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Zero Trust Gateway profile references

Path: API Reference › Zero Trust › Gateway › Profiles

`GET /accounts/{account_id}/gateway/profiles/{profile_id}/references`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/gateway/profiles/{profile_id}/references`

List the rules that reference a profile and that the caller can read.
The total count includes all referencing rules, including rules the
caller cannot read, so it may exceed the returned array's length.

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `profile_id` (`zero-trust-gateway-profiles-profile-references.path.profile_id`; string, required) — Identify the resource with a UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `account_id` (`zero-trust-gateway-profiles-profile-references.path.account_id`; string, required) — Specify the Cloudflare account identifier.
  - example: `"699d98642c564d2e855e9661899b7252"`

## Code samples

### cf CLI

```cf
cf zero-trust gateway profiles references <profile-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/profiles/$PROFILE_ID/references \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Returns a profile references response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "referencing_rules": [
      {
        "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
        "name": "Block example.com"
      }
    ],
    "total_referencing_count": 2
  }
}
```

- `errors` (`zero-trust-gateway-profiles-profile-references.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-profiles-profile-references.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-profiles-profile-references.response.200.errors.message`; string, required)
- `messages` (`zero-trust-gateway-profiles-profile-references.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-profiles-profile-references.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-profiles-profile-references.response.200.messages.message`; string, required)
- `success` (`zero-trust-gateway-profiles-profile-references.response.200.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`zero-trust-gateway-profiles-profile-references.response.200.result`; object, optional)
  - `referencing_rules` (`zero-trust-gateway-profiles-profile-references.response.200.result.referencing_rules`; array of object, required) — The rules that reference the profile and that the caller can read. Rules the caller cannot read are omitted.
    - `id` (`zero-trust-gateway-profiles-profile-references.response.200.result.referencing_rules.id`; string, required) — Identify the resource with a UUID.
      - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `name` (`zero-trust-gateway-profiles-profile-references.response.200.result.referencing_rules.name`; string, required) — The name of the referencing rule.
      - example: `"Block example.com"`
  - `total_referencing_count` (`zero-trust-gateway-profiles-profile-references.response.200.result.total_referencing_count`; integer, required) — The total number of rules that reference the profile, including rules the caller cannot read.
    - minimum: `0` · example: `2`

### 4XX

List Zero Trust Gateway profile references response failure.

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

- `errors` (`zero-trust-gateway-profiles-profile-references.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-gateway-profiles-profile-references.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-profiles-profile-references.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-profiles-profile-references.response.4XX.messages.message`; string, required)
- `result` (`zero-trust-gateway-profiles-profile-references.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-gateway-profiles-profile-references.response.4XX.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/gateway/profiles/methods/references/index.md
