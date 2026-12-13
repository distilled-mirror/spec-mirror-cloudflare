---
title: "Patch Smart Shield Settings"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Patch Smart Shield Settings

Path: API Reference › Smart Shield

`PATCH /zones/{zone_id}/smart_shield`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/smart_shield`

Set Smart Shield Settings.

Accepted token permissions (at least one required): `Zone Settings Write`, `Zone Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`smart-shield-patch-settings.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `cache_reserve` (`smart-shield-patch-settings.cache_reserve`; object, optional)
  - `value` (`smart-shield-patch-settings.cache_reserve.value`; string, optional) — Specifies the enablement value of Cache Reserve.
    - one of `"on"`, `"off"` · example: `"on"`
- `regional_tiered_cache` (`smart-shield-patch-settings.regional_tiered_cache`; object, optional)
  - `value` (`smart-shield-patch-settings.regional_tiered_cache.value`; string, optional) — Specifies the enablement value of Regional Tiered Cache.
    - one of `"on"`, `"off"` · example: `"on"`
- `smart_routing` (`smart-shield-patch-settings.smart_routing`; object, optional)
  - `value` (`smart-shield-patch-settings.smart_routing.value`; string, optional) — Specifies the enablement value of Smart Routing.
    - one of `"on"`, `"off"` · example: `"on"`
- `smart_tiered_cache` (`smart-shield-patch-settings.smart_tiered_cache`; object, optional)
  - `value` (`smart-shield-patch-settings.smart_tiered_cache.value`; string, optional) — Specifies the enablement value of Smart Tiered Cache.
    - one of `"on"`, `"off"` · example: `"on"`

## Example request

```json
{
  "smart_tiered_cache": {
    "value": "on"
  }
}
```

## Code samples

### cf CLI

```cf
cf smart-shield update
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/zones/$ZONE_ID/smart_shield \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"smart_tiered_cache":{"value":"on"}}'
```

## Responses

### 200

Smart Shield Settings response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "cache_reserve": {
      "editable": true,
      "id": "cache_reserve",
      "value": "off"
    },
    "regional_tiered_cache": {
      "editable": true,
      "id": "regional_tiered_cache",
      "value": "off"
    },
    "smart_routing": {
      "editable": true,
      "id": "smart_routing",
      "value": "off"
    },
    "smart_tiered_cache": {
      "editable": true,
      "id": "smart_tiered_cache",
      "modified_on": "2025-09-10T22:53:22.946098Z",
      "value": "on"
    }
  },
  "success": true
}
```

- `errors` (`smart-shield-patch-settings.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`smart-shield-patch-settings.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`smart-shield-patch-settings.response.200.errors.message`; string, required)
- `messages` (`smart-shield-patch-settings.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`smart-shield-patch-settings.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`smart-shield-patch-settings.response.200.messages.message`; string, required)
- `result` (`smart-shield-patch-settings.response.200.result`; object, required) — A consolidated object containing settings from multiple APIs for partial updates.
  - `cache_reserve` (`smart-shield-patch-settings.response.200.result.cache_reserve`; object, required)
    - `editable` (`smart-shield-patch-settings.response.200.result.cache_reserve.editable`; boolean, optional) — Whether the setting is editable.
      - example: `true`
    - `id` (`smart-shield-patch-settings.response.200.result.cache_reserve.id`; string, optional) — The id of the Cache Reserve setting.
      - example: `"cache_reserve"`
    - `value` (`smart-shield-patch-settings.response.200.result.cache_reserve.value`; string, optional) — Specifies the enablement value of Cache Reserve.
      - one of `"on"`, `"off"` · example: `"off"`
  - `regional_tiered_cache` (`smart-shield-patch-settings.response.200.result.regional_tiered_cache`; object, required)
    - `editable` (`smart-shield-patch-settings.response.200.result.regional_tiered_cache.editable`; boolean, optional) — Whether the setting is editable.
      - example: `true`
    - `id` (`smart-shield-patch-settings.response.200.result.regional_tiered_cache.id`; string, optional) — The id of the Regional Tiered Cache setting.
      - example: `"regional_tiered_cache"`
    - `value` (`smart-shield-patch-settings.response.200.result.regional_tiered_cache.value`; string, optional) — Specifies the enablement value of Regional Tiered Cache.
      - one of `"on"`, `"off"` · example: `"off"`
  - `smart_routing` (`smart-shield-patch-settings.response.200.result.smart_routing`; object, required)
    - `editable` (`smart-shield-patch-settings.response.200.result.smart_routing.editable`; boolean, optional) — Whether the setting is editable.
      - example: `true`
    - `id` (`smart-shield-patch-settings.response.200.result.smart_routing.id`; string, optional) — The id of the Smart Routing setting.
      - example: `"smart_routing"`
    - `value` (`smart-shield-patch-settings.response.200.result.smart_routing.value`; string, optional) — Specifies the enablement value of Argo Smart Routing.
      - one of `"on"`, `"off"` · example: `"off"`
  - `smart_tiered_cache` (`smart-shield-patch-settings.response.200.result.smart_tiered_cache`; object, required)
    - `editable` (`smart-shield-patch-settings.response.200.result.smart_tiered_cache.editable`; boolean, optional) — Whether the setting is editable.
      - example: `true`
    - `id` (`smart-shield-patch-settings.response.200.result.smart_tiered_cache.id`; string, optional) — The id of the Smart Tiered Cache setting.
      - example: `"smart_tiered_cache"`
    - `modified_on` (`smart-shield-patch-settings.response.200.result.smart_tiered_cache.modified_on`; string, optional) — The last time the setting was modified.
      - example: `"2025-09-10T22:53:22.946098Z"`
    - `value` (`smart-shield-patch-settings.response.200.result.smart_tiered_cache.value`; string, optional) — Specifies the enablement value of Tiered Cache.
      - one of `"on"`, `"off"` · example: `"on"`
- `success` (`smart-shield-patch-settings.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 500

Get Smart Shield Settings response failure.

#### Example

```json
{
  "errors": [
    {
      "code": 1137,
      "message": "Unable to process request. Internal error."
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`smart-shield-patch-settings.response.500.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `success` (`smart-shield-patch-settings.response.500.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `messages` (`smart-shield-patch-settings.response.500.messages`; array of object, optional)
  - example: `[]`
- `result` (`smart-shield-patch-settings.response.500.result`; object, optional, nullable)
  - one of `null`

### 502

Smart Shield Settings response failure.

#### Example

```json
{
  "errors": [
    {
      "code": 1016,
      "message": "Unable to update smart_tiered_cache."
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`smart-shield-patch-settings.response.502.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `success` (`smart-shield-patch-settings.response.502.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `messages` (`smart-shield-patch-settings.response.502.messages`; array of object, optional)
  - example: `[]`
- `result` (`smart-shield-patch-settings.response.502.result`; object, optional, nullable)
  - one of `null`

### 4XX

Patch Smart Shield Settings response failure.

#### Example

```json
{
  "errors": [
    {
      "code": 1035,
      "message": "Invalid value for smart_tiered_cache. Value must be 'on' or 'off'."
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`smart-shield-patch-settings.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `success` (`smart-shield-patch-settings.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `messages` (`smart-shield-patch-settings.response.4XX.messages`; array of object, optional)
  - example: `[]`
- `result` (`smart-shield-patch-settings.response.4XX.result`; object, optional, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/smart-shield/methods/update/index.md
