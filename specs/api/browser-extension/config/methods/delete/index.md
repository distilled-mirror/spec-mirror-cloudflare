---
title: "Delete browser extension configuration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete browser extension configuration

Path: API Reference › Browser Extension › Config

`DELETE /accounts/{account_id}/browser-extension/config`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/browser-extension/config`

Deletes the browser extension configuration for an account.
The shard mapping is preserved and not deleted.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`accounts-browser-extension-config-delete.path.account_id`; string, required) — Cloudflare account ID.
  - minLength: `1`

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/browser-extension/config \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Browser extension configuration deleted.

#### Example

```json
{
  "errors": [],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`accounts-browser-extension-config-delete.response.200.errors`; array of object, required)
  - `code` (`accounts-browser-extension-config-delete.response.200.errors.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-delete.response.200.errors.message`; string, optional)
- `messages` (`accounts-browser-extension-config-delete.response.200.messages`; array of object, required)
  - `code` (`accounts-browser-extension-config-delete.response.200.messages.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-delete.response.200.messages.message`; string, optional)
- `result` (`accounts-browser-extension-config-delete.response.200.result`; object, required, nullable)
- `success` (`accounts-browser-extension-config-delete.response.200.success`; boolean, required)
  - one of `true`

### 400

Invalid request body or account ID.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`accounts-browser-extension-config-delete.response.400.errors`; array of object, required)
  - `code` (`accounts-browser-extension-config-delete.response.400.errors.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-delete.response.400.errors.message`; string, optional)
- `messages` (`accounts-browser-extension-config-delete.response.400.messages`; array of object, required)
  - `code` (`accounts-browser-extension-config-delete.response.400.messages.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-delete.response.400.messages.message`; string, optional)
- `result` (`accounts-browser-extension-config-delete.response.400.result`; object, required, nullable)
- `success` (`accounts-browser-extension-config-delete.response.400.success`; boolean, required)
  - one of `false`

### 401

Authentication failed.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`accounts-browser-extension-config-delete.response.401.errors`; array of object, required)
  - `code` (`accounts-browser-extension-config-delete.response.401.errors.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-delete.response.401.errors.message`; string, optional)
- `messages` (`accounts-browser-extension-config-delete.response.401.messages`; array of object, required)
  - `code` (`accounts-browser-extension-config-delete.response.401.messages.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-delete.response.401.messages.message`; string, optional)
- `result` (`accounts-browser-extension-config-delete.response.401.result`; object, required, nullable)
- `success` (`accounts-browser-extension-config-delete.response.401.success`; boolean, required)
  - one of `false`

### 403

The authenticated user is not authorized to access this account, the Browser Extension service is not enabled for this account, or service availability could not be verified for this account.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`accounts-browser-extension-config-delete.response.403.errors`; array of object, required)
  - `code` (`accounts-browser-extension-config-delete.response.403.errors.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-delete.response.403.errors.message`; string, optional)
- `messages` (`accounts-browser-extension-config-delete.response.403.messages`; array of object, required)
  - `code` (`accounts-browser-extension-config-delete.response.403.messages.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-delete.response.403.messages.message`; string, optional)
- `result` (`accounts-browser-extension-config-delete.response.403.result`; object, required, nullable)
- `success` (`accounts-browser-extension-config-delete.response.403.success`; boolean, required)
  - one of `false`

### 404

Resource not found.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`accounts-browser-extension-config-delete.response.404.errors`; array of object, required)
  - `code` (`accounts-browser-extension-config-delete.response.404.errors.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-delete.response.404.errors.message`; string, optional)
- `messages` (`accounts-browser-extension-config-delete.response.404.messages`; array of object, required)
  - `code` (`accounts-browser-extension-config-delete.response.404.messages.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-delete.response.404.messages.message`; string, optional)
- `result` (`accounts-browser-extension-config-delete.response.404.result`; object, required, nullable)
- `success` (`accounts-browser-extension-config-delete.response.404.success`; boolean, required)
  - one of `false`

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
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`accounts-browser-extension-config-delete.response.500.errors`; array of object, required)
  - `code` (`accounts-browser-extension-config-delete.response.500.errors.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-delete.response.500.errors.message`; string, optional)
- `messages` (`accounts-browser-extension-config-delete.response.500.messages`; array of object, required)
  - `code` (`accounts-browser-extension-config-delete.response.500.messages.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-delete.response.500.messages.message`; string, optional)
- `result` (`accounts-browser-extension-config-delete.response.500.result`; object, required, nullable)
- `success` (`accounts-browser-extension-config-delete.response.500.success`; boolean, required)
  - one of `false`

### 503

Browser Extension service availability could not be verified.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`accounts-browser-extension-config-delete.response.503.errors`; array of object, required)
  - `code` (`accounts-browser-extension-config-delete.response.503.errors.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-delete.response.503.errors.message`; string, optional)
- `messages` (`accounts-browser-extension-config-delete.response.503.messages`; array of object, required)
  - `code` (`accounts-browser-extension-config-delete.response.503.messages.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-delete.response.503.messages.message`; string, optional)
- `result` (`accounts-browser-extension-config-delete.response.503.result`; object, required, nullable)
- `success` (`accounts-browser-extension-config-delete.response.503.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/browser-extension/config/methods/delete/index.md
