---
title: "Change Transformations configuration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Change Transformations configuration

Path: API Reference › Zones › Transformations Config

`PATCH /zones/{zone_id}/settings/transformations_config`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/settings/transformations_config`

Updates one or more fields of the combined Transformations configuration for a zone.
Omitted fields are left unchanged. The response always returns the full current state
of all three sub-settings.

Accepted token permissions (at least one required): `Zone Settings Write`, `Workers Routes Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`zone-settings-change-transformations-config.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `value` (`zone-settings-change-transformations-config.value`; object, required) — Combined configuration value for Transformations. All fields are optional on PATCH; omitted fields are left unchanged.
  - `allowed_origins` (`zone-settings-change-transformations-config.value.allowed_origins`; string, optional) — Comma-separated list of allowed origin domains for image and video transformations. Use "*" to allow all origins (default).
    - example: `"example.com,cdn.example.com"`
  - `c2pa` (`zone-settings-change-transformations-config.value.c2pa`; string, optional) — Whether C2PA signing is enabled for image transformations.
    - one of `"off"`, `"on"`
  - `transformations` (`zone-settings-change-transformations-config.value.transformations`; string, optional) — Controls Image Transformations behavior: - "off": Feature disabled. - "on": Transformations enabled for same-zone images only. - "open": Transformations enabled for images from any origin. - "latest": Transformations enabled using the latest version.
    - one of `"off"`, `"on"`, `"open"`, `"latest"`

## Example request

```json
{
  "value": {
    "allowed_origins": "example.com,cdn.example.com",
    "c2pa": "off",
    "transformations": "off"
  }
}
```

## Code samples

### cf CLI

```cf
cf zones transformations-config edit
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/zones/$ZONE_ID/settings/transformations_config \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"value":{}}'
```

## Responses

### 200

Change Transformations configuration response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "editable": true,
    "id": "transformations_config",
    "modified_on": "2014-01-01T05:20:00.12345Z",
    "value": {
      "allowed_origins": "example.com,cdn.example.com",
      "c2pa": "off",
      "transformations": "off"
    }
  }
}
```

- `errors` (`zone-settings-change-transformations-config.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zone-settings-change-transformations-config.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-settings-change-transformations-config.response.200.errors.message`; string, required)
- `messages` (`zone-settings-change-transformations-config.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zone-settings-change-transformations-config.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-settings-change-transformations-config.response.200.messages.message`; string, required)
- `success` (`zone-settings-change-transformations-config.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`zone-settings-change-transformations-config.response.200.result`; object, optional) — Combined view of Transformations, Allowed Origins, and C2PA settings for a zone.
  - `editable` (`zone-settings-change-transformations-config.response.200.result.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
    - one of `true`, `false`
  - `id` (`zone-settings-change-transformations-config.response.200.result.id`; string, optional) — ID of the zone setting.
    - one of `"transformations_config"` · example: `"transformations_config"`
  - `modified_on` (`zone-settings-change-transformations-config.response.200.result.modified_on`; string, optional, nullable) — last time this setting was modified.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `value` (`zone-settings-change-transformations-config.response.200.result.value`; object, optional) — Combined configuration value for Transformations. All fields are optional on PATCH; omitted fields are left unchanged.
    - `allowed_origins` (`zone-settings-change-transformations-config.response.200.result.value.allowed_origins`; string, optional) — Comma-separated list of allowed origin domains for image and video transformations. Use "*" to allow all origins (default).
      - example: `"example.com,cdn.example.com"`
    - `c2pa` (`zone-settings-change-transformations-config.response.200.result.value.c2pa`; string, optional) — Whether C2PA signing is enabled for image transformations.
      - one of `"off"`, `"on"`
    - `transformations` (`zone-settings-change-transformations-config.response.200.result.value.transformations`; string, optional) — Controls Image Transformations behavior: - "off": Feature disabled. - "on": Transformations enabled for same-zone images only. - "open": Transformations enabled for images from any origin. - "latest": Transformations enabled using the latest version.
      - one of `"off"`, `"on"`, `"open"`, `"latest"`

### 4XX

Change Transformations configuration response failure.

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": {},
  "success": false
}
```

- `errors` (`zone-settings-change-transformations-config.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zone-settings-change-transformations-config.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zone-settings-change-transformations-config.response.4XX.result`; object, required, nullable)
- `success` (`zone-settings-change-transformations-config.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zones/transformations-config/methods/edit/index.md
