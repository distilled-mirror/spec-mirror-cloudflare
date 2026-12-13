---
title: "Create new logo queries from image files"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create new logo queries from image files

> **Deprecated.**

Path: API Reference › Brand Protection › Scan Logo

`POST /accounts/{account_id}/brand-protection/scan-logo`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/brand-protection/scan-logo`

Return new logo queries created from image files.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Intel Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`postAccountsAccountIdBrandProtectionScanLogo.path.account_id`; string, required)
  - minLength: `1`

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/brand-protection/scan-logo \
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

- `code` (`postAccountsAccountIdBrandProtectionScanLogo.response.400.code`; integer, optional) — Error code.
- `errors` (`postAccountsAccountIdBrandProtectionScanLogo.response.400.errors`; map of object, optional) — Errors.
- `message` (`postAccountsAccountIdBrandProtectionScanLogo.response.400.message`; string, optional) — Error message.
- `status` (`postAccountsAccountIdBrandProtectionScanLogo.response.400.status`; string, optional) — Error name.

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

- `code` (`postAccountsAccountIdBrandProtectionScanLogo.response.403.code`; integer, optional) — Error code.
- `errors` (`postAccountsAccountIdBrandProtectionScanLogo.response.403.errors`; map of object, optional) — Errors.
- `message` (`postAccountsAccountIdBrandProtectionScanLogo.response.403.message`; string, optional) — Error message.
- `status` (`postAccountsAccountIdBrandProtectionScanLogo.response.403.status`; string, optional) — Error name.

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

- `code` (`postAccountsAccountIdBrandProtectionScanLogo.response.404.code`; integer, optional) — Error code.
- `errors` (`postAccountsAccountIdBrandProtectionScanLogo.response.404.errors`; map of object, optional) — Errors.
- `message` (`postAccountsAccountIdBrandProtectionScanLogo.response.404.message`; string, optional) — Error message.
- `status` (`postAccountsAccountIdBrandProtectionScanLogo.response.404.status`; string, optional) — Error name.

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

- `code` (`postAccountsAccountIdBrandProtectionScanLogo.response.429.code`; integer, optional) — Error code.
- `errors` (`postAccountsAccountIdBrandProtectionScanLogo.response.429.errors`; map of object, optional) — Errors.
- `message` (`postAccountsAccountIdBrandProtectionScanLogo.response.429.message`; string, optional) — Error message.
- `status` (`postAccountsAccountIdBrandProtectionScanLogo.response.429.status`; string, optional) — Error name.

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

- `code` (`postAccountsAccountIdBrandProtectionScanLogo.response.500.code`; integer, optional) — Error code.
- `errors` (`postAccountsAccountIdBrandProtectionScanLogo.response.500.errors`; map of object, optional) — Errors.
- `message` (`postAccountsAccountIdBrandProtectionScanLogo.response.500.message`; string, optional) — Error message.
- `status` (`postAccountsAccountIdBrandProtectionScanLogo.response.500.status`; string, optional) — Error name.

### 2XX

Successful response.


Source: https://docs.cf-api-docs.workers.dev/api/brand-protection/scan-logo/methods/create/index.md
