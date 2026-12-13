---
title: "Get an abuse report against the account"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get an abuse report against the account

Path: API Reference › Abuse Reports

`GET /accounts/{account_id}/abuse-reports/{report_param}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/abuse-reports/{report_param}`

Retrieve the details of an abuse report made against a domain or other content associated with the account. To retrieve a report that the account submitted, use the submitted abuse report endpoint instead.

Accepted token permissions (at least one required): `Trust and Safety Write`, `Trust and Safety Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`GetAbuseReport.path.account_id`; string, required) — Cloudflare Account ID
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `report_param` (`GetAbuseReport.path.report_param`; string, required) — Public report ID.

## Code samples

### cf CLI

```cf
cf abuse-reports get <report-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/abuse-reports/$REPORT_PARAM \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const abuseReport = await client.abuseReports.get('report_param', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(abuseReport.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
abuse_report = client.abuse_reports.get(
    report_param="report_param",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(abuse_report.id)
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
  abuseReport, err := client.AbuseReports.Get(
    context.TODO(),
    "report_param",
    abuse_reports.AbuseReportGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", abuseReport.ID)
}

```

## Responses

### 200

Abuse report found.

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
  },
  "success": true
}
```

- `result` (`GetAbuseReport.response.200.result`; object, required)
  - `cdate` (`GetAbuseReport.response.200.result.cdate`; string, required) — Creation date of report. Time in RFC 3339 format (https://www.rfc-editor.org/rfc/rfc3339.html)
    - example: `"2009-11-10T23:00:00Z"`
  - `domain` (`GetAbuseReport.response.200.result.domain`; string, required) — Domain that relates to the report.
  - `id` (`GetAbuseReport.response.200.result.id`; string, required) — Public facing ID of abuse report, aka abuse_rand.
  - `mitigation_summary` (`GetAbuseReport.response.200.result.mitigation_summary`; object, required) — A summary of the mitigations related to this report.
    - `accepted_url_count` (`GetAbuseReport.response.200.result.mitigation_summary.accepted_url_count`; integer, required) — How many of the reported URLs were confirmed as abusive.
    - `active_count` (`GetAbuseReport.response.200.result.mitigation_summary.active_count`; integer, required) — How many mitigations are active.
    - `external_host_notified` (`GetAbuseReport.response.200.result.mitigation_summary.external_host_notified`; boolean, required) — Whether the report has been forwarded to an external hosting provider.
    - `in_review_count` (`GetAbuseReport.response.200.result.mitigation_summary.in_review_count`; integer, required) — How many mitigations are under review.
    - `pending_count` (`GetAbuseReport.response.200.result.mitigation_summary.pending_count`; integer, required) — How many mitigations are pending their effective date.
  - `status` (`GetAbuseReport.response.200.result.status`; string, required) — An enum value that represents the status of an abuse record
    - one of `"accepted"`, `"in_review"`
  - `type` (`GetAbuseReport.response.200.result.type`; string, required) — The abuse report type
    - one of `"PHISH"`, `"GEN"`, `"THREAT"`, `"DMCA"`, `"EMER"`, `"TM"`, `"REG_WHO"`, `"NCSEI"`, `"NETWORK"`
  - `has_pending_notice` (`GetAbuseReport.response.200.result.has_pending_notice`; boolean, optional) — Whether the report is in an open Notice and Takedown notice period: no mitigation is placed yet, but one will take effect when the period ends.
  - `justification` (`GetAbuseReport.response.200.result.justification`; string, optional) — Justification for the report.
  - `original_work` (`GetAbuseReport.response.200.result.original_work`; string, optional) — Original work / Targeted brand in the alleged abuse.
  - `submitter` (`GetAbuseReport.response.200.result.submitter`; object, optional) — Information about the submitter of the report.
    - `company` (`GetAbuseReport.response.200.result.submitter.company`; string, optional)
    - `email` (`GetAbuseReport.response.200.result.submitter.email`; string, optional)
    - `name` (`GetAbuseReport.response.200.result.submitter.name`; string, optional)
    - `telephone` (`GetAbuseReport.response.200.result.submitter.telephone`; string, optional)
  - `urls` (`GetAbuseReport.response.200.result.urls`; array of string, optional)
- `success` (`GetAbuseReport.response.200.success`; boolean, required)
- `errors` (`GetAbuseReport.response.200.errors`; array of object, optional)
  - `message` (`GetAbuseReport.response.200.errors.message`; string, required)
  - `code` (`GetAbuseReport.response.200.errors.code`; one of, optional)
    - one of the following: `string`, `number`
- `messages` (`GetAbuseReport.response.200.messages`; array of object, optional)
  - `message` (`GetAbuseReport.response.200.messages.message`; string, required)

### 400

Report submitted with an error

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
  },
  "success": true
}
```

- `errors` (`GetAbuseReport.response.400.errors`; array of object, required)
  - `message` (`GetAbuseReport.response.400.errors.message`; string, required)
  - `code` (`GetAbuseReport.response.400.errors.code`; one of, optional)
    - one of the following: `string`, `number`
- `success` (`GetAbuseReport.response.400.success`; boolean, required)
- `messages` (`GetAbuseReport.response.400.messages`; array of object, optional)
  - `message` (`GetAbuseReport.response.400.messages.message`; string, required)
- `result` (`GetAbuseReport.response.400.result`; object, optional)
  - `cdate` (`GetAbuseReport.response.400.result.cdate`; string, required) — Creation date of report. Time in RFC 3339 format (https://www.rfc-editor.org/rfc/rfc3339.html)
    - example: `"2009-11-10T23:00:00Z"`
  - `domain` (`GetAbuseReport.response.400.result.domain`; string, required) — Domain that relates to the report.
  - `id` (`GetAbuseReport.response.400.result.id`; string, required) — Public facing ID of abuse report, aka abuse_rand.
  - `mitigation_summary` (`GetAbuseReport.response.400.result.mitigation_summary`; object, required) — A summary of the mitigations related to this report.
    - `accepted_url_count` (`GetAbuseReport.response.400.result.mitigation_summary.accepted_url_count`; integer, required) — How many of the reported URLs were confirmed as abusive.
    - `active_count` (`GetAbuseReport.response.400.result.mitigation_summary.active_count`; integer, required) — How many mitigations are active.
    - `external_host_notified` (`GetAbuseReport.response.400.result.mitigation_summary.external_host_notified`; boolean, required) — Whether the report has been forwarded to an external hosting provider.
    - `in_review_count` (`GetAbuseReport.response.400.result.mitigation_summary.in_review_count`; integer, required) — How many mitigations are under review.
    - `pending_count` (`GetAbuseReport.response.400.result.mitigation_summary.pending_count`; integer, required) — How many mitigations are pending their effective date.
  - `status` (`GetAbuseReport.response.400.result.status`; string, required) — An enum value that represents the status of an abuse record
    - one of `"accepted"`, `"in_review"`
  - `type` (`GetAbuseReport.response.400.result.type`; string, required) — The abuse report type
    - one of `"PHISH"`, `"GEN"`, `"THREAT"`, `"DMCA"`, `"EMER"`, `"TM"`, `"REG_WHO"`, `"NCSEI"`, `"NETWORK"`
  - `has_pending_notice` (`GetAbuseReport.response.400.result.has_pending_notice`; boolean, optional) — Whether the report is in an open Notice and Takedown notice period: no mitigation is placed yet, but one will take effect when the period ends.
  - `justification` (`GetAbuseReport.response.400.result.justification`; string, optional) — Justification for the report.
  - `original_work` (`GetAbuseReport.response.400.result.original_work`; string, optional) — Original work / Targeted brand in the alleged abuse.
  - `submitter` (`GetAbuseReport.response.400.result.submitter`; object, optional) — Information about the submitter of the report.
    - `company` (`GetAbuseReport.response.400.result.submitter.company`; string, optional)
    - `email` (`GetAbuseReport.response.400.result.submitter.email`; string, optional)
    - `name` (`GetAbuseReport.response.400.result.submitter.name`; string, optional)
    - `telephone` (`GetAbuseReport.response.400.result.submitter.telephone`; string, optional)
  - `urls` (`GetAbuseReport.response.400.result.urls`; array of string, optional)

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

- `errors` (`GetAbuseReport.response.403.errors`; array of object, required) — Cloudflare API error details.
  - example: `[{"code":10000,"message":"Authentication error"}]`
  - `message` (`GetAbuseReport.response.403.errors.message`; string, required)
  - `code` (`GetAbuseReport.response.403.errors.code`; one of, optional)
    - one of the following: `string`, `number`
- `messages` (`GetAbuseReport.response.403.messages`; array of object, required) — Informational messages.
  - example: `[]`
  - `message` (`GetAbuseReport.response.403.messages.message`; string, required)
- `result` (`GetAbuseReport.response.403.result`; object, required, nullable) — Always null for this error response.
- `success` (`GetAbuseReport.response.403.success`; boolean, required) — Whether the request succeeded.
  - example: `false`

### 500

Report submitted with an error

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
  },
  "success": true
}
```

- `errors` (`GetAbuseReport.response.500.errors`; array of object, required)
  - `message` (`GetAbuseReport.response.500.errors.message`; string, required)
  - `code` (`GetAbuseReport.response.500.errors.code`; one of, optional)
    - one of the following: `string`, `number`
- `success` (`GetAbuseReport.response.500.success`; boolean, required)
- `messages` (`GetAbuseReport.response.500.messages`; array of object, optional)
  - `message` (`GetAbuseReport.response.500.messages.message`; string, required)
- `result` (`GetAbuseReport.response.500.result`; object, optional)
  - `cdate` (`GetAbuseReport.response.500.result.cdate`; string, required) — Creation date of report. Time in RFC 3339 format (https://www.rfc-editor.org/rfc/rfc3339.html)
    - example: `"2009-11-10T23:00:00Z"`
  - `domain` (`GetAbuseReport.response.500.result.domain`; string, required) — Domain that relates to the report.
  - `id` (`GetAbuseReport.response.500.result.id`; string, required) — Public facing ID of abuse report, aka abuse_rand.
  - `mitigation_summary` (`GetAbuseReport.response.500.result.mitigation_summary`; object, required) — A summary of the mitigations related to this report.
    - `accepted_url_count` (`GetAbuseReport.response.500.result.mitigation_summary.accepted_url_count`; integer, required) — How many of the reported URLs were confirmed as abusive.
    - `active_count` (`GetAbuseReport.response.500.result.mitigation_summary.active_count`; integer, required) — How many mitigations are active.
    - `external_host_notified` (`GetAbuseReport.response.500.result.mitigation_summary.external_host_notified`; boolean, required) — Whether the report has been forwarded to an external hosting provider.
    - `in_review_count` (`GetAbuseReport.response.500.result.mitigation_summary.in_review_count`; integer, required) — How many mitigations are under review.
    - `pending_count` (`GetAbuseReport.response.500.result.mitigation_summary.pending_count`; integer, required) — How many mitigations are pending their effective date.
  - `status` (`GetAbuseReport.response.500.result.status`; string, required) — An enum value that represents the status of an abuse record
    - one of `"accepted"`, `"in_review"`
  - `type` (`GetAbuseReport.response.500.result.type`; string, required) — The abuse report type
    - one of `"PHISH"`, `"GEN"`, `"THREAT"`, `"DMCA"`, `"EMER"`, `"TM"`, `"REG_WHO"`, `"NCSEI"`, `"NETWORK"`
  - `has_pending_notice` (`GetAbuseReport.response.500.result.has_pending_notice`; boolean, optional) — Whether the report is in an open Notice and Takedown notice period: no mitigation is placed yet, but one will take effect when the period ends.
  - `justification` (`GetAbuseReport.response.500.result.justification`; string, optional) — Justification for the report.
  - `original_work` (`GetAbuseReport.response.500.result.original_work`; string, optional) — Original work / Targeted brand in the alleged abuse.
  - `submitter` (`GetAbuseReport.response.500.result.submitter`; object, optional) — Information about the submitter of the report.
    - `company` (`GetAbuseReport.response.500.result.submitter.company`; string, optional)
    - `email` (`GetAbuseReport.response.500.result.submitter.email`; string, optional)
    - `name` (`GetAbuseReport.response.500.result.submitter.name`; string, optional)
    - `telephone` (`GetAbuseReport.response.500.result.submitter.telephone`; string, optional)
  - `urls` (`GetAbuseReport.response.500.result.urls`; array of string, optional)


Source: https://docs.cf-api-docs.workers.dev/api/abuse-reports/methods/get/index.md
