---
title: "Replace Worker Script Usage Model"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Replace Worker Script Usage Model

> **Deprecated.**

Path: API Reference › Workers › Legacy › Scripts › Usage Model

`PUT /accounts/{account_id}/workers/scripts/{script_name}/usage-model`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/scripts/{script_name}/usage-model`

Replaces the usage model for a Worker script. Requires a Workers Paid subscription.

Accepted token permissions (at least one required): `Workers Scripts Write`, `Workers Admin`, `Workers Editor`, `Individual Workers Admin`, `Individual Workers Editor`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`worker-script-update-usage-model.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `script_name` (`worker-script-update-usage-model.path.script_name`; string, required) — Name of the script.
  - pattern: `^[a-z0-9_][a-z0-9-_]*$` · example: `"this-is_my_script-01"`

## Request body

_Required._

- `usage_model` (`worker-script-update-usage-model.usage_model`; string, optional) — Usage model for the Worker invocations.
  - one of `"standard"`, `"bundled"`, `"unbound"` · default: `"standard"` · example: `"standard"`
- `user_limits` (`worker-script-update-usage-model.user_limits`; object, optional, nullable) — User-defined resource limits for Workers with standard usage model.
  - `cpu_ms` (`worker-script-update-usage-model.user_limits.cpu_ms`; integer, optional, nullable) — The amount of CPU time this Worker can use in milliseconds.
    - example: `50`

## Example request

```json
{
  "usage_model": "standard",
  "user_limits": {
    "cpu_ms": 50
  }
}
```

## Code samples

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/scripts/$SCRIPT_NAME/usage-model \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"usage_model":"standard"}'
```

## Responses

### 200

Update Usage Model response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "usage_model": "standard",
    "user_limits": {
      "cpu_ms": 50
    }
  }
}
```

- `errors` (`worker-script-update-usage-model.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`worker-script-update-usage-model.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`worker-script-update-usage-model.response.200.errors.message`; string, required)
  - `documentation_url` (`worker-script-update-usage-model.response.200.errors.documentation_url`; string, optional)
  - `source` (`worker-script-update-usage-model.response.200.errors.source`; object, optional)
    - `pointer` (`worker-script-update-usage-model.response.200.errors.source.pointer`; string, optional)
- `messages` (`worker-script-update-usage-model.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`worker-script-update-usage-model.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`worker-script-update-usage-model.response.200.messages.message`; string, required)
  - `documentation_url` (`worker-script-update-usage-model.response.200.messages.documentation_url`; string, optional)
  - `source` (`worker-script-update-usage-model.response.200.messages.source`; object, optional)
    - `pointer` (`worker-script-update-usage-model.response.200.messages.source.pointer`; string, optional)
- `success` (`worker-script-update-usage-model.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`worker-script-update-usage-model.response.200.result`; object, required)
  - `usage_model` (`worker-script-update-usage-model.response.200.result.usage_model`; string, optional) — Usage model for the Worker invocations.
    - one of `"standard"`, `"bundled"`, `"unbound"` · default: `"standard"` · example: `"standard"`
  - `user_limits` (`worker-script-update-usage-model.response.200.result.user_limits`; object, optional, nullable) — User-defined resource limits for Workers with standard usage model.
    - `cpu_ms` (`worker-script-update-usage-model.response.200.result.user_limits.cpu_ms`; integer, optional, nullable) — The amount of CPU time this Worker can use in milliseconds.
      - example: `50`

### 4XX

Update Usage Model response failure.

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

- `errors` (`worker-script-update-usage-model.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`worker-script-update-usage-model.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`worker-script-update-usage-model.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`worker-script-update-usage-model.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers/legacy/scripts/usage-model/methods/update/index.md
