---
title: "Create new string queries"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create new string queries

> **Deprecated.**

Path: API Reference › Brand Protection › Search

`POST /accounts/{account_id}/brand-protection/search`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/brand-protection/search`

Return new string queries.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Intel Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`postAccountsAccountIdBrandProtectionSearch.path.account_id`; string, required)
  - minLength: `1`

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/brand-protection/search \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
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

- `code` (`postAccountsAccountIdBrandProtectionSearch.response.400.code`; integer, optional) — Error code.
- `errors` (`postAccountsAccountIdBrandProtectionSearch.response.400.errors`; map of object, optional) — Errors.
- `message` (`postAccountsAccountIdBrandProtectionSearch.response.400.message`; string, optional) — Error message.
- `status` (`postAccountsAccountIdBrandProtectionSearch.response.400.status`; string, optional) — Error name.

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

- `code` (`postAccountsAccountIdBrandProtectionSearch.response.403.code`; integer, optional) — Error code.
- `errors` (`postAccountsAccountIdBrandProtectionSearch.response.403.errors`; map of object, optional) — Errors.
- `message` (`postAccountsAccountIdBrandProtectionSearch.response.403.message`; string, optional) — Error message.
- `status` (`postAccountsAccountIdBrandProtectionSearch.response.403.status`; string, optional) — Error name.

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

- `code` (`postAccountsAccountIdBrandProtectionSearch.response.404.code`; integer, optional) — Error code.
- `errors` (`postAccountsAccountIdBrandProtectionSearch.response.404.errors`; map of object, optional) — Errors.
- `message` (`postAccountsAccountIdBrandProtectionSearch.response.404.message`; string, optional) — Error message.
- `status` (`postAccountsAccountIdBrandProtectionSearch.response.404.status`; string, optional) — Error name.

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

- `code` (`postAccountsAccountIdBrandProtectionSearch.response.429.code`; integer, optional) — Error code.
- `errors` (`postAccountsAccountIdBrandProtectionSearch.response.429.errors`; map of object, optional) — Errors.
- `message` (`postAccountsAccountIdBrandProtectionSearch.response.429.message`; string, optional) — Error message.
- `status` (`postAccountsAccountIdBrandProtectionSearch.response.429.status`; string, optional) — Error name.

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

- `code` (`postAccountsAccountIdBrandProtectionSearch.response.500.code`; integer, optional) — Error code.
- `errors` (`postAccountsAccountIdBrandProtectionSearch.response.500.errors`; map of object, optional) — Errors.
- `message` (`postAccountsAccountIdBrandProtectionSearch.response.500.message`; string, optional) — Error message.
- `status` (`postAccountsAccountIdBrandProtectionSearch.response.500.status`; string, optional) — Error name.

### 2XX

Successful response.


Source: https://docs.cf-api-docs.workers.dev/api/brand-protection/search/methods/create/index.md
