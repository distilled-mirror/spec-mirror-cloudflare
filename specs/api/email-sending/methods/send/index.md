---
title: "Send an email"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Send an email

Path: API Reference › Email Sending

`POST /accounts/{account_id}/email/sending/send`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email/sending/send`

Send an email for the specified account using the structured builder. Provide the sender, recipients, subject, and at least one of text or html; attachments are optional.

Accepted token permissions (at least one required): `Email Sending Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`email-sending-account-send-builder.path.account_id`; string, required) — Identifier of the account.

## Request body

_Required._

- `from` (`email-sending-account-send-builder.from`; one of, required) — Sender email address. Either a plain string or an object with address and name.
  - example: `"sender@example.com"`
  - one of the following:
    - `email-sending_EmailAddressString`
    - `email-sending_EmailAddressObject`
      - `address` (`email-sending_EmailAddressObject.address`; string, required) — Email address (e.g., 'user@example.com').
        - pattern: `^[\x20-\x7E]+$` · example: `"user@example.com"`
      - `name` (`email-sending_EmailAddressObject.name`; string, optional, nullable) — Display name for the email address (e.g., 'John Doe'). Optional; set to null or leave it unset to send the address on its own.
        - example: `"John Doe"`
- `subject` (`email-sending-account-send-builder.subject`; string, required) — Email subject line.
  - example: `"Monthly Report"`
- `attachments` (`email-sending-account-send-builder.attachments`; array\<one of\>, optional) — File attachments and inline images.
  - example: `[{"content":"JVBERi0xLjQK...","disposition":"attachment","filename":"report.pdf","type":"application/pdf"}]`
  - one of the following:
    - `email-sending_EmailAttachment` (`attachment`)
      - `content` (`email-sending_EmailAttachment.content`; string, required) — Base64-encoded content of the attachment.
        - example: `"JVBERi0xLjQK..."`
      - `disposition` (`email-sending_EmailAttachment.disposition`; string, required) — Use 'attachment' for a standard file attachment.
        - one of `"attachment"`
      - `filename` (`email-sending_EmailAttachment.filename`; string, required) — Filename for the attachment.
        - example: `"report.pdf"`
      - `type` (`email-sending_EmailAttachment.type`; string, required) — MIME type of the attachment (e.g., 'application/pdf', 'text/plain').
        - example: `"application/pdf"`
    - `email-sending_EmailInlineAttachment` (`inline`)
      - `content` (`email-sending_EmailInlineAttachment.content`; string, required) — Base64-encoded content of the attachment.
        - example: `"iVBORw0KGgoAAAANSUhEUgAA..."`
      - `content_id` (`email-sending_EmailInlineAttachment.content_id`; string, required) — Content ID used to reference this attachment in HTML via cid: URI (e.g., <img src="cid:logo">).
        - example: `"logo"`
      - `disposition` (`email-sending_EmailInlineAttachment.disposition`; string, required) — Use 'inline' to embed the attachment in the email body.
        - one of `"inline"`
      - `filename` (`email-sending_EmailInlineAttachment.filename`; string, required) — Filename for the attachment.
        - example: `"logo.png"`
      - `type` (`email-sending_EmailInlineAttachment.type`; string, required) — MIME type of the attachment (e.g., 'image/png', 'text/plain').
        - example: `"image/png"`
  - discriminator: `disposition`
- `bcc` (`email-sending-account-send-builder.bcc`; one of, optional) — Blind carbon copy recipient(s). Optional. A single email string, a named address object, or an array of either.
  - example: `["bcc-recipient@example.com"]`
  - one of the following:
    - `email-sending_EmailAddressString`
    - `email-sending_EmailAddressObject`
      - `address` (`email-sending_EmailAddressObject.address`; string, required) — Email address (e.g., 'user@example.com').
        - pattern: `^[\x20-\x7E]+$` · example: `"user@example.com"`
      - `name` (`email-sending_EmailAddressObject.name`; string, optional, nullable) — Display name for the email address (e.g., 'John Doe'). Optional; set to null or leave it unset to send the address on its own.
        - example: `"John Doe"`
    - `array<one of>`
      - one of the following:
        - `email-sending_EmailAddressString`
        - `email-sending_EmailAddressObject`
          - `address` (`email-sending_EmailAddressObject.address`; string, required) — Email address (e.g., 'user@example.com').
            - pattern: `^[\x20-\x7E]+$` · example: `"user@example.com"`
          - `name` (`email-sending_EmailAddressObject.name`; string, optional, nullable) — Display name for the email address (e.g., 'John Doe'). Optional; set to null or leave it unset to send the address on its own.
            - example: `"John Doe"`
- `cc` (`email-sending-account-send-builder.cc`; one of, optional) — Carbon copy recipient(s). Optional. A single email string, a named address object, or an array of either.
  - example: `["cc-recipient@example.com"]`
  - one of the following:
    - `email-sending_EmailAddressString`
    - `email-sending_EmailAddressObject`
      - `address` (`email-sending_EmailAddressObject.address`; string, required) — Email address (e.g., 'user@example.com').
        - pattern: `^[\x20-\x7E]+$` · example: `"user@example.com"`
      - `name` (`email-sending_EmailAddressObject.name`; string, optional, nullable) — Display name for the email address (e.g., 'John Doe'). Optional; set to null or leave it unset to send the address on its own.
        - example: `"John Doe"`
    - `array<one of>`
      - one of the following:
        - `email-sending_EmailAddressString`
        - `email-sending_EmailAddressObject`
          - `address` (`email-sending_EmailAddressObject.address`; string, required) — Email address (e.g., 'user@example.com').
            - pattern: `^[\x20-\x7E]+$` · example: `"user@example.com"`
          - `name` (`email-sending_EmailAddressObject.name`; string, optional, nullable) — Display name for the email address (e.g., 'John Doe'). Optional; set to null or leave it unset to send the address on its own.
            - example: `"John Doe"`
- `headers` (`email-sending-account-send-builder.headers`; map of string, optional) — Custom email headers as key-value pairs.
  - example: `{"X-Custom-Header":"value"}`
- `html` (`email-sending-account-send-builder.html`; string, optional) — HTML body of the email. Provide at least one of text or html (non-empty).
  - example: `"<h1>Hello</h1><p>Please find your report attached.</p>"`
- `reply_to` (`email-sending-account-send-builder.reply_to`; one of, optional) — Reply-to address. Either a plain string or an object with address and name.
  - example: `"replies@example.com"`
  - one of the following:
    - `email-sending_EmailAddressString`
    - `email-sending_EmailAddressObject`
      - `address` (`email-sending_EmailAddressObject.address`; string, required) — Email address (e.g., 'user@example.com').
        - pattern: `^[\x20-\x7E]+$` · example: `"user@example.com"`
      - `name` (`email-sending_EmailAddressObject.name`; string, optional, nullable) — Display name for the email address (e.g., 'John Doe'). Optional; set to null or leave it unset to send the address on its own.
        - example: `"John Doe"`
- `text` (`email-sending-account-send-builder.text`; string, optional) — Plain text body of the email. Provide at least one of text or html (non-empty).
  - example: `"Hello\n\nPlease find your report attached."`
- `to` (`email-sending-account-send-builder.to`; one of, optional) — Recipient(s). Optional if cc or bcc is provided. A single email string, a named address object, or an array of either.
  - example: `["recipient@example.com"]`
  - one of the following:
    - `email-sending_EmailAddressString`
    - `email-sending_EmailAddressObject`
      - `address` (`email-sending_EmailAddressObject.address`; string, required) — Email address (e.g., 'user@example.com').
        - pattern: `^[\x20-\x7E]+$` · example: `"user@example.com"`
      - `name` (`email-sending_EmailAddressObject.name`; string, optional, nullable) — Display name for the email address (e.g., 'John Doe'). Optional; set to null or leave it unset to send the address on its own.
        - example: `"John Doe"`
    - `array<one of>`
      - one of the following:
        - `email-sending_EmailAddressString`
        - `email-sending_EmailAddressObject`
          - `address` (`email-sending_EmailAddressObject.address`; string, required) — Email address (e.g., 'user@example.com').
            - pattern: `^[\x20-\x7E]+$` · example: `"user@example.com"`
          - `name` (`email-sending_EmailAddressObject.name`; string, optional, nullable) — Display name for the email address (e.g., 'John Doe'). Optional; set to null or leave it unset to send the address on its own.
            - example: `"John Doe"`

And any of the following:

- `object`
- `object`

## Example request

```json
{
  "attachments": [
    {
      "content": "JVBERi0xLjQK...",
      "disposition": "attachment",
      "filename": "report.pdf",
      "type": "application/pdf"
    }
  ],
  "from": "sender@example.com",
  "html": "<h1>Hello</h1><p>Please find your report attached.</p>",
  "subject": "Monthly Report",
  "text": "Hello\n\nPlease find your report attached.",
  "to": [
    "recipient@example.com"
  ]
}
```

## Code samples

### cf CLI

```cf
cf email-sending send \
    --subject <subject>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email/sending/send \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"attachments":[{"content":"JVBERi0xLjQK...","disposition":"attachment","filename":"report.pdf","type":"application/pdf"}],"from":"sender@example.com","html":"<h1>Hello</h1><p>Please find your report attached.</p>","subject":"Monthly Report","text":"Hello\n\nPlease find your report attached.","to":["recipient@example.com"]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.emailSending.send({
  account_id: 'account_id',
  body: {
    attachments: [
      {
        content: 'JVBERi0xLjQK...',
        disposition: 'attachment',
        filename: 'report.pdf',
        type: 'application/pdf',
      },
    ],
    from: 'sender@example.com',
    html: '<h1>Hello</h1><p>Please find your report attached.</p>',
    subject: 'Monthly Report',
    text: 'Hello\n\nPlease find your report attached.',
    to: ['recipient@example.com'],
  },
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
response = client.email_sending.send(
    account_id="account_id",
    body={
        "attachments": [{
            "content": "JVBERi0xLjQK...",
            "disposition": "attachment",
            "filename": "report.pdf",
            "type": "application/pdf",
        }],
        "from": "sender@example.com",
        "html": "<h1>Hello</h1><p>Please find your report attached.</p>",
        "subject": "Monthly Report",
        "text": "Hello\n\nPlease find your report attached.",
        "to": ["recipient@example.com"],
    },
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
  "github.com/cloudflare/cloudflare-go/shared"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.EmailSending.Send(context.TODO(), email_sending.EmailSendingSendParams{
    AccountID: cloudflare.F("account_id"),
    Body: email_sending.EmailSendingSendParamsBody{

    },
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

- `errors` (`email-sending-account-send-builder.response.200.errors`; array of object, required)
  - `code` (`email-sending-account-send-builder.response.200.errors.code`; number, required)
  - `message` (`email-sending-account-send-builder.response.200.errors.message`; string, required)
- `messages` (`email-sending-account-send-builder.response.200.messages`; array of object, required)
  - `code` (`email-sending-account-send-builder.response.200.messages.code`; number, required)
  - `message` (`email-sending-account-send-builder.response.200.messages.message`; string, required)
- `result` (`email-sending-account-send-builder.response.200.result`; object, required)
  - example: `{"delivered":["recipient@example.com"],"message_id":"<aB3xK9mP2qR5sT8uV0wX1yZ4cD6fG7hJ9kL0@example.com>","permanent_bounces":[],"queued":[],"suppressed_recipients":[]}`
  - `delivered` (`email-sending-account-send-builder.response.200.result.delivered`; array of string, required) — Email addresses to which the message was delivered immediately.
    - pattern: `^[\x20-\x7E]+$` · example: `["recipient@example.com"]`
  - `message_id` (`email-sending-account-send-builder.response.200.result.message_id`; string, required) — Message ID of the sent email.
    - pattern: `^[\x20-\x7E]+$` · example: `"<aB3xK9mP2qR5sT8uV0wX1yZ4cD6fG7hJ9kL0@example.com>"`
  - `permanent_bounces` (`email-sending-account-send-builder.response.200.result.permanent_bounces`; array of string, required) — Email addresses that permanently bounced.
    - pattern: `^[\x20-\x7E]+$` · example: `[]`
  - `queued` (`email-sending-account-send-builder.response.200.result.queued`; array of string, required) — Email addresses for which delivery was queued for later.
    - pattern: `^[\x20-\x7E]+$` · example: `[]`
  - `suppressed_recipients` (`email-sending-account-send-builder.response.200.result.suppressed_recipients`; array of string, required) — Email addresses dropped because they are on the suppression list. Returned when suppressed-recipient dropping is enabled for the sending subdomain; otherwise the request fails instead.
    - pattern: `^[\x20-\x7E]+$` · example: `[]`
- `success` (`email-sending-account-send-builder.response.200.success`; boolean, required)
  - one of `true`
- `result_info` (`email-sending-account-send-builder.response.200.result_info`; object, optional)
  - `count` (`email-sending-account-send-builder.response.200.result_info.count`; number, required)
  - `per_page` (`email-sending-account-send-builder.response.200.result_info.per_page`; number, required)
  - `total_count` (`email-sending-account-send-builder.response.200.result_info.total_count`; number, required)
  - `cursor` (`email-sending-account-send-builder.response.200.result_info.cursor`; string, optional)
  - `page` (`email-sending-account-send-builder.response.200.result_info.page`; number, optional)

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

- `errors` (`email-sending-account-send-builder.response.400.errors`; array of object, required)
  - `code` (`email-sending-account-send-builder.response.400.errors.code`; number, required, nullable)
  - `message` (`email-sending-account-send-builder.response.400.errors.message`; string, required)
    - one of `"email.sending.error.invalid_request_schema"`, `"email.sending.error.email.invalid"`, `"email.sending.error.email.no_content_length"`, `"email.sending.error.email.too_big"`, `"email.sending.error.email.recipient_suppressed"`
- `messages` (`email-sending-account-send-builder.response.400.messages`; array of string, required)
- `result` (`email-sending-account-send-builder.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`email-sending-account-send-builder.response.400.success`; boolean, required)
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

- `errors` (`email-sending-account-send-builder.response.403.errors`; array of object, required)
  - `code` (`email-sending-account-send-builder.response.403.errors.code`; number, required, nullable)
  - `message` (`email-sending-account-send-builder.response.403.errors.message`; string, required)
    - one of `"email.sending.error.email.sending_disabled"`, `"email.sending.error.email.sender_not_configured"`, `"email.sending.error.email.account_suspended"`, `"email.sending.error.email.recipient_plan_restricted"`
- `messages` (`email-sending-account-send-builder.response.403.messages`; array of string, required)
- `result` (`email-sending-account-send-builder.response.403.result`; object, required, nullable)
  - one of `null`
- `success` (`email-sending-account-send-builder.response.403.success`; boolean, required)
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

- `errors` (`email-sending-account-send-builder.response.409.errors`; array of object, required)
  - `code` (`email-sending-account-send-builder.response.409.errors.code`; number, required, nullable)
  - `message` (`email-sending-account-send-builder.response.409.errors.message`; string, required)
    - one of `"email.sending.error.email.sending_not_ready"`
- `messages` (`email-sending-account-send-builder.response.409.messages`; array of string, required)
- `result` (`email-sending-account-send-builder.response.409.result`; object, required, nullable)
  - one of `null`
- `success` (`email-sending-account-send-builder.response.409.success`; boolean, required)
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

- `errors` (`email-sending-account-send-builder.response.429.errors`; array of object, required)
  - `code` (`email-sending-account-send-builder.response.429.errors.code`; number, required, nullable)
  - `message` (`email-sending-account-send-builder.response.429.errors.message`; string, required)
    - one of `"email.sending.error.throttled"`
- `messages` (`email-sending-account-send-builder.response.429.messages`; array of string, required)
- `result` (`email-sending-account-send-builder.response.429.result`; object, required, nullable)
  - one of `null`
- `success` (`email-sending-account-send-builder.response.429.success`; boolean, required)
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

- `errors` (`email-sending-account-send-builder.response.500.errors`; array of object, required)
  - `code` (`email-sending-account-send-builder.response.500.errors.code`; number, required, nullable)
  - `message` (`email-sending-account-send-builder.response.500.errors.message`; string, required)
    - one of `"email.sending.error.internal_server"`
- `messages` (`email-sending-account-send-builder.response.500.messages`; array of string, required)
- `result` (`email-sending-account-send-builder.response.500.result`; object, required, nullable)
  - one of `null`
- `success` (`email-sending-account-send-builder.response.500.success`; boolean, required)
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

- `errors` (`email-sending-account-send-builder.response.503.errors`; array of object, required)
  - `code` (`email-sending-account-send-builder.response.503.errors.code`; number, required, nullable)
  - `message` (`email-sending-account-send-builder.response.503.errors.message`; string, required)
    - one of `"email.sending.error.authentication.upstream"`
- `messages` (`email-sending-account-send-builder.response.503.messages`; array of string, required)
- `result` (`email-sending-account-send-builder.response.503.result`; object, required, nullable)
  - one of `null`
- `success` (`email-sending-account-send-builder.response.503.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-sending/methods/send/index.md
