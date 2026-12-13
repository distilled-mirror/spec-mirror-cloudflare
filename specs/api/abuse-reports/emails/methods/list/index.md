---
title: "List abuse report emails"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List abuse report emails

Path: API Reference › Abuse Reports › Emails

`GET /accounts/{account_id}/abuse-reports/{report_id}/emails`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/abuse-reports/{report_id}/emails`

List emails sent to the customer for an abuse report. Returns all successful customer emails sent for the specified abuse report. Does not include emails sent to hosts or submitters.

Accepted token permissions (at least one required): `Trust and Safety Write`, `Trust and Safety Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`ListEmails.path.account_id`; string, required) — Cloudflare Account ID
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `report_id` (`ListEmails.path.report_id`; string, required) — Abuse Report ID

## Query parameters

- `page` (`ListEmails.query.page`; integer, optional) — Page number to retrieve (default 1)
- `per_page` (`ListEmails.query.per_page`; integer, optional) — Number of emails per page (default 20, max 100)
  - minimum: `1`

## Code samples

### cf CLI

```cf
cf abuse-reports emails list \
    --report-id <report-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/abuse-reports/$REPORT_ID/emails \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List abuse report emails successful

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "result": {
    "emails": [
      {
        "body": "string",
        "id": "string",
        "recipient": "string",
        "sent_at": "2009-11-10T23:00:00Z",
        "subject": "string"
      }
    ]
  },
  "result_info": {
    "count": 0,
    "page": 0,
    "per_page": 0,
    "total_count": 0,
    "total_pages": 0
  },
  "success": true
}
```

- `success` (`ListEmails.response.200.success`; boolean, required)
- `errors` (`ListEmails.response.200.errors`; array of object, optional)
  - `message` (`ListEmails.response.200.errors.message`; string, required)
- `messages` (`ListEmails.response.200.messages`; array of object, optional)
  - `message` (`ListEmails.response.200.messages.message`; string, required)
- `result` (`ListEmails.response.200.result`; object, optional)
  - `emails` (`ListEmails.response.200.result.emails`; array of object, required)
    - `body` (`ListEmails.response.200.result.emails.body`; string, required) — Body content of the email.
    - `id` (`ListEmails.response.200.result.emails.id`; string, required) — Unique identifier of the email.
    - `recipient` (`ListEmails.response.200.result.emails.recipient`; string, required) — Email address of the recipient.
    - `sent_at` (`ListEmails.response.200.result.emails.sent_at`; string, required) — When the email was sent. Time in RFC 3339 format (https://www.rfc-editor.org/rfc/rfc3339.html)
      - example: `"2009-11-10T23:00:00Z"`
    - `subject` (`ListEmails.response.200.result.emails.subject`; string, required) — Subject line of the email.
- `result_info` (`ListEmails.response.200.result_info`; object, optional)
  - `count` (`ListEmails.response.200.result_info.count`; number, required)
  - `page` (`ListEmails.response.200.result_info.page`; number, required)
  - `per_page` (`ListEmails.response.200.result_info.per_page`; number, required)
  - `total_count` (`ListEmails.response.200.result_info.total_count`; number, required)
  - `total_pages` (`ListEmails.response.200.result_info.total_pages`; number, required)

### 400

Bad request - invalid parameters or report not found

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "success": true
}
```

- `success` (`ListEmails.response.400.success`; boolean, required)
- `errors` (`ListEmails.response.400.errors`; array of object, optional)
  - `message` (`ListEmails.response.400.errors.message`; string, required)
- `messages` (`ListEmails.response.400.messages`; array of object, optional)
  - `message` (`ListEmails.response.400.messages.message`; string, required)

### 401

The request is not authorized. Missing or invalid credentials may be
rejected with the standard Cloudflare API authentication error. If
credentials are valid, the API token does not have the
`Trust and Safety Read` or `Trust and Safety Write` permission for
this account.

#### Example

```json
{
  "errors": [
    {
      "code": 10000,
      "message": "Authentication error"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

One of the following:

- `abuse-reports_CloudflareAPIErrorResponse`
  - `errors` (`abuse-reports_CloudflareAPIErrorResponse.errors`; array of object, required) — Cloudflare API error details.
    - example: `[{"code":10000,"message":"Authentication error"}]`
    - `message` (`abuse-reports_CloudflareAPIErrorResponse.errors.message`; string, required)
    - `code` (`abuse-reports_CloudflareAPIErrorResponse.errors.code`; one of, optional)
      - one of the following: `string`, `number`
  - `messages` (`abuse-reports_CloudflareAPIErrorResponse.messages`; array of object, required) — Informational messages.
    - example: `[]`
    - `message` (`abuse-reports_CloudflareAPIErrorResponse.messages.message`; string, required)
  - `result` (`abuse-reports_CloudflareAPIErrorResponse.result`; object, required, nullable) — Always null for this error response.
  - `success` (`abuse-reports_CloudflareAPIErrorResponse.success`; boolean, required) — Whether the request succeeded.
    - example: `false`
- `abuse-reports_AuthErrorResponse`
  - `err_code` (`abuse-reports_AuthErrorResponse.err_code`; string, required) — Machine-readable error code.
    - example: `"unknown_err"`
  - `error_code` (`abuse-reports_AuthErrorResponse.error_code`; string, required) — Legacy alias for err_code.
    - example: `"unknown_err"`
  - `msg` (`abuse-reports_AuthErrorResponse.msg`; string, required) — Human-readable description of the authorization error. Submission entitlement failures return "Not entitled to use feature: Abuse Report API".
    - example: `"Not entitled to use feature: Abuse Report API"`
  - `result` (`abuse-reports_AuthErrorResponse.result`; string, required) — The result is 'error' for an error response.
    - example: `"error"`

### 403

Cloudflare's API layer rejected the request because the API token or
OAuth grant does not have the required Trust and Safety permission for
this account. The response uses error code `10000`.

#### Example

```json
{
  "errors": [
    {
      "code": 10000,
      "message": "Authentication error"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`ListEmails.response.403.errors`; array of object, required) — Cloudflare API error details.
  - example: `[{"code":10000,"message":"Authentication error"}]`
  - `message` (`ListEmails.response.403.errors.message`; string, required)
  - `code` (`ListEmails.response.403.errors.code`; one of, optional)
    - one of the following: `string`, `number`
- `messages` (`ListEmails.response.403.messages`; array of object, required) — Informational messages.
  - example: `[]`
  - `message` (`ListEmails.response.403.messages.message`; string, required)
- `result` (`ListEmails.response.403.result`; object, required, nullable) — Always null for this error response.
- `success` (`ListEmails.response.403.success`; boolean, required) — Whether the request succeeded.
  - example: `false`

### 500

Failed to list abuse report emails

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "success": true
}
```

- `success` (`ListEmails.response.500.success`; boolean, required)
- `errors` (`ListEmails.response.500.errors`; array of object, optional)
  - `message` (`ListEmails.response.500.errors.message`; string, required)
- `messages` (`ListEmails.response.500.messages`; array of object, optional)
  - `message` (`ListEmails.response.500.messages.message`; string, required)


Source: https://docs.cf-api-docs.workers.dev/api/abuse-reports/emails/methods/list/index.md
