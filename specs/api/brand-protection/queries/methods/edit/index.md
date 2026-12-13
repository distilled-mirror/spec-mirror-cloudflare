---
title: "Update saved string queries by ID"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update saved string queries by ID

> **Deprecated.**

Path: API Reference › Brand Protection › Queries

`PATCH /accounts/{account_id}/brand-protection/queries`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/brand-protection/queries`

Update a saved query's tag, scan setting, or string_matches (pattern). When string_matches is provided, the query parameters and hash are updated. At least one of tag, scan, or string_matches is required.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Intel Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`patchAccountsAccountIdBrandProtectionQueries.path.account_id`; string, required)
  - minLength: `1`

## Request body

_Required._

- `id` (`patchAccountsAccountIdBrandProtectionQueries.id`; integer, optional) — The query ID to update (required when updating tag or scan).
- `scan` (`patchAccountsAccountIdBrandProtectionQueries.scan`; boolean, optional) — Whether to scan matches.
- `string_matches` (`patchAccountsAccountIdBrandProtectionQueries.string_matches`; array of object, optional) — Updated pattern match constraints. When provided, replaces the existing string_matches.
  - `pattern` (`patchAccountsAccountIdBrandProtectionQueries.string_matches.pattern`; string, required) — The pattern to match against.
  - `max_edit_distance` (`patchAccountsAccountIdBrandProtectionQueries.string_matches.max_edit_distance`; number, optional) — Maximum Levenshtein edit distance for fuzzy matching.
- `tag` (`patchAccountsAccountIdBrandProtectionQueries.tag`; string, optional) — Query tag. Required as identifier when updating string_matches.

## Example request

```json
{
  "id": 0,
  "scan": true,
  "string_matches": [
    {
      "max_edit_distance": 0,
      "pattern": "string"
    }
  ],
  "tag": "string"
}
```

## Code samples

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/brand-protection/queries \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

## Responses

### 400

Bad request.

#### Example

```json
{
  "code": 0,
  "errors": {
    "property1": {},
    "property2": {}
  },
  "message": "string",
  "status": "string"
}
```

- `code` (`patchAccountsAccountIdBrandProtectionQueries.response.400.code`; integer, optional) — Error code.
- `errors` (`patchAccountsAccountIdBrandProtectionQueries.response.400.errors`; map of object, optional) — Errors.
- `message` (`patchAccountsAccountIdBrandProtectionQueries.response.400.message`; string, optional) — Error message.
- `status` (`patchAccountsAccountIdBrandProtectionQueries.response.400.status`; string, optional) — Error name.

### 403

Forbidden.

#### Example

```json
{
  "code": 0,
  "errors": {
    "property1": {},
    "property2": {}
  },
  "message": "string",
  "status": "string"
}
```

- `code` (`patchAccountsAccountIdBrandProtectionQueries.response.403.code`; integer, optional) — Error code.
- `errors` (`patchAccountsAccountIdBrandProtectionQueries.response.403.errors`; map of object, optional) — Errors.
- `message` (`patchAccountsAccountIdBrandProtectionQueries.response.403.message`; string, optional) — Error message.
- `status` (`patchAccountsAccountIdBrandProtectionQueries.response.403.status`; string, optional) — Error name.

### 404

Resource not found.

#### Example

```json
{
  "code": 0,
  "errors": {
    "property1": {},
    "property2": {}
  },
  "message": "string",
  "status": "string"
}
```

- `code` (`patchAccountsAccountIdBrandProtectionQueries.response.404.code`; integer, optional) — Error code.
- `errors` (`patchAccountsAccountIdBrandProtectionQueries.response.404.errors`; map of object, optional) — Errors.
- `message` (`patchAccountsAccountIdBrandProtectionQueries.response.404.message`; string, optional) — Error message.
- `status` (`patchAccountsAccountIdBrandProtectionQueries.response.404.status`; string, optional) — Error name.

### 429

Rate limit exceeded.

#### Example

```json
{
  "code": 0,
  "errors": {
    "property1": {},
    "property2": {}
  },
  "message": "string",
  "status": "string"
}
```

- `code` (`patchAccountsAccountIdBrandProtectionQueries.response.429.code`; integer, optional) — Error code.
- `errors` (`patchAccountsAccountIdBrandProtectionQueries.response.429.errors`; map of object, optional) — Errors.
- `message` (`patchAccountsAccountIdBrandProtectionQueries.response.429.message`; string, optional) — Error message.
- `status` (`patchAccountsAccountIdBrandProtectionQueries.response.429.status`; string, optional) — Error name.

### 500

Default error response.

#### Example

```json
{
  "code": 0,
  "errors": {
    "property1": {},
    "property2": {}
  },
  "message": "string",
  "status": "string"
}
```

- `code` (`patchAccountsAccountIdBrandProtectionQueries.response.500.code`; integer, optional) — Error code.
- `errors` (`patchAccountsAccountIdBrandProtectionQueries.response.500.errors`; map of object, optional) — Errors.
- `message` (`patchAccountsAccountIdBrandProtectionQueries.response.500.message`; string, optional) — Error message.
- `status` (`patchAccountsAccountIdBrandProtectionQueries.response.500.status`; string, optional) — Error name.

### 2XX

Successful response.


Source: https://docs.cf-api-docs.workers.dev/api/brand-protection/queries/methods/edit/index.md
