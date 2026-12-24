---
title: "Create an SFU app"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create an SFU app

Path: API Reference › Realtime › SFU › Apps

`POST /accounts/{account_id}/realtime/sfu_apps`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/realtime/sfu_apps`

Creates a Realtime SFU app. An app is an isolated namespace in which sessions can access the app's tracks.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`realtime-sfu-apps-create.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `name` (`realtime-sfu-apps-create.name`; string, optional) — A short description of a Realtime SFU app, not shown to end users.
  - default: `""` · example: `"production-realtime-app"`

## Example request

```json
{
  "name": "production-realtime-app"
}
```

## Code samples

### cf CLI

```cf
cf realtime sfu apps create
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/realtime/sfu_apps \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"production-realtime-app"}'
```

## Responses

### 201

Created a new app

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
    "secret": "66bcf64aa8907b9f9d90ac17746a77ce394c393b92b3916633dc02846e608ad4",
    "uid": "2a95132c15732412d22c1476fa83f27a"
  }
}
```

- `errors` (`realtime-sfu-apps-create.response.201.errors`; array of object, required)
  - example: `[]`
  - `code` (`realtime-sfu-apps-create.response.201.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`realtime-sfu-apps-create.response.201.errors.message`; string, required)
  - `documentation_url` (`realtime-sfu-apps-create.response.201.errors.documentation_url`; string, optional)
  - `source` (`realtime-sfu-apps-create.response.201.errors.source`; object, optional)
    - `pointer` (`realtime-sfu-apps-create.response.201.errors.source.pointer`; string, optional)
- `messages` (`realtime-sfu-apps-create.response.201.messages`; array of object, required)
  - example: `[]`
  - `code` (`realtime-sfu-apps-create.response.201.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`realtime-sfu-apps-create.response.201.messages.message`; string, required)
  - `documentation_url` (`realtime-sfu-apps-create.response.201.messages.documentation_url`; string, optional)
  - `source` (`realtime-sfu-apps-create.response.201.messages.source`; object, optional)
    - `pointer` (`realtime-sfu-apps-create.response.201.messages.source.pointer`; string, optional)
- `success` (`realtime-sfu-apps-create.response.201.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`realtime-sfu-apps-create.response.201.result`; object, optional)
  - `created` (`realtime-sfu-apps-create.response.201.result.created`; string, required) — The date and time the item was created.
    - format: `date-time` · example: `"2014-01-02T02:20:00Z"`
  - `modified` (`realtime-sfu-apps-create.response.201.result.modified`; string, required) — The date and time the item was last modified.
    - format: `date-time` · example: `"2014-01-02T02:20:00Z"`
  - `name` (`realtime-sfu-apps-create.response.201.result.name`; string, required) — A short description of a Realtime SFU app, not shown to end users.
    - default: `""` · example: `"production-realtime-app"`
  - `secret` (`realtime-sfu-apps-create.response.201.result.secret`; string, required) — Bearer token
    - maxLength: `64` · minLength: `64` · example: `"66bcf64aa8907b9f9d90ac17746a77ce394c393b92b3916633dc02846e608ad4"`
  - `uid` (`realtime-sfu-apps-create.response.201.result.uid`; string, required) — A Cloudflare-generated unique identifier for a item.
    - maxLength: `32` · minLength: `32` · example: `"2a95132c15732412d22c1476fa83f27a"`

### 4XX

Create app response failure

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

- `errors` (`realtime-sfu-apps-create.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`realtime-sfu-apps-create.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`realtime-sfu-apps-create.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`realtime-sfu-apps-create.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/realtime/sfu/apps/methods/create/index.md
