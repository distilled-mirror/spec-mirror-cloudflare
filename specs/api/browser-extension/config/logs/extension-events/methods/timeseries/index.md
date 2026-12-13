---
title: "Query browser extension event timeseries"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Query browser extension event timeseries

Path: API Reference › Browser Extension › Config › Logs › Extension Events

`POST /accounts/{account_id}/browser-extension/config/logs/extension-events/timeseries`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/browser-extension/config/logs/extension-events/timeseries`

Returns browser extension event counts grouped by time bucket and the requested
`groupBy` fields. Accepts the same filters as event log search. When `resolution` is
omitted, ranges shorter than 10 days use `1 hours` buckets and ranges of 10 days or
more use `1 days`. Empty buckets are omitted. Results over 10000 slots return 400.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`accounts-browser-extension-config-extension-events-timeseries.path.account_id`; string, required) — Cloudflare account ID.
  - minLength: `1`

## Request body

_Required._

- `from` (`accounts-browser-extension-config-extension-events-timeseries.from`; string, required) — Start of the query range (inclusive).
  - format: `date-time` · maxLength: `64`
- `to` (`accounts-browser-extension-config-extension-events-timeseries.to`; string, required) — End of the query range (exclusive). The range must not exceed 30 days.
  - format: `date-time` · maxLength: `64`
- `filters` (`accounts-browser-extension-config-extension-events-timeseries.filters`; array of object, optional)
  - `field` (`accounts-browser-extension-config-extension-events-timeseries.filters.field`; string, required)
    - one of `"timestamp"`, `"durationMs"`, `"eventName"`, `"action"`, `"userEmail"`, `"registrationId"`, `"eventId"`, `"policyId"`, `"url"`, `"matchedDlpProfiles"`, `"inventoryExtensionId"`, `"inventoryExtensionName"`, `"inventoryExtensionVersion"`
  - `op` (`accounts-browser-extension-config-extension-events-timeseries.filters.op`; string, required)
    - one of `"eq"`, `"neq"`, `"in"`, `"notIn"`, `"contains"`, `"notContains"`, `"includes"`, `"notIncludes"`, `"gte"`, `"lte"`
  - `value` (`accounts-browser-extension-config-extension-events-timeseries.filters.value`; one of, required)
    - one of the following: `string`, `integer`, `array<string>`, `array<integer>`
- `groupBy` (`accounts-browser-extension-config-extension-events-timeseries.groupBy`; array of string, optional) — Fields to group each bucket by. Each requested field is returned on every slot. An empty array returns one total per bucket.
  - one of `"eventName"`, `"action"` · default: `["eventName"]`
- `resolution` (`accounts-browser-extension-config-extension-events-timeseries.resolution`; string, optional) — Bucket size, for example `15 minutes`, `1 hours`, or `1 days`. Defaults to `1 hours` for ranges shorter than 10 days and `1 days` otherwise. A request must not produce more than 1440 buckets.
  - maxLength: `32` · pattern: `^(hour|day|[1-9][0-9]{0,3} (minute|hour|day)s?)$` · example: `"1 hours"`
- `stats` (`accounts-browser-extension-config-extension-events-timeseries.stats`; array of string, optional)
  - one of `"eventsTotal"` · default: `["eventsTotal"]`

## Example request

```json
{
  "filters": [
    {
      "field": "timestamp",
      "op": "eq",
      "value": "string"
    }
  ],
  "from": "2019-08-24T14:15:22Z",
  "groupBy": [
    "eventName"
  ],
  "resolution": "1 hours",
  "stats": [
    "eventsTotal"
  ],
  "to": "2019-08-24T14:15:22Z"
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/browser-extension/config/logs/extension-events/timeseries \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"from":"<from>","to":"<to>"}'
```

## Responses

### 200

Browser extension event timeseries response.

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
    "resolution": "1 hours",
    "slots": [
      {
        "action": "string",
        "eventName": "string",
        "eventsTotal": 0,
        "timestamp": "2019-08-24T14:15:22Z"
      }
    ]
  },
  "success": true
}
```

- `errors` (`accounts-browser-extension-config-extension-events-timeseries.response.200.errors`; array of object, required)
  - `code` (`accounts-browser-extension-config-extension-events-timeseries.response.200.errors.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-extension-events-timeseries.response.200.errors.message`; string, optional)
- `messages` (`accounts-browser-extension-config-extension-events-timeseries.response.200.messages`; array of object, required)
  - `code` (`accounts-browser-extension-config-extension-events-timeseries.response.200.messages.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-extension-events-timeseries.response.200.messages.message`; string, optional)
- `result` (`accounts-browser-extension-config-extension-events-timeseries.response.200.result`; object, required)
  - `resolution` (`accounts-browser-extension-config-extension-events-timeseries.response.200.result.resolution`; string, required) — Bucket size used for the query.
    - example: `"1 hours"`
  - `slots` (`accounts-browser-extension-config-extension-events-timeseries.response.200.result.slots`; array of object, required)
    - `eventsTotal` (`accounts-browser-extension-config-extension-events-timeseries.response.200.result.slots.eventsTotal`; integer, required)
      - minimum: `0`
    - `timestamp` (`accounts-browser-extension-config-extension-events-timeseries.response.200.result.slots.timestamp`; string, required) — Start of the time bucket.
      - format: `date-time`
    - `action` (`accounts-browser-extension-config-extension-events-timeseries.response.200.result.slots.action`; string, optional) — Present when `action` is in `groupBy`.
    - `eventName` (`accounts-browser-extension-config-extension-events-timeseries.response.200.result.slots.eventName`; string, optional) — Present when `eventName` is in `groupBy`.
- `success` (`accounts-browser-extension-config-extension-events-timeseries.response.200.success`; boolean, required)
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

- `errors` (`accounts-browser-extension-config-extension-events-timeseries.response.400.errors`; array of object, required)
  - `code` (`accounts-browser-extension-config-extension-events-timeseries.response.400.errors.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-extension-events-timeseries.response.400.errors.message`; string, optional)
- `messages` (`accounts-browser-extension-config-extension-events-timeseries.response.400.messages`; array of object, required)
  - `code` (`accounts-browser-extension-config-extension-events-timeseries.response.400.messages.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-extension-events-timeseries.response.400.messages.message`; string, optional)
- `result` (`accounts-browser-extension-config-extension-events-timeseries.response.400.result`; object, required, nullable)
- `success` (`accounts-browser-extension-config-extension-events-timeseries.response.400.success`; boolean, required)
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

- `errors` (`accounts-browser-extension-config-extension-events-timeseries.response.401.errors`; array of object, required)
  - `code` (`accounts-browser-extension-config-extension-events-timeseries.response.401.errors.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-extension-events-timeseries.response.401.errors.message`; string, optional)
- `messages` (`accounts-browser-extension-config-extension-events-timeseries.response.401.messages`; array of object, required)
  - `code` (`accounts-browser-extension-config-extension-events-timeseries.response.401.messages.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-extension-events-timeseries.response.401.messages.message`; string, optional)
- `result` (`accounts-browser-extension-config-extension-events-timeseries.response.401.result`; object, required, nullable)
- `success` (`accounts-browser-extension-config-extension-events-timeseries.response.401.success`; boolean, required)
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

- `errors` (`accounts-browser-extension-config-extension-events-timeseries.response.403.errors`; array of object, required)
  - `code` (`accounts-browser-extension-config-extension-events-timeseries.response.403.errors.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-extension-events-timeseries.response.403.errors.message`; string, optional)
- `messages` (`accounts-browser-extension-config-extension-events-timeseries.response.403.messages`; array of object, required)
  - `code` (`accounts-browser-extension-config-extension-events-timeseries.response.403.messages.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-extension-events-timeseries.response.403.messages.message`; string, optional)
- `result` (`accounts-browser-extension-config-extension-events-timeseries.response.403.result`; object, required, nullable)
- `success` (`accounts-browser-extension-config-extension-events-timeseries.response.403.success`; boolean, required)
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

- `errors` (`accounts-browser-extension-config-extension-events-timeseries.response.413.errors`; array of object, required)
  - `code` (`accounts-browser-extension-config-extension-events-timeseries.response.413.errors.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-extension-events-timeseries.response.413.errors.message`; string, optional)
- `messages` (`accounts-browser-extension-config-extension-events-timeseries.response.413.messages`; array of object, required)
  - `code` (`accounts-browser-extension-config-extension-events-timeseries.response.413.messages.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-extension-events-timeseries.response.413.messages.message`; string, optional)
- `result` (`accounts-browser-extension-config-extension-events-timeseries.response.413.result`; object, required, nullable)
- `success` (`accounts-browser-extension-config-extension-events-timeseries.response.413.success`; boolean, required)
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

- `errors` (`accounts-browser-extension-config-extension-events-timeseries.response.500.errors`; array of object, required)
  - `code` (`accounts-browser-extension-config-extension-events-timeseries.response.500.errors.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-extension-events-timeseries.response.500.errors.message`; string, optional)
- `messages` (`accounts-browser-extension-config-extension-events-timeseries.response.500.messages`; array of object, required)
  - `code` (`accounts-browser-extension-config-extension-events-timeseries.response.500.messages.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-extension-events-timeseries.response.500.messages.message`; string, optional)
- `result` (`accounts-browser-extension-config-extension-events-timeseries.response.500.result`; object, required, nullable)
- `success` (`accounts-browser-extension-config-extension-events-timeseries.response.500.success`; boolean, required)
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

- `errors` (`accounts-browser-extension-config-extension-events-timeseries.response.502.errors`; array of object, required)
  - `code` (`accounts-browser-extension-config-extension-events-timeseries.response.502.errors.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-extension-events-timeseries.response.502.errors.message`; string, optional)
- `messages` (`accounts-browser-extension-config-extension-events-timeseries.response.502.messages`; array of object, required)
  - `code` (`accounts-browser-extension-config-extension-events-timeseries.response.502.messages.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-extension-events-timeseries.response.502.messages.message`; string, optional)
- `result` (`accounts-browser-extension-config-extension-events-timeseries.response.502.result`; object, required, nullable)
- `success` (`accounts-browser-extension-config-extension-events-timeseries.response.502.success`; boolean, required)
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

- `errors` (`accounts-browser-extension-config-extension-events-timeseries.response.503.errors`; array of object, required)
  - `code` (`accounts-browser-extension-config-extension-events-timeseries.response.503.errors.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-extension-events-timeseries.response.503.errors.message`; string, optional)
- `messages` (`accounts-browser-extension-config-extension-events-timeseries.response.503.messages`; array of object, required)
  - `code` (`accounts-browser-extension-config-extension-events-timeseries.response.503.messages.code`; integer, optional)
  - `message` (`accounts-browser-extension-config-extension-events-timeseries.response.503.messages.message`; string, optional)
- `result` (`accounts-browser-extension-config-extension-events-timeseries.response.503.result`; object, required, nullable)
- `success` (`accounts-browser-extension-config-extension-events-timeseries.response.503.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/browser-extension/config/logs/extension-events/methods/timeseries/index.md
