---
title: "Request review on mitigations"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Request review on mitigations

Path: API Reference › Abuse Reports › Mitigations

`POST /accounts/{account_id}/abuse-reports/{report_id}/mitigations/appeal`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/abuse-reports/{report_id}/mitigations/appeal`

Request a review of mitigations applied because of an abuse report, or submit a report-level appeal.

- To request a review of specific mitigations, send `appeals` with the mitigation IDs and reasons. Repeating a request for a mitigation with an unresolved appeal is idempotent and returns that mitigation in the in-review state.
- To submit a report-level appeal, send `type` and, for a `counter_notice`, the counter-notice details in `data`. Report-level appeals are available for DMCA (copyright) reports, and for trademark reports where enabled.

Accepted token permissions (at least one required): `Trust and Safety Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`RequestReview.path.account_id`; string, required) — Cloudflare Account ID
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `report_id` (`RequestReview.path.report_id`; string, required) — Abuse Report ID

## Request body

_Required._

- `appeals` (`RequestReview.appeals`; array of object, optional) — List of mitigations to appeal.
  - `id` (`RequestReview.appeals.id`; string, required) — ID of the mitigation to appeal.
  - `reason` (`RequestReview.appeals.reason`; string, required) — Reason why the customer is appealing.
    - one of `"removed"`, `"misclassified"` · example: `"misclassified"`
- `data` (`RequestReview.data`; object, optional) — Counter-notice details supporting an appeal. Used for a DMCA counter notice and for a trademark counter-statement.
  - `city` (`RequestReview.data.city`; string, required)
  - `country` (`RequestReview.data.country`; string, required)
  - `email` (`RequestReview.data.email`; string, required)
    - format: `email`
  - `full_name` (`RequestReview.data.full_name`; string, required)
  - `jurisdiction_consent` (`RequestReview.data.jurisdiction_consent`; boolean, required)
  - `perjury_attestation` (`RequestReview.data.perjury_attestation`; boolean, required)
  - `phone_number` (`RequestReview.data.phone_number`; string, required)
  - `signature` (`RequestReview.data.signature`; string, required)
  - `state` (`RequestReview.data.state`; string, required)
  - `street_address` (`RequestReview.data.street_address`; string, required)
  - `urls` (`RequestReview.data.urls`; array of string, required)
    - format: `uri`
  - `zip_code` (`RequestReview.data.zip_code`; string, required)
  - `company` (`RequestReview.data.company`; string, optional)
  - `counter_notice_response` (`RequestReview.data.counter_notice_response`; string, optional)
- `explanation` (`RequestReview.explanation`; string, optional) — Optional explanation for a "content_removed" appeal, such as how the content was removed, or for a "misclassified" appeal, such as why the report is a mistake. Not accepted for "counter_notice".
  - maxLength: `5000`
- `type` (`RequestReview.type`; string, optional) — The type of appeal being submitted. "misclassified" says the report is a mistake (shown as "False positive").
  - one of `"counter_notice"`, `"content_removed"`, `"misclassified"` · example: `"counter_notice"`

And one of the following:

- `object`
- `object`

## Example request

```json
{
  "appeals": [
    {
      "id": "string",
      "reason": "misclassified"
    }
  ],
  "data": {
    "city": "string",
    "company": "string",
    "counter_notice_response": "string",
    "country": "string",
    "email": "user@example.com",
    "full_name": "string",
    "jurisdiction_consent": true,
    "perjury_attestation": true,
    "phone_number": "string",
    "signature": "string",
    "state": "string",
    "street_address": "string",
    "urls": [
      "http://example.com"
    ],
    "zip_code": "string"
  },
  "explanation": "string",
  "type": "counter_notice"
}
```

## Code samples

### cf CLI

```cf
cf abuse-reports mitigations review <report-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/abuse-reports/$REPORT_ID/mitigations/appeal \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const mitigationReviewResponse of client.abuseReports.mitigations.review('report_id', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(mitigationReviewResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.abuse_reports.mitigations.review(
    report_id="report_id",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.id)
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
  page, err := client.AbuseReports.Mitigations.Review(
    context.TODO(),
    "report_id",
    abuse_reports.MitigationReviewParams{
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

Mitigation appeals received, including idempotent replays of unresolved appeals.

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
  "result": [
    {
      "effective_date": "2009-11-10T23:00:00Z",
      "entity_id": "string",
      "entity_type": "url_pattern",
      "id": "string",
      "scheduled_removal_date": "2009-11-10T23:00:00Z",
      "status": "pending",
      "type": "string"
    }
  ],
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

- `result_info` (`RequestReview.response.200.result_info`; object, required)
  - `count` (`RequestReview.response.200.result_info.count`; number, required)
  - `page` (`RequestReview.response.200.result_info.page`; number, required)
  - `per_page` (`RequestReview.response.200.result_info.per_page`; number, required)
  - `total_count` (`RequestReview.response.200.result_info.total_count`; number, required)
  - `total_pages` (`RequestReview.response.200.result_info.total_pages`; number, required)
- `success` (`RequestReview.response.200.success`; boolean, required)
- `errors` (`RequestReview.response.200.errors`; array of object, optional)
  - `message` (`RequestReview.response.200.errors.message`; string, required)
- `messages` (`RequestReview.response.200.messages`; array of object, optional)
  - `message` (`RequestReview.response.200.messages.message`; string, required)
- `result` (`RequestReview.response.200.result`; array of object, optional)
  - `effective_date` (`RequestReview.response.200.result.effective_date`; string, required) — Date when the mitigation will become active. Time in RFC 3339 format (https://www.rfc-editor.org/rfc/rfc3339.html)
    - example: `"2009-11-10T23:00:00Z"`
  - `entity_id` (`RequestReview.response.200.result.entity_id`; string, required)
  - `entity_type` (`RequestReview.response.200.result.entity_type`; string, required) — The type of entity targeted by a mitigation.
    - one of `"url_pattern"`, `"account"`, `"zone"`, `"domain"`, `"workers_script"`, `"custom_expression"`, `"r2_bucket"`, `"r2_object"`
  - `id` (`RequestReview.response.200.result.id`; string, required) — ID of remediation.
  - `status` (`RequestReview.response.200.result.status`; string, required) — The status of a mitigation
    - one of `"pending"`, `"active"`, `"in_review"`, `"cancelled"`, `"removed"`
  - `type` (`RequestReview.response.200.result.type`; string, required) — The type of mitigation applied to a reported entity.
  - `scheduled_removal_date` (`RequestReview.response.200.result.scheduled_removal_date`; string, optional) — Date when the mitigation is scheduled to be removed. Present only when a removal is scheduled, for example after an approved counter notice. Time in RFC 3339 format (https://www.rfc-editor.org/rfc/rfc3339.html)
    - format: `date-time` · example: `"2009-11-10T23:00:00Z"`

### 207

Some mitigation appeals were accepted while others were invalid or cannot be appealed.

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
  "result": [
    {
      "effective_date": "2009-11-10T23:00:00Z",
      "entity_id": "string",
      "entity_type": "url_pattern",
      "id": "string",
      "scheduled_removal_date": "2009-11-10T23:00:00Z",
      "status": "pending",
      "type": "string"
    }
  ],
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

- `result_info` (`RequestReview.response.207.result_info`; object, required)
  - `count` (`RequestReview.response.207.result_info.count`; number, required)
  - `page` (`RequestReview.response.207.result_info.page`; number, required)
  - `per_page` (`RequestReview.response.207.result_info.per_page`; number, required)
  - `total_count` (`RequestReview.response.207.result_info.total_count`; number, required)
  - `total_pages` (`RequestReview.response.207.result_info.total_pages`; number, required)
- `success` (`RequestReview.response.207.success`; boolean, required)
- `errors` (`RequestReview.response.207.errors`; array of object, optional)
  - `message` (`RequestReview.response.207.errors.message`; string, required)
- `messages` (`RequestReview.response.207.messages`; array of object, optional)
  - `message` (`RequestReview.response.207.messages.message`; string, required)
- `result` (`RequestReview.response.207.result`; array of object, optional)
  - `effective_date` (`RequestReview.response.207.result.effective_date`; string, required) — Date when the mitigation will become active. Time in RFC 3339 format (https://www.rfc-editor.org/rfc/rfc3339.html)
    - example: `"2009-11-10T23:00:00Z"`
  - `entity_id` (`RequestReview.response.207.result.entity_id`; string, required)
  - `entity_type` (`RequestReview.response.207.result.entity_type`; string, required) — The type of entity targeted by a mitigation.
    - one of `"url_pattern"`, `"account"`, `"zone"`, `"domain"`, `"workers_script"`, `"custom_expression"`, `"r2_bucket"`, `"r2_object"`
  - `id` (`RequestReview.response.207.result.id`; string, required) — ID of remediation.
  - `status` (`RequestReview.response.207.result.status`; string, required) — The status of a mitigation
    - one of `"pending"`, `"active"`, `"in_review"`, `"cancelled"`, `"removed"`
  - `type` (`RequestReview.response.207.result.type`; string, required) — The type of mitigation applied to a reported entity.
  - `scheduled_removal_date` (`RequestReview.response.207.result.scheduled_removal_date`; string, optional) — Date when the mitigation is scheduled to be removed. Present only when a removal is scheduled, for example after an approved counter notice. Time in RFC 3339 format (https://www.rfc-editor.org/rfc/rfc3339.html)
    - format: `date-time` · example: `"2009-11-10T23:00:00Z"`

### 400

The request was rejected before any appeal was created: the path parameters or body are malformed,
no mitigation was selected, a mitigation appeal has a missing or unsupported
reason (it must be `removed` or `misclassified`), the report does not support
this appeal, or the report-level appeal is invalid or incomplete.

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "success": true
}
```

- `success` (`RequestReview.response.400.success`; boolean, required)
- `errors` (`RequestReview.response.400.errors`; array of object, optional)
  - `message` (`RequestReview.response.400.errors.message`; string, required)

### 401

The request is not authorized. Missing or invalid credentials may be
rejected with the standard Cloudflare API authentication error. If
credentials are valid, the API token does not have the
`Trust and Safety Write` permission for this account.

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

- `errors` (`RequestReview.response.403.errors`; array of object, required) — Cloudflare API error details.
  - example: `[{"code":10000,"message":"Authentication error"}]`
  - `message` (`RequestReview.response.403.errors.message`; string, required)
  - `code` (`RequestReview.response.403.errors.code`; one of, optional)
    - one of the following: `string`, `number`
- `messages` (`RequestReview.response.403.messages`; array of object, required) — Informational messages.
  - example: `[]`
  - `message` (`RequestReview.response.403.messages.message`; string, required)
- `result` (`RequestReview.response.403.result`; object, required, nullable) — Always null for this error response.
- `success` (`RequestReview.response.403.success`; boolean, required) — Whether the request succeeded.
  - example: `false`

### 409

The report-level appeal was rejected because the report already has an open,
undecided appeal ("An appeal is already open for this report"), or has reached its
per-report appeal limit ("This report has reached its appeal limit").

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "success": true
}
```

- `success` (`RequestReview.response.409.success`; boolean, required)
- `errors` (`RequestReview.response.409.errors`; array of object, optional)
  - `message` (`RequestReview.response.409.errors.message`; string, required)

### 500

Failed to request review on delayed action.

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

- `success` (`RequestReview.response.500.success`; boolean, required)
- `errors` (`RequestReview.response.500.errors`; array of object, optional)
  - `message` (`RequestReview.response.500.errors.message`; string, required)
- `messages` (`RequestReview.response.500.messages`; array of object, optional)
  - `message` (`RequestReview.response.500.messages.message`; string, required)


Source: https://docs.cf-api-docs.workers.dev/api/abuse-reports/mitigations/methods/review/index.md
