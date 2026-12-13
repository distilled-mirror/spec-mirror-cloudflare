---
title: "Change Cloudflare Speed Brain setting"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Change Cloudflare Speed Brain setting

Path: API Reference › Zones › Speed Brain

`PATCH /zones/{zone_id}/settings/speed_brain`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/settings/speed_brain`

Speed Brain lets compatible browsers speculate on content which can be prefetched or preloaded, making website
navigation faster. Refer to the Cloudflare Speed Brain documentation for more information.

Accepted token permissions (at least one required): `Zone Settings Write`, `Workers Routes Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`zone-settings-change-speed-brain-setting.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `value` (`zone-settings-change-speed-brain-setting.value`; string, required) — Whether the feature is enabled or disabled.
  - one of `"on"`, `"off"`

## Example request

```json
{
  "value": "on"
}
```

## Code samples

### cf CLI

```cf
cf zones speed-brain edit \
    --value <value>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/zones/$ZONE_ID/settings/speed_brain \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"value":"on"}'
```

## Responses

### 200

Cloudflare Speed Brain setting response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "value": "string"
  }
}
```

- `errors` (`zone-settings-change-speed-brain-setting.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zone-settings-change-speed-brain-setting.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-settings-change-speed-brain-setting.response.200.errors.message`; string, required)
- `messages` (`zone-settings-change-speed-brain-setting.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zone-settings-change-speed-brain-setting.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-settings-change-speed-brain-setting.response.200.messages.message`; string, required)
- `success` (`zone-settings-change-speed-brain-setting.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`zone-settings-change-speed-brain-setting.response.200.result`; object, optional)
  - `editable` (`zone-settings-change-speed-brain-setting.response.200.result.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
    - one of `true`, `false`
  - `id` (`zone-settings-change-speed-brain-setting.response.200.result.id`; string, optional) — Identifier of the zone setting.
    - example: `"development_mode"`
  - `modified_on` (`zone-settings-change-speed-brain-setting.response.200.result.modified_on`; string, optional, nullable) — last time this setting was modified.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `value` (`zone-settings-change-speed-brain-setting.response.200.result.value`; string, optional) — Whether the feature is enabled or disabled. Defaults to "on" for Free plans, otherwise defaults to "off".

### 4XX

Change Cloudflare Speed Brain setting response failure.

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

- `errors` (`zone-settings-change-speed-brain-setting.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zone-settings-change-speed-brain-setting.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zone-settings-change-speed-brain-setting.response.4XX.result`; object, required, nullable)
- `success` (`zone-settings-change-speed-brain-setting.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zones/speed-brain/methods/edit/index.md
