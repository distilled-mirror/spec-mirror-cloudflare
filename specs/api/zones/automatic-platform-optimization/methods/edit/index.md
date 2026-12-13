---
title: "Change Automatic Platform Optimization setting"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Change Automatic Platform Optimization setting

Path: API Reference › Zones › Automatic Platform Optimization

`PATCH /zones/{zone_id}/settings/automatic_platform_optimization`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/settings/automatic_platform_optimization`

Automatic Platform Optimization (APO) for WordPress is a performance feature that serves your
WordPress site from Cloudflare's edge network, reducing load times for visitors.
Refer to the APO documentation for more information.
When an APO configuration already exists, fields omitted from an object `value` keep their current value, except `recheck`, which is false unless the request sends it. Setting `value` to `"off"` disables APO but keeps the detected zone/site/plugin facts.
On the first write for a zone (no existing configuration) an object `value` must include `enabled`, `cf`, `wordpress` and `wp_plugin`; otherwise the request fails with error 1023. `"off"` is a no-op when no configuration exists.

Accepted token permissions (at least one required): `Zone Settings Write`, `Workers Routes Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`zone-settings-change-automatic-platform-optimization-setting.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `value` (`zone-settings-change-automatic-platform-optimization-setting.value`; speed\_automatic\_platform\_optimization\_patch\_value, required) — Configuration for Automatic Platform Optimization (APO) for WordPress. Set to "off" to disable, or provide an object to configure APO settings. When an APO configuration already exists, fields omitted from the object keep their current value, and "off" disables APO without erasing the detected zone/site/plugin facts. On the first write for a zone (no existing configuration) an object must include `enabled`, `cf`, `wordpress` and `wp_plugin`; otherwise the request fails with error 1023 and no configuration is created. Setting "off" when no configuration exists is a no-op.
  - one of the following:
    - `string`: one of `"off"` — Disable Automatic Platform Optimization. On a zone with no APO configuration this is a no-op.
    - `object`
      - `cache_by_device_type` (`zone-settings-change-automatic-platform-optimization-setting.value.2.cache_by_device_type`; boolean, optional) — Whether to cache by device type.
        - example: `false`
      - `cf` (`zone-settings-change-automatic-platform-optimization-setting.value.2.cf`; boolean, optional) — Whether the zone is proxied through Cloudflare.
        - example: `true`
      - `enabled` (`zone-settings-change-automatic-platform-optimization-setting.value.2.enabled`; boolean, optional) — Whether APO is enabled.
        - example: `true`
      - `hostnames` (`zone-settings-change-automatic-platform-optimization-setting.value.2.hostnames`; array of string, optional) — List of hostnames where APO is active.
        - example: `["www.example.com"]`
      - `recheck` (`zone-settings-change-automatic-platform-optimization-setting.value.2.recheck`; boolean, optional) — Whether to recheck WordPress and plugin detection. When an APO configuration already exists, an omitted `recheck` is false, not its stored value.
        - example: `false`
      - `wordpress` (`zone-settings-change-automatic-platform-optimization-setting.value.2.wordpress`; boolean, optional) — Whether the site is a WordPress site.
        - example: `true`
      - `wp_plugin` (`zone-settings-change-automatic-platform-optimization-setting.value.2.wp_plugin`; boolean, optional) — Whether the Cloudflare WordPress plugin is installed.
        - example: `true`

## Example request

```json
{
  "value": "off"
}
```

## Code samples

### cf CLI

```cf
cf zones automatic-platform-optimization edit
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/zones/$ZONE_ID/settings/automatic_platform_optimization \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"value":"off"}'
```

## Responses

### 200

Change Automatic Platform Optimization setting response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "automatic_platform_optimization",
    "value": "off"
  }
}
```

- `errors` (`zone-settings-change-automatic-platform-optimization-setting.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zone-settings-change-automatic-platform-optimization-setting.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-settings-change-automatic-platform-optimization-setting.response.200.errors.message`; string, required)
- `messages` (`zone-settings-change-automatic-platform-optimization-setting.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zone-settings-change-automatic-platform-optimization-setting.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-settings-change-automatic-platform-optimization-setting.response.200.messages.message`; string, required)
- `success` (`zone-settings-change-automatic-platform-optimization-setting.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`zone-settings-change-automatic-platform-optimization-setting.response.200.result`; object, optional) — Controls Automatic Platform Optimization (APO) for WordPress.
  - `editable` (`zone-settings-change-automatic-platform-optimization-setting.response.200.result.editable`; boolean, optional) — Whether or not this setting can be modified for this zone (based on your Cloudflare plan level).
    - one of `true`, `false`
  - `id` (`zone-settings-change-automatic-platform-optimization-setting.response.200.result.id`; string, optional) — ID of the zone setting.
    - one of `"automatic_platform_optimization"` · example: `"automatic_platform_optimization"`
  - `modified_on` (`zone-settings-change-automatic-platform-optimization-setting.response.200.result.modified_on`; string, optional, nullable) — last time this setting was modified.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `value` (`zone-settings-change-automatic-platform-optimization-setting.response.200.result.value`; speed\_automatic\_platform\_optimization\_value, optional) — Configuration for Automatic Platform Optimization (APO) for WordPress. Set to "off" to disable, or provide an object to configure APO settings.
    - one of the following:
      - `string`: one of `"off"` — Disable Automatic Platform Optimization.
      - `object`
        - `cf` (`zone-settings-change-automatic-platform-optimization-setting.response.200.result.value.2.cf`; boolean, required) — Whether the zone is proxied through Cloudflare.
          - example: `true`
        - `enabled` (`zone-settings-change-automatic-platform-optimization-setting.response.200.result.value.2.enabled`; boolean, required) — Whether APO is enabled.
          - example: `true`
        - `wordpress` (`zone-settings-change-automatic-platform-optimization-setting.response.200.result.value.2.wordpress`; boolean, required) — Whether the site is a WordPress site.
          - example: `true`
        - `wp_plugin` (`zone-settings-change-automatic-platform-optimization-setting.response.200.result.value.2.wp_plugin`; boolean, required) — Whether the Cloudflare WordPress plugin is installed.
          - example: `true`
        - `cache_by_device_type` (`zone-settings-change-automatic-platform-optimization-setting.response.200.result.value.2.cache_by_device_type`; boolean, optional) — Whether to cache by device type.
          - example: `false`
        - `hostnames` (`zone-settings-change-automatic-platform-optimization-setting.response.200.result.value.2.hostnames`; array of string, optional) — List of hostnames where APO is active.
          - example: `["www.example.com"]`
        - `recheck` (`zone-settings-change-automatic-platform-optimization-setting.response.200.result.value.2.recheck`; boolean, optional) — Whether to recheck WordPress and plugin detection.
          - example: `false`

### 4XX

Change Automatic Platform Optimization setting response failure.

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

- `errors` (`zone-settings-change-automatic-platform-optimization-setting.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zone-settings-change-automatic-platform-optimization-setting.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zone-settings-change-automatic-platform-optimization-setting.response.4XX.result`; object, required, nullable)
- `success` (`zone-settings-change-automatic-platform-optimization-setting.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zones/automatic-platform-optimization/methods/edit/index.md
