---
title: "Search browser extension event logs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Search browser extension event logs

Path: API Reference › Browser Extension › Config › Logs › Extension Events

`POST /accounts/{account_id}/browser-extension/config/logs/extension-events/search`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/browser-extension/config/logs/extension-events/search`

Searches browser extension event logs for an account. The request accepts
only supported fields and filters; raw SQL is not accepted.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`accounts-browser-extension-config-extension-events-search.path.account_id`; string, required) — Cloudflare account ID.
  - minLength: `1`

## Request body

_Required._

- `from` (`accounts-browser-extension-config-extension-events-search.from`; string, required)
  - format: `date-time` · maxLength: `64`
- `to` (`accounts-browser-extension-config-extension-events-search.to`; string, required)
  - format: `date-time` · maxLength: `64`
- `fields` (`accounts-browser-extension-config-extension-events-search.fields`; array of string, optional)
  - one of `"timestamp"`, `"durationMs"`, `"eventName"`, `"action"`, `"userEmail"`, `"registrationId"`, `"eventId"`, `"policyId"`, `"url"`, `"matchedDlpProfiles"`, `"inventoryExtensionId"`, `"inventoryExtensionName"`, `"inventoryExtensionVersion"`
- `filters` (`accounts-browser-extension-config-extension-events-search.filters`; array of object, optional)
  - `field` (`accounts-browser-extension-config-extension-events-search.filters.field`; string, required)
    - one of `"timestamp"`, `"durationMs"`, `"eventName"`, `"action"`, `"userEmail"`, `"registrationId"`, `"eventId"`, `"policyId"`, `"url"`, `"matchedDlpProfiles"`, `"inventoryExtensionId"`, `"inventoryExtensionName"`, `"inventoryExtensionVersion"`
  - `op` (`accounts-browser-extension-config-extension-events-search.filters.op`; string, required)
    - one of `"eq"`, `"neq"`, `"in"`, `"notIn"`, `"contains"`, `"notContains"`, `"includes"`, `"notIncludes"`, `"gte"`, `"lte"`
  - `value` (`accounts-browser-extension-config-extension-events-search.filters.value`; one of, required)
    - one of the following: `string`, `integer`, `array<string>`, `array<integer>`
- `includeTotal` (`accounts-browser-extension-config-extension-events-search.includeTotal`; boolean, optional)
  - default: `false`
- `limit` (`accounts-browser-extension-config-extension-events-search.limit`; integer, optional)
  - maximum: `200` · minimum: `1` · default: `50`
- `page` (`accounts-browser-extension-config-extension-events-search.page`; integer, optional)
  - minimum: `1` · default: `1`

## Example request

```json
{
  "fields": [
    "timestamp"
  ],
  "filters": [
    {
      "field": "timestamp",
      "op": "eq",
      "value": "string"
    }
  ],
  "from": "2019-08-24T14:15:22Z",
  "includeTotal": false,
  "limit": 50,
  "page": 1,
  "to": "2019-08-24T14:15:22Z"
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/browser-extension/config/logs/extension-events/search \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"from":"<from>","to":"<to>"}'
```

## Responses

### 200

Browser extension event log search response.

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
      "action": "string",
      "durationMs": 0,
      "eventId": "string",
      "eventName": "string",
      "inventoryExtensionId": "string",
      "inventoryExtensionName": "string",
      "inventoryExtensionVersion": "string",
      "matchedDlpProfiles": [
        "string"
      ],
      "policyId": "string",
      "registrationId": "string",
      "timestamp": "string",
      "url": "string",
      "userEmail": "string"
    }
  ],
  "result_info": {
    "count": 0,
    "page": 0,
    "per_page": 0,
    "total_count": 0
  },
  "success": true
}
```

- `errors` (`accounts-browser-extension-config-extension-events-search.response.200.errors`; array of object, required)
  - `code` (`accounts-browser-extension-config-extension-events-search.response.200.errors.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-extension-events-search.response.200.errors.message`; string, optional)
- `messages` (`accounts-browser-extension-config-extension-events-search.response.200.messages`; array of object, required)
  - `code` (`accounts-browser-extension-config-extension-events-search.response.200.messages.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-extension-events-search.response.200.messages.message`; string, optional)
- `result` (`accounts-browser-extension-config-extension-events-search.response.200.result`; array of object, required)
  - `action` (`accounts-browser-extension-config-extension-events-search.response.200.result.action`; string, optional)
  - `durationMs` (`accounts-browser-extension-config-extension-events-search.response.200.result.durationMs`; number, optional)
  - `eventId` (`accounts-browser-extension-config-extension-events-search.response.200.result.eventId`; string, optional) — Client-generated event ID. Use it to fetch a detection's trace.
  - `eventName` (`accounts-browser-extension-config-extension-events-search.response.200.result.eventName`; string, optional)
  - `inventoryExtensionId` (`accounts-browser-extension-config-extension-events-search.response.200.result.inventoryExtensionId`; string, optional)
  - `inventoryExtensionName` (`accounts-browser-extension-config-extension-events-search.response.200.result.inventoryExtensionName`; string, optional)
  - `inventoryExtensionVersion` (`accounts-browser-extension-config-extension-events-search.response.200.result.inventoryExtensionVersion`; string, optional)
  - `matchedDlpProfiles` (`accounts-browser-extension-config-extension-events-search.response.200.result.matchedDlpProfiles`; array of string, optional)
  - `policyId` (`accounts-browser-extension-config-extension-events-search.response.200.result.policyId`; string, optional)
  - `registrationId` (`accounts-browser-extension-config-extension-events-search.response.200.result.registrationId`; string, optional)
  - `timestamp` (`accounts-browser-extension-config-extension-events-search.response.200.result.timestamp`; string, optional)
  - `url` (`accounts-browser-extension-config-extension-events-search.response.200.result.url`; string, optional)
  - `userEmail` (`accounts-browser-extension-config-extension-events-search.response.200.result.userEmail`; string, optional)
- `result_info` (`accounts-browser-extension-config-extension-events-search.response.200.result_info`; object, required)
  - `count` (`accounts-browser-extension-config-extension-events-search.response.200.result_info.count`; integer, required)
  - `page` (`accounts-browser-extension-config-extension-events-search.response.200.result_info.page`; integer, required)
  - `per_page` (`accounts-browser-extension-config-extension-events-search.response.200.result_info.per_page`; integer, required)
  - `total_count` (`accounts-browser-extension-config-extension-events-search.response.200.result_info.total_count`; integer, optional)
- `success` (`accounts-browser-extension-config-extension-events-search.response.200.success`; boolean, required)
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

- `errors` (`accounts-browser-extension-config-extension-events-search.response.400.errors`; array of object, required)
  - `code` (`accounts-browser-extension-config-extension-events-search.response.400.errors.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-extension-events-search.response.400.errors.message`; string, optional)
- `messages` (`accounts-browser-extension-config-extension-events-search.response.400.messages`; array of object, required)
  - `code` (`accounts-browser-extension-config-extension-events-search.response.400.messages.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-extension-events-search.response.400.messages.message`; string, optional)
- `result` (`accounts-browser-extension-config-extension-events-search.response.400.result`; object, required, nullable)
- `success` (`accounts-browser-extension-config-extension-events-search.response.400.success`; boolean, required)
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

- `errors` (`accounts-browser-extension-config-extension-events-search.response.401.errors`; array of object, required)
  - `code` (`accounts-browser-extension-config-extension-events-search.response.401.errors.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-extension-events-search.response.401.errors.message`; string, optional)
- `messages` (`accounts-browser-extension-config-extension-events-search.response.401.messages`; array of object, required)
  - `code` (`accounts-browser-extension-config-extension-events-search.response.401.messages.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-extension-events-search.response.401.messages.message`; string, optional)
- `result` (`accounts-browser-extension-config-extension-events-search.response.401.result`; object, required, nullable)
- `success` (`accounts-browser-extension-config-extension-events-search.response.401.success`; boolean, required)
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

- `errors` (`accounts-browser-extension-config-extension-events-search.response.403.errors`; array of object, required)
  - `code` (`accounts-browser-extension-config-extension-events-search.response.403.errors.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-extension-events-search.response.403.errors.message`; string, optional)
- `messages` (`accounts-browser-extension-config-extension-events-search.response.403.messages`; array of object, required)
  - `code` (`accounts-browser-extension-config-extension-events-search.response.403.messages.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-extension-events-search.response.403.messages.message`; string, optional)
- `result` (`accounts-browser-extension-config-extension-events-search.response.403.result`; object, required, nullable)
- `success` (`accounts-browser-extension-config-extension-events-search.response.403.success`; boolean, required)
  - one of `false`

### 413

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

- `errors` (`accounts-browser-extension-config-extension-events-search.response.413.errors`; array of object, required)
  - `code` (`accounts-browser-extension-config-extension-events-search.response.413.errors.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-extension-events-search.response.413.errors.message`; string, optional)
- `messages` (`accounts-browser-extension-config-extension-events-search.response.413.messages`; array of object, required)
  - `code` (`accounts-browser-extension-config-extension-events-search.response.413.messages.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-extension-events-search.response.413.messages.message`; string, optional)
- `result` (`accounts-browser-extension-config-extension-events-search.response.413.result`; object, required, nullable)
- `success` (`accounts-browser-extension-config-extension-events-search.response.413.success`; boolean, required)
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

- `errors` (`accounts-browser-extension-config-extension-events-search.response.500.errors`; array of object, required)
  - `code` (`accounts-browser-extension-config-extension-events-search.response.500.errors.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-extension-events-search.response.500.errors.message`; string, optional)
- `messages` (`accounts-browser-extension-config-extension-events-search.response.500.messages`; array of object, required)
  - `code` (`accounts-browser-extension-config-extension-events-search.response.500.messages.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-extension-events-search.response.500.messages.message`; string, optional)
- `result` (`accounts-browser-extension-config-extension-events-search.response.500.result`; object, required, nullable)
- `success` (`accounts-browser-extension-config-extension-events-search.response.500.success`; boolean, required)
  - one of `false`

### 502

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

- `errors` (`accounts-browser-extension-config-extension-events-search.response.502.errors`; array of object, required)
  - `code` (`accounts-browser-extension-config-extension-events-search.response.502.errors.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-extension-events-search.response.502.errors.message`; string, optional)
- `messages` (`accounts-browser-extension-config-extension-events-search.response.502.messages`; array of object, required)
  - `code` (`accounts-browser-extension-config-extension-events-search.response.502.messages.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-extension-events-search.response.502.messages.message`; string, optional)
- `result` (`accounts-browser-extension-config-extension-events-search.response.502.result`; object, required, nullable)
- `success` (`accounts-browser-extension-config-extension-events-search.response.502.success`; boolean, required)
  - one of `false`

### 503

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

- `errors` (`accounts-browser-extension-config-extension-events-search.response.503.errors`; array of object, required)
  - `code` (`accounts-browser-extension-config-extension-events-search.response.503.errors.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-extension-events-search.response.503.errors.message`; string, optional)
- `messages` (`accounts-browser-extension-config-extension-events-search.response.503.messages`; array of object, required)
  - `code` (`accounts-browser-extension-config-extension-events-search.response.503.messages.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-extension-events-search.response.503.messages.message`; string, optional)
- `result` (`accounts-browser-extension-config-extension-events-search.response.503.result`; object, required, nullable)
- `success` (`accounts-browser-extension-config-extension-events-search.response.503.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/browser-extension/config/logs/extension-events/methods/search/index.md
