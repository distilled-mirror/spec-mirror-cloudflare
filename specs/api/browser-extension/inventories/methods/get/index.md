---
title: "Get a single browser extension inventory"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a single browser extension inventory

Path: API Reference › Browser Extension › Inventories

`GET /accounts/{account_id}/browser-extension/config/inventories/{registration_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/browser-extension/config/inventories/{registration_id}`

Returns the installed extension inventory for a single registered browser
extension device.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`accounts-browser-extension-inventories-get.path.account_id`; string, required) — Cloudflare account ID.
  - minLength: `1`
- `registration_id` (`accounts-browser-extension-inventories-get.path.registration_id`; string, required) — Browser extension registration ID.
  - maxLength: `256` · minLength: `1`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/browser-extension/config/inventories/$REGISTRATION_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Browser extension inventory response.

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
    "account_id": "string",
    "created_at": "2019-08-24T14:15:22Z",
    "installed_extensions": [
      {
        "enabled": true,
        "hostPermissions": [
          "string"
        ],
        "id": "string",
        "installType": "development",
        "name": "string",
        "permissions": [
          "string"
        ],
        "version": "string"
      }
    ],
    "observed_at": "2019-08-24T14:15:22Z",
    "physical_device_id": "string",
    "registration_id": "string",
    "updated_at": "2019-08-24T14:15:22Z"
  },
  "success": true
}
```

- `errors` (`accounts-browser-extension-inventories-get.response.200.errors`; array of object, required)
  - `code` (`accounts-browser-extension-inventories-get.response.200.errors.code`; integer, optional)
  - `message` (`accounts-browser-extension-inventories-get.response.200.errors.message`; string, optional)
- `messages` (`accounts-browser-extension-inventories-get.response.200.messages`; array of object, required)
  - `code` (`accounts-browser-extension-inventories-get.response.200.messages.code`; integer, optional)
  - `message` (`accounts-browser-extension-inventories-get.response.200.messages.message`; string, optional)
- `result` (`accounts-browser-extension-inventories-get.response.200.result`; object, required)
  - `account_id` (`accounts-browser-extension-inventories-get.response.200.result.account_id`; string, required) — Cloudflare account internal ID.
  - `created_at` (`accounts-browser-extension-inventories-get.response.200.result.created_at`; string, required) — When the device state row was created.
    - format: `date-time`
  - `installed_extensions` (`accounts-browser-extension-inventories-get.response.200.result.installed_extensions`; array of object, required)
    - `enabled` (`accounts-browser-extension-inventories-get.response.200.result.installed_extensions.enabled`; boolean, required) — Whether the extension is enabled.
    - `hostPermissions` (`accounts-browser-extension-inventories-get.response.200.result.installed_extensions.hostPermissions`; array of string, required) — Browser extension host permissions (URL patterns).
    - `id` (`accounts-browser-extension-inventories-get.response.200.result.installed_extensions.id`; string, required) — Browser extension ID.
    - `installType` (`accounts-browser-extension-inventories-get.response.200.result.installed_extensions.installType`; string, required) — How the extension was installed.
      - one of `"development"`, `"normal"`, `"admin"`, `"sideload"`, `"other"`
    - `name` (`accounts-browser-extension-inventories-get.response.200.result.installed_extensions.name`; string, required) — Browser extension display name.
    - `permissions` (`accounts-browser-extension-inventories-get.response.200.result.installed_extensions.permissions`; array of string, required) — Browser extension API permissions.
    - `version` (`accounts-browser-extension-inventories-get.response.200.result.installed_extensions.version`; string, required) — Browser extension version string.
  - `observed_at` (`accounts-browser-extension-inventories-get.response.200.result.observed_at`; string, required) — When the browser extension took the inventory snapshot.
    - format: `date-time`
  - `registration_id` (`accounts-browser-extension-inventories-get.response.200.result.registration_id`; string, required) — Browser extension registration ID.
  - `updated_at` (`accounts-browser-extension-inventories-get.response.200.result.updated_at`; string, required) — When the device state row was last updated.
    - format: `date-time`
  - `physical_device_id` (`accounts-browser-extension-inventories-get.response.200.result.physical_device_id`; string, optional, nullable) — Physical device ID from trusted device identity.
- `success` (`accounts-browser-extension-inventories-get.response.200.success`; boolean, required)
  - one of `true`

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

- `errors` (`accounts-browser-extension-inventories-get.response.401.errors`; array of object, required)
  - `code` (`accounts-browser-extension-inventories-get.response.401.errors.code`; integer, optional)
  - `message` (`accounts-browser-extension-inventories-get.response.401.errors.message`; string, optional)
- `messages` (`accounts-browser-extension-inventories-get.response.401.messages`; array of object, required)
  - `code` (`accounts-browser-extension-inventories-get.response.401.messages.code`; integer, optional)
  - `message` (`accounts-browser-extension-inventories-get.response.401.messages.message`; string, optional)
- `result` (`accounts-browser-extension-inventories-get.response.401.result`; object, required, nullable)
- `success` (`accounts-browser-extension-inventories-get.response.401.success`; boolean, required)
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

- `errors` (`accounts-browser-extension-inventories-get.response.403.errors`; array of object, required)
  - `code` (`accounts-browser-extension-inventories-get.response.403.errors.code`; integer, optional)
  - `message` (`accounts-browser-extension-inventories-get.response.403.errors.message`; string, optional)
- `messages` (`accounts-browser-extension-inventories-get.response.403.messages`; array of object, required)
  - `code` (`accounts-browser-extension-inventories-get.response.403.messages.code`; integer, optional)
  - `message` (`accounts-browser-extension-inventories-get.response.403.messages.message`; string, optional)
- `result` (`accounts-browser-extension-inventories-get.response.403.result`; object, required, nullable)
- `success` (`accounts-browser-extension-inventories-get.response.403.success`; boolean, required)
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

- `errors` (`accounts-browser-extension-inventories-get.response.404.errors`; array of object, required)
  - `code` (`accounts-browser-extension-inventories-get.response.404.errors.code`; integer, optional)
  - `message` (`accounts-browser-extension-inventories-get.response.404.errors.message`; string, optional)
- `messages` (`accounts-browser-extension-inventories-get.response.404.messages`; array of object, required)
  - `code` (`accounts-browser-extension-inventories-get.response.404.messages.code`; integer, optional)
  - `message` (`accounts-browser-extension-inventories-get.response.404.messages.message`; string, optional)
- `result` (`accounts-browser-extension-inventories-get.response.404.result`; object, required, nullable)
- `success` (`accounts-browser-extension-inventories-get.response.404.success`; boolean, required)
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

- `errors` (`accounts-browser-extension-inventories-get.response.500.errors`; array of object, required)
  - `code` (`accounts-browser-extension-inventories-get.response.500.errors.code`; integer, optional)
  - `message` (`accounts-browser-extension-inventories-get.response.500.errors.message`; string, optional)
- `messages` (`accounts-browser-extension-inventories-get.response.500.messages`; array of object, required)
  - `code` (`accounts-browser-extension-inventories-get.response.500.messages.code`; integer, optional)
  - `message` (`accounts-browser-extension-inventories-get.response.500.messages.message`; string, optional)
- `result` (`accounts-browser-extension-inventories-get.response.500.result`; object, required, nullable)
- `success` (`accounts-browser-extension-inventories-get.response.500.success`; boolean, required)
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

- `errors` (`accounts-browser-extension-inventories-get.response.503.errors`; array of object, required)
  - `code` (`accounts-browser-extension-inventories-get.response.503.errors.code`; integer, optional)
  - `message` (`accounts-browser-extension-inventories-get.response.503.errors.message`; string, optional)
- `messages` (`accounts-browser-extension-inventories-get.response.503.messages`; array of object, required)
  - `code` (`accounts-browser-extension-inventories-get.response.503.messages.code`; integer, optional)
  - `message` (`accounts-browser-extension-inventories-get.response.503.messages.message`; string, optional)
- `result` (`accounts-browser-extension-inventories-get.response.503.result`; object, required, nullable)
- `success` (`accounts-browser-extension-inventories-get.response.503.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/browser-extension/inventories/methods/get/index.md
