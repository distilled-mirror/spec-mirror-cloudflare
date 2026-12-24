---
title: "List posture logs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List posture logs

Path: API Reference › Zero Trust › Devices › Posture › Logs

`GET /accounts/{account_id}/devices/logs/posture`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/devices/logs/posture`

Lists posture check results reported by an account's devices, newest first.

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`list-device-posture-logs.path.account_id`; string, required)

## Query parameters

- `since` (`list-device-posture-logs.query.since`; string, required) — Start of the time range, in RFC 3339 format.
  - format: `date-time`
- `until` (`list-device-posture-logs.query.until`; string, required) — End of the time range, in RFC 3339 format.
  - format: `date-time`
- `device_id` (`list-device-posture-logs.query.device_id`; string, optional) — Filter by device ID or registration ID.
- `rule_id` (`list-device-posture-logs.query.rule_id`; string, optional) — Filter by posture rule ID.
- `os` (`list-device-posture-logs.query.os`; array of string, optional) — Filter by device operating system, e.g. `windows`, `mac`, `linux`, `android`, `ios` or `chromeos`. Repeat to match any of several.
- `result` (`list-device-posture-logs.query.result`; boolean, optional) — Filter by rule evaluation result. `true` returns passed evaluation, `false` failed evaluation.
- `page` (`list-device-posture-logs.query.page`; integer, optional) — The page number of the response.
  - minimum: `1` · default: `1`
- `per_page` (`list-device-posture-logs.query.per_page`; integer, optional) — The maximum number of posture logs to return in a single response.
  - minimum: `1` · default: `25`

## Code samples

### cf CLI

```cf
cf zero-trust devices posture logs list \
    --since <since> \
    --until <until>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/devices/logs/posture \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "since=$SINCE" \
    --url-query "until=$UNTIL"
```

## Responses

### 200

Returns a list of posture logs.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "device": {
        "device_type": "mac",
        "id": "4599bc42-8702-11ef-a48d-06d969f9b01b",
        "manufacturer": "",
        "model": "Mac14,2",
        "name": "My Laptop",
        "os_version": "13.0.0",
        "serial_number": "QQ4QLQ4630",
        "version": "2025.1.861"
      },
      "id": "73f64f3058b64cfbaa9cb79262cc6390",
      "posture": {
        "access_apps": {},
        "check": {
          "exists": true,
          "path": "/tmp/foo",
          "sha256": null,
          "thumbprint": null
        },
        "gateway_policies": [],
        "id": "b55b6cab-a0dc-4c52-853a-5d901f46597e",
        "input": {
          "exists": true,
          "path": "/tmp/foo"
        },
        "name": "/tmp/foo exists",
        "success": true,
        "type": "file"
      },
      "registration_id": "fed4c453-85be-4d88-9748-705b1dfc197d",
      "timestamp": "2025-03-11T09:28:31Z",
      "user": {
        "email": "bob@example.org",
        "id": "8e90093c-0d9b-5c2d-9cb3-7a781ce044d5",
        "name": ""
      }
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

- `errors` (`list-device-posture-logs.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`list-device-posture-logs.response.200.errors.code`; integer, required)
  - `message` (`list-device-posture-logs.response.200.errors.message`; string, required)
- `messages` (`list-device-posture-logs.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`list-device-posture-logs.response.200.messages.code`; integer, required)
  - `message` (`list-device-posture-logs.response.200.messages.message`; string, required)
- `result` (`list-device-posture-logs.response.200.result`; array of object, required)
  - `device` (`list-device-posture-logs.response.200.result.device`; object, required)
    - `device_type` (`list-device-posture-logs.response.200.result.device.device_type`; string, required) — Device operating system, e.g. `windows` or `mac`.
    - `id` (`list-device-posture-logs.response.200.result.device.id`; string, required) — Device ID.
    - `manufacturer` (`list-device-posture-logs.response.200.result.device.manufacturer`; string, required) — Device manufacturer.
    - `model` (`list-device-posture-logs.response.200.result.device.model`; string, required) — Device model.
    - `name` (`list-device-posture-logs.response.200.result.device.name`; string, required) — Device name.
    - `os_version` (`list-device-posture-logs.response.200.result.device.os_version`; string, required) — Operating system version.
    - `serial_number` (`list-device-posture-logs.response.200.result.device.serial_number`; string, required) — Device serial number.
    - `version` (`list-device-posture-logs.response.200.result.device.version`; string, required) — WARP client version.
  - `id` (`list-device-posture-logs.response.200.result.id`; string, required) — Posture log ID.
  - `posture` (`list-device-posture-logs.response.200.result.posture`; object, required)
    - `access_apps` (`list-device-posture-logs.response.200.result.posture.access_apps`; map of array\<string\>, required) — Access applications with policies that use the posture rule, keyed by application ID. Each value lists the IDs of those policies.
    - `check` (`list-device-posture-logs.response.200.result.posture.check`; object, required, nullable) — Values reported by the device or integration.
    - `gateway_policies` (`list-device-posture-logs.response.200.result.posture.gateway_policies`; array of string, required) — IDs of Gateway rules that use the posture rule.
    - `id` (`list-device-posture-logs.response.200.result.posture.id`; string, required) — Posture rule ID.
    - `input` (`list-device-posture-logs.response.200.result.posture.input`; object, required) — Posture rule definition.
    - `name` (`list-device-posture-logs.response.200.result.posture.name`; string, required) — Posture rule name.
    - `success` (`list-device-posture-logs.response.200.result.posture.success`; boolean, required) — Whether the device passed the posture rule.
    - `type` (`list-device-posture-logs.response.200.result.posture.type`; string, required) — Posture rule type.
  - `registration_id` (`list-device-posture-logs.response.200.result.registration_id`; string, required) — Registration ID.
  - `timestamp` (`list-device-posture-logs.response.200.result.timestamp`; string, required) — When the posture check was reported.
    - format: `date-time`
  - `user` (`list-device-posture-logs.response.200.result.user`; object, required)
    - `email` (`list-device-posture-logs.response.200.result.user.email`; string, required) — User email.
    - `id` (`list-device-posture-logs.response.200.result.user.id`; string, required) — User ID.
    - `name` (`list-device-posture-logs.response.200.result.user.name`; string, required) — User name.
- `result_info` (`list-device-posture-logs.response.200.result_info`; object, required) — Page-based pagination metadata.
  - `count` (`list-device-posture-logs.response.200.result_info.count`; integer, required) — Number of posture logs in this response.
  - `page` (`list-device-posture-logs.response.200.result_info.page`; integer, required) — Zero-based index of the returned page (the requested `page` minus 1).
  - `per_page` (`list-device-posture-logs.response.200.result_info.per_page`; integer, required) — The requested `per_page`, or `0` when it was not sent.
  - `total_count` (`list-device-posture-logs.response.200.result_info.total_count`; integer, required) — Same as `count`. The total across all pages is not computed.
- `success` (`list-device-posture-logs.response.200.success`; boolean, required) — Whether the API call was successful.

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

- `errors` (`list-device-posture-logs.response.4XX.errors`; array of object, required)
  - `code` (`list-device-posture-logs.response.4XX.errors.code`; integer, required)
  - `message` (`list-device-posture-logs.response.4XX.errors.message`; string, required)
- `success` (`list-device-posture-logs.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/devices/posture/logs/methods/list/index.md
