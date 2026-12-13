---
title: "Get Transformations configuration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Transformations configuration

Path: API Reference › Zones › Transformations Config

`GET /zones/{zone_id}/settings/transformations_config`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/settings/transformations_config`

Returns the combined Transformations configuration for a zone, including the transformations
toggle, allowed origins, and C2PA signing settings in a single response.

Accepted token permissions (at least one required): `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Zone Settings Write`, `Zone Settings Read`, `Workers Routes Write`, `Workers Routes Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`zone-settings-get-transformations-config.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf zones transformations-config get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/settings/transformations_config \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Get Transformations configuration response.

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

- `errors` (`zone-settings-get-transformations-config.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zone-settings-get-transformations-config.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-settings-get-transformations-config.response.200.errors.message`; string, required)
- `messages` (`zone-settings-get-transformations-config.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zone-settings-get-transformations-config.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-settings-get-transformations-config.response.200.messages.message`; string, required)
- `success` (`zone-settings-get-transformations-config.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`zone-settings-get-transformations-config.response.200.result`; object, optional) — Combined view of Transformations, Allowed Origins, and C2PA settings for a zone.
  - `editable` (`zone-settings-get-transformations-config.response.200.result.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
    - one of `true`, `false`
  - `id` (`zone-settings-get-transformations-config.response.200.result.id`; string, optional) — ID of the zone setting.
    - one of `"transformations_config"` · example: `"transformations_config"`
  - `modified_on` (`zone-settings-get-transformations-config.response.200.result.modified_on`; string, optional, nullable) — last time this setting was modified.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `value` (`zone-settings-get-transformations-config.response.200.result.value`; object, optional) — Combined configuration value for Transformations. All fields are optional on PATCH; omitted fields are left unchanged.
    - `allowed_origins` (`zone-settings-get-transformations-config.response.200.result.value.allowed_origins`; string, optional) — Comma-separated list of allowed origin domains for image and video transformations. Use "*" to allow all origins (default).
      - example: `"example.com,cdn.example.com"`
    - `c2pa` (`zone-settings-get-transformations-config.response.200.result.value.c2pa`; string, optional) — Whether C2PA signing is enabled for image transformations.
      - one of `"off"`, `"on"`
    - `transformations` (`zone-settings-get-transformations-config.response.200.result.value.transformations`; string, optional) — Controls Image Transformations behavior: - "off": Feature disabled. - "on": Transformations enabled for same-zone images only. - "open": Transformations enabled for images from any origin. - "latest": Transformations enabled using the latest version.
      - one of `"off"`, `"on"`, `"open"`, `"latest"`

### 4XX

Get Transformations configuration response failure.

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

- `errors` (`zone-settings-get-transformations-config.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zone-settings-get-transformations-config.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zone-settings-get-transformations-config.response.4XX.result`; object, required, nullable)
- `success` (`zone-settings-get-transformations-config.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zones/transformations-config/methods/get/index.md
