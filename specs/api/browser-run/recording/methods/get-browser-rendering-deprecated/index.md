---
title: "Get recording data."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get recording data.

> **Deprecated.**

Path: API Reference › Browser Run › Recording

`GET /accounts/{account_id}/browser-rendering/recording/{session_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/browser-rendering/recording/{session_id}`

Returns the recording data for a given session as a dictionary of events per targetId.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `Browser Run Write`, `Browser Run Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`brapi-get_Recording-browser-rendering-deprecated.path.account_id`; string, required) — Account ID.
- `session_id` (`brapi-get_Recording-browser-rendering-deprecated.path.session_id`; string, required) — Session ID.
  - minLength: `1`

## Code samples

### cf CLI

```cf
cf browser-run recording get <session-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/browser-rendering/recording/$SESSION_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Returns the recording data as a dictionary of events per targetId.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {
    "duration": 0,
    "events": {
      "property1": [
        {
          "property1": {},
          "property2": {}
        }
      ],
      "property2": [
        {
          "property1": {},
          "property2": {}
        }
      ]
    },
    "sessionId": "string"
  },
  "success": true
}
```

- `result` (`brapi-get_Recording-browser-rendering-deprecated.response.200.result`; object, required)
  - `duration` (`brapi-get_Recording-browser-rendering-deprecated.response.200.result.duration`; number, required) — Recording duration in milliseconds.
  - `events` (`brapi-get_Recording-browser-rendering-deprecated.response.200.result.events`; map of array\<map\<object\>\>, required) — Recording events by target ID.
  - `sessionId` (`brapi-get_Recording-browser-rendering-deprecated.response.200.result.sessionId`; string, required) — Session ID.
- `success` (`brapi-get_Recording-browser-rendering-deprecated.response.200.success`; boolean, required) — Response status.
- `errors` (`brapi-get_Recording-browser-rendering-deprecated.response.200.errors`; array of object, optional)
  - `code` (`brapi-get_Recording-browser-rendering-deprecated.response.200.errors.code`; number, required) — Error code.
  - `message` (`brapi-get_Recording-browser-rendering-deprecated.response.200.errors.message`; string, required) — Error message.

### 400

The request contains errors or didn't properly encode content.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": true
}
```

- `success` (`brapi-get_Recording-browser-rendering-deprecated.response.400.success`; boolean, required) — Response status.
- `errors` (`brapi-get_Recording-browser-rendering-deprecated.response.400.errors`; array of object, optional)
  - `code` (`brapi-get_Recording-browser-rendering-deprecated.response.400.errors.code`; number, required) — Error code.
  - `message` (`brapi-get_Recording-browser-rendering-deprecated.response.400.errors.message`; string, required) — Error message.

### 404

Recording not found

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": true
}
```

- `success` (`brapi-get_Recording-browser-rendering-deprecated.response.404.success`; boolean, required) — Response status.
- `errors` (`brapi-get_Recording-browser-rendering-deprecated.response.404.errors`; array of object, optional)
  - `code` (`brapi-get_Recording-browser-rendering-deprecated.response.404.errors.code`; number, required) — Error code.
  - `message` (`brapi-get_Recording-browser-rendering-deprecated.response.404.errors.message`; string, required) — Error message.

### 500

Internal server error

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": true
}
```

- `success` (`brapi-get_Recording-browser-rendering-deprecated.response.500.success`; boolean, required) — Response status.
- `errors` (`brapi-get_Recording-browser-rendering-deprecated.response.500.errors`; array of object, optional)
  - `code` (`brapi-get_Recording-browser-rendering-deprecated.response.500.errors.code`; number, required) — Error code.
  - `message` (`brapi-get_Recording-browser-rendering-deprecated.response.500.errors.message`; string, required) — Error message.


Source: https://docs.cf-api-docs.workers.dev/api/browser-run/recording/methods/get-browser-rendering-deprecated/index.md
