---
title: "Get communication preferences"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get communication preferences

Path: API Reference › CPS

`GET /user/communication_preferences`

URL: `https://api.cloudflare.com/client/v4/user/communication_preferences`

Retrieve the communication preferences for the authenticated user, including email verification status, marketing subscription opt-in/opt-out state, and language locale. Callers authenticate with standard Cloudflare API tokens or keys.

Accepted token permissions (at least one required): `User Details Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Code samples

### cf CLI

```cf
cf cps get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/user/communication_preferences \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Successfully retrieved communication preferences.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "created_on": "2024-06-01T14:20:00Z",
    "email": {
      "hard_bounce": false,
      "verified": true
    },
    "language-locale": "en-US",
    "preferences": {
      "marketing": {
        "created_on": "2024-01-15T10:30:00Z",
        "subscribed": false,
        "updated_on": "2024-08-12T09:45:00Z"
      },
      "product_news": {
        "created_on": "2024-01-15T10:30:00Z",
        "subscribed": true,
        "updated_on": "2024-06-01T14:20:00Z"
      }
    },
    "updated_on": "2024-08-12T09:45:00Z"
  },
  "success": true
}
```

- `errors` (`user-communication-preferences-get.response.200.errors`; array of object, required)
  - `code` (`user-communication-preferences-get.response.200.errors.code`; integer, required) — Error or message code.
    - minimum: `1000`
  - `message` (`user-communication-preferences-get.response.200.errors.message`; string, required) — Human-readable message.
- `messages` (`user-communication-preferences-get.response.200.messages`; array of object, required)
  - `code` (`user-communication-preferences-get.response.200.messages.code`; integer, required) — Error or message code.
    - minimum: `1000`
  - `message` (`user-communication-preferences-get.response.200.messages.message`; string, required) — Human-readable message.
- `result` (`user-communication-preferences-get.response.200.result`; object, required) — The user's communication preferences.
  - `created_on` (`user-communication-preferences-get.response.200.result.created_on`; string, required) — Timestamp of the most recently created preference.
    - format: `date-time` · example: `"2024-06-01T14:20:00Z"`
  - `email` (`user-communication-preferences-get.response.200.result.email`; object, required) — Email verification status for the user.
    - `hard_bounce` (`user-communication-preferences-get.response.200.result.email.hard_bounce`; boolean, optional) — True when delivery attempts to this email address fail permanently.
      - example: `false`
    - `verified` (`user-communication-preferences-get.response.200.result.email.verified`; boolean, optional) — True when the user verifies their email address.
      - example: `true`
  - `language-locale` (`user-communication-preferences-get.response.200.result.language-locale`; string, required) — The user's preferred language locale for communications.
    - one of `"en-US"`, `"es-ES"`, `"de-DE"`, `"fr-FR"`, `"it-IT"`, `"ja-JP"`, `"ko-KR"`, `"pt-BR"`, `"zh-CN"`, `"zh-TW"` · example: `"en-US"`
  - `preferences` (`user-communication-preferences-get.response.200.result.preferences`; map of cps\_customer\_preference, required) — Preference keys mapped to subscription states. Keys use human-readable slugs (e.g. "product_news", "marketing").
    - example: `{"marketing":{"created_on":"2024-01-15T10:30:00Z","subscribed":false,"updated_on":"2024-08-12T09:45:00Z"},"product_news":{"created_on":"2024-01-15T10:30:00Z","subscribed":true,"updated_on":"2024-06-01T14:20:00Z"}}`
  - `updated_on` (`user-communication-preferences-get.response.200.result.updated_on`; string, required) — Timestamp of the most recently updated preference.
    - format: `date-time` · example: `"2024-08-12T09:45:00Z"`
- `success` (`user-communication-preferences-get.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`

### 400

The request contains invalid parameters.

#### Example

```json
{
  "errors": [
    {
      "code": 4002,
      "message": "Invalid request"
    }
  ],
  "messages": [],
  "result": [],
  "success": false
}
```

- `errors` (`user-communication-preferences-get.response.400.errors`; array of object, required)
  - `code` (`user-communication-preferences-get.response.400.errors.code`; integer, required) — Error or message code.
    - minimum: `1000`
  - `message` (`user-communication-preferences-get.response.400.errors.message`; string, required) — Human-readable message.
- `success` (`user-communication-preferences-get.response.400.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `messages` (`user-communication-preferences-get.response.400.messages`; array of object, optional)
  - `code` (`user-communication-preferences-get.response.400.messages.code`; integer, required) — Error or message code.
    - minimum: `1000`
  - `message` (`user-communication-preferences-get.response.400.messages.message`; string, required) — Human-readable message.
- `result` (`user-communication-preferences-get.response.400.result`; array of object, optional) — Empty result on failure.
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

- `errors` (`user-communication-preferences-get.response.401.errors`; array of object, required)
  - `code` (`user-communication-preferences-get.response.401.errors.code`; integer, required) — Error or message code.
    - minimum: `1000`
  - `message` (`user-communication-preferences-get.response.401.errors.message`; string, required) — Human-readable message.
- `success` (`user-communication-preferences-get.response.401.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `messages` (`user-communication-preferences-get.response.401.messages`; array of object, optional)
  - `code` (`user-communication-preferences-get.response.401.messages.code`; integer, required) — Error or message code.
    - minimum: `1000`
  - `message` (`user-communication-preferences-get.response.401.messages.message`; string, required) — Human-readable message.
- `result` (`user-communication-preferences-get.response.401.result`; array of object, optional) — Empty result on failure.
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

- `errors` (`user-communication-preferences-get.response.403.errors`; array of object, required)
  - `code` (`user-communication-preferences-get.response.403.errors.code`; integer, required) — Error or message code.
    - minimum: `1000`
  - `message` (`user-communication-preferences-get.response.403.errors.message`; string, required) — Human-readable message.
- `success` (`user-communication-preferences-get.response.403.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `messages` (`user-communication-preferences-get.response.403.messages`; array of object, optional)
  - `code` (`user-communication-preferences-get.response.403.messages.code`; integer, required) — Error or message code.
    - minimum: `1000`
  - `message` (`user-communication-preferences-get.response.403.messages.message`; string, required) — Human-readable message.
- `result` (`user-communication-preferences-get.response.403.result`; array of object, optional) — Empty result on failure.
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

- `errors` (`user-communication-preferences-get.response.404.errors`; array of object, required)
  - `code` (`user-communication-preferences-get.response.404.errors.code`; integer, required) — Error or message code.
    - minimum: `1000`
  - `message` (`user-communication-preferences-get.response.404.errors.message`; string, required) — Human-readable message.
- `success` (`user-communication-preferences-get.response.404.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `messages` (`user-communication-preferences-get.response.404.messages`; array of object, optional)
  - `code` (`user-communication-preferences-get.response.404.messages.code`; integer, required) — Error or message code.
    - minimum: `1000`
  - `message` (`user-communication-preferences-get.response.404.messages.message`; string, required) — Human-readable message.
- `result` (`user-communication-preferences-get.response.404.result`; array of object, optional) — Empty result on failure.
  - example: `[]`

### 500

The server encountered an unexpected error.

#### Example

```json
{
  "errors": [
    {
      "code": 5002,
      "message": "Something went wrong"
    }
  ],
  "messages": [],
  "result": [],
  "success": false
}
```

- `errors` (`user-communication-preferences-get.response.500.errors`; array of object, required)
  - `code` (`user-communication-preferences-get.response.500.errors.code`; integer, required) — Error or message code.
    - minimum: `1000`
  - `message` (`user-communication-preferences-get.response.500.errors.message`; string, required) — Human-readable message.
- `success` (`user-communication-preferences-get.response.500.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `messages` (`user-communication-preferences-get.response.500.messages`; array of object, optional)
  - `code` (`user-communication-preferences-get.response.500.messages.code`; integer, required) — Error or message code.
    - minimum: `1000`
  - `message` (`user-communication-preferences-get.response.500.messages.message`; string, required) — Human-readable message.
- `result` (`user-communication-preferences-get.response.500.result`; array of object, optional) — Empty result on failure.
  - example: `[]`


Source: https://docs.cf-api-docs.workers.dev/api/cps/methods/get/index.md
