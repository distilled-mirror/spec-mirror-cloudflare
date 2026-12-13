---
title: "Delete Image Transformations setting for a Worker"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Image Transformations setting for a Worker

Path: API Reference › Accounts › Transformations › Workers

`DELETE /accounts/{account_id}/settings/transformations/workers/{script_name}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/settings/transformations/workers/{script_name}`

Removes the Worker's `/cdn-cgi/image/` URL transformations setting, so the zone-level
Image Transformations settings apply again.

Accepted token permissions (at least one required): `Workers Editor`, `Workers Admin`, `Individual Workers Editor`, `Individual Workers Admin`, `Workers Scripts Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`account-settings-delete-worker-transformations.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `script_name` (`account-settings-delete-worker-transformations.path.script_name`; string, required) — Name of the Worker script.
  - pattern: `^[a-z0-9_][a-z0-9-_]{0,255}$` · example: `"my-worker"`

## Code samples

### cf CLI

```cf
cf accounts transformations workers delete <script-name>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/settings/transformations/workers/$SCRIPT_NAME \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Delete Image Transformations setting for a Worker response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {}
}
```

- `errors` (`account-settings-delete-worker-transformations.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-settings-delete-worker-transformations.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-settings-delete-worker-transformations.response.200.errors.message`; string, required)
- `messages` (`account-settings-delete-worker-transformations.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-settings-delete-worker-transformations.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-settings-delete-worker-transformations.response.200.messages.message`; string, required)
- `success` (`account-settings-delete-worker-transformations.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`account-settings-delete-worker-transformations.response.200.result`; object, optional, nullable) — Always `null`, as the zone-level settings now apply.

### 4XX

Delete Image Transformations setting for a Worker response failure.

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

- `errors` (`account-settings-delete-worker-transformations.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-settings-delete-worker-transformations.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-settings-delete-worker-transformations.response.4XX.result`; object, required, nullable)
- `success` (`account-settings-delete-worker-transformations.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/accounts/transformations/workers/methods/delete/index.md
