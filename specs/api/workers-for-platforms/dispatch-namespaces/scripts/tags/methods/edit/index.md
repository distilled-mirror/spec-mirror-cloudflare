---
title: "Update Workers for Platforms Script Tag"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Workers for Platforms Script Tag

Path: API Reference › Workers For Platforms › Dispatch Namespaces › Scripts › Tags

`PATCH /accounts/{account_id}/workers/dispatch/namespaces/{dispatch_namespace}/scripts/{script_name}/tags/{tag}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/dispatch/namespaces/{dispatch_namespace}/scripts/{script_name}/tags/{tag}`

Add or update one tag key/value on a script uploaded to a Workers for Platforms dispatch namespace without replacing its other tags.

This operation requires an `api-version` on or after `2026-10-01`.

Accepted token permissions (at least one required): `Workers Scripts Write`, `Workers Admin`, `Workers Editor`, `Workers Namespace Admin`, `Workers Namespace Editor`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`namespace-worker-patch-script-tag.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `dispatch_namespace` (`namespace-worker-patch-script-tag.path.dispatch_namespace`; string, required) — Name of the Workers for Platforms dispatch namespace.
  - pattern: `^.+$` · example: `"my-dispatch-namespace"`
- `script_name` (`namespace-worker-patch-script-tag.path.script_name`; string, required) — Name of the script.
  - pattern: `^[a-z0-9_][a-z0-9-_]*$` · example: `"this-is_my_script-01"`
- `tag` (`namespace-worker-patch-script-tag.path.tag`; string, required) — Tag key. Cloudflare-reserved prefixes are not accepted.
  - maxLength: `256` · minLength: `1` · example: `"environment"`

## Header parameters

- `api-version` (`namespace-worker-patch-script-tag.header.api-version`; string, optional) — Requested API compatibility date in `YYYY-MM-DD[.release]` format (UTC). The optional release suffix contains lowercase letters; for example, `2026-10-01.epoch`. Typed Worker tag operations require a date on or after `2026-10-01`.
  - pattern: `^\d{4}-\d{2}-\d{2}(\.[a-z]+)?$` · example: `"2026-10-01.epoch"`

## Request body

_Required._

- `value` (`namespace-worker-patch-script-tag.value`; string, required)
  - example: `"production"`

## Example request

```json
{
  "value": "production"
}
```

## Code samples

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/dispatch/namespaces/$DISPATCH_NAMESPACE/scripts/$SCRIPT_NAME/tags/$TAG \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"value":"production"}'
```

## Responses

### 200

The complete updated tag map.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "environment": "production",
    "team": "my-team"
  }
}
```

Headers:

- `api-version` (`namespace-worker-patch-script-tag.response.200.header.api-version`; string, optional) — The resolved API compatibility date used to serve this request.
  - pattern: `^\d{4}-\d{2}-\d{2}$`

Body:

- `errors` (`namespace-worker-patch-script-tag.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`namespace-worker-patch-script-tag.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`namespace-worker-patch-script-tag.response.200.errors.message`; string, required)
  - `documentation_url` (`namespace-worker-patch-script-tag.response.200.errors.documentation_url`; string, optional)
  - `source` (`namespace-worker-patch-script-tag.response.200.errors.source`; object, optional)
    - `pointer` (`namespace-worker-patch-script-tag.response.200.errors.source.pointer`; string, optional)
- `messages` (`namespace-worker-patch-script-tag.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`namespace-worker-patch-script-tag.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`namespace-worker-patch-script-tag.response.200.messages.message`; string, required)
  - `documentation_url` (`namespace-worker-patch-script-tag.response.200.messages.documentation_url`; string, optional)
  - `source` (`namespace-worker-patch-script-tag.response.200.messages.source`; object, optional)
    - `pointer` (`namespace-worker-patch-script-tag.response.200.messages.source.pointer`; string, optional)
- `success` (`namespace-worker-patch-script-tag.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`namespace-worker-patch-script-tag.response.200.result`; map of string, required) — Tags associated with the Worker, as a key/value object. Each complete UTF-8 encoded tag (the key plus `=` and the value when the value is non-empty) must not exceed 1024 bytes.
  - example: `{"environment":"production","team":"my-team"}`

### 4XX

Update script tag failure.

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

- `errors` (`namespace-worker-patch-script-tag.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`namespace-worker-patch-script-tag.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`namespace-worker-patch-script-tag.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`namespace-worker-patch-script-tag.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers-for-platforms/dispatch-namespaces/scripts/tags/methods/edit/index.md
