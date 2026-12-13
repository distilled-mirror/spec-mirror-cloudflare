---
title: "Change Image Transformations setting"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Change Image Transformations setting

Path: API Reference › Zones › Image Resizing

`PATCH /zones/{zone_id}/settings/image_resizing`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/settings/image_resizing`

Sets the Image Transformations setting for a zone. Accepted values are `off`, `on`, `open`, and `latest`.

Accepted token permissions (at least one required): `Zone Settings Write`, `Workers Routes Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`zone-settings-change-image-resizing-setting.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `value` (`zone-settings-change-image-resizing-setting.value`; string, required) — Controls Image Resizing behavior: - "off": Feature disabled. - "on": Resizing is enabled for same-zone images only. - "open": Resizing is enabled for images from any origin. - "latest": Resizing is enabled for same-zone images using the latest version.
  - one of `"off"`, `"on"`, `"open"`, `"latest"`

## Example request

```json
{
  "value": "off"
}
```

## Code samples

### cf CLI

```cf
cf zones image-resizing edit \
    --value <value>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/zones/$ZONE_ID/settings/image_resizing \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"value":"off"}'
```

## Responses

### 200

Change Image Resizing setting response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "image_resizing",
    "value": "off"
  }
}
```

- `errors` (`zone-settings-change-image-resizing-setting.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zone-settings-change-image-resizing-setting.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-settings-change-image-resizing-setting.response.200.errors.message`; string, required)
- `messages` (`zone-settings-change-image-resizing-setting.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zone-settings-change-image-resizing-setting.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-settings-change-image-resizing-setting.response.200.messages.message`; string, required)
- `success` (`zone-settings-change-image-resizing-setting.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`zone-settings-change-image-resizing-setting.response.200.result`; object, optional) — Controls Cloudflare Image Resizing for the zone.
  - `editable` (`zone-settings-change-image-resizing-setting.response.200.result.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
    - one of `true`, `false`
  - `id` (`zone-settings-change-image-resizing-setting.response.200.result.id`; string, optional) — ID of the zone setting.
    - one of `"image_resizing"` · example: `"image_resizing"`
  - `modified_on` (`zone-settings-change-image-resizing-setting.response.200.result.modified_on`; string, optional, nullable) — last time this setting was modified.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `value` (`zone-settings-change-image-resizing-setting.response.200.result.value`; string, optional) — Controls Image Resizing behavior: - "off": Feature disabled. - "on": Resizing is enabled for same-zone images only. - "open": Resizing is enabled for images from any origin. - "latest": Resizing is enabled for same-zone images using the latest version.
    - one of `"off"`, `"on"`, `"open"`, `"latest"`

### 4XX

Change Image Resizing setting response failure.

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

- `errors` (`zone-settings-change-image-resizing-setting.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zone-settings-change-image-resizing-setting.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zone-settings-change-image-resizing-setting.response.4XX.result`; object, required, nullable)
- `success` (`zone-settings-change-image-resizing-setting.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zones/image-resizing/methods/edit/index.md
