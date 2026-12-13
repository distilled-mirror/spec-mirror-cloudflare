---
title: "Update an App Config"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update an App Config

Path: API Reference › Magic Transit › Sites › App Configuration

`PUT /accounts/{account_id}/magic/sites/{site_id}/app_configs/{app_config_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/sites/{site_id}/app_configs/{app_config_id}`

Updates an App Config for a site

Accepted token permissions (at least one required): `Magic WAN Write`, `Magic Transit Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`magic-site-app-configs-update-app-config.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `site_id` (`magic-site-app-configs-update-app-config.path.site_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `app_config_id` (`magic-site-app-configs-update-app-config.path.app_config_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `account_app_id` (`magic-site-app-configs-update-app-config.account_app_id`; string, optional) — Magic account app ID.
  - example: `"ac60d3d0435248289d446cedd870bcf4"`
- `breakout` (`magic-site-app-configs-update-app-config.breakout`; boolean, optional) — Whether to breakout traffic to the app's endpoints directly. Null preserves default behavior.
  - example: `true`
- `managed_app_id` (`magic-site-app-configs-update-app-config.managed_app_id`; string, optional) — Managed app ID.
  - example: `"cloudflare"`
- `preferred_wans` (`magic-site-app-configs-update-app-config.preferred_wans`; array of string, optional) — WAN interfaces to prefer over default WANs, highest-priority first. Can only be specified for breakout rules (breakout must be true).
  - maxLength: `32`
- `priority` (`magic-site-app-configs-update-app-config.priority`; integer, optional) — Priority of traffic. 0 is default, anything greater is prioritized. (Currently only 0 and 1 are supported)
  - maximum: `1` · minimum: `0`

## Example request

```json
{
  "account_app_id": "ac60d3d0435248289d446cedd870bcf4",
  "breakout": true,
  "managed_app_id": "cloudflare",
  "preferred_wans": [
    "023e105f4ecef8ad9ca31a8372d0c353"
  ],
  "priority": 1
}
```

## Code samples

### cf CLI

```cf
cf magic-transit sites app-configuration update <app-config-id> \
    --site-id <site-id>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/sites/$SITE_ID/app_configs/$APP_CONFIG_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"account_app_id":"ac60d3d0435248289d446cedd870bcf4","breakout":true,"managed_app_id":"cloudflare"}'
```

## Responses

### 200

Update Site App Config response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "breakout": true,
    "id": "023e105f4ecef8ad9ca31a8372d0c353",
    "preferred_wans": [
      "023e105f4ecef8ad9ca31a8372d0c353"
    ],
    "priority": 1,
    "site_id": "023e105f4ecef8ad9ca31a8372d0c353",
    "account_app_id": "ac60d3d0435248289d446cedd870bcf4"
  },
  "success": true
}
```

- `errors` (`magic-site-app-configs-update-app-config.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`magic-site-app-configs-update-app-config.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-site-app-configs-update-app-config.response.200.errors.message`; string, required)
- `messages` (`magic-site-app-configs-update-app-config.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`magic-site-app-configs-update-app-config.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-site-app-configs-update-app-config.response.200.messages.message`; string, required)
- `result` (`magic-site-app-configs-update-app-config.response.200.result`; magic\_app\_config, required) — Traffic decision configuration for an app.
  - `id` (`magic-site-app-configs-update-app-config.response.200.result.id`; string, required) — Identifier
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `site_id` (`magic-site-app-configs-update-app-config.response.200.result.site_id`; string, required) — Identifier
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `breakout` (`magic-site-app-configs-update-app-config.response.200.result.breakout`; boolean, optional) — Whether to breakout traffic to the app's endpoints directly. Null preserves default behavior.
    - example: `true`
  - `preferred_wans` (`magic-site-app-configs-update-app-config.response.200.result.preferred_wans`; array of string, optional) — WAN interfaces to prefer over default WANs, highest-priority first. Can only be specified for breakout rules (breakout must be true).
    - maxLength: `32`
  - `priority` (`magic-site-app-configs-update-app-config.response.200.result.priority`; integer, optional) — Priority of traffic. 0 is default, anything greater is prioritized. (Currently only 0 and 1 are supported)
    - maximum: `1` · minimum: `0`
  - and one of the following:
    - `Account App`
      - `account_app_id` (`magic-site-app-configs-update-app-config.response.200.result.1.account_app_id`; string, required) — Magic account app ID.
        - example: `"ac60d3d0435248289d446cedd870bcf4"`
    - `Managed App`
      - `managed_app_id` (`magic-site-app-configs-update-app-config.response.200.result.2.managed_app_id`; string, required) — Managed app ID.
        - example: `"cloudflare"`
- `success` (`magic-site-app-configs-update-app-config.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Update Site App Config response failure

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

- `errors` (`magic-site-app-configs-update-app-config.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`magic-site-app-configs-update-app-config.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`magic-site-app-configs-update-app-config.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`magic-site-app-configs-update-app-config.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/sites/app-configuration/methods/update/index.md
