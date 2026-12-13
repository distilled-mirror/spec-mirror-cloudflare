---
title: "Patch Automatic SSL/TLS Enrollment status for given zone"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Patch Automatic SSL/TLS Enrollment status for given zone

Path: API Reference › SSL › Automatic Upgrader

`PATCH /zones/{zone_id}/settings/ssl_automatic_mode`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/settings/ssl_automatic_mode`

The automatic system is enabled when this endpoint is hit with value in the request body is set to "auto", and disabled when the request body value is set to "custom".

Accepted token permissions (at least one required): `Zone Settings Write`, `Workers Routes Write`, `SSL and Certificates Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`ssl-detector-automatic-mode-patch-enrollment.path.zone_id`; string, required)
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `value` (`ssl-detector-automatic-mode-patch-enrollment.value`; string, required) — Controls enablement of Automatic SSL/TLS.
  - one of `"auto"`, `"custom"` · example: `"auto"`

## Example request

```json
{
  "value": "auto"
}
```

## Code samples

### cf CLI

```cf
cf ssl automatic-upgrader patch \
    --value <value>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/zones/$ZONE_ID/settings/ssl_automatic_mode \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"value":"auto"}'
```

## Responses

### 200

Patch Automatic SSL/TLS Enrollment status response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "editable": true,
    "id": "ssl_automatic_mode",
    "modified_on": "2014-01-01T05:20:00.12345Z",
    "next_scheduled_scan": "2014-02-01T05:20:00.12345Z",
    "value": "auto"
  },
  "success": true
}
```

- `errors` (`ssl-detector-automatic-mode-patch-enrollment.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`ssl-detector-automatic-mode-patch-enrollment.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`ssl-detector-automatic-mode-patch-enrollment.response.200.errors.message`; string, required)
- `messages` (`ssl-detector-automatic-mode-patch-enrollment.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`ssl-detector-automatic-mode-patch-enrollment.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ssl-detector-automatic-mode-patch-enrollment.response.200.messages.message`; string, required)
- `result` (`ssl-detector-automatic-mode-patch-enrollment.response.200.result`; object, required)
  - `editable` (`ssl-detector-automatic-mode-patch-enrollment.response.200.result.editable`; boolean, required) — Whether this setting can be updated or not.
  - `id` (`ssl-detector-automatic-mode-patch-enrollment.response.200.result.id`; string, required)
    - example: `"ssl_automatic_mode"`
  - `modified_on` (`ssl-detector-automatic-mode-patch-enrollment.response.200.result.modified_on`; string, required) — Last time this setting was modified.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `value` (`ssl-detector-automatic-mode-patch-enrollment.response.200.result.value`; string, required) — Current setting of the automatic SSL/TLS.
    - one of `"auto"`, `"custom"` · example: `"auto"`
  - `next_scheduled_scan` (`ssl-detector-automatic-mode-patch-enrollment.response.200.result.next_scheduled_scan`; string, optional, nullable) — Next time this zone will be scanned by the Automatic SSL/TLS.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
- `success` (`ssl-detector-automatic-mode-patch-enrollment.response.200.success`; boolean, required) — Indicates the API call's success or failure.
  - example: `true`

### 4XX

Patch Automatic SSL/TLS Enrollment status failure.

#### Example

```json
{
  "errors": [
    {
      "code": 1008,
      "message": "Invalid SSL/TLS encryption configuration value, only auto or custom accepted"
    }
  ],
  "messages": [],
  "result": {
    "editable": true,
    "id": "ssl_automatic_mode",
    "modified_on": "2014-01-01T05:20:00.12345Z",
    "value": "custom"
  },
  "success": false
}
```

- `errors` (`ssl-detector-automatic-mode-patch-enrollment.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`ssl-detector-automatic-mode-patch-enrollment.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`ssl-detector-automatic-mode-patch-enrollment.response.4XX.result`; object, required)
  - `editable` (`ssl-detector-automatic-mode-patch-enrollment.response.4XX.result.editable`; boolean, required) — Whether this setting can be updated or not.
  - `id` (`ssl-detector-automatic-mode-patch-enrollment.response.4XX.result.id`; string, required)
    - example: `"ssl_automatic_mode"`
  - `modified_on` (`ssl-detector-automatic-mode-patch-enrollment.response.4XX.result.modified_on`; string, required) — Last time this setting was modified.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `value` (`ssl-detector-automatic-mode-patch-enrollment.response.4XX.result.value`; string, required) — Current setting of the automatic SSL/TLS.
    - one of `"auto"`, `"custom"` · example: `"auto"`
  - `next_scheduled_scan` (`ssl-detector-automatic-mode-patch-enrollment.response.4XX.result.next_scheduled_scan`; string, optional, nullable) — Next time this zone will be scanned by the Automatic SSL/TLS.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
- `success` (`ssl-detector-automatic-mode-patch-enrollment.response.4XX.success`; boolean, required) — Indicates the API call's success or failure.
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/ssl/automatic-upgrader/methods/patch/index.md
