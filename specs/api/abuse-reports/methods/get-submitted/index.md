---
title: "Get a submitted abuse report"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a submitted abuse report

Path: API Reference › Abuse Reports

`GET /accounts/{account_id}/abuse-reports/submitted/{report_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/abuse-reports/submitted/{report_id}`

Retrieve a report submitted by the account.

Accepted token permissions (at least one required): `Trust and Safety Write`, `Trust and Safety Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`GetSubmittedAbuseReport.path.account_id`; string, required) — Cloudflare Account ID
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `report_id` (`GetSubmittedAbuseReport.path.report_id`; string, required) — Public report code.

## Code samples

### cf CLI

```cf
cf abuse-reports get-submitted <report-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/abuse-reports/submitted/$REPORT_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const submitted = await client.abuseReports.submitted.get('report_id', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(submitted.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
submitted = client.abuse_reports.submitted.get(
    report_id="report_id",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(submitted.id)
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
  submitted, err := client.AbuseReports.Submitted.Get(
    context.TODO(),
    "report_id",
    abuse_reports.SubmittedGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", submitted.ID)
}

```

## Responses

### 200

Submitted abuse report found.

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
    "type": "PHISH",
    "agent_name": "string",
    "comments": "string",
    "court": "string",
    "destination_ips": [
      "string"
    ],
    "dsa_attestation": true,
    "host_notification": "string",
    "justification": "string",
    "ncmec_notification": "string",
    "ncsei_subject_representation": true,
    "original_work": "string",
    "owner_notification": "string",
    "ports_protocols": [
      "string"
    ],
    "reg_who_request": {
      "reg_who_authorization_statement": "string",
      "reg_who_good_faith_affirmation": true,
      "reg_who_lawful_processing_agreement": true,
      "reg_who_legal_basis": "string",
      "reg_who_request_type": "disclosure",
      "reg_who_requested_data_elements": [
        "registrant_name"
      ],
      "reg_who_requestor_type": "government"
    },
    "reported_country": "string",
    "reported_user_agent": "string",
    "source_ips": [
      "string"
    ],
    "subtypes": [
      "string"
    ],
    "title": "string",
    "udrp": "string",
    "urls": [
      "string"
    ],
    "urs": "string"
  },
  "success": true
}
```

- `result` (`GetSubmittedAbuseReport.response.200.result`; object, required)
  - `cdate` (`GetSubmittedAbuseReport.response.200.result.cdate`; string, required) — Time the report was submitted.
    - format: `date-time`
  - `denial_reason` (`GetSubmittedAbuseReport.response.200.result.denial_reason`; string, required, nullable) — Submitter-safe reason for a denied report. Null when unavailable.
    - one of `"unable_to_confirm"`, `"incomplete_report"`, `"not_on_cloudflare"`, `"duplicate_report"`, `"content_removed"`, `"report_details_mismatch"`, `"no_abuse_found"`, `"missing_original_work"`, `"direct_url_required"`, `"wrong_report_category"`, `"content_unavailable"`, `"law_enforcement_referral_required"`, `"domain_dispute_process_required"`
  - `domain` (`GetSubmittedAbuseReport.response.200.result.domain`; string, required) — Domain identified in the report.
  - `id` (`GetSubmittedAbuseReport.response.200.result.id`; string, required) — Public report code.
  - `status` (`GetSubmittedAbuseReport.response.200.result.status`; string, required) — Status visible to the account that submitted the report.
    - one of `"submitted"`, `"accepted"`, `"denied"`
  - `type` (`GetSubmittedAbuseReport.response.200.result.type`; string, required) — The abuse report type
    - one of `"PHISH"`, `"GEN"`, `"THREAT"`, `"DMCA"`, `"EMER"`, `"TM"`, `"REG_WHO"`, `"NCSEI"`, `"NETWORK"`
  - `dsa_attestation` (`GetSubmittedAbuseReport.response.200.result.dsa_attestation`; boolean, required) — Whether the submitter provided the Digital Services Act attestation.
  - `urls` (`GetSubmittedAbuseReport.response.200.result.urls`; array of string, required) — URLs supplied with the report.
  - `submitter` (`GetSubmittedAbuseReport.response.200.result.submitter`; object, optional) — Information about the submitter of the report.
    - `company` (`GetSubmittedAbuseReport.response.200.result.submitter.company`; string, optional)
    - `email` (`GetSubmittedAbuseReport.response.200.result.submitter.email`; string, optional)
    - `name` (`GetSubmittedAbuseReport.response.200.result.submitter.name`; string, optional)
    - `telephone` (`GetSubmittedAbuseReport.response.200.result.submitter.telephone`; string, optional)
  - `agent_name` (`GetSubmittedAbuseReport.response.200.result.agent_name`; string, optional) — Authorized agent name supplied with the report.
  - `comments` (`GetSubmittedAbuseReport.response.200.result.comments`; string, optional) — Additional comments supplied with the report.
  - `court` (`GetSubmittedAbuseReport.response.200.result.court`; string, optional) — The string "on" when a court proceeding applies to the report; otherwise omitted.
  - `destination_ips` (`GetSubmittedAbuseReport.response.200.result.destination_ips`; array of string, optional) — Destination IP addresses supplied with a network abuse report.
  - `host_notification` (`GetSubmittedAbuseReport.response.200.result.host_notification`; string, optional) — Submitter preference for notifying the hosting provider.
  - `justification` (`GetSubmittedAbuseReport.response.200.result.justification`; string, optional) — Evidence supplied with the report.
  - `ncmec_notification` (`GetSubmittedAbuseReport.response.200.result.ncmec_notification`; string, optional) — Submitter preference for notifying NCMEC.
  - `ncsei_subject_representation` (`GetSubmittedAbuseReport.response.200.result.ncsei_subject_representation`; boolean, optional) — Representation supplied for an NCSEI report.
  - `original_work` (`GetSubmittedAbuseReport.response.200.result.original_work`; string, optional) — Original work or targeted brand supplied with the report.
  - `owner_notification` (`GetSubmittedAbuseReport.response.200.result.owner_notification`; string, optional) — Submitter preference for notifying the content owner.
  - `ports_protocols` (`GetSubmittedAbuseReport.response.200.result.ports_protocols`; array of string, optional) — Ports and protocols supplied with a network abuse report.
  - `reg_who_request` (`GetSubmittedAbuseReport.response.200.result.reg_who_request`; object, optional) — RDP-mandated fields for registrar WHOIS data disclosure requests.
    - `reg_who_good_faith_affirmation` (`GetSubmittedAbuseReport.response.200.result.reg_who_request.reg_who_good_faith_affirmation`; boolean, required) — Affirmation that the request is made in good faith per RDP 10.2.4. Must be true.
    - `reg_who_lawful_processing_agreement` (`GetSubmittedAbuseReport.response.200.result.reg_who_request.reg_who_lawful_processing_agreement`; boolean, required) — Agreement to process data lawfully per RDP 10.2.5. Must be true.
    - `reg_who_legal_basis` (`GetSubmittedAbuseReport.response.200.result.reg_who_request.reg_who_legal_basis`; string, required) — Legal rights and rationale for the request per RDP 10.2.3. Required for all WHOIS requests.
      - maxLength: `5000`
    - `reg_who_request_type` (`GetSubmittedAbuseReport.response.200.result.reg_who_request.reg_who_request_type`; string, required) — The type of WHOIS data request per RDP procedure.
      - one of `"disclosure"`, `"invalid_whois"`
    - `reg_who_requested_data_elements` (`GetSubmittedAbuseReport.response.200.result.reg_who_request.reg_who_requested_data_elements`; array of string, required) — The specific WHOIS data elements being requested per RDP 10.2.2. Required for all WHOIS requests.
      - one of `"registrant_name"`, `"registrant_organization"`, `"registrant_email"`, `"registrant_phone"`, `"registrant_address"`, `"registrant_address_country"`, `"registrant_address_postal_code"`, `"admin_name"`, `"admin_organization"`, `"admin_email"`, `"admin_phone"`, `"admin_address"`, `"tech_name"`, `"tech_organization"`, `"tech_email"`, `"tech_phone"`, `"tech_address"`
    - `reg_who_authorization_statement` (`GetSubmittedAbuseReport.response.200.result.reg_who_request.reg_who_authorization_statement`; string, optional) — Optional authorization statement or power of attorney per RDP 10.2.1.3.
      - maxLength: `5000`
    - `reg_who_requestor_type` (`GetSubmittedAbuseReport.response.200.result.reg_who_request.reg_who_requestor_type`; string, optional) — The nature of the requestor per RDP 10.2.1.2.
      - one of `"government"`, `"corporation"`, `"individual"`
  - `reported_country` (`GetSubmittedAbuseReport.response.200.result.reported_country`; string, optional) — Country associated with the reported activity.
  - `reported_user_agent` (`GetSubmittedAbuseReport.response.200.result.reported_user_agent`; string, optional) — User agent associated with the reported activity.
  - `source_ips` (`GetSubmittedAbuseReport.response.200.result.source_ips`; array of string, optional) — Source IP addresses supplied with a network abuse report.
  - `subtypes` (`GetSubmittedAbuseReport.response.200.result.subtypes`; array of string, optional) — Additional abuse classifications supplied with the report.
  - `title` (`GetSubmittedAbuseReport.response.200.result.title`; string, optional) — Title supplied with the report.
  - `udrp` (`GetSubmittedAbuseReport.response.200.result.udrp`; string, optional) — The string "on" when a UDRP proceeding applies to the report; otherwise omitted.
  - `urs` (`GetSubmittedAbuseReport.response.200.result.urs`; string, optional) — The string "on" when a URS proceeding applies to the report; otherwise omitted.
- `success` (`GetSubmittedAbuseReport.response.200.success`; boolean, required)
- `errors` (`GetSubmittedAbuseReport.response.200.errors`; array of object, optional)
  - `message` (`GetSubmittedAbuseReport.response.200.errors.message`; string, required)
  - `code` (`GetSubmittedAbuseReport.response.200.errors.code`; one of, optional)
    - one of the following: `string`, `number`
- `messages` (`GetSubmittedAbuseReport.response.200.messages`; array of object, optional)
  - `message` (`GetSubmittedAbuseReport.response.200.messages.message`; string, required)

### 400

Invalid account or report code.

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

- `errors` (`GetSubmittedAbuseReport.response.403.errors`; array of object, required) — Cloudflare API error details.
  - example: `[{"code":10000,"message":"Authentication error"}]`
  - `message` (`GetSubmittedAbuseReport.response.403.errors.message`; string, required)
  - `code` (`GetSubmittedAbuseReport.response.403.errors.code`; one of, optional)
    - one of the following: `string`, `number`
- `messages` (`GetSubmittedAbuseReport.response.403.messages`; array of object, required) — Informational messages.
  - example: `[]`
  - `message` (`GetSubmittedAbuseReport.response.403.messages.message`; string, required)
- `result` (`GetSubmittedAbuseReport.response.403.result`; object, required, nullable) — Always null for this error response.
- `success` (`GetSubmittedAbuseReport.response.403.success`; boolean, required) — Whether the request succeeded.
  - example: `false`

### 404

No matching submitted report was found for the account.

### 500

Failed to retrieve the submitted abuse report.


Source: https://docs.cf-api-docs.workers.dev/api/abuse-reports/methods/get-submitted/index.md
