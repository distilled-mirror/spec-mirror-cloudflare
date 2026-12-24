---
title: "Update TURN key details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update TURN key details

Path: API Reference › Realtime › TURN › Keys

`PUT /accounts/{account_id}/realtime/turn_keys/{key_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/realtime/turn_keys/{key_id}`

Updates details for a single TURN key.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `key_id` (`realtime-turn-keys-update.path.key_id`; string, required) — A Cloudflare-generated unique identifier for a item.
  - maxLength: `32` · minLength: `32` · example: `"2a95132c15732412d22c1476fa83f27a"`
- `account_id` (`realtime-turn-keys-update.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `name` (`realtime-turn-keys-update.name`; string, optional) — A short description of a TURN key, not shown to end users.
  - default: `""` · example: `"my-turn-key"`

## Example request

```json
{
  "name": "my-turn-key"
}
```

## Code samples

### cf CLI

```cf
cf realtime turn keys update <key-id>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/realtime/turn_keys/$KEY_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"my-turn-key"}'
```

## Responses

### 200

Update TURN key details response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created": "2014-01-02T02:20:00Z",
    "modified": "2014-01-02T02:20:00Z",
    "name": "production-realtime-app",
    "uid": "2a95132c15732412d22c1476fa83f27a"
  }
}
```

- `errors` (`realtime-turn-keys-update.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`realtime-turn-keys-update.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`realtime-turn-keys-update.response.200.errors.message`; string, required)
  - `documentation_url` (`realtime-turn-keys-update.response.200.errors.documentation_url`; string, optional)
  - `source` (`realtime-turn-keys-update.response.200.errors.source`; object, optional)
    - `pointer` (`realtime-turn-keys-update.response.200.errors.source.pointer`; string, optional)
- `messages` (`realtime-turn-keys-update.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`realtime-turn-keys-update.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`realtime-turn-keys-update.response.200.messages.message`; string, required)
  - `documentation_url` (`realtime-turn-keys-update.response.200.messages.documentation_url`; string, optional)
  - `source` (`realtime-turn-keys-update.response.200.messages.source`; object, optional)
    - `pointer` (`realtime-turn-keys-update.response.200.messages.source.pointer`; string, optional)
- `success` (`realtime-turn-keys-update.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`realtime-turn-keys-update.response.200.result`; object, optional)
  - `created` (`realtime-turn-keys-update.response.200.result.created`; string, required) — The date and time the item was created.
    - format: `date-time` · example: `"2014-01-02T02:20:00Z"`
  - `modified` (`realtime-turn-keys-update.response.200.result.modified`; string, required) — The date and time the item was last modified.
    - format: `date-time` · example: `"2014-01-02T02:20:00Z"`
  - `name` (`realtime-turn-keys-update.response.200.result.name`; string, required) — A short description of a Realtime SFU app, not shown to end users.
    - default: `""` · example: `"production-realtime-app"`
  - `uid` (`realtime-turn-keys-update.response.200.result.uid`; string, required) — A Cloudflare-generated unique identifier for a item.
    - maxLength: `32` · minLength: `32` · example: `"2a95132c15732412d22c1476fa83f27a"`

### 4XX

Update TURN key details response failure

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

- `errors` (`realtime-turn-keys-update.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`realtime-turn-keys-update.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`realtime-turn-keys-update.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`realtime-turn-keys-update.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/realtime/turn/keys/methods/update/index.md
