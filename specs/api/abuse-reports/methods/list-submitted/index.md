---
title: "List submitted abuse reports"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List submitted abuse reports

Path: API Reference › Abuse Reports

`GET /accounts/{account_id}/abuse-reports/submitted`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/abuse-reports/submitted`

List abuse reports submitted by the account.

Accepted token permissions (at least one required): `Trust and Safety Write`, `Trust and Safety Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`ListSubmittedAbuseReports.path.account_id`; string, required) — Cloudflare Account ID
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `page` (`ListSubmittedAbuseReports.query.page`; integer, optional) — Page of submitted reports to return.
  - minimum: `1` · default: `1`
- `per_page` (`ListSubmittedAbuseReports.query.per_page`; integer, optional) — Number of submitted reports per page.
  - maximum: `200` · minimum: `1` · default: `100`
- `sort` (`ListSubmittedAbuseReports.query.sort`; string, optional) — A property and direction to sort by (id, cdate, domain, type, status).
  - example: `"cdate,desc"`
- `id` (`ListSubmittedAbuseReports.query.id`; string, optional) — Filter by report code.
- `domain` (`ListSubmittedAbuseReports.query.domain`; array of string, optional) — Filter by reported domain. This parameter can be specified multiple times.
- `created_before` (`ListSubmittedAbuseReports.query.created_before`; string, optional) — Return reports submitted before this time.
  - format: `date-time`
- `created_after` (`ListSubmittedAbuseReports.query.created_after`; string, optional) — Return reports submitted after this time.
  - format: `date-time`
- `status` (`ListSubmittedAbuseReports.query.status`; array of string, optional) — Filter by submitter-facing status. This parameter can be specified multiple times.
- `type` (`ListSubmittedAbuseReports.query.type`; array of string, optional) — Filter by report type. This parameter can be specified multiple times.

## Code samples

### cf CLI

```cf
cf abuse-reports list-submitted
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/abuse-reports/submitted \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const submittedListResponse of client.abuseReports.submitted.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(submittedListResponse.reports);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.abuse_reports.submitted.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result.items[0]
print(page.reports)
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
  page, err := client.AbuseReports.Submitted.List(context.TODO(), abuse_reports.SubmittedListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Submitted abuse reports listed successfully.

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
    "reports": [
      {
        "cdate": "2019-08-24T14:15:22Z",
        "denial_reason": "unable_to_confirm",
        "domain": "string",
        "id": "string",
        "status": "submitted",
        "submitter": {
          "company": "string",
          "email": "string",
          "name": "string",
          "telephone": "string"
        },
        "type": "PHISH"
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

- `result` (`ListSubmittedAbuseReports.response.200.result`; object, required)
  - `reports` (`ListSubmittedAbuseReports.response.200.result.reports`; array of object, required)
    - `cdate` (`ListSubmittedAbuseReports.response.200.result.reports.cdate`; string, required) — Time the report was submitted.
      - format: `date-time`
    - `denial_reason` (`ListSubmittedAbuseReports.response.200.result.reports.denial_reason`; string, required, nullable) — Submitter-safe reason for a denied report. Null when unavailable.
      - one of `"unable_to_confirm"`, `"incomplete_report"`, `"not_on_cloudflare"`, `"duplicate_report"`, `"content_removed"`, `"report_details_mismatch"`, `"no_abuse_found"`, `"missing_original_work"`, `"direct_url_required"`, `"wrong_report_category"`, `"content_unavailable"`, `"law_enforcement_referral_required"`, `"domain_dispute_process_required"`
    - `domain` (`ListSubmittedAbuseReports.response.200.result.reports.domain`; string, required) — Domain identified in the report.
    - `id` (`ListSubmittedAbuseReports.response.200.result.reports.id`; string, required) — Public report code.
    - `status` (`ListSubmittedAbuseReports.response.200.result.reports.status`; string, required) — Status visible to the account that submitted the report.
      - one of `"submitted"`, `"accepted"`, `"denied"`
    - `type` (`ListSubmittedAbuseReports.response.200.result.reports.type`; string, required) — The abuse report type
      - one of `"PHISH"`, `"GEN"`, `"THREAT"`, `"DMCA"`, `"EMER"`, `"TM"`, `"REG_WHO"`, `"NCSEI"`, `"NETWORK"`
    - `submitter` (`ListSubmittedAbuseReports.response.200.result.reports.submitter`; object, optional) — Information about the submitter of the report.
      - `company` (`ListSubmittedAbuseReports.response.200.result.reports.submitter.company`; string, optional)
      - `email` (`ListSubmittedAbuseReports.response.200.result.reports.submitter.email`; string, optional)
      - `name` (`ListSubmittedAbuseReports.response.200.result.reports.submitter.name`; string, optional)
      - `telephone` (`ListSubmittedAbuseReports.response.200.result.reports.submitter.telephone`; string, optional)
- `success` (`ListSubmittedAbuseReports.response.200.success`; boolean, required)
- `errors` (`ListSubmittedAbuseReports.response.200.errors`; array of object, optional)
  - `message` (`ListSubmittedAbuseReports.response.200.errors.message`; string, required)
  - `code` (`ListSubmittedAbuseReports.response.200.errors.code`; one of, optional)
    - one of the following: `string`, `number`
- `messages` (`ListSubmittedAbuseReports.response.200.messages`; array of object, optional)
  - `message` (`ListSubmittedAbuseReports.response.200.messages.message`; string, required)
- `result_info` (`ListSubmittedAbuseReports.response.200.result_info`; object, optional)
  - `count` (`ListSubmittedAbuseReports.response.200.result_info.count`; number, required)
  - `page` (`ListSubmittedAbuseReports.response.200.result_info.page`; number, required)
  - `per_page` (`ListSubmittedAbuseReports.response.200.result_info.per_page`; number, required)
  - `total_count` (`ListSubmittedAbuseReports.response.200.result_info.total_count`; number, required)
  - `total_pages` (`ListSubmittedAbuseReports.response.200.result_info.total_pages`; number, required)

### 400

Invalid account or query parameters.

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

- `errors` (`ListSubmittedAbuseReports.response.403.errors`; array of object, required) — Cloudflare API error details.
  - example: `[{"code":10000,"message":"Authentication error"}]`
  - `message` (`ListSubmittedAbuseReports.response.403.errors.message`; string, required)
  - `code` (`ListSubmittedAbuseReports.response.403.errors.code`; one of, optional)
    - one of the following: `string`, `number`
- `messages` (`ListSubmittedAbuseReports.response.403.messages`; array of object, required) — Informational messages.
  - example: `[]`
  - `message` (`ListSubmittedAbuseReports.response.403.messages.message`; string, required)
- `result` (`ListSubmittedAbuseReports.response.403.result`; object, required, nullable) — Always null for this error response.
- `success` (`ListSubmittedAbuseReports.response.403.success`; boolean, required) — Whether the request succeeded.
  - example: `false`

### 500

Failed to retrieve submitted abuse reports.


Source: https://docs.cf-api-docs.workers.dev/api/abuse-reports/methods/list-submitted/index.md
