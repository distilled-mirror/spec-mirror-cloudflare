---
title: "Toggle RUM on/off for a zone"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Toggle RUM on/off for a zone

Path: API Reference › Zones › RUM

`PATCH /zones/{zone_id}/settings/rum`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/settings/rum`

Toggles RUM on/off for an existing zone.

Accepted token permissions (at least one required): `Zone Settings Write`, `Workers Routes Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`web-analytics-toggle-rum.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `value` (`web-analytics-toggle-rum.value`; string, optional) — Value can either be On or Off.
  - example: `"on"`

## Example request

```json
{
  "value": "on"
}
```

## Code samples

### cf CLI

```cf
cf zones rum edit
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/zones/$ZONE_ID/settings/rum \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"value":"on"}'
```

## Responses

### 200

Rum toggled on/off for an existing zone.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "editable": true,
    "id": "rum",
    "value": "on"
  }
}
```

- `errors` (`web-analytics-toggle-rum.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`web-analytics-toggle-rum.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`web-analytics-toggle-rum.response.200.errors.message`; string, required)
- `messages` (`web-analytics-toggle-rum.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`web-analytics-toggle-rum.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`web-analytics-toggle-rum.response.200.messages.message`; string, required)
- `success` (`web-analytics-toggle-rum.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`web-analytics-toggle-rum.response.200.result`; object, optional)
  - `editable` (`web-analytics-toggle-rum.response.200.result.editable`; boolean, optional)
    - example: `true`
  - `id` (`web-analytics-toggle-rum.response.200.result.id`; string, optional)
    - example: `"rum"`
  - `value` (`web-analytics-toggle-rum.response.200.result.value`; string, optional) — Current state of RUM. Returns On, Off, or Manual.
    - example: `"on"`

### 4XX

Failure response.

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

- `errors` (`web-analytics-toggle-rum.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`web-analytics-toggle-rum.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`web-analytics-toggle-rum.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`web-analytics-toggle-rum.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zones/rum/methods/edit/index.md
