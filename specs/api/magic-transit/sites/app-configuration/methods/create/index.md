---
title: "Create a new App Config"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a new App Config

Path: API Reference › Magic Transit › Sites › App Configuration

`POST /accounts/{account_id}/magic/sites/{site_id}/app_configs`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/sites/{site_id}/app_configs`

Creates a new App Config for a site

Accepted token permissions (at least one required): `Magic WAN Write`, `Magic Transit Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`magic-site-app-configs-add-app-config.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `site_id` (`magic-site-app-configs-add-app-config.path.site_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `breakout` (`magic-site-app-configs-add-app-config.breakout`; boolean, optional) — Whether to breakout traffic to the app's endpoints directly. Null preserves default behavior.
  - example: `true`
- `preferred_wans` (`magic-site-app-configs-add-app-config.preferred_wans`; array of string, optional) — WAN interfaces to prefer over default WANs, highest-priority first. Can only be specified for breakout rules (breakout must be true).
  - maxLength: `32`
- `priority` (`magic-site-app-configs-add-app-config.priority`; integer, optional) — Priority of traffic. 0 is default, anything greater is prioritized. (Currently only 0 and 1 are supported)
  - maximum: `1` · minimum: `0`

And one of the following:

- `Account App`
  - `account_app_id` (`magic-site-app-configs-add-app-config.1.account_app_id`; string, required) — Magic account app ID.
    - example: `"ac60d3d0435248289d446cedd870bcf4"`
- `Managed App`
  - `managed_app_id` (`magic-site-app-configs-add-app-config.2.managed_app_id`; string, required) — Managed app ID.
    - example: `"cloudflare"`

## Example request

```json
{
  "account_app_id": "ac60d3d0435248289d446cedd870bcf4",
  "breakout": true,
  "preferred_wans": [
    "023e105f4ecef8ad9ca31a8372d0c353"
  ],
  "priority": 1
}
```

## Code samples

### cf CLI

```cf
cf magic-transit sites app-configuration create <site-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/sites/$SITE_ID/app_configs \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"breakout":true}'
```

## Responses

### 201

Create Site App Config response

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

- `errors` (`magic-site-app-configs-add-app-config.response.201.errors`; array of object, required)
  - example: `[]`
  - `code` (`magic-site-app-configs-add-app-config.response.201.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-site-app-configs-add-app-config.response.201.errors.message`; string, required)
- `messages` (`magic-site-app-configs-add-app-config.response.201.messages`; array of object, required)
  - example: `[]`
  - `code` (`magic-site-app-configs-add-app-config.response.201.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-site-app-configs-add-app-config.response.201.messages.message`; string, required)
- `result` (`magic-site-app-configs-add-app-config.response.201.result`; magic\_app\_config, required) — Traffic decision configuration for an app.
  - `id` (`magic-site-app-configs-add-app-config.response.201.result.id`; string, required) — Identifier
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `site_id` (`magic-site-app-configs-add-app-config.response.201.result.site_id`; string, required) — Identifier
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `breakout` (`magic-site-app-configs-add-app-config.response.201.result.breakout`; boolean, optional) — Whether to breakout traffic to the app's endpoints directly. Null preserves default behavior.
    - example: `true`
  - `preferred_wans` (`magic-site-app-configs-add-app-config.response.201.result.preferred_wans`; array of string, optional) — WAN interfaces to prefer over default WANs, highest-priority first. Can only be specified for breakout rules (breakout must be true).
    - maxLength: `32`
  - `priority` (`magic-site-app-configs-add-app-config.response.201.result.priority`; integer, optional) — Priority of traffic. 0 is default, anything greater is prioritized. (Currently only 0 and 1 are supported)
    - maximum: `1` · minimum: `0`
  - and one of the following:
    - `Account App`
      - `account_app_id` (`magic-site-app-configs-add-app-config.response.201.result.1.account_app_id`; string, required) — Magic account app ID.
        - example: `"ac60d3d0435248289d446cedd870bcf4"`
    - `Managed App`
      - `managed_app_id` (`magic-site-app-configs-add-app-config.response.201.result.2.managed_app_id`; string, required) — Managed app ID.
        - example: `"cloudflare"`
- `success` (`magic-site-app-configs-add-app-config.response.201.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Create Site App Config response failure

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

- `errors` (`magic-site-app-configs-add-app-config.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`magic-site-app-configs-add-app-config.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`magic-site-app-configs-add-app-config.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`magic-site-app-configs-add-app-config.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/sites/app-configuration/methods/create/index.md
