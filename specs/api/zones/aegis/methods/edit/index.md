---
title: "Change aegis setting"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Change aegis setting

Path: API Reference › Zones › Aegis

`PATCH /zones/{zone_id}/settings/aegis`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/settings/aegis`

Aegis provides dedicated egress IPs (from Cloudflare to your origin) for your layer 7 WAF and CDN services. The egress IPs are reserved exclusively for your account so that you can increase your origin security by only allowing traffic from a small list of IP addresses.

Send a `value` with every request:

- `enabled: false` turns Aegis off and removes its `pool_id`, whatever else the request sets.
- A `pool_id` sets the pool, which must belong to your account. Send `enabled: true` with it. Currently a `pool_id` without `enabled` also turns Aegis on while it's off, but don't rely on that: it may be rejected in the future.
- A request without `pool_id` is rejected unless it sends `enabled: false` to turn Aegis off.

Accepted token permissions (at least one required): `Zone Settings Write`, `Zone Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`zone-cache-settings-change-aegis-setting.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `value` (`zone-cache-settings-change-aegis-setting.value`; object, required) — Value of the zone setting.
  - `enabled` (`zone-cache-settings-change-aegis-setting.value.enabled`; boolean, optional) — Whether the feature is enabled or not.
  - `pool_id` (`zone-cache-settings-change-aegis-setting.value.pool_id`; string, optional) — Egress pool id which refers to a grouping of dedicated egress IPs through which Cloudflare will connect to origin.
    - example: `"pool-id"`

## Example request

```json
{
  "value": {
    "enabled": true,
    "pool_id": "pool-id"
  }
}
```

## Code samples

### cf CLI

```cf
cf zones aegis edit
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/zones/$ZONE_ID/settings/aegis \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"value":{}}'
```

## Responses

### 200

Change aegis setting response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "editable": true,
    "id": "aegis",
    "modified_on": "2014-01-01T05:20:00.12345Z",
    "value": {
      "enabled": true,
      "pool_id": "pool-id"
    }
  }
}
```

- `errors` (`zone-cache-settings-change-aegis-setting.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zone-cache-settings-change-aegis-setting.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-cache-settings-change-aegis-setting.response.200.errors.message`; string, required)
- `messages` (`zone-cache-settings-change-aegis-setting.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zone-cache-settings-change-aegis-setting.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zone-cache-settings-change-aegis-setting.response.200.messages.message`; string, required)
- `success` (`zone-cache-settings-change-aegis-setting.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`zone-cache-settings-change-aegis-setting.response.200.result`; object, optional) — Aegis provides dedicated egress IPs (from Cloudflare to your origin) for your layer 7 WAF and CDN services. The egress IPs are reserved exclusively for your account so that you can increase your origin security by only allowing traffic from a small list of IP addresses.
  - `id` (`zone-cache-settings-change-aegis-setting.response.200.result.id`; string, required) — ID of the zone setting.
    - one of `"aegis"` · example: `"aegis"`
  - `modified_on` (`zone-cache-settings-change-aegis-setting.response.200.result.modified_on`; string, optional, nullable) — Last time this setting was modified.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `value` (`zone-cache-settings-change-aegis-setting.response.200.result.value`; object, optional) — Value of the zone setting.
    - `enabled` (`zone-cache-settings-change-aegis-setting.response.200.result.value.enabled`; boolean, optional) — Whether the feature is enabled or not.
    - `pool_id` (`zone-cache-settings-change-aegis-setting.response.200.result.value.pool_id`; string, optional) — Egress pool id which refers to a grouping of dedicated egress IPs through which Cloudflare will connect to origin.
      - example: `"pool-id"`

### 4XX

Change aegis setting response failure.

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
  "result": null,
  "success": false
}
```

- `errors` (`zone-cache-settings-change-aegis-setting.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zone-cache-settings-change-aegis-setting.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zone-cache-settings-change-aegis-setting.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zone-cache-settings-change-aegis-setting.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zones/aegis/methods/edit/index.md
