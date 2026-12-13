---
title: "Update communication preferences"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update communication preferences

Path: API Reference › CPS

`PUT /user/communication_preferences`

URL: `https://api.cloudflare.com/client/v4/user/communication_preferences`

Set one or more communication preferences for the authenticated user. Supply a map of preference keys to subscription states, and an optional language locale. This endpoint does not modify email verification settings. Callers authenticate with standard Cloudflare API tokens or keys.

Accepted token permissions (at least one required): `User Details Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Request body

_Required._

- `language-locale` (`user-communication-preferences-update.language-locale`; string, optional) — The user's preferred language locale for communications. If omitted, the language locale does not change.
  - one of `"en-US"`, `"es-ES"`, `"de-DE"`, `"fr-FR"`, `"it-IT"`, `"ja-JP"`, `"ko-KR"`, `"pt-BR"`, `"zh-CN"`, `"zh-TW"` · example: `"en-US"`
- `preferences` (`user-communication-preferences-update.preferences`; map of object, optional) — Preference keys mapped to subscription states to update. Only the preferences in this map change; others remain unchanged.
  - example: `{"marketing":{"subscribed":false},"product_news":{"subscribed":true}}`

## Example requests

### Update preferences and language

```json
{
  "language-locale": "es-ES",
  "preferences": {
    "marketing": {
      "subscribed": true
    },
    "product_news": {
      "subscribed": true
    }
  }
}
```

### Update language locale

```json
{
  "language-locale": "fr-FR",
  "preferences": {}
}
```

### Update marketing subscription preferences

```json
{
  "preferences": {
    "marketing": {
      "subscribed": false
    },
    "product_news": {
      "subscribed": true
    }
  }
}
```

## Code samples

### cf CLI

```cf
cf cps update
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/user/communication_preferences \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"language-locale":"es-ES","preferences":{"marketing":{"subscribed":true},"product_news":{"subscribed":true}}}'
```

## Responses

### 200

Successfully updated communication preferences.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "created_on": "2024-09-01T16:00:00Z",
    "email": {
      "hard_bounce": false,
      "verified": true
    },
    "language-locale": "es-ES",
    "preferences": {
      "marketing": {
        "created_on": "2024-01-15T10:30:00Z",
        "subscribed": false,
        "updated_on": "2024-09-01T16:00:00Z"
      },
      "product_news": {
        "created_on": "2024-01-15T10:30:00Z",
        "subscribed": true,
        "updated_on": "2024-09-01T16:00:00Z"
      }
    },
    "updated_on": "2024-09-01T16:00:00Z"
  },
  "success": true
}
```

- `errors` (`user-communication-preferences-update.response.200.errors`; array of object, required)
  - `code` (`user-communication-preferences-update.response.200.errors.code`; integer, required) — Error or message code.
    - minimum: `1000`
  - `message` (`user-communication-preferences-update.response.200.errors.message`; string, required) — Human-readable message.
- `messages` (`user-communication-preferences-update.response.200.messages`; array of object, required)
  - `code` (`user-communication-preferences-update.response.200.messages.code`; integer, required) — Error or message code.
    - minimum: `1000`
  - `message` (`user-communication-preferences-update.response.200.messages.message`; string, required) — Human-readable message.
- `result` (`user-communication-preferences-update.response.200.result`; object, required) — The user's communication preferences.
  - `created_on` (`user-communication-preferences-update.response.200.result.created_on`; string, required) — Timestamp of the most recently created preference.
    - format: `date-time` · example: `"2024-06-01T14:20:00Z"`
  - `email` (`user-communication-preferences-update.response.200.result.email`; object, required) — Email verification status for the user.
    - `hard_bounce` (`user-communication-preferences-update.response.200.result.email.hard_bounce`; boolean, optional) — True when delivery attempts to this email address fail permanently.
      - example: `false`
    - `verified` (`user-communication-preferences-update.response.200.result.email.verified`; boolean, optional) — True when the user verifies their email address.
      - example: `true`
  - `language-locale` (`user-communication-preferences-update.response.200.result.language-locale`; string, required) — The user's preferred language locale for communications.
    - one of `"en-US"`, `"es-ES"`, `"de-DE"`, `"fr-FR"`, `"it-IT"`, `"ja-JP"`, `"ko-KR"`, `"pt-BR"`, `"zh-CN"`, `"zh-TW"` · example: `"en-US"`
  - `preferences` (`user-communication-preferences-update.response.200.result.preferences`; map of cps\_customer\_preference, required) — Preference keys mapped to subscription states. Keys use human-readable slugs (e.g. "product_news", "marketing").
    - example: `{"marketing":{"created_on":"2024-01-15T10:30:00Z","subscribed":false,"updated_on":"2024-08-12T09:45:00Z"},"product_news":{"created_on":"2024-01-15T10:30:00Z","subscribed":true,"updated_on":"2024-06-01T14:20:00Z"}}`
  - `updated_on` (`user-communication-preferences-update.response.200.result.updated_on`; string, required) — Timestamp of the most recently updated preference.
    - format: `date-time` · example: `"2024-08-12T09:45:00Z"`
- `success` (`user-communication-preferences-update.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`

### 400

The request contains invalid parameters or body.

#### Example

```json
{
  "errors": [
    {
      "code": 4003,
      "message": "Invalid request"
    }
  ],
  "messages": [],
  "result": [],
  "success": false
}
```

- `errors` (`user-communication-preferences-update.response.400.errors`; array of object, required)
  - `code` (`user-communication-preferences-update.response.400.errors.code`; integer, required) — Error or message code.
    - minimum: `1000`
  - `message` (`user-communication-preferences-update.response.400.errors.message`; string, required) — Human-readable message.
- `success` (`user-communication-preferences-update.response.400.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `messages` (`user-communication-preferences-update.response.400.messages`; array of object, optional)
  - `code` (`user-communication-preferences-update.response.400.messages.code`; integer, required) — Error or message code.
    - minimum: `1000`
  - `message` (`user-communication-preferences-update.response.400.messages.message`; string, required) — Human-readable message.
- `result` (`user-communication-preferences-update.response.400.result`; array of object, optional) — Empty result on failure.
  - example: `[]`

### 401

The request lacks valid authentication credentials.

#### Example

```json
{
  "errors": [
    {
      "code": 4010,
      "message": "Request unauthorized"
    }
  ],
  "messages": [],
  "result": [],
  "success": false
}
```

- `errors` (`user-communication-preferences-update.response.401.errors`; array of object, required)
  - `code` (`user-communication-preferences-update.response.401.errors.code`; integer, required) — Error or message code.
    - minimum: `1000`
  - `message` (`user-communication-preferences-update.response.401.errors.message`; string, required) — Human-readable message.
- `success` (`user-communication-preferences-update.response.401.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `messages` (`user-communication-preferences-update.response.401.messages`; array of object, optional)
  - `code` (`user-communication-preferences-update.response.401.messages.code`; integer, required) — Error or message code.
    - minimum: `1000`
  - `message` (`user-communication-preferences-update.response.401.messages.message`; string, required) — Human-readable message.
- `result` (`user-communication-preferences-update.response.401.result`; array of object, optional) — Empty result on failure.
  - example: `[]`

### 403

The authenticated user does not own the requested resource.

#### Example

```json
{
  "errors": [
    {
      "code": 4030,
      "message": "Request unauthorized"
    }
  ],
  "messages": [],
  "result": [],
  "success": false
}
```

- `errors` (`user-communication-preferences-update.response.403.errors`; array of object, required)
  - `code` (`user-communication-preferences-update.response.403.errors.code`; integer, required) — Error or message code.
    - minimum: `1000`
  - `message` (`user-communication-preferences-update.response.403.errors.message`; string, required) — Human-readable message.
- `success` (`user-communication-preferences-update.response.403.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `messages` (`user-communication-preferences-update.response.403.messages`; array of object, optional)
  - `code` (`user-communication-preferences-update.response.403.messages.code`; integer, required) — Error or message code.
    - minimum: `1000`
  - `message` (`user-communication-preferences-update.response.403.messages.message`; string, required) — Human-readable message.
- `result` (`user-communication-preferences-update.response.403.result`; array of object, optional) — Empty result on failure.
  - example: `[]`

### 404

The requested user identity does not exist.

#### Example

```json
{
  "errors": [
    {
      "code": 4040,
      "message": "Id not found"
    }
  ],
  "messages": [],
  "result": [],
  "success": false
}
```

- `errors` (`user-communication-preferences-update.response.404.errors`; array of object, required)
  - `code` (`user-communication-preferences-update.response.404.errors.code`; integer, required) — Error or message code.
    - minimum: `1000`
  - `message` (`user-communication-preferences-update.response.404.errors.message`; string, required) — Human-readable message.
- `success` (`user-communication-preferences-update.response.404.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `messages` (`user-communication-preferences-update.response.404.messages`; array of object, optional)
  - `code` (`user-communication-preferences-update.response.404.messages.code`; integer, required) — Error or message code.
    - minimum: `1000`
  - `message` (`user-communication-preferences-update.response.404.messages.message`; string, required) — Human-readable message.
- `result` (`user-communication-preferences-update.response.404.result`; array of object, optional) — Empty result on failure.
  - example: `[]`

### 500

The server encountered an unexpected error.

#### Example

```json
{
  "errors": [
    {
      "code": 5003,
      "message": "Something went wrong"
    }
  ],
  "messages": [],
  "result": [],
  "success": false
}
```

- `errors` (`user-communication-preferences-update.response.500.errors`; array of object, required)
  - `code` (`user-communication-preferences-update.response.500.errors.code`; integer, required) — Error or message code.
    - minimum: `1000`
  - `message` (`user-communication-preferences-update.response.500.errors.message`; string, required) — Human-readable message.
- `success` (`user-communication-preferences-update.response.500.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `messages` (`user-communication-preferences-update.response.500.messages`; array of object, optional)
  - `code` (`user-communication-preferences-update.response.500.messages.code`; integer, required) — Error or message code.
    - minimum: `1000`
  - `message` (`user-communication-preferences-update.response.500.messages.message`; string, required) — Human-readable message.
- `result` (`user-communication-preferences-update.response.500.result`; array of object, optional) — Empty result on failure.
  - example: `[]`


Source: https://docs.cf-api-docs.workers.dev/api/cps/methods/update/index.md
