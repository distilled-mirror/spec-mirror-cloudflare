---
title: "Delete signing keys"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete signing keys

Path: API Reference › Stream › Keys

`DELETE /accounts/{account_id}/media/keys/{identifier}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/media/keys/{identifier}`

Deletes signing keys and revokes all signed URLs generated with the key.

Accepted token permissions (at least one required): `Stream Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `identifier` (`stream-signing-keys-delete-signing-keys-media-alias.path.identifier`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `account_id` (`stream-signing-keys-delete-signing-keys-media-alias.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/media/keys/$IDENTIFIER \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Delete signing keys response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": "ok"
}
```

- `errors` (`stream-signing-keys-delete-signing-keys-media-alias.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`stream-signing-keys-delete-signing-keys-media-alias.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`stream-signing-keys-delete-signing-keys-media-alias.response.200.errors.message`; string, required)
  - `documentation_url` (`stream-signing-keys-delete-signing-keys-media-alias.response.200.errors.documentation_url`; string, optional)
  - `source` (`stream-signing-keys-delete-signing-keys-media-alias.response.200.errors.source`; object, optional)
    - `pointer` (`stream-signing-keys-delete-signing-keys-media-alias.response.200.errors.source.pointer`; string, optional)
- `messages` (`stream-signing-keys-delete-signing-keys-media-alias.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`stream-signing-keys-delete-signing-keys-media-alias.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`stream-signing-keys-delete-signing-keys-media-alias.response.200.messages.message`; string, required)
  - `documentation_url` (`stream-signing-keys-delete-signing-keys-media-alias.response.200.messages.documentation_url`; string, optional)
  - `source` (`stream-signing-keys-delete-signing-keys-media-alias.response.200.messages.source`; object, optional)
    - `pointer` (`stream-signing-keys-delete-signing-keys-media-alias.response.200.messages.source.pointer`; string, optional)
- `success` (`stream-signing-keys-delete-signing-keys-media-alias.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`stream-signing-keys-delete-signing-keys-media-alias.response.200.result`; string, optional)
  - example: `"ok"`

### 4XX

Delete signing keys response failure.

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

- `errors` (`stream-signing-keys-delete-signing-keys-media-alias.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`stream-signing-keys-delete-signing-keys-media-alias.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`stream-signing-keys-delete-signing-keys-media-alias.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`stream-signing-keys-delete-signing-keys-media-alias.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/stream/keys/methods/delete-media-alias/index.md
