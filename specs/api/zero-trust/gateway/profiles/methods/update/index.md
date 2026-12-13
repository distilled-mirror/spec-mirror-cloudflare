---
title: "Update a Zero Trust Gateway profile"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a Zero Trust Gateway profile

Path: API Reference › Zero Trust › Gateway › Profiles

`PUT /accounts/{account_id}/gateway/profiles/{profile_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/gateway/profiles/{profile_id}`

Replace a profile's name, description, and expression. Supply both name
and expression; omitting description clears it. Names must remain unique
within the account, ignoring case.

Expression changes apply to all rules referencing the profile. The API
rejects changes that make any referencing rule invalid, and rejects
changes to the derived section while rules reference the profile.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `profile_id` (`zero-trust-gateway-profiles-update-profile.path.profile_id`; string, required) — Identify the resource with a UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `account_id` (`zero-trust-gateway-profiles-update-profile.path.account_id`; string, required) — Specify the Cloudflare account identifier.
  - example: `"699d98642c564d2e855e9661899b7252"`

## Request body

_Required._

- `expression` (`zero-trust-gateway-profiles-update-profile.expression`; string, required) — A wirefilter expression of 1 to 4096 UTF-8 bytes. Multibyte characters consume more than one byte; the API enforces this byte limit. All selectors must belong to a single section (traffic, identity, or device posture), and the expression must be compatible with at least one Gateway filter. Profiles cannot reference other profiles using expand().
  - maxLength: `4096` · minLength: `1` · example: `"http.request.host == \"example.com\""`
- `name` (`zero-trust-gateway-profiles-update-profile.name`; string, required) — Profile name, unique within the account ignoring case. Must be between 1 and 200 UTF-8 bytes. Multibyte characters consume more than one byte; the API enforces this byte limit.
  - maxLength: `200` · minLength: `1` · example: `"Corporate HTTP profile"`
- `description` (`zero-trust-gateway-profiles-update-profile.description`; string, optional) — A description of the profile. Defaults to an empty string when omitted on create or update.
  - default: `""` · example: `"Matches corporate HTTP traffic."`

## Example request

```json
{
  "description": "Matches corporate HTTP traffic.",
  "expression": "http.request.host == \"example.com\"",
  "name": "Corporate HTTP profile"
}
```

## Code samples

### cf CLI

```cf
cf zero-trust gateway profiles update <profile-id> \
    --expression <expression> \
    --name <name>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/profiles/$PROFILE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"expression":"http.request.host == \"example.com\"","name":"Corporate HTTP profile"}'
```

## Responses

### 200

Returns an updated profile response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "compatible_filters": [
      "http"
    ],
    "created_at": "2014-01-01T05:20:00.12345Z",
    "description": "Matches corporate HTTP traffic.",
    "expression": "http.request.host == \"example.com\"",
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    "name": "Corporate HTTP profile",
    "referencing_count": {
      "rules": 2
    },
    "section": "traffic",
    "updated_at": "2014-01-01T05:20:00.12345Z"
  }
}
```

- `errors` (`zero-trust-gateway-profiles-update-profile.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-profiles-update-profile.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-profiles-update-profile.response.200.errors.message`; string, required)
- `messages` (`zero-trust-gateway-profiles-update-profile.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-profiles-update-profile.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-profiles-update-profile.response.200.messages.message`; string, required)
- `success` (`zero-trust-gateway-profiles-update-profile.response.200.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`zero-trust-gateway-profiles-update-profile.response.200.result`; object, optional)
  - `compatible_filters` (`zero-trust-gateway-profiles-update-profile.response.200.result.compatible_filters`; array of string, required) — The filters the profile is compatible with, derived from the expression.
    - one of `"http"`, `"dns"`, `"dns_resolver"`, `"l4"`, `"egress"`
  - `created_at` (`zero-trust-gateway-profiles-update-profile.response.200.result.created_at`; string, required) — The date and time the profile was created.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `description` (`zero-trust-gateway-profiles-update-profile.response.200.result.description`; string, required) — A description of the profile. Defaults to an empty string when omitted on create or update.
    - default: `""` · example: `"Matches corporate HTTP traffic."`
  - `expression` (`zero-trust-gateway-profiles-update-profile.response.200.result.expression`; string, required) — A wirefilter expression of 1 to 4096 UTF-8 bytes. Multibyte characters consume more than one byte; the API enforces this byte limit. All selectors must belong to a single section (traffic, identity, or device posture), and the expression must be compatible with at least one Gateway filter. Profiles cannot reference other profiles using expand().
    - maxLength: `4096` · minLength: `1` · example: `"http.request.host == \"example.com\""`
  - `id` (`zero-trust-gateway-profiles-update-profile.response.200.result.id`; string, required) — The server-generated identifier of the profile.
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `name` (`zero-trust-gateway-profiles-update-profile.response.200.result.name`; string, required) — Profile name, unique within the account ignoring case. Must be between 1 and 200 UTF-8 bytes. Multibyte characters consume more than one byte; the API enforces this byte limit.
    - maxLength: `200` · minLength: `1` · example: `"Corporate HTTP profile"`
  - `section` (`zero-trust-gateway-profiles-update-profile.response.200.result.section`; string, required) — The section the profile's expression selects, derived from the expression.
    - one of `"traffic"`, `"identity"`, `"device_posture"` · example: `"traffic"`
  - `updated_at` (`zero-trust-gateway-profiles-update-profile.response.200.result.updated_at`; string, required) — The date and time the profile was last updated.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `referencing_count` (`zero-trust-gateway-profiles-update-profile.response.200.result.referencing_count`; object, optional) — A count of all rules that reference the profile, including rules the caller cannot read. Omitted when no rules reference the profile, and on create.
    - `rules` (`zero-trust-gateway-profiles-update-profile.response.200.result.referencing_count.rules`; integer, required) — The number of Secure Web Gateway rules that reference the profile.
      - minimum: `0` · example: `2`

### 4XX

Update a Zero Trust Gateway profile response failure.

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

- `errors` (`zero-trust-gateway-profiles-update-profile.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-gateway-profiles-update-profile.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-profiles-update-profile.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-profiles-update-profile.response.4XX.messages.message`; string, required)
- `result` (`zero-trust-gateway-profiles-update-profile.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-gateway-profiles-update-profile.response.4XX.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/gateway/profiles/methods/update/index.md
