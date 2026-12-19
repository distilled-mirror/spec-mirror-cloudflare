---
title: "List abuse report mitigations"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List abuse report mitigations

Path: API Reference › Abuse Reports › Mitigations

`GET /accounts/{account_id}/abuse-reports/{report_id}/mitigations`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/abuse-reports/{report_id}/mitigations`

List mitigations done to remediate the abuse report.

Accepted token permissions (at least one required): `Trust and Safety Write`, `Trust and Safety Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`ListMitigations.path.account_id`; string, required) — Cloudflare Account ID
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `report_id` (`ListMitigations.path.report_id`; string, required) — Abuse Report ID

## Query parameters

- `page` (`ListMitigations.query.page`; integer, optional) — Where in pagination to start listing abuse reports
- `per_page` (`ListMitigations.query.per_page`; integer, optional) — How many abuse reports per page to list
  - minimum: `1`
- `sort` (`ListMitigations.query.sort`; string, optional) — A property to sort by, followed by the order
  - one of `"type,asc"`, `"type,desc"`, `"effective_date,asc"`, `"effective_date,desc"`, `"status,asc"`, `"status,desc"`, `"entity_type,asc"`, `"entity_type,desc"` · example: `"type,desc"`
- `type` (`ListMitigations.query.type`; string, optional) — Filter by the type of mitigation. This filter parameter can be specified multiple times to include multiple types of mitigations in the result set.
- `effective_before` (`ListMitigations.query.effective_before`; string, optional) — Returns mitigations that were dispatched before the given date
  - example: `"2009-11-10T23:00:00Z"`
- `effective_after` (`ListMitigations.query.effective_after`; string, optional) — Returns mitigation that were dispatched after the given date
  - example: `"2009-11-10T23:00:00Z"`
- `status` (`ListMitigations.query.status`; string, optional) — Filter by the status of the mitigation.
  - one of `"pending"`, `"active"`, `"in_review"`, `"cancelled"`, `"removed"`
- `entity_type` (`ListMitigations.query.entity_type`; string, optional) — Filter by the type of entity the mitigation impacts.
  - one of `"url_pattern"`, `"account"`, `"zone"`, `"domain"`, `"workers_script"`, `"custom_expression"`, `"r2_bucket"`, `"r2_object"`

## Code samples

### cf CLI

```cf
cf abuse-reports mitigations list \
    --report-id <report-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/abuse-reports/$REPORT_ID/mitigations \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const mitigationListResponse of client.abuseReports.mitigations.list('report_id', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(mitigationListResponse.mitigations);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.abuse_reports.mitigations.list(
    report_id="report_id",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result.items[0]
print(page.mitigations)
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
  page, err := client.AbuseReports.Mitigations.List(
    context.TODO(),
    "report_id",
    abuse_reports.MitigationListParams{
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

List abuse report mitigations successful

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
    "mitigations": [
      {
        "effective_date": "2009-11-10T23:00:00Z",
        "entity_id": "string",
        "entity_type": "url_pattern",
        "id": "string",
        "scheduled_removal_date": "2009-11-10T23:00:00Z",
        "status": "pending",
        "type": "string"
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

- `success` (`ListMitigations.response.200.success`; boolean, required)
- `errors` (`ListMitigations.response.200.errors`; array of object, optional)
  - `message` (`ListMitigations.response.200.errors.message`; string, required)
- `messages` (`ListMitigations.response.200.messages`; array of object, optional)
  - `message` (`ListMitigations.response.200.messages.message`; string, required)
- `result` (`ListMitigations.response.200.result`; object, optional)
  - `mitigations` (`ListMitigations.response.200.result.mitigations`; array of object, required)
    - `effective_date` (`ListMitigations.response.200.result.mitigations.effective_date`; string, required) — Date when the mitigation will become active. Time in RFC 3339 format (https://www.rfc-editor.org/rfc/rfc3339.html)
      - example: `"2009-11-10T23:00:00Z"`
    - `entity_id` (`ListMitigations.response.200.result.mitigations.entity_id`; string, required)
    - `entity_type` (`ListMitigations.response.200.result.mitigations.entity_type`; string, required) — The type of entity targeted by a mitigation.
      - one of `"url_pattern"`, `"account"`, `"zone"`, `"domain"`, `"workers_script"`, `"custom_expression"`, `"r2_bucket"`, `"r2_object"`
    - `id` (`ListMitigations.response.200.result.mitigations.id`; string, required) — ID of remediation.
    - `status` (`ListMitigations.response.200.result.mitigations.status`; string, required) — The status of a mitigation
      - one of `"pending"`, `"active"`, `"in_review"`, `"cancelled"`, `"removed"`
    - `type` (`ListMitigations.response.200.result.mitigations.type`; string, required) — The type of mitigation applied to a reported entity.
    - `scheduled_removal_date` (`ListMitigations.response.200.result.mitigations.scheduled_removal_date`; string, optional) — Date when the mitigation is scheduled to be removed. Present only when a removal is scheduled, for example after an approved counter notice. Time in RFC 3339 format (https://www.rfc-editor.org/rfc/rfc3339.html)
      - format: `date-time` · example: `"2009-11-10T23:00:00Z"`
- `result_info` (`ListMitigations.response.200.result_info`; object, optional)
  - `count` (`ListMitigations.response.200.result_info.count`; number, required)
  - `page` (`ListMitigations.response.200.result_info.page`; number, required)
  - `per_page` (`ListMitigations.response.200.result_info.per_page`; number, required)
  - `total_count` (`ListMitigations.response.200.result_info.total_count`; number, required)
  - `total_pages` (`ListMitigations.response.200.result_info.total_pages`; number, required)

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

- `errors` (`ListMitigations.response.403.errors`; array of object, required) — Cloudflare API error details.
  - example: `[{"code":10000,"message":"Authentication error"}]`
  - `message` (`ListMitigations.response.403.errors.message`; string, required)
  - `code` (`ListMitigations.response.403.errors.code`; one of, optional)
    - one of the following: `string`, `number`
- `messages` (`ListMitigations.response.403.messages`; array of object, required) — Informational messages.
  - example: `[]`
  - `message` (`ListMitigations.response.403.messages.message`; string, required)
- `result` (`ListMitigations.response.403.result`; object, required, nullable) — Always null for this error response.
- `success` (`ListMitigations.response.403.success`; boolean, required) — Whether the request succeeded.
  - example: `false`

### 500

Failed to list abuse report mitigations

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

- `success` (`ListMitigations.response.500.success`; boolean, required)
- `errors` (`ListMitigations.response.500.errors`; array of object, optional)
  - `message` (`ListMitigations.response.500.errors.message`; string, required)
- `messages` (`ListMitigations.response.500.messages`; array of object, optional)
  - `message` (`ListMitigations.response.500.messages.message`; string, required)


Source: https://docs.cf-api-docs.workers.dev/api/abuse-reports/mitigations/methods/list/index.md
