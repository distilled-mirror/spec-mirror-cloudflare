---
title: "Create browser extension configuration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create browser extension configuration

Path: API Reference › Browser Extension › Config

`POST /accounts/{account_id}/browser-extension/config`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/browser-extension/config`

Creates the browser extension configuration for an account.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`accounts-browser-extension-config-post.path.account_id`; string, required) — Cloudflare account ID.
  - minLength: `1`

## Request body

_Required._

- `config` (`accounts-browser-extension-config-post.config`; object, required)
  - `team_name` (`accounts-browser-extension-config-post.config.team_name`; string, required) — Access team name. The service derives `team_domain` as `<team_name>.cloudflareaccess.com`.
    - pattern: `^[a-z0-9](?:[a-z0-9-]{0,61}[a-z0-9])?$`
  - `min_extension_version` (`accounts-browser-extension-config-post.config.min_extension_version`; string, optional) — Minimum required browser extension version.

## Example request

```json
{
  "config": {
    "min_extension_version": "string",
    "team_name": "string"
  }
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/browser-extension/config \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"config":{"team_name":"<team_name>"}}'
```

## Responses

### 200

Browser extension configuration created.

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
  "result": {
    "min_extension_version": "string",
    "team_domain": "string",
    "created_at": "2019-08-24T14:15:22Z",
    "updated_at": "2019-08-24T14:15:22Z"
  },
  "success": true
}
```

- `errors` (`accounts-browser-extension-config-post.response.200.errors`; array of object, required)
  - `code` (`accounts-browser-extension-config-post.response.200.errors.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-post.response.200.errors.message`; string, optional)
- `messages` (`accounts-browser-extension-config-post.response.200.messages`; array of object, required)
  - `code` (`accounts-browser-extension-config-post.response.200.messages.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-post.response.200.messages.message`; string, optional)
- `result` (`accounts-browser-extension-config-post.response.200.result`; object, required)
  - `team_domain` (`accounts-browser-extension-config-post.response.200.result.team_domain`; string, required) — Team domain for the browser extension.
  - `created_at` (`accounts-browser-extension-config-post.response.200.result.created_at`; string, required) — ISO 8601 timestamp of when the configuration was created.
    - format: `date-time`
  - `updated_at` (`accounts-browser-extension-config-post.response.200.result.updated_at`; string, required) — ISO 8601 timestamp of the last configuration update.
    - format: `date-time`
  - `min_extension_version` (`accounts-browser-extension-config-post.response.200.result.min_extension_version`; string, optional) — Minimum required browser extension version.
- `success` (`accounts-browser-extension-config-post.response.200.success`; boolean, required)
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

- `errors` (`accounts-browser-extension-config-post.response.400.errors`; array of object, required)
  - `code` (`accounts-browser-extension-config-post.response.400.errors.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-post.response.400.errors.message`; string, optional)
- `messages` (`accounts-browser-extension-config-post.response.400.messages`; array of object, required)
  - `code` (`accounts-browser-extension-config-post.response.400.messages.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-post.response.400.messages.message`; string, optional)
- `result` (`accounts-browser-extension-config-post.response.400.result`; object, required, nullable)
- `success` (`accounts-browser-extension-config-post.response.400.success`; boolean, required)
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

- `errors` (`accounts-browser-extension-config-post.response.401.errors`; array of object, required)
  - `code` (`accounts-browser-extension-config-post.response.401.errors.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-post.response.401.errors.message`; string, optional)
- `messages` (`accounts-browser-extension-config-post.response.401.messages`; array of object, required)
  - `code` (`accounts-browser-extension-config-post.response.401.messages.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-post.response.401.messages.message`; string, optional)
- `result` (`accounts-browser-extension-config-post.response.401.result`; object, required, nullable)
- `success` (`accounts-browser-extension-config-post.response.401.success`; boolean, required)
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

- `errors` (`accounts-browser-extension-config-post.response.403.errors`; array of object, required)
  - `code` (`accounts-browser-extension-config-post.response.403.errors.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-post.response.403.errors.message`; string, optional)
- `messages` (`accounts-browser-extension-config-post.response.403.messages`; array of object, required)
  - `code` (`accounts-browser-extension-config-post.response.403.messages.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-post.response.403.messages.message`; string, optional)
- `result` (`accounts-browser-extension-config-post.response.403.result`; object, required, nullable)
- `success` (`accounts-browser-extension-config-post.response.403.success`; boolean, required)
  - one of `false`

### 409

Configuration already exists for this account.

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

- `errors` (`accounts-browser-extension-config-post.response.409.errors`; array of object, required)
  - `code` (`accounts-browser-extension-config-post.response.409.errors.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-post.response.409.errors.message`; string, optional)
- `messages` (`accounts-browser-extension-config-post.response.409.messages`; array of object, required)
  - `code` (`accounts-browser-extension-config-post.response.409.messages.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-post.response.409.messages.message`; string, optional)
- `result` (`accounts-browser-extension-config-post.response.409.result`; object, required, nullable)
- `success` (`accounts-browser-extension-config-post.response.409.success`; boolean, required)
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

- `errors` (`accounts-browser-extension-config-post.response.500.errors`; array of object, required)
  - `code` (`accounts-browser-extension-config-post.response.500.errors.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-post.response.500.errors.message`; string, optional)
- `messages` (`accounts-browser-extension-config-post.response.500.messages`; array of object, required)
  - `code` (`accounts-browser-extension-config-post.response.500.messages.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-post.response.500.messages.message`; string, optional)
- `result` (`accounts-browser-extension-config-post.response.500.result`; object, required, nullable)
- `success` (`accounts-browser-extension-config-post.response.500.success`; boolean, required)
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

- `errors` (`accounts-browser-extension-config-post.response.503.errors`; array of object, required)
  - `code` (`accounts-browser-extension-config-post.response.503.errors.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-post.response.503.errors.message`; string, optional)
- `messages` (`accounts-browser-extension-config-post.response.503.messages`; array of object, required)
  - `code` (`accounts-browser-extension-config-post.response.503.messages.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-post.response.503.messages.message`; string, optional)
- `result` (`accounts-browser-extension-config-post.response.503.result`; object, required, nullable)
- `success` (`accounts-browser-extension-config-post.response.503.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/browser-extension/config/methods/create/index.md
