---
title: "List browser extension inventories"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List browser extension inventories

Path: API Reference › Browser Extension › Inventories

`GET /accounts/{account_id}/browser-extension/config/inventories`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/browser-extension/config/inventories`

Returns the installed extension inventory for each registered browser
extension device in the account. Each device reports its inventory
periodically; this endpoint returns the latest known snapshot per device.

Results are paginated by cursor. Pass the `cursor` from a previous
response to fetch the next page. `per_page` controls page size
(default 50, max 200).

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`accounts-browser-extension-inventories-list.path.account_id`; string, required) — Cloudflare account ID.
  - minLength: `1`

## Query parameters

- `cursor` (`accounts-browser-extension-inventories-list.query.cursor`; string, optional) — Opaque cursor from a previous response to fetch the next page.
  - maxLength: `256` · minLength: `1`
- `per_page` (`accounts-browser-extension-inventories-list.query.per_page`; integer, optional) — Number of results per page (default 50, max 200).
  - maximum: `200` · minimum: `1` · default: `50`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/browser-extension/config/inventories \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Browser extension inventories response.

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
  "result": [
    {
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
    }
  ],
  "result_info": {
    "cursor": "string",
    "per_page": 0
  },
  "success": true
}
```

- `errors` (`accounts-browser-extension-inventories-list.response.200.errors`; array of object, required)
  - `code` (`accounts-browser-extension-inventories-list.response.200.errors.code`; integer, optional)
  - `message` (`accounts-browser-extension-inventories-list.response.200.errors.message`; string, optional)
- `messages` (`accounts-browser-extension-inventories-list.response.200.messages`; array of object, required)
  - `code` (`accounts-browser-extension-inventories-list.response.200.messages.code`; integer, optional)
  - `message` (`accounts-browser-extension-inventories-list.response.200.messages.message`; string, optional)
- `result` (`accounts-browser-extension-inventories-list.response.200.result`; array of object, required)
  - `account_id` (`accounts-browser-extension-inventories-list.response.200.result.account_id`; string, required) — Cloudflare account internal ID.
  - `created_at` (`accounts-browser-extension-inventories-list.response.200.result.created_at`; string, required) — When the device state row was created.
    - format: `date-time`
  - `installed_extensions` (`accounts-browser-extension-inventories-list.response.200.result.installed_extensions`; array of object, required)
    - `enabled` (`accounts-browser-extension-inventories-list.response.200.result.installed_extensions.enabled`; boolean, required) — Whether the extension is enabled.
    - `hostPermissions` (`accounts-browser-extension-inventories-list.response.200.result.installed_extensions.hostPermissions`; array of string, required) — Browser extension host permissions (URL patterns).
    - `id` (`accounts-browser-extension-inventories-list.response.200.result.installed_extensions.id`; string, required) — Browser extension ID.
    - `installType` (`accounts-browser-extension-inventories-list.response.200.result.installed_extensions.installType`; string, required) — How the extension was installed.
      - one of `"development"`, `"normal"`, `"admin"`, `"sideload"`, `"other"`
    - `name` (`accounts-browser-extension-inventories-list.response.200.result.installed_extensions.name`; string, required) — Browser extension display name.
    - `permissions` (`accounts-browser-extension-inventories-list.response.200.result.installed_extensions.permissions`; array of string, required) — Browser extension API permissions.
    - `version` (`accounts-browser-extension-inventories-list.response.200.result.installed_extensions.version`; string, required) — Browser extension version string.
  - `observed_at` (`accounts-browser-extension-inventories-list.response.200.result.observed_at`; string, required) — When the browser extension took the inventory snapshot.
    - format: `date-time`
  - `registration_id` (`accounts-browser-extension-inventories-list.response.200.result.registration_id`; string, required) — Browser extension registration ID.
  - `updated_at` (`accounts-browser-extension-inventories-list.response.200.result.updated_at`; string, required) — When the device state row was last updated.
    - format: `date-time`
  - `physical_device_id` (`accounts-browser-extension-inventories-list.response.200.result.physical_device_id`; string, optional, nullable) — Physical device ID from trusted device identity.
- `result_info` (`accounts-browser-extension-inventories-list.response.200.result_info`; object, required)
  - `cursor` (`accounts-browser-extension-inventories-list.response.200.result_info.cursor`; string, required, nullable) — Opaque cursor for the next page. Null when there are no more results.
  - `per_page` (`accounts-browser-extension-inventories-list.response.200.result_info.per_page`; integer, required) — Number of results returned per page.
- `success` (`accounts-browser-extension-inventories-list.response.200.success`; boolean, required)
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

- `errors` (`accounts-browser-extension-inventories-list.response.401.errors`; array of object, required)
  - `code` (`accounts-browser-extension-inventories-list.response.401.errors.code`; integer, optional)
  - `message` (`accounts-browser-extension-inventories-list.response.401.errors.message`; string, optional)
- `messages` (`accounts-browser-extension-inventories-list.response.401.messages`; array of object, required)
  - `code` (`accounts-browser-extension-inventories-list.response.401.messages.code`; integer, optional)
  - `message` (`accounts-browser-extension-inventories-list.response.401.messages.message`; string, optional)
- `result` (`accounts-browser-extension-inventories-list.response.401.result`; object, required, nullable)
- `success` (`accounts-browser-extension-inventories-list.response.401.success`; boolean, required)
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

- `errors` (`accounts-browser-extension-inventories-list.response.403.errors`; array of object, required)
  - `code` (`accounts-browser-extension-inventories-list.response.403.errors.code`; integer, optional)
  - `message` (`accounts-browser-extension-inventories-list.response.403.errors.message`; string, optional)
- `messages` (`accounts-browser-extension-inventories-list.response.403.messages`; array of object, required)
  - `code` (`accounts-browser-extension-inventories-list.response.403.messages.code`; integer, optional)
  - `message` (`accounts-browser-extension-inventories-list.response.403.messages.message`; string, optional)
- `result` (`accounts-browser-extension-inventories-list.response.403.result`; object, required, nullable)
- `success` (`accounts-browser-extension-inventories-list.response.403.success`; boolean, required)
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

- `errors` (`accounts-browser-extension-inventories-list.response.500.errors`; array of object, required)
  - `code` (`accounts-browser-extension-inventories-list.response.500.errors.code`; integer, optional)
  - `message` (`accounts-browser-extension-inventories-list.response.500.errors.message`; string, optional)
- `messages` (`accounts-browser-extension-inventories-list.response.500.messages`; array of object, required)
  - `code` (`accounts-browser-extension-inventories-list.response.500.messages.code`; integer, optional)
  - `message` (`accounts-browser-extension-inventories-list.response.500.messages.message`; string, optional)
- `result` (`accounts-browser-extension-inventories-list.response.500.result`; object, required, nullable)
- `success` (`accounts-browser-extension-inventories-list.response.500.success`; boolean, required)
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

- `errors` (`accounts-browser-extension-inventories-list.response.503.errors`; array of object, required)
  - `code` (`accounts-browser-extension-inventories-list.response.503.errors.code`; integer, optional)
  - `message` (`accounts-browser-extension-inventories-list.response.503.errors.message`; string, optional)
- `messages` (`accounts-browser-extension-inventories-list.response.503.messages`; array of object, required)
  - `code` (`accounts-browser-extension-inventories-list.response.503.messages.code`; integer, optional)
  - `message` (`accounts-browser-extension-inventories-list.response.503.messages.message`; string, optional)
- `result` (`accounts-browser-extension-inventories-list.response.503.result`; object, required, nullable)
- `success` (`accounts-browser-extension-inventories-list.response.503.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/browser-extension/inventories/methods/list/index.md
