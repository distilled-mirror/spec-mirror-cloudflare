---
title: "List abuse reports against the account"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List abuse reports against the account

Path: API Reference › Abuse Reports

`GET /accounts/{account_id}/abuse-reports`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/abuse-reports`

List abuse reports made against domains or other content associated with the account. To list reports that the account submitted, use the submitted abuse reports endpoint instead.

Accepted token permissions (at least one required): `Trust and Safety Write`, `Trust and Safety Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`ListAbuseReports.path.account_id`; string, required) — Cloudflare Account ID
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `page` (`ListAbuseReports.query.page`; integer, optional) — Where in pagination to start listing abuse reports
- `per_page` (`ListAbuseReports.query.per_page`; integer, optional) — How many abuse reports per page to list
  - minimum: `1`
- `sort` (`ListAbuseReports.query.sort`; string, optional) — A property to sort by, followed by the order (id, cdate, domain, type, status)
  - example: `"cdate,desc"`
- `search` (`ListAbuseReports.query.search`; string, optional) — Free-text search. Returns reports whose report ID starts with the term or whose domain contains the term, both case-insensitively. Surrounding whitespace is ignored, and an empty value is treated as absent. Combined with the other filters using AND.
  - maxLength: `255` · example: `"example.com"`
- `domain` (`ListAbuseReports.query.domain`; string, optional) — Filter by domain name related to the abuse report
  - example: `"example.com"`
- `created_before` (`ListAbuseReports.query.created_before`; string, optional) — Returns reports created before the specified date
  - example: `"2009-11-10T23:00:00Z"`
- `created_after` (`ListAbuseReports.query.created_after`; string, optional) — Returns reports created after the specified date
  - example: `"2009-11-10T23:00:00Z"`
- `status` (`ListAbuseReports.query.status`; string, optional) — Filter by the status of the report.
  - one of `"accepted"`, `"in_review"` · example: `"denied"`
- `type` (`ListAbuseReports.query.type`; string, optional) — Filter by the type of the report.
  - one of `"PHISH"`, `"GEN"`, `"THREAT"`, `"DMCA"`, `"EMER"`, `"TM"`, `"REG_WHO"`, `"NCSEI"`, `"NETWORK"` · example: `"denied"`
- `mitigation_status` (`ListAbuseReports.query.mitigation_status`; string, optional) — Filter reports that have any mitigations in the given status.
  - one of `"pending"`, `"active"`, `"in_review"`, `"cancelled"`, `"removed"` · example: `"active"`
- `pending_notice` (`ListAbuseReports.query.pending_notice`; boolean, optional) — Also include reports in an open Notice and Takedown notice period. Combined with mitigation_status using OR, e.g. ?mitigation_status=active&pending_notice=true.
  - example: `true`

## Code samples

### cf CLI

```cf
cf abuse-reports list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/abuse-reports \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const abuseReportListResponse of client.abuseReports.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(abuseReportListResponse.reports);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.abuse_reports.list(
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
  page, err := client.AbuseReports.List(context.TODO(), abuse_reports.AbuseReportListParams{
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

Abuse report list successful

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
    "reports": [
      {
        "cdate": "2009-11-10T23:00:00Z",
        "domain": "string",
        "has_pending_notice": true,
        "id": "string",
        "justification": "string",
        "mitigation_summary": {
          "accepted_url_count": 0,
          "active_count": 0,
          "external_host_notified": true,
          "in_review_count": 0,
          "pending_count": 0
        },
        "original_work": "string",
        "status": "accepted",
        "submitter": {
          "company": "string",
          "email": "string",
          "name": "string",
          "telephone": "string"
        },
        "type": "PHISH",
        "urls": [
          "string"
        ]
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

- `success` (`ListAbuseReports.response.200.success`; boolean, required)
- `errors` (`ListAbuseReports.response.200.errors`; array of object, optional)
  - `message` (`ListAbuseReports.response.200.errors.message`; string, required)
- `messages` (`ListAbuseReports.response.200.messages`; array of object, optional)
  - `message` (`ListAbuseReports.response.200.messages.message`; string, required)
- `result` (`ListAbuseReports.response.200.result`; object, optional)
  - `reports` (`ListAbuseReports.response.200.result.reports`; array of object, required)
    - `cdate` (`ListAbuseReports.response.200.result.reports.cdate`; string, required) — Creation date of report. Time in RFC 3339 format (https://www.rfc-editor.org/rfc/rfc3339.html)
      - example: `"2009-11-10T23:00:00Z"`
    - `domain` (`ListAbuseReports.response.200.result.reports.domain`; string, required) — Domain that relates to the report.
    - `id` (`ListAbuseReports.response.200.result.reports.id`; string, required) — Public facing ID of abuse report, aka abuse_rand.
    - `mitigation_summary` (`ListAbuseReports.response.200.result.reports.mitigation_summary`; object, required) — A summary of the mitigations related to this report.
      - `accepted_url_count` (`ListAbuseReports.response.200.result.reports.mitigation_summary.accepted_url_count`; integer, required) — How many of the reported URLs were confirmed as abusive.
      - `active_count` (`ListAbuseReports.response.200.result.reports.mitigation_summary.active_count`; integer, required) — How many mitigations are active.
      - `external_host_notified` (`ListAbuseReports.response.200.result.reports.mitigation_summary.external_host_notified`; boolean, required) — Whether the report has been forwarded to an external hosting provider.
      - `in_review_count` (`ListAbuseReports.response.200.result.reports.mitigation_summary.in_review_count`; integer, required) — How many mitigations are under review.
      - `pending_count` (`ListAbuseReports.response.200.result.reports.mitigation_summary.pending_count`; integer, required) — How many mitigations are pending their effective date.
    - `status` (`ListAbuseReports.response.200.result.reports.status`; string, required) — An enum value that represents the status of an abuse record
      - one of `"accepted"`, `"in_review"`
    - `type` (`ListAbuseReports.response.200.result.reports.type`; string, required) — The abuse report type
      - one of `"PHISH"`, `"GEN"`, `"THREAT"`, `"DMCA"`, `"EMER"`, `"TM"`, `"REG_WHO"`, `"NCSEI"`, `"NETWORK"`
    - `has_pending_notice` (`ListAbuseReports.response.200.result.reports.has_pending_notice`; boolean, optional) — Whether the report is in an open Notice and Takedown notice period: no mitigation is placed yet, but one will take effect when the period ends.
    - `justification` (`ListAbuseReports.response.200.result.reports.justification`; string, optional) — Justification for the report.
    - `original_work` (`ListAbuseReports.response.200.result.reports.original_work`; string, optional) — Original work / Targeted brand in the alleged abuse.
    - `submitter` (`ListAbuseReports.response.200.result.reports.submitter`; object, optional) — Information about the submitter of the report.
      - `company` (`ListAbuseReports.response.200.result.reports.submitter.company`; string, optional)
      - `email` (`ListAbuseReports.response.200.result.reports.submitter.email`; string, optional)
      - `name` (`ListAbuseReports.response.200.result.reports.submitter.name`; string, optional)
      - `telephone` (`ListAbuseReports.response.200.result.reports.submitter.telephone`; string, optional)
    - `urls` (`ListAbuseReports.response.200.result.reports.urls`; array of string, optional)
- `result_info` (`ListAbuseReports.response.200.result_info`; object, optional)
  - `count` (`ListAbuseReports.response.200.result_info.count`; number, required)
  - `page` (`ListAbuseReports.response.200.result_info.page`; number, required)
  - `per_page` (`ListAbuseReports.response.200.result_info.per_page`; number, required)
  - `total_count` (`ListAbuseReports.response.200.result_info.total_count`; number, required)
  - `total_pages` (`ListAbuseReports.response.200.result_info.total_pages`; number, required)

### 400

Invalid account or query parameters, including a search term longer than 255 characters.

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

- `errors` (`ListAbuseReports.response.403.errors`; array of object, required) — Cloudflare API error details.
  - example: `[{"code":10000,"message":"Authentication error"}]`
  - `message` (`ListAbuseReports.response.403.errors.message`; string, required)
  - `code` (`ListAbuseReports.response.403.errors.code`; one of, optional)
    - one of the following: `string`, `number`
- `messages` (`ListAbuseReports.response.403.messages`; array of object, required) — Informational messages.
  - example: `[]`
  - `message` (`ListAbuseReports.response.403.messages.message`; string, required)
- `result` (`ListAbuseReports.response.403.result`; object, required, nullable) — Always null for this error response.
- `success` (`ListAbuseReports.response.403.success`; boolean, required) — Whether the request succeeded.
  - example: `false`

### 500

Failed to retrieve abuse reports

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

- `success` (`ListAbuseReports.response.500.success`; boolean, required)
- `errors` (`ListAbuseReports.response.500.errors`; array of object, optional)
  - `message` (`ListAbuseReports.response.500.errors.message`; string, required)
- `messages` (`ListAbuseReports.response.500.messages`; array of object, optional)
  - `message` (`ListAbuseReports.response.500.messages.message`; string, required)


Source: https://docs.cf-api-docs.workers.dev/api/abuse-reports/methods/list/index.md
