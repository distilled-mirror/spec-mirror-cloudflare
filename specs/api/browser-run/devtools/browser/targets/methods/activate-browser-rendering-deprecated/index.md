---
title: "Activate a browser target."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Activate a browser target.

> **Deprecated.**

Path: API Reference › Browser Run › Devtools › Browser › Targets

`GET /accounts/{account_id}/browser-rendering/devtools/browser/{session_id}/json/activate/{target_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/browser-rendering/devtools/browser/{session_id}/json/activate/{target_id}`

Activates (brings to front) a specific browser target by its ID.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `Browser Run Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `session_id` (`brapi-get_DevtoolsJsonActivate-browser-rendering-deprecated.path.session_id`; string, required) — Browser session ID.
  - format: `uuid`
- `account_id` (`brapi-get_DevtoolsJsonActivate-browser-rendering-deprecated.path.account_id`; string, required) — Account ID.
- `target_id` (`brapi-get_DevtoolsJsonActivate-browser-rendering-deprecated.path.target_id`; string, required) — Target ID to activate.
  - pattern: `^[a-zA-Z0-9]+$`

## Code samples

### cf CLI

```cf
cf browser-run devtools browser targets activate <target-id> \
    --session-id <session-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/browser-rendering/devtools/browser/$SESSION_ID/json/activate/$TARGET_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Target activated successfully.

#### Example

```json
{
  "message": "string"
}
```

- `message` (`brapi-get_DevtoolsJsonActivate-browser-rendering-deprecated.response.200.message`; string, required) — Target activated.

### 400

Bad request.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": true
}
```

- `success` (`brapi-get_DevtoolsJsonActivate-browser-rendering-deprecated.response.400.success`; boolean, required) — Response status.
- `errors` (`brapi-get_DevtoolsJsonActivate-browser-rendering-deprecated.response.400.errors`; array of object, optional)
  - `code` (`brapi-get_DevtoolsJsonActivate-browser-rendering-deprecated.response.400.errors.code`; number, required) — Error code.
  - `message` (`brapi-get_DevtoolsJsonActivate-browser-rendering-deprecated.response.400.errors.message`; string, required) — Error message.

### 404

Target not found.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": true
}
```

- `success` (`brapi-get_DevtoolsJsonActivate-browser-rendering-deprecated.response.404.success`; boolean, required) — Response status.
- `errors` (`brapi-get_DevtoolsJsonActivate-browser-rendering-deprecated.response.404.errors`; array of object, optional)
  - `code` (`brapi-get_DevtoolsJsonActivate-browser-rendering-deprecated.response.404.errors.code`; number, required) — Error code.
  - `message` (`brapi-get_DevtoolsJsonActivate-browser-rendering-deprecated.response.404.errors.message`; string, required) — Error message.

### 500

Internal server error.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": true
}
```

- `success` (`brapi-get_DevtoolsJsonActivate-browser-rendering-deprecated.response.500.success`; boolean, required) — Response status.
- `errors` (`brapi-get_DevtoolsJsonActivate-browser-rendering-deprecated.response.500.errors`; array of object, optional)
  - `code` (`brapi-get_DevtoolsJsonActivate-browser-rendering-deprecated.response.500.errors.code`; number, required) — Error code.
  - `message` (`brapi-get_DevtoolsJsonActivate-browser-rendering-deprecated.response.500.errors.message`; string, required) — Error message.


Source: https://docs.cf-api-docs.workers.dev/api/browser-run/devtools/browser/targets/methods/activate-browser-rendering-deprecated/index.md
