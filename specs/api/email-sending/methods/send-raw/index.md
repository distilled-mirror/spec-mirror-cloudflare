---
title: "Send a raw MIME email"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Send a raw MIME email

Path: API Reference › Email Sending

`POST /accounts/{account_id}/email/sending/send_raw`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email/sending/send_raw`

Send a raw RFC 5322 (MIME) email for the specified account. Provide the full MIME message plus the SMTP envelope (from and recipients).

Accepted token permissions (at least one required): `Email Sending Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`email-sending-account-send-raw-message.path.account_id`; string, required) — Identifier of the account.

## Request body

_Required._

- `from` (`email-sending-account-send-raw-message.from`; string, required) — Sender email address.
  - pattern: `^[\x20-\x7E]+$` · example: `"sender@example.com"`
- `mime_message` (`email-sending-account-send-raw-message.mime_message`; string, required) — The full MIME-encoded email message. Should include standard RFC 5322 headers such as From, To, Subject, and Content-Type. The from and recipients fields in the request body control SMTP envelope routing; the From and To headers in the MIME message control what the recipient's email client displays.
  - example: `"From: sender@example.com\r\nTo: recipient@example.com\r\nSubject: Hello\r\nContent-Type: text/plain\r\n\r\nHello, World!"`
- `recipients` (`email-sending-account-send-raw-message.recipients`; array of string, required) — List of recipient email addresses.
  - pattern: `^[\x20-\x7E]+$` · example: `["recipient@example.com"]`

## Example request

```json
{
  "from": "sender@example.com",
  "mime_message": "From: sender@example.com\r\nTo: recipient@example.com\r\nSubject: Hello\r\nContent-Type: text/plain\r\n\r\nHello, World!",
  "recipients": [
    "recipient@example.com"
  ]
}
```

## Code samples

### cf CLI

```cf
cf email-sending send-raw \
    --from <from> \
    --mime-message <mime-message> \
    --recipients <recipients>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email/sending/send_raw \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"from":"sender@example.com","mime_message":"From: sender@example.com\r\nTo: recipient@example.com\r\nSubject: Hello\r\nContent-Type: text/plain\r\n\r\nHello, World!","recipients":["recipient@example.com"]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.emailSending.sendRaw({
  account_id: 'account_id',
  from: 'sender@example.com',
  mime_message:
    'From: sender@example.com\r\nTo: recipient@example.com\r\nSubject: Hello\r\nContent-Type: text/plain\r\n\r\nHello, World!',
  recipients: ['recipient@example.com'],
});

console.log(response.message_id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.email_sending.send_raw(
    account_id="account_id",
    from_="sender@example.com",
    mime_message="From: sender@example.com\r\nTo: recipient@example.com\r\nSubject: Hello\r\nContent-Type: text/plain\r\n\r\nHello, World!",
    recipients=["recipient@example.com"],
)
print(response.message_id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/email_sending"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.EmailSending.SendRaw(context.TODO(), email_sending.EmailSendingSendRawParams{
    AccountID: cloudflare.F("account_id"),
    From: cloudflare.F("sender@example.com"),
    MimeMessage: cloudflare.F("From: sender@example.com\r\nTo: recipient@example.com\r\nSubject: Hello\r\nContent-Type: text/plain\r\n\r\nHello, World!"),
    Recipients: cloudflare.F([]string{"recipient@example.com"}),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.MessageID)
}

```

## Responses

### 200

Email sending results.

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
  "result": {
    "delivered": [
      "recipient@example.com"
    ],
    "message_id": "<aB3xK9mP2qR5sT8uV0wX1yZ4cD6fG7hJ9kL0@example.com>",
    "permanent_bounces": [],
    "queued": [],
    "suppressed_recipients": []
  },
  "result_info": {
    "count": 0,
    "cursor": "string",
    "page": 0,
    "per_page": 0,
    "total_count": 0
  },
  "success": true
}
```

- `errors` (`email-sending-account-send-raw-message.response.200.errors`; array of object, required)
  - `code` (`email-sending-account-send-raw-message.response.200.errors.code`; number, required)
  - `message` (`email-sending-account-send-raw-message.response.200.errors.message`; string, required)
- `messages` (`email-sending-account-send-raw-message.response.200.messages`; array of object, required)
  - `code` (`email-sending-account-send-raw-message.response.200.messages.code`; number, required)
  - `message` (`email-sending-account-send-raw-message.response.200.messages.message`; string, required)
- `result` (`email-sending-account-send-raw-message.response.200.result`; object, required)
  - example: `{"delivered":["recipient@example.com"],"message_id":"<aB3xK9mP2qR5sT8uV0wX1yZ4cD6fG7hJ9kL0@example.com>","permanent_bounces":[],"queued":[],"suppressed_recipients":[]}`
  - `delivered` (`email-sending-account-send-raw-message.response.200.result.delivered`; array of string, required) — Email addresses to which the message was delivered immediately.
    - pattern: `^[\x20-\x7E]+$` · example: `["recipient@example.com"]`
  - `message_id` (`email-sending-account-send-raw-message.response.200.result.message_id`; string, required) — Message ID of the sent email.
    - pattern: `^[\x20-\x7E]+$` · example: `"<aB3xK9mP2qR5sT8uV0wX1yZ4cD6fG7hJ9kL0@example.com>"`
  - `permanent_bounces` (`email-sending-account-send-raw-message.response.200.result.permanent_bounces`; array of string, required) — Email addresses that permanently bounced.
    - pattern: `^[\x20-\x7E]+$` · example: `[]`
  - `queued` (`email-sending-account-send-raw-message.response.200.result.queued`; array of string, required) — Email addresses for which delivery was queued for later.
    - pattern: `^[\x20-\x7E]+$` · example: `[]`
  - `suppressed_recipients` (`email-sending-account-send-raw-message.response.200.result.suppressed_recipients`; array of string, required) — Email addresses dropped because they are on the suppression list. Returned when suppressed-recipient dropping is enabled for the sending subdomain; otherwise the request fails instead.
    - pattern: `^[\x20-\x7E]+$` · example: `[]`
- `success` (`email-sending-account-send-raw-message.response.200.success`; boolean, required)
  - one of `true`
- `result_info` (`email-sending-account-send-raw-message.response.200.result_info`; object, optional)
  - `count` (`email-sending-account-send-raw-message.response.200.result_info.count`; number, required)
  - `per_page` (`email-sending-account-send-raw-message.response.200.result_info.per_page`; number, required)
  - `total_count` (`email-sending-account-send-raw-message.response.200.result_info.total_count`; number, required)
  - `cursor` (`email-sending-account-send-raw-message.response.200.result_info.cursor`; string, optional)
  - `page` (`email-sending-account-send-raw-message.response.200.result_info.page`; number, optional)

### 400

Invalid request, generally because of the format/content of the email send request. No email will be sent when this happens.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "email.sending.error.invalid_request_schema"
    }
  ],
  "messages": [
    "string"
  ],
  "result": null,
  "success": false
}
```

- `errors` (`email-sending-account-send-raw-message.response.400.errors`; array of object, required)
  - `code` (`email-sending-account-send-raw-message.response.400.errors.code`; number, required, nullable)
  - `message` (`email-sending-account-send-raw-message.response.400.errors.message`; string, required)
    - one of `"email.sending.error.invalid_request_schema"`, `"email.sending.error.email.invalid"`, `"email.sending.error.email.no_content_length"`, `"email.sending.error.email.too_big"`, `"email.sending.error.email.recipient_suppressed"`
- `messages` (`email-sending-account-send-raw-message.response.400.messages`; array of string, required)
- `result` (`email-sending-account-send-raw-message.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`email-sending-account-send-raw-message.response.400.success`; boolean, required)
  - one of `false`

### 403

Email sending is disabled, the sending domain is not configured for email sending, email sending is suspended for this account, or a recipient is not a verified address and the account's plan allows sending only to verified addresses.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "email.sending.error.email.sending_disabled"
    }
  ],
  "messages": [
    "string"
  ],
  "result": null,
  "success": false
}
```

- `errors` (`email-sending-account-send-raw-message.response.403.errors`; array of object, required)
  - `code` (`email-sending-account-send-raw-message.response.403.errors.code`; number, required, nullable)
  - `message` (`email-sending-account-send-raw-message.response.403.errors.message`; string, required)
    - one of `"email.sending.error.email.sending_disabled"`, `"email.sending.error.email.sender_not_configured"`, `"email.sending.error.email.account_suspended"`, `"email.sending.error.email.recipient_plan_restricted"`
- `messages` (`email-sending-account-send-raw-message.response.403.messages`; array of string, required)
- `result` (`email-sending-account-send-raw-message.response.403.result`; object, required, nullable)
  - one of `null`
- `success` (`email-sending-account-send-raw-message.response.403.success`; boolean, required)
  - one of `false`

### 409

Email Sending setup is still in progress. Retry later; no email was sent.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "email.sending.error.email.sending_not_ready"
    }
  ],
  "messages": [
    "string"
  ],
  "result": null,
  "success": false
}
```

- `errors` (`email-sending-account-send-raw-message.response.409.errors`; array of object, required)
  - `code` (`email-sending-account-send-raw-message.response.409.errors.code`; number, required, nullable)
  - `message` (`email-sending-account-send-raw-message.response.409.errors.message`; string, required)
    - one of `"email.sending.error.email.sending_not_ready"`
- `messages` (`email-sending-account-send-raw-message.response.409.messages`; array of string, required)
- `result` (`email-sending-account-send-raw-message.response.409.result`; object, required, nullable)
  - one of `null`
- `success` (`email-sending-account-send-raw-message.response.409.success`; boolean, required)
  - one of `false`

### 429

Account/zone has surpassed the rate at which it can send email, please try again later. No email will be sent when this happens.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "email.sending.error.throttled"
    }
  ],
  "messages": [
    "string"
  ],
  "result": null,
  "success": false
}
```

- `errors` (`email-sending-account-send-raw-message.response.429.errors`; array of object, required)
  - `code` (`email-sending-account-send-raw-message.response.429.errors.code`; number, required, nullable)
  - `message` (`email-sending-account-send-raw-message.response.429.errors.message`; string, required)
    - one of `"email.sending.error.throttled"`
- `messages` (`email-sending-account-send-raw-message.response.429.messages`; array of string, required)
- `result` (`email-sending-account-send-raw-message.response.429.result`; object, required, nullable)
  - one of `null`
- `success` (`email-sending-account-send-raw-message.response.429.success`; boolean, required)
  - one of `false`

### 500

An unexpected error while processing the email send request. No email will be sent when this happens.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "email.sending.error.internal_server"
    }
  ],
  "messages": [
    "string"
  ],
  "result": null,
  "success": false
}
```

- `errors` (`email-sending-account-send-raw-message.response.500.errors`; array of object, required)
  - `code` (`email-sending-account-send-raw-message.response.500.errors.code`; number, required, nullable)
  - `message` (`email-sending-account-send-raw-message.response.500.errors.message`; string, required)
    - one of `"email.sending.error.internal_server"`
- `messages` (`email-sending-account-send-raw-message.response.500.messages`; array of string, required)
- `result` (`email-sending-account-send-raw-message.response.500.result`; object, required, nullable)
  - one of `null`
- `success` (`email-sending-account-send-raw-message.response.500.success`; boolean, required)
  - one of `false`

### 503

Authorization service is temporarily unavailable. Retry later; no email was sent.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "email.sending.error.authentication.upstream"
    }
  ],
  "messages": [
    "string"
  ],
  "result": null,
  "success": false
}
```

- `errors` (`email-sending-account-send-raw-message.response.503.errors`; array of object, required)
  - `code` (`email-sending-account-send-raw-message.response.503.errors.code`; number, required, nullable)
  - `message` (`email-sending-account-send-raw-message.response.503.errors.message`; string, required)
    - one of `"email.sending.error.authentication.upstream"`
- `messages` (`email-sending-account-send-raw-message.response.503.messages`; array of string, required)
- `result` (`email-sending-account-send-raw-message.response.503.result`; object, required, nullable)
  - one of `null`
- `success` (`email-sending-account-send-raw-message.response.503.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-sending/methods/send-raw/index.md
