---
title: "Delete webhooks"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete webhooks

Path: API Reference › Stream › Webhooks

`DELETE /accounts/{account_id}/media/webhook`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/media/webhook`

Deletes the on-demand video webhook.

Accepted token permissions (at least one required): `Stream Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`stream-webhook-delete-webhooks-media-alias.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/media/webhook \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Delete webhooks response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": "ok"
}
```

- `errors` (`stream-webhook-delete-webhooks-media-alias.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`stream-webhook-delete-webhooks-media-alias.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`stream-webhook-delete-webhooks-media-alias.response.200.errors.message`; string, required)
  - `documentation_url` (`stream-webhook-delete-webhooks-media-alias.response.200.errors.documentation_url`; string, optional)
  - `source` (`stream-webhook-delete-webhooks-media-alias.response.200.errors.source`; object, optional)
    - `pointer` (`stream-webhook-delete-webhooks-media-alias.response.200.errors.source.pointer`; string, optional)
- `messages` (`stream-webhook-delete-webhooks-media-alias.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`stream-webhook-delete-webhooks-media-alias.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`stream-webhook-delete-webhooks-media-alias.response.200.messages.message`; string, required)
  - `documentation_url` (`stream-webhook-delete-webhooks-media-alias.response.200.messages.documentation_url`; string, optional)
  - `source` (`stream-webhook-delete-webhooks-media-alias.response.200.messages.source`; object, optional)
    - `pointer` (`stream-webhook-delete-webhooks-media-alias.response.200.messages.source.pointer`; string, optional)
- `success` (`stream-webhook-delete-webhooks-media-alias.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`stream-webhook-delete-webhooks-media-alias.response.200.result`; string, optional)
  - example: `"ok"`

### 4XX

Delete webhooks response failure.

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

- `errors` (`stream-webhook-delete-webhooks-media-alias.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`stream-webhook-delete-webhooks-media-alias.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`stream-webhook-delete-webhooks-media-alias.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`stream-webhook-delete-webhooks-media-alias.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/stream/webhooks/methods/delete-media-alias/index.md
