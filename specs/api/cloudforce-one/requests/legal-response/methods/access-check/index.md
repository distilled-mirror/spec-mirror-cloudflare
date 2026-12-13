---
title: "Check if current user is allowlisted for Legal Response"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Check if current user is allowlisted for Legal Response

Path: API Reference › Cloudforce One › Requests › Legal Response

`GET /accounts/{account_id}/cloudforce-one/v2/requests/legal-response/access-check`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/requests/legal-response/access-check`

Returns whether the JWT-authenticated user's email is on the legal-response allowlist. This endpoint is purely informational for UI gating; actual access enforcement is performed by `legalResponseMiddleware` on real legal-response endpoints. Read-only — no Durable Object writes are performed.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_LegalResponseAccessCheck.path.account_id`; string, required) — Account ID (used for JWT validation only)

## Code samples

### cf CLI

```cf
cf cloudforce-one requests legal-response access-check
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/requests/legal-response/access-check \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Access decision for the JWT user

#### Example

```json
{
  "errors": [
    "string"
  ],
  "messages": [
    "string"
  ],
  "result": {
    "allowed": true
  },
  "success": true
}
```

- `errors` (`get_LegalResponseAccessCheck.response.200.errors`; array of string, required) — Always empty on success
- `messages` (`get_LegalResponseAccessCheck.response.200.messages`; array of string, required) — Always empty on success
- `result` (`get_LegalResponseAccessCheck.response.200.result`; object, required)
  - `allowed` (`get_LegalResponseAccessCheck.response.200.result.allowed`; boolean, required) — True if the JWT user's email is on the legal-response allowlist
- `success` (`get_LegalResponseAccessCheck.response.200.success`; boolean, required)
  - one of `true`

### 401

Bad Request.

#### Example

```json
{
  "errors": [
    {
      "message": "An error occurred."
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`get_LegalResponseAccessCheck.response.401.errors`; array of object, required)
  - `message` (`get_LegalResponseAccessCheck.response.401.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_LegalResponseAccessCheck.response.401.result`; object, required)
- `success` (`get_LegalResponseAccessCheck.response.401.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/requests/legal-response/methods/access-check/index.md
