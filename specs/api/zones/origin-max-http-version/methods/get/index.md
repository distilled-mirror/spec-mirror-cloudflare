---
title: "Get Origin Max HTTP Version Setting"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Origin Max HTTP Version Setting

Path: API Reference › Zones › Origin Max HTTP Version

`GET /zones/{zone_id}/settings/origin_max_http_version`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/settings/origin_max_http_version`

Origin Max HTTP Setting Version sets the highest HTTP version Cloudflare will attempt to use with your origin. This setting allows Cloudflare to make HTTP/2 requests to your origin. (Refer to [Enable HTTP/2 to Origin](https://developers.cloudflare.com/cache/how-to/enable-http2-to-origin/), for more information.). The default value is "2" for all plan types except Enterprise where it is "1".

Accepted token permissions (at least one required): `Zone Settings Write`, `Zone Settings Read`, `Zone Read`, `Zone Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`zone-cache-settings-get-origin-max-http-version-setting.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf zones origin-max-http-version get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/settings/origin_max_http_version \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Get Origin Max HTTP Version setting response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "editable": true,
    "id": "origin_max_http_version",
    "value": "2"
  },
  "success": true
}
```

- `errors` (`zone-cache-settings-get-origin-max-http-version-setting.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zone-cache-settings-get-origin-max-http-version-setting.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-cache-settings-get-origin-max-http-version-setting.response.200.errors.message`; string, required)
- `messages` (`zone-cache-settings-get-origin-max-http-version-setting.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zone-cache-settings-get-origin-max-http-version-setting.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-cache-settings-get-origin-max-http-version-setting.response.200.messages.message`; string, required)
- `success` (`zone-cache-settings-get-origin-max-http-version-setting.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`zone-cache-settings-get-origin-max-http-version-setting.response.200.result`; object, optional) — Origin Max HTTP Setting Version sets the highest HTTP version Cloudflare will attempt to use with your origin. This setting allows Cloudflare to make HTTP/2 requests to your origin. (Refer to [Enable HTTP/2 to Origin](https://developers.cloudflare.com/cache/how-to/enable-http2-to-origin/), for more information.). The default value is "2" for all plan types except Enterprise where it is "1".
  - `id` (`zone-cache-settings-get-origin-max-http-version-setting.response.200.result.id`; string, required) — Value of the zone setting.
    - one of `"origin_max_http_version"` · example: `"origin_max_http_version"`
  - `modified_on` (`zone-cache-settings-get-origin-max-http-version-setting.response.200.result.modified_on`; string, optional, nullable) — Last time this setting was modified.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `value` (`zone-cache-settings-get-origin-max-http-version-setting.response.200.result.value`; string, optional) — Value of the Origin Max HTTP Version Setting.
    - one of `"2"`, `"1"`

### 4XX

Get Origin Max HTTP Version setting response failure.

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

- `errors` (`zone-cache-settings-get-origin-max-http-version-setting.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zone-cache-settings-get-origin-max-http-version-setting.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zone-cache-settings-get-origin-max-http-version-setting.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zone-cache-settings-get-origin-max-http-version-setting.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zones/origin-max-http-version/methods/get/index.md
