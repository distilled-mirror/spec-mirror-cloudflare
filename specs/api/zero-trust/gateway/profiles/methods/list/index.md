---
title: "List Zero Trust Gateway profiles"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Zero Trust Gateway profiles

Path: API Reference › Zero Trust › Gateway › Profiles

`GET /accounts/{account_id}/gateway/profiles`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/gateway/profiles`

List the Zero Trust Gateway profiles the caller can read in an account.
Returns all matching profiles in a single response.

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`zero-trust-gateway-profiles-list-profiles.path.account_id`; string, required) — Specify the Cloudflare account identifier.
  - example: `"699d98642c564d2e855e9661899b7252"`

## Query parameters

- `filter` (`zero-trust-gateway-profiles-list-profiles.query.filter`; array\<any of\>, optional) — Filter the returned profiles by one or more `field:value` pairs. Repeat the parameter to apply multiple filters; they are combined with logical AND (a profile must satisfy every filter to be returned). Supported fields and their matching behaviour: * `name` — case-insensitive substring match on the profile name. * `id` — substring match on the profile ID (UUID), with or without dashes. * `section` — exact match on the profile section. The value must be one of `traffic`, `identity`, or `device_posture`; any other value returns `400`. * `expression` — case-insensitive substring match on the profile expression. Each entry must match one of the per-field patterns below: the field must be one of `name`, `id`, `section`, or `expression`; all accept a free-form value (`section` values are validated server-side against the known sections). Limits: each filter value may be at most **1024 bytes**, and at most **32** filter clauses may be supplied per request. Exceeding either limit returns `400`.
  - example: `["name:prod","section:traffic"]`
  - any of the following: `string`, `string`, `string`, `string`
- `search` (`zero-trust-gateway-profiles-list-profiles.query.search`; string, optional) — Case-insensitive substring match on the profile name or description. When combined with `filter`, both must match (logical AND). The search value may be at most **1024 bytes**; exceeding this limit returns `400`.
- `order_by` (`zero-trust-gateway-profiles-list-profiles.query.order_by`; string, optional) — Field to sort the returned profiles by. When omitted, results are ordered by `name` in ascending order. Supported values: * `name` — sort alphabetically by profile name. * `created_at` — sort by creation time; defaults to descending unless `direction` is set. * `updated_at` — sort by last-modified time; defaults to descending unless `direction` is set.
  - one of `"name"`, `"created_at"`, `"updated_at"`
- `direction` (`zero-trust-gateway-profiles-list-profiles.query.direction`; string, optional) — Sort direction. Applies to the field named in `order_by`; when `order_by` is omitted it applies to the default `name` ordering. When `direction` is omitted the default is field-specific: `created_at` and `updated_at` default to descending (newest first); `name` defaults to ascending. * `asc` — ascending. * `desc` — descending.
  - one of `"asc"`, `"desc"`

## Code samples

### cf CLI

```cf
cf zero-trust gateway profiles list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/profiles \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Returns a list of profiles response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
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
  ]
}
```

- `errors` (`zero-trust-gateway-profiles-list-profiles.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-profiles-list-profiles.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-profiles-list-profiles.response.200.errors.message`; string, required)
- `messages` (`zero-trust-gateway-profiles-list-profiles.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-profiles-list-profiles.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-profiles-list-profiles.response.200.messages.message`; string, required)
- `success` (`zero-trust-gateway-profiles-list-profiles.response.200.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`zero-trust-gateway-profiles-list-profiles.response.200.result`; array of object, optional)
  - `compatible_filters` (`zero-trust-gateway-profiles-list-profiles.response.200.result.compatible_filters`; array of string, required) — The filters the profile is compatible with, derived from the expression.
    - one of `"http"`, `"dns"`, `"dns_resolver"`, `"l4"`, `"egress"`
  - `created_at` (`zero-trust-gateway-profiles-list-profiles.response.200.result.created_at`; string, required) — The date and time the profile was created.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `description` (`zero-trust-gateway-profiles-list-profiles.response.200.result.description`; string, required) — A description of the profile. Defaults to an empty string when omitted on create or update.
    - default: `""` · example: `"Matches corporate HTTP traffic."`
  - `expression` (`zero-trust-gateway-profiles-list-profiles.response.200.result.expression`; string, required) — A wirefilter expression of 1 to 4096 UTF-8 bytes. Multibyte characters consume more than one byte; the API enforces this byte limit. All selectors must belong to a single section (traffic, identity, or device posture), and the expression must be compatible with at least one Gateway filter. Profiles cannot reference other profiles using expand().
    - maxLength: `4096` · minLength: `1` · example: `"http.request.host == \"example.com\""`
  - `id` (`zero-trust-gateway-profiles-list-profiles.response.200.result.id`; string, required) — The server-generated identifier of the profile.
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `name` (`zero-trust-gateway-profiles-list-profiles.response.200.result.name`; string, required) — Profile name, unique within the account ignoring case. Must be between 1 and 200 UTF-8 bytes. Multibyte characters consume more than one byte; the API enforces this byte limit.
    - maxLength: `200` · minLength: `1` · example: `"Corporate HTTP profile"`
  - `section` (`zero-trust-gateway-profiles-list-profiles.response.200.result.section`; string, required) — The section the profile's expression selects, derived from the expression.
    - one of `"traffic"`, `"identity"`, `"device_posture"` · example: `"traffic"`
  - `updated_at` (`zero-trust-gateway-profiles-list-profiles.response.200.result.updated_at`; string, required) — The date and time the profile was last updated.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `referencing_count` (`zero-trust-gateway-profiles-list-profiles.response.200.result.referencing_count`; object, optional) — A count of all rules that reference the profile, including rules the caller cannot read. Omitted when no rules reference the profile, and on create.
    - `rules` (`zero-trust-gateway-profiles-list-profiles.response.200.result.referencing_count.rules`; integer, required) — The number of Secure Web Gateway rules that reference the profile.
      - minimum: `0` · example: `2`

### 4XX

List Zero Trust Gateway profiles response failure.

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

- `errors` (`zero-trust-gateway-profiles-list-profiles.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-gateway-profiles-list-profiles.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-profiles-list-profiles.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-profiles-list-profiles.response.4XX.messages.message`; string, required)
- `result` (`zero-trust-gateway-profiles-list-profiles.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-gateway-profiles-list-profiles.response.4XX.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/gateway/profiles/methods/list/index.md
