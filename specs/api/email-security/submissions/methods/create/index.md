---
title: "Create new submissions"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create new submissions

Path: API Reference › Email Security › Submissions

`POST /accounts/{account_id}/email-security/submissions`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email-security/submissions`

Submits messages for reclassification or to report missed detections.

Accepted token permissions (at least one required): `Cloud Email Security: Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email_security_create_submissions.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

One of the following:

- `object`
  - `messages` (`email_security_create_submissions.1.messages`; array of object, required)
    - `alert_id` (`email_security_create_submissions.1.messages.alert_id`; string, required) — Alert ID of the detection to reclassify.
    - `expected_disposition` (`email_security_create_submissions.1.messages.expected_disposition`; string, required) — The disposition a message is submitted to have.
      - one of `"MALICIOUS"`, `"SUSPICIOUS"`, `"SPOOF"`, `"SPAM"`, `"BULK"`, `"NONE"`
    - `escalated_submission_id` (`email_security_create_submissions.1.messages.escalated_submission_id`; string, optional) — Submission ID of the original user submission, when reclassifying an escalated user report.
  - `type` (`email_security_create_submissions.1.type`; string, required)
    - one of `"reclassification"`
- `object`
  - `messages` (`email_security_create_submissions.2.messages`; array of object, required)
    - `expected_disposition` (`email_security_create_submissions.2.messages.expected_disposition`; string, required) — The disposition a message is submitted to have.
      - one of `"MALICIOUS"`, `"SUSPICIOUS"`, `"SPOOF"`, `"SPAM"`, `"BULK"`, `"NONE"`
    - `message_id` (`email_security_create_submissions.2.messages.message_id`; string, required) — Message-ID header value of the reported message.
    - `postfix_id` (`email_security_create_submissions.2.messages.postfix_id`; string, required) — The identifier of the message.
      - example: `"4Njp3P0STMz2c02Q"`
    - `recipient_emails` (`email_security_create_submissions.2.messages.recipient_emails`; array of string, required) — Recipient email addresses of the reported message.
    - `eml_content` (`email_security_create_submissions.2.messages.eml_content`; string, optional) — Base64 encoded content of the EML file.
    - `escalated_submission_id` (`email_security_create_submissions.2.messages.escalated_submission_id`; string, optional) — Submission ID of the original user submission, when escalating an escalated user report.
  - `type` (`email_security_create_submissions.2.type`; string, required)
    - one of `"missed_detection"`

Discriminator: `type`

## Example request

```json
{
  "messages": [
    {
      "alert_id": "string",
      "escalated_submission_id": "string",
      "expected_disposition": "MALICIOUS"
    }
  ],
  "type": "reclassification"
}
```

## Code samples

### cf CLI

```cf
cf email-security submissions create \
    --messages <messages> \
    --type <type>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email-security/submissions \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"messages":[{"alert_id":"<alert_id>","expected_disposition":"MALICIOUS"}],"type":"reclassification"}'
```

## Responses

### 202

Submission accepted.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "results": [
      {
        "accepted": true,
        "error": "string",
        "id": "string"
      }
    ]
  }
}
```

- `errors` (`email_security_create_submissions.response.202.errors`; array of object, required)
  - example: `[]`
  - `code` (`email_security_create_submissions.response.202.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_create_submissions.response.202.errors.message`; string, required)
  - `documentation_url` (`email_security_create_submissions.response.202.errors.documentation_url`; string, optional)
  - `source` (`email_security_create_submissions.response.202.errors.source`; object, optional)
    - `pointer` (`email_security_create_submissions.response.202.errors.source.pointer`; string, optional)
- `messages` (`email_security_create_submissions.response.202.messages`; array of object, required)
  - example: `[]`
  - `code` (`email_security_create_submissions.response.202.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email_security_create_submissions.response.202.messages.message`; string, required)
  - `documentation_url` (`email_security_create_submissions.response.202.messages.documentation_url`; string, optional)
  - `source` (`email_security_create_submissions.response.202.messages.source`; object, optional)
    - `pointer` (`email_security_create_submissions.response.202.messages.source.pointer`; string, optional)
- `success` (`email_security_create_submissions.response.202.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email_security_create_submissions.response.202.result`; object, required)
  - `results` (`email_security_create_submissions.response.202.result.results`; array of object, required)
    - `accepted` (`email_security_create_submissions.response.202.result.results.accepted`; boolean, required)
    - `id` (`email_security_create_submissions.response.202.result.results.id`; string, required)
    - `error` (`email_security_create_submissions.response.202.result.results.error`; string, optional, nullable)

### 4XX

Client error.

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

- `errors` (`email_security_create_submissions.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`email_security_create_submissions.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`email_security_create_submissions.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`email_security_create_submissions.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/email-security/submissions/methods/create/index.md
