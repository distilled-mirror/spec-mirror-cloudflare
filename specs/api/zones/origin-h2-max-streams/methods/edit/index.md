---
title: "Change Origin H2 Max Streams Setting"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Change Origin H2 Max Streams Setting

Path: API Reference › Zones › Origin H2 Max Streams

`PATCH /zones/{zone_id}/settings/origin_h2_max_streams`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/settings/origin_h2_max_streams`

Origin H2 Max Streams configures the max number of concurrent requests that Cloudflare will send within the same connection when communicating with the origin server, if the origin supports it. Note that if your origin does not support H2 multiplexing, 5xx errors may be observed, particularly 520s. Also note that the default value is `100` for all plan types except Enterprise where it is `1`. `1` means that H2 multiplexing is disabled.

Accepted token permissions (at least one required): `Zone Settings Write`, `Zone Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`zone-cache-settings-change-origin-h2-max-streams-setting.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `value` (`zone-cache-settings-change-origin-h2-max-streams-setting.value`; integer, required) — Value of the Origin H2 Max Streams Setting.
  - maximum: `1000` · minimum: `1` · example: `50`

## Example request

```json
{
  "value": 50
}
```

## Code samples

### cf CLI

```cf
cf zones origin-h2-max-streams edit \
    --value <value>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/zones/$ZONE_ID/settings/origin_h2_max_streams \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"value":50}'
```

## Responses

### 200

Change Origin H2 Max Streams setting response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "editable": true,
    "id": "origin_h2_max_streams",
    "value": 50
  },
  "success": true
}
```

- `errors` (`zone-cache-settings-change-origin-h2-max-streams-setting.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zone-cache-settings-change-origin-h2-max-streams-setting.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-cache-settings-change-origin-h2-max-streams-setting.response.200.errors.message`; string, required)
- `messages` (`zone-cache-settings-change-origin-h2-max-streams-setting.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zone-cache-settings-change-origin-h2-max-streams-setting.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-cache-settings-change-origin-h2-max-streams-setting.response.200.messages.message`; string, required)
- `success` (`zone-cache-settings-change-origin-h2-max-streams-setting.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`zone-cache-settings-change-origin-h2-max-streams-setting.response.200.result`; object, optional) — Origin H2 Max Streams configures the max number of concurrent requests that Cloudflare will send within the same connection when communicating with the origin server, if the origin supports it. Note that if your origin does not support H2 multiplexing, 5xx errors may be observed, particularly 520s. Also note that the default value is `100` for all plan types except Enterprise where it is `1`. `1` means that H2 multiplexing is disabled.
  - `id` (`zone-cache-settings-change-origin-h2-max-streams-setting.response.200.result.id`; string, required) — Value of the zone setting.
    - one of `"origin_h2_max_streams"` · example: `"origin_h2_max_streams"`
  - `modified_on` (`zone-cache-settings-change-origin-h2-max-streams-setting.response.200.result.modified_on`; string, optional, nullable) — Last time this setting was modified.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `value` (`zone-cache-settings-change-origin-h2-max-streams-setting.response.200.result.value`; integer, optional) — Value of the Origin H2 Max Streams Setting.
    - maximum: `1000` · minimum: `1` · example: `50`

### 4XX

Change Origin H2 Max Streams response failure.

#### Example

```json
{
  "errors": [
    {
      "code": 12345,
      "message": "Some error message"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`zone-cache-settings-change-origin-h2-max-streams-setting.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zone-cache-settings-change-origin-h2-max-streams-setting.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zone-cache-settings-change-origin-h2-max-streams-setting.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zone-cache-settings-change-origin-h2-max-streams-setting.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zones/origin-h2-max-streams/methods/edit/index.md
