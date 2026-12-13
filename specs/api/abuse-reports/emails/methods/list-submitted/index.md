---
title: "List emails sent to an abuse report submitter"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List emails sent to an abuse report submitter

Path: API Reference › Abuse Reports › Emails

`GET /accounts/{account_id}/abuse-reports/submitted/{report_id}/emails`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/abuse-reports/submitted/{report_id}/emails`

List successful emails sent to the submitter of a report submitted by the account. Does not include emails sent to customers or hosts.

Accepted token permissions (at least one required): `Trust and Safety Write`, `Trust and Safety Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`ListSubmittedAbuseReportEmails.path.account_id`; string, required) — Cloudflare Account ID
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `report_id` (`ListSubmittedAbuseReportEmails.path.report_id`; string, required) — Public report code.

## Query parameters

- `page` (`ListSubmittedAbuseReportEmails.query.page`; integer, optional) — Page number to retrieve (default 1).
- `per_page` (`ListSubmittedAbuseReportEmails.query.per_page`; integer, optional) — Number of emails per page (default 20, max 100).
  - minimum: `1`

## Code samples

### cf CLI

```cf
cf abuse-reports emails list-submitted <report-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/abuse-reports/submitted/$REPORT_ID/emails \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const emailListResponse of client.abuseReports.submitted.emails.list('report_id', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(emailListResponse.emails);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.abuse_reports.submitted.emails.list(
    report_id="report_id",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result.items[0]
print(page.emails)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/abuse_reports"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.AbuseReports.Submitted.Emails.List(
    context.TODO(),
    "report_id",
    abuse_reports.SubmittedEmailListParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Submitted abuse report emails listed successfully.

#### Example

```json
{
  "errors": [
    {
      "code": "string",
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

- `result` (`ListSubmittedAbuseReportEmails.response.200.result`; object, required)
  - `emails` (`ListSubmittedAbuseReportEmails.response.200.result.emails`; array of object, required)
    - `body` (`ListSubmittedAbuseReportEmails.response.200.result.emails.body`; string, required) — Body content of the email.
    - `id` (`ListSubmittedAbuseReportEmails.response.200.result.emails.id`; string, required) — Unique identifier of the email.
    - `recipient` (`ListSubmittedAbuseReportEmails.response.200.result.emails.recipient`; string, required) — Email address of the recipient.
    - `sent_at` (`ListSubmittedAbuseReportEmails.response.200.result.emails.sent_at`; string, required) — When the email was sent. Time in RFC 3339 format (https://www.rfc-editor.org/rfc/rfc3339.html)
      - example: `"2009-11-10T23:00:00Z"`
    - `subject` (`ListSubmittedAbuseReportEmails.response.200.result.emails.subject`; string, required) — Subject line of the email.
- `success` (`ListSubmittedAbuseReportEmails.response.200.success`; boolean, required)
- `errors` (`ListSubmittedAbuseReportEmails.response.200.errors`; array of object, optional)
  - `message` (`ListSubmittedAbuseReportEmails.response.200.errors.message`; string, required)
  - `code` (`ListSubmittedAbuseReportEmails.response.200.errors.code`; one of, optional)
    - one of the following: `string`, `number`
- `messages` (`ListSubmittedAbuseReportEmails.response.200.messages`; array of object, optional)
  - `message` (`ListSubmittedAbuseReportEmails.response.200.messages.message`; string, required)
- `result_info` (`ListSubmittedAbuseReportEmails.response.200.result_info`; object, optional)
  - `count` (`ListSubmittedAbuseReportEmails.response.200.result_info.count`; number, required)
  - `page` (`ListSubmittedAbuseReportEmails.response.200.result_info.page`; number, required)
  - `per_page` (`ListSubmittedAbuseReportEmails.response.200.result_info.per_page`; number, required)
  - `total_count` (`ListSubmittedAbuseReportEmails.response.200.result_info.total_count`; number, required)
  - `total_pages` (`ListSubmittedAbuseReportEmails.response.200.result_info.total_pages`; number, required)

### 400

Invalid account, report, or query parameters.

### 401

The request is not authorized to read abuse reports for this account.
The API token needs the `Trust and Safety Read` or
`Trust and Safety Write` permission.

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

- `errors` (`ListSubmittedAbuseReportEmails.response.403.errors`; array of object, required) — Cloudflare API error details.
  - example: `[{"code":10000,"message":"Authentication error"}]`
  - `message` (`ListSubmittedAbuseReportEmails.response.403.errors.message`; string, required)
  - `code` (`ListSubmittedAbuseReportEmails.response.403.errors.code`; one of, optional)
    - one of the following: `string`, `number`
- `messages` (`ListSubmittedAbuseReportEmails.response.403.messages`; array of object, required) — Informational messages.
  - example: `[]`
  - `message` (`ListSubmittedAbuseReportEmails.response.403.messages.message`; string, required)
- `result` (`ListSubmittedAbuseReportEmails.response.403.result`; object, required, nullable) — Always null for this error response.
- `success` (`ListSubmittedAbuseReportEmails.response.403.success`; boolean, required) — Whether the request succeeded.
  - example: `false`

### 404

Submitted abuse report not found for the selected account.

### 500

Failed to retrieve submitted abuse report emails.


Source: https://docs.cf-api-docs.workers.dev/api/abuse-reports/emails/methods/list-submitted/index.md
