---
title: "Rotate an SFU app secret"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Rotate an SFU app secret

Path: API Reference › Realtime › SFU › Apps

`POST /accounts/{account_id}/realtime/sfu_apps/{app_id}/secrets/rotate`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/realtime/sfu_apps/{app_id}/secrets/rotate`

Issues a new secret without changing the app ID. Store the returned secret securely; it cannot be retrieved later. The previous secret remains valid for up to seven days. Rotating again replaces that previous secret, so do not automatically retry this request.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`realtime-sfu-apps-rotate-secret.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `app_id` (`realtime-sfu-apps-rotate-secret.path.app_id`; string, required) — A Cloudflare-generated unique identifier for a item.
  - maxLength: `32` · minLength: `32` · example: `"2a95132c15732412d22c1476fa83f27a"`

## Code samples

### cf CLI

```cf
cf realtime sfu apps rotate-secret <app-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/realtime/sfu_apps/$APP_ID/secrets/rotate \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

The existing SFU app ID and its newly issued secret.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "2a95132c15732412d22c1476fa83f27a",
    "secret": "66bcf64aa8907b9f9d90ac17746a77ce394c393b92b3916633dc02846e608ad4"
  }
}
```

Headers:

- `Cache-Control` (`realtime-sfu-apps-rotate-secret.response.200.header.Cache-Control`; string, optional)
  - one of `"no-store"`

Body:

- `errors` (`realtime-sfu-apps-rotate-secret.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`realtime-sfu-apps-rotate-secret.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`realtime-sfu-apps-rotate-secret.response.200.errors.message`; string, required)
  - `documentation_url` (`realtime-sfu-apps-rotate-secret.response.200.errors.documentation_url`; string, optional)
  - `source` (`realtime-sfu-apps-rotate-secret.response.200.errors.source`; object, optional)
    - `pointer` (`realtime-sfu-apps-rotate-secret.response.200.errors.source.pointer`; string, optional)
- `messages` (`realtime-sfu-apps-rotate-secret.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`realtime-sfu-apps-rotate-secret.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`realtime-sfu-apps-rotate-secret.response.200.messages.message`; string, required)
  - `documentation_url` (`realtime-sfu-apps-rotate-secret.response.200.messages.documentation_url`; string, optional)
  - `source` (`realtime-sfu-apps-rotate-secret.response.200.messages.source`; object, optional)
    - `pointer` (`realtime-sfu-apps-rotate-secret.response.200.messages.source.pointer`; string, optional)
- `success` (`realtime-sfu-apps-rotate-secret.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`realtime-sfu-apps-rotate-secret.response.200.result`; object, required)
  - `id` (`realtime-sfu-apps-rotate-secret.response.200.result.id`; string, required) — A Cloudflare-generated unique identifier for a item.
    - maxLength: `32` · minLength: `32` · example: `"2a95132c15732412d22c1476fa83f27a"`
  - `secret` (`realtime-sfu-apps-rotate-secret.response.200.result.secret`; string, required) — Bearer token
    - maxLength: `64` · minLength: `64` · example: `"66bcf64aa8907b9f9d90ac17746a77ce394c393b92b3916633dc02846e608ad4"`

### 500

Rotation could not be confirmed. Do not retry automatically.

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

- `errors` (`realtime-sfu-apps-rotate-secret.response.500.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`realtime-sfu-apps-rotate-secret.response.500.messages`; array of object, required)
  - example: `[]`
- `result` (`realtime-sfu-apps-rotate-secret.response.500.result`; object, required, nullable)
  - one of `null`
- `success` (`realtime-sfu-apps-rotate-secret.response.500.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 4XX

The request is invalid, is not authorized, or the app could not be found.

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

- `errors` (`realtime-sfu-apps-rotate-secret.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`realtime-sfu-apps-rotate-secret.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`realtime-sfu-apps-rotate-secret.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`realtime-sfu-apps-rotate-secret.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/realtime/sfu/apps/methods/rotate-secret/index.md
