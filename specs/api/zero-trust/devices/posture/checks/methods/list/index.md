---
title: "List posture checks for a device"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List posture checks for a device

Path: API Reference › Zero Trust › Devices › Posture › Checks

`GET /accounts/{account_id}/devices/physical-devices/{device_id}/posture/check`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/devices/physical-devices/{device_id}/posture/check`

Lists the current posture check results of a device.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`list-device-posture-checks.path.account_id`; string, required)
- `device_id` (`list-device-posture-checks.path.device_id`; string, required) — Device ID.

## Query parameters

- `posture_category` (`list-device-posture-checks.query.posture_category`; string, optional) — Category of posture rules to return. `client` returns WARP client checks, `integration` returns third-party service provider integration checks.
  - one of `"client"`, `"integration"` · default: `"client"`
- `platform` (`list-device-posture-checks.query.platform`; boolean, optional) — When `true`, omits rules whose `match` platforms do not include the device's platform. Has no effect when `enrich` is `false`.
  - default: `false`
- `enrich` (`list-device-posture-checks.query.enrich`; boolean, optional) — When `false`, skips the Access and Gateway policy lookups: items omit `access` and `gateway`, and `platform` has no effect.
  - default: `true`
- `page` (`list-device-posture-checks.query.page`; integer, optional) — The page number of the response.
  - minimum: `1` · default: `1`
- `per_page` (`list-device-posture-checks.query.per_page`; integer, optional) — The maximum number of posture checks to return in a single response.
  - minimum: `1` · default: `10`

## Code samples

### cf CLI

```cf
cf zero-trust devices posture checks list \
    --device-id <device-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/devices/physical-devices/$DEVICE_ID/posture/check \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Returns a list of posture checks.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "access": [],
      "check": {
        "exists": true,
        "path": "/tmp/foo"
      },
      "description": "",
      "device_id": "accbb67d-0b9c-4644-85b7-95346e626554",
      "gateway": [],
      "input": {
        "exists": true,
        "path": "/tmp/foo"
      },
      "registration_id": "fed4c453-85be-4d88-9748-705b1dfc197d",
      "rule_id": "b55b6cab-a0dc-4c52-853a-5d901f46597e",
      "rule_name": "/tmp/foo exists",
      "schedule": "5m",
      "success": true,
      "timestamp": "2025-03-11T09:28:27.668Z",
      "type": "file",
      "user_email": "bob@example.org"
    }
  ],
  "result_info": {
    "count": 0,
    "page": 0,
    "per_page": 0,
    "total_count": 0,
    "total_pages": 0
  },
  "success": true
}
```

- `result` (`list-device-posture-checks.response.200.result`; array of object, required)
  - `device_id` (`list-device-posture-checks.response.200.result.device_id`; string, required) — Device ID.
  - `registration_id` (`list-device-posture-checks.response.200.result.registration_id`; string, required) — Registration ID.
  - `rule_id` (`list-device-posture-checks.response.200.result.rule_id`; string, required) — Posture rule ID.
  - `rule_name` (`list-device-posture-checks.response.200.result.rule_name`; string, required) — Posture rule name.
  - `success` (`list-device-posture-checks.response.200.result.success`; boolean, required) — Whether the device passes the posture rule.
  - `type` (`list-device-posture-checks.response.200.result.type`; string, required) — Posture rule type.
  - `user_email` (`list-device-posture-checks.response.200.result.user_email`; string, required) — Email of the user the registration belongs to.
  - `access` (`list-device-posture-checks.response.200.result.access`; array of string, optional) — IDs of Access policies that use the posture rule. Omitted when `enrich` is `false`.
  - `check` (`list-device-posture-checks.response.200.result.check`; object, optional) — Values reported by the device or integration.
  - `description` (`list-device-posture-checks.response.200.result.description`; string, optional) — Posture rule description.
  - `error` (`list-device-posture-checks.response.200.result.error`; string, optional) — Why the check failed, e.g. `Rule was not checked` or `Check expired.`
  - `gateway` (`list-device-posture-checks.response.200.result.gateway`; array of string, optional) — IDs of Gateway rules that use the posture rule. Omitted when `enrich` is `false`.
  - `input` (`list-device-posture-checks.response.200.result.input`; object, optional) — Posture rule definition.
  - `schedule` (`list-device-posture-checks.response.200.result.schedule`; string, optional) — The interval used for running the posture rule.
  - `timestamp` (`list-device-posture-checks.response.200.result.timestamp`; string, optional) — When the check result was uploaded.
- `result_info` (`list-device-posture-checks.response.200.result_info`; object, required) — Page-based pagination metadata.
  - `count` (`list-device-posture-checks.response.200.result_info.count`; integer, required) — Number of posture checks in this response.
  - `page` (`list-device-posture-checks.response.200.result_info.page`; integer, required) — Current page number.
  - `per_page` (`list-device-posture-checks.response.200.result_info.per_page`; integer, required) — Requested page size.
  - `total_count` (`list-device-posture-checks.response.200.result_info.total_count`; integer, required) — Total number of posture checks across all pages.
  - `total_pages` (`list-device-posture-checks.response.200.result_info.total_pages`; integer, required) — Total number of pages.
- `success` (`list-device-posture-checks.response.200.success`; boolean, required) — Whether the API call was successful.
- `errors` (`list-device-posture-checks.response.200.errors`; array of object, optional)
  - example: `[]`
  - `code` (`list-device-posture-checks.response.200.errors.code`; integer, required)
  - `message` (`list-device-posture-checks.response.200.errors.message`; string, required)
- `messages` (`list-device-posture-checks.response.200.messages`; array of object, optional)
  - example: `[]`
  - `code` (`list-device-posture-checks.response.200.messages.code`; integer, required)
  - `message` (`list-device-posture-checks.response.200.messages.message`; string, required)

### 4XX

Client error response.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`list-device-posture-checks.response.4XX.errors`; array of object, required)
  - `code` (`list-device-posture-checks.response.4XX.errors.code`; integer, required)
  - `message` (`list-device-posture-checks.response.4XX.errors.message`; string, required)
- `success` (`list-device-posture-checks.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/devices/posture/checks/methods/list/index.md
