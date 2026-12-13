---
title: "Update verification statuses of submitted URLs to disproven by ID"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update verification statuses of submitted URLs to disproven by ID

> **Deprecated.**

Path: API Reference › Brand Protection › Refute

`PATCH /accounts/{account_id}/brand-protection/refute`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/brand-protection/refute`

Return a success message after updating verification statuses of submitted URLs to disproven by ID.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Intel Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`patchAccountsAccountIdBrandProtectionRefute.path.account_id`; string, required)
  - minLength: `1`

## Code samples

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/brand-protection/refute \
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

- `code` (`patchAccountsAccountIdBrandProtectionRefute.response.400.code`; integer, optional) — Error code.
- `errors` (`patchAccountsAccountIdBrandProtectionRefute.response.400.errors`; map of object, optional) — Errors.
- `message` (`patchAccountsAccountIdBrandProtectionRefute.response.400.message`; string, optional) — Error message.
- `status` (`patchAccountsAccountIdBrandProtectionRefute.response.400.status`; string, optional) — Error name.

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

- `code` (`patchAccountsAccountIdBrandProtectionRefute.response.403.code`; integer, optional) — Error code.
- `errors` (`patchAccountsAccountIdBrandProtectionRefute.response.403.errors`; map of object, optional) — Errors.
- `message` (`patchAccountsAccountIdBrandProtectionRefute.response.403.message`; string, optional) — Error message.
- `status` (`patchAccountsAccountIdBrandProtectionRefute.response.403.status`; string, optional) — Error name.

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

- `code` (`patchAccountsAccountIdBrandProtectionRefute.response.404.code`; integer, optional) — Error code.
- `errors` (`patchAccountsAccountIdBrandProtectionRefute.response.404.errors`; map of object, optional) — Errors.
- `message` (`patchAccountsAccountIdBrandProtectionRefute.response.404.message`; string, optional) — Error message.
- `status` (`patchAccountsAccountIdBrandProtectionRefute.response.404.status`; string, optional) — Error name.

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

- `code` (`patchAccountsAccountIdBrandProtectionRefute.response.429.code`; integer, optional) — Error code.
- `errors` (`patchAccountsAccountIdBrandProtectionRefute.response.429.errors`; map of object, optional) — Errors.
- `message` (`patchAccountsAccountIdBrandProtectionRefute.response.429.message`; string, optional) — Error message.
- `status` (`patchAccountsAccountIdBrandProtectionRefute.response.429.status`; string, optional) — Error name.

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

- `code` (`patchAccountsAccountIdBrandProtectionRefute.response.500.code`; integer, optional) — Error code.
- `errors` (`patchAccountsAccountIdBrandProtectionRefute.response.500.errors`; map of object, optional) — Errors.
- `message` (`patchAccountsAccountIdBrandProtectionRefute.response.500.message`; string, optional) — Error message.
- `status` (`patchAccountsAccountIdBrandProtectionRefute.response.500.status`; string, optional) — Error name.

### 2XX

Successful response.


Source: https://docs.cf-api-docs.workers.dev/api/brand-protection/refute/methods/edit/index.md
