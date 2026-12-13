---
title: "Update pay-per-use zone configuration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update pay-per-use zone configuration

Path: API Reference › Pay Per Use › Zones › Configuration

`PATCH /zones/{zone_id}/pay-per-use/configuration`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/pay-per-use/configuration`

Enables or disables an existing pay-per-use zone configuration. Omitting enabled leaves the zone unchanged. Enabling a disabled billable zone requires completed publisher Stripe onboarding, while non-billable zones do not; an already-enabled zone is not affected by later Stripe status changes. Disabling starts a disabled period immediately while existing accepted licenses remain active until the start of the next UTC month; re-enabling before expiry clears the schedule and restores those licenses.

Accepted token permissions (at least one required): `Zone Settings Write`, `Workers Routes Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`pay-per-crawl.patchPPUZoneConfiguration.path.zone_id`; string, required) — zone id

## Request body

_Required._

Pay-per-use zone configuration update

- `enabled` (`pay-per-crawl.patchPPUZoneConfiguration.enabled`; boolean, optional)

## Example request

```json
{
  "enabled": true
}
```

## Code samples

### cf CLI

```cf
cf pay-per-use zones configuration edit
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/zones/$ZONE_ID/pay-per-use/configuration \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

## Responses

### 200

OK

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "documentation_url": "string",
      "error_chain": [
        {
          "code": 0,
          "documentation_url": "string",
          "error_chain": [],
          "message": "string",
          "meta": {},
          "source": {
            "parameter": "string",
            "parameter_value_index": 0,
            "pointer": [
              "string"
            ]
          }
        }
      ],
      "message": "string",
      "meta": {},
      "source": {
        "parameter": "string",
        "parameter_value_index": 0,
        "pointer": [
          "string"
        ]
      }
    }
  ],
  "messages": [
    {
      "code": 0,
      "documentation_url": "string",
      "error_chain": [
        {
          "code": 0,
          "documentation_url": "string",
          "error_chain": [],
          "message": "string",
          "meta": {},
          "source": {
            "parameter": "string",
            "parameter_value_index": 0,
            "pointer": [
              "string"
            ]
          }
        }
      ],
      "message": "string",
      "meta": {},
      "source": {
        "parameter": "string",
        "parameter_value_index": 0,
        "pointer": [
          "string"
        ]
      }
    }
  ],
  "result": {
    "can_be_enabled": true,
    "disabled_at": "2019-08-24T14:15:22Z",
    "enabled": true,
    "expires_at": "2019-08-24T14:15:22Z"
  },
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

- `errors` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.errors`; array of object, optional)
  - `code` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.errors.documentation_url`; string, optional)
  - `error_chain` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.errors.error_chain`; array of object, optional)
    - `code` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.errors.error_chain.code`; integer, optional)
    - `documentation_url` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.errors.error_chain.documentation_url`; string, optional)
    - `error_chain` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.errors.error_chain.error_chain`; array of pay-per-crawl\_Msg, optional)
    - `message` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.errors.error_chain.message`; string, optional)
    - `meta` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.errors.error_chain.meta`; object, optional, nullable) — Meta object containing non-standard meta-information about the error. This field must be an object or null!
    - `source` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.errors.error_chain.source`; object, optional)
      - `parameter` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.errors.error_chain.source.parameter`; string, optional) — Parameter is a string indicating which URI query parameter caused the error.
      - `parameter_value_index` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.errors.error_chain.source.parameter_value_index`; integer, optional) — ParameterPosition indicates position of parameter value which caused the error, for cases when there are multiple values for the same parameter.
      - `pointer` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.errors.error_chain.source.pointer`; array of string, optional) — Pointer is a JSON Pointer [RFC6901] to the associated entity in the request document e.g. "/data" for a primary data object, or "/data/attributes/title" for a specific attribute.
  - `message` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.errors.message`; string, optional)
  - `meta` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.errors.meta`; object, optional, nullable) — Meta object containing non-standard meta-information about the error. This field must be an object or null!
  - `source` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.errors.source`; object, optional)
    - `parameter` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.errors.source.parameter`; string, optional) — Parameter is a string indicating which URI query parameter caused the error.
    - `parameter_value_index` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.errors.source.parameter_value_index`; integer, optional) — ParameterPosition indicates position of parameter value which caused the error, for cases when there are multiple values for the same parameter.
    - `pointer` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.errors.source.pointer`; array of string, optional) — Pointer is a JSON Pointer [RFC6901] to the associated entity in the request document e.g. "/data" for a primary data object, or "/data/attributes/title" for a specific attribute.
- `messages` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.messages`; array of object, optional)
  - `code` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.messages.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.messages.documentation_url`; string, optional)
  - `error_chain` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.messages.error_chain`; array of object, optional)
    - `code` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.messages.error_chain.code`; integer, optional)
    - `documentation_url` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.messages.error_chain.documentation_url`; string, optional)
    - `error_chain` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.messages.error_chain.error_chain`; array of pay-per-crawl\_Msg, optional)
    - `message` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.messages.error_chain.message`; string, optional)
    - `meta` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.messages.error_chain.meta`; object, optional, nullable) — Meta object containing non-standard meta-information about the error. This field must be an object or null!
    - `source` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.messages.error_chain.source`; object, optional)
      - `parameter` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.messages.error_chain.source.parameter`; string, optional) — Parameter is a string indicating which URI query parameter caused the error.
      - `parameter_value_index` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.messages.error_chain.source.parameter_value_index`; integer, optional) — ParameterPosition indicates position of parameter value which caused the error, for cases when there are multiple values for the same parameter.
      - `pointer` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.messages.error_chain.source.pointer`; array of string, optional) — Pointer is a JSON Pointer [RFC6901] to the associated entity in the request document e.g. "/data" for a primary data object, or "/data/attributes/title" for a specific attribute.
  - `message` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.messages.message`; string, optional)
  - `meta` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.messages.meta`; object, optional, nullable) — Meta object containing non-standard meta-information about the error. This field must be an object or null!
  - `source` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.messages.source`; object, optional)
    - `parameter` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.messages.source.parameter`; string, optional) — Parameter is a string indicating which URI query parameter caused the error.
    - `parameter_value_index` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.messages.source.parameter_value_index`; integer, optional) — ParameterPosition indicates position of parameter value which caused the error, for cases when there are multiple values for the same parameter.
    - `pointer` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.messages.source.pointer`; array of string, optional) — Pointer is a JSON Pointer [RFC6901] to the associated entity in the request document e.g. "/data" for a primary data object, or "/data/attributes/title" for a specific attribute.
- `result` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.result`; object, optional)
  - `can_be_enabled` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.result.can_be_enabled`; boolean, required)
  - `disabled_at` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.result.disabled_at`; string, required, nullable) — The start of the current disabled period after an enabled zone is disabled directly or by eligibility revocation. Null before the first disabled period and while enabled. Restoring eligibility alone does not clear it.
    - format: `date-time`
  - `enabled` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.result.enabled`; boolean, required)
  - `expires_at` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.result.expires_at`; string, required, nullable) — The exclusive end of the zone-level grace period. Existing agreements remain usable until this time while the zone is disabled. Null while enabled or when a disabled zone has no grace period.
    - format: `date-time`
- `result_info` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.result_info`; object, optional)
  - `count` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.result_info.count`; integer, optional)
  - `page` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.result_info.page`; integer, optional)
  - `per_page` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.result_info.per_page`; integer, optional)
  - `total_count` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.result_info.total_count`; integer, optional)
  - `total_pages` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.result_info.total_pages`; integer, optional) — TotalPages is a pointer so that if TotalPages == 0 we return that there are indeed 0 pages. omitempty would have removed the field otherwise. This is important as a customer may be relying on always reading this property and it should not be absent just because it is 0, only absent if a value is never provided.
- `success` (`pay-per-crawl.patchPPUZoneConfiguration.response.200.success`; boolean, optional)

### 400

Bad Request

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "documentation_url": "string",
      "error": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`pay-per-crawl.patchPPUZoneConfiguration.response.400.errors`; array of object, optional)
  - `code` (`pay-per-crawl.patchPPUZoneConfiguration.response.400.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.patchPPUZoneConfiguration.response.400.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.patchPPUZoneConfiguration.response.400.errors.error`; string, optional)
  - `source` (`pay-per-crawl.patchPPUZoneConfiguration.response.400.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.patchPPUZoneConfiguration.response.400.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.patchPPUZoneConfiguration.response.400.result`; object, optional, nullable)
- `success` (`pay-per-crawl.patchPPUZoneConfiguration.response.400.success`; boolean, optional)

### 403

Forbidden

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "documentation_url": "string",
      "error": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`pay-per-crawl.patchPPUZoneConfiguration.response.403.errors`; array of object, optional)
  - `code` (`pay-per-crawl.patchPPUZoneConfiguration.response.403.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.patchPPUZoneConfiguration.response.403.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.patchPPUZoneConfiguration.response.403.errors.error`; string, optional)
  - `source` (`pay-per-crawl.patchPPUZoneConfiguration.response.403.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.patchPPUZoneConfiguration.response.403.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.patchPPUZoneConfiguration.response.403.result`; object, optional, nullable)
- `success` (`pay-per-crawl.patchPPUZoneConfiguration.response.403.success`; boolean, optional)

### 404

Not Found

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "documentation_url": "string",
      "error": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`pay-per-crawl.patchPPUZoneConfiguration.response.404.errors`; array of object, optional)
  - `code` (`pay-per-crawl.patchPPUZoneConfiguration.response.404.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.patchPPUZoneConfiguration.response.404.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.patchPPUZoneConfiguration.response.404.errors.error`; string, optional)
  - `source` (`pay-per-crawl.patchPPUZoneConfiguration.response.404.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.patchPPUZoneConfiguration.response.404.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.patchPPUZoneConfiguration.response.404.result`; object, optional, nullable)
- `success` (`pay-per-crawl.patchPPUZoneConfiguration.response.404.success`; boolean, optional)

### 409

Conflict

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "documentation_url": "string",
      "error": "string",
      "source": {
        "pointer": "string"
      }
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`pay-per-crawl.patchPPUZoneConfiguration.response.409.errors`; array of object, optional)
  - `code` (`pay-per-crawl.patchPPUZoneConfiguration.response.409.errors.code`; integer, optional)
  - `documentation_url` (`pay-per-crawl.patchPPUZoneConfiguration.response.409.errors.documentation_url`; string, optional)
  - `error` (`pay-per-crawl.patchPPUZoneConfiguration.response.409.errors.error`; string, optional)
  - `source` (`pay-per-crawl.patchPPUZoneConfiguration.response.409.errors.source`; object, optional)
    - `pointer` (`pay-per-crawl.patchPPUZoneConfiguration.response.409.errors.source.pointer`; string, optional)
- `result` (`pay-per-crawl.patchPPUZoneConfiguration.response.409.result`; object, optional, nullable)
- `success` (`pay-per-crawl.patchPPUZoneConfiguration.response.409.success`; boolean, optional)


Source: https://docs.cf-api-docs.workers.dev/api/pay-per-use/zones/configuration/methods/edit/index.md
