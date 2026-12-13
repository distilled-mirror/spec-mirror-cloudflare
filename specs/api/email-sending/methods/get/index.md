---
title: "Fetch an email message"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Fetch an email message

Path: API Reference › Email Sending

`GET /accounts/{account_id}/email/sending/messages/{message_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email/sending/messages/{message_id}`

Returns the raw RFC 5322 MIME message for the given account and message id.

Accepted token permissions (at least one required): `Email Sending Write`, `Email Sending Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`email-sending-get-email-message.path.account_id`; string, required)
  - pattern: `^\d+$` · example: `"12345"`
- `message_id` (`email-sending-get-email-message.path.message_id`; string, required)
  - example: `"<aB3xK9mP@example.com>"`

## Code samples

### cf CLI

```cf
cf email-sending get <message-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email/sending/messages/$MESSAGE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

The raw RFC 5322 MIME message.

#### Example

```text
string
```

#### Body (message/rfc822)

Type: `string`

- format: `binary`

### 404

Account or message not found.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": null,
  "success": false
}
```

- `errors` (`email-sending-get-email-message.response.404.errors`; array of object, required)
  - `code` (`email-sending-get-email-message.response.404.errors.code`; number, required)
  - `message` (`email-sending-get-email-message.response.404.errors.message`; string, required)
- `messages` (`email-sending-get-email-message.response.404.messages`; array of object, required)
  - `code` (`email-sending-get-email-message.response.404.messages.code`; number, required)
  - `message` (`email-sending-get-email-message.response.404.messages.message`; string, required)
- `result` (`email-sending-get-email-message.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`email-sending-get-email-message.response.404.success`; boolean, required)
  - one of `false`

### 500

An unexpected error occurred.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": null,
  "success": false
}
```

- `errors` (`email-sending-get-email-message.response.500.errors`; array of object, required)
  - `code` (`email-sending-get-email-message.response.500.errors.code`; number, required)
  - `message` (`email-sending-get-email-message.response.500.errors.message`; string, required)
- `messages` (`email-sending-get-email-message.response.500.messages`; array of object, required)
  - `code` (`email-sending-get-email-message.response.500.messages.code`; number, required)
  - `message` (`email-sending-get-email-message.response.500.messages.message`; string, required)
- `result` (`email-sending-get-email-message.response.500.result`; object, required, nullable)
  - one of `null`
- `success` (`email-sending-get-email-message.response.500.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-sending/methods/get/index.md
