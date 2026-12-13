---
title: "Set Image Transformations setting for a Worker"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Set Image Transformations setting for a Worker

Path: API Reference › Accounts › Transformations › Workers

`PUT /accounts/{account_id}/settings/transformations/workers/{script_name}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/settings/transformations/workers/{script_name}`

Sets the `/cdn-cgi/image/` URL transformations setting for requests served by a Worker.
This overrides the zone-level Image Transformations and Allowed Origins settings for
requests handled by the Worker.

Accepted token permissions (at least one required): `Workers Editor`, `Workers Admin`, `Individual Workers Editor`, `Individual Workers Admin`, `Workers Scripts Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`account-settings-update-worker-transformations.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `script_name` (`account-settings-update-worker-transformations.path.script_name`; string, required) — Name of the Worker script.
  - pattern: `^[a-z0-9_][a-z0-9-_]{0,255}$` · example: `"my-worker"`

## Request body

_Required._

- `enabled` (`account-settings-update-worker-transformations.enabled`; boolean, required) — Whether URL transformations are enabled for the Worker. Set to `false` to disable them, overriding the zone-level setting.
  - example: `true`
- `allowed_origins` (`account-settings-update-worker-transformations.allowed_origins`; array of string, optional) — Origins that source images may be fetched from, without a protocol, e.g. `images.example.com`, `*.example.com` or `images.example.com/uploads/`. When set, only these origins are allowed, so include the Worker's own hostname if it serves the images. Omit to allow only images from the zone of the request. To allow any origin, set a single `*` entry. Ignored when `enabled` is `false`.
  - example: `["images.example.com"]`

## Example request

```json
{
  "allowed_origins": [
    "images.example.com"
  ],
  "enabled": true
}
```

## Code samples

### cf CLI

```cf
cf accounts transformations workers update <script-name> \
    --enabled
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/settings/transformations/workers/$SCRIPT_NAME \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"enabled":true}'
```

## Responses

### 200

Set Image Transformations setting for a Worker response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "allowed_origins": [
      "images.example.com"
    ],
    "enabled": true,
    "id": "my-worker"
  }
}
```

- `errors` (`account-settings-update-worker-transformations.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-settings-update-worker-transformations.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-settings-update-worker-transformations.response.200.errors.message`; string, required)
- `messages` (`account-settings-update-worker-transformations.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-settings-update-worker-transformations.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-settings-update-worker-transformations.response.200.messages.message`; string, required)
- `success` (`account-settings-update-worker-transformations.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`account-settings-update-worker-transformations.response.200.result`; object, optional, nullable) — The Worker's setting, or `null` when the zone-level settings apply.
  - `enabled` (`account-settings-update-worker-transformations.response.200.result.enabled`; boolean, required) — Whether URL transformations are enabled for the Worker. Set to `false` to disable them, overriding the zone-level setting.
    - example: `true`
  - `id` (`account-settings-update-worker-transformations.response.200.result.id`; string, required) — Name of the Worker script the setting applies to.
    - example: `"my-worker"`
  - `allowed_origins` (`account-settings-update-worker-transformations.response.200.result.allowed_origins`; array of string, optional) — Origins that source images may be fetched from, without a protocol, e.g. `images.example.com`, `*.example.com` or `images.example.com/uploads/`. When set, only these origins are allowed, so include the Worker's own hostname if it serves the images. Omit to allow only images from the zone of the request. To allow any origin, set a single `*` entry. Ignored when `enabled` is `false`.
    - example: `["images.example.com"]`

### 4XX

Set Image Transformations setting for a Worker response failure.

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

- `errors` (`account-settings-update-worker-transformations.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-settings-update-worker-transformations.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-settings-update-worker-transformations.response.4XX.result`; object, required, nullable)
- `success` (`account-settings-update-worker-transformations.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/accounts/transformations/workers/methods/update/index.md
