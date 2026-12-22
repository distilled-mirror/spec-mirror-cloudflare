---
title: "Submit an abuse report"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Submit an abuse report

Path: API Reference › Abuse Reports

`POST /accounts/{account_id}/abuse-reports/{report_param}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/abuse-reports/{report_param}`

Submit an abuse report of a particular type.

Requires the abuse-reports entitlement on the account (Enterprise
accounts have it by default; other accounts must request access) and an
API token with the `Trust and Safety Write` permission. If the account
is not entitled, the request is rejected with an HTTP `401` response
(see below).

Delegated reports: In limited circumstances, Cloudflare delegates
processing of abuse reports to select customers who have established
abuse-handling programs. For
these customers, Cloudflare may forward abuse reports directly and in
full—including reporter contact information, comments, and supporting
evidence—without redaction or preprocessing by Cloudflare. This allows
the customer to investigate and respond using their own policies and
processes. For delegated reports, the report—including contact
information and comments—will be forwarded to the customer in full
regardless of the `host_notification` and `owner_notification` values.

Accepted token permissions (at least one required): `Trust and Safety Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`SubmitAbuseReport.path.account_id`; string, required) — Cloudflare Account ID
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `report_param` (`SubmitAbuseReport.path.report_param`; string, required) — The report type to be submitted. Example: abuse_general

## Request body

_Required._

Every option has:

- `email` (`<option>.email`; string, required) — A valid email of the abuse reporter. This field may be released by Cloudflare to third parties such as the Lumen Database (https://lumendatabase.org/).
- `email2` (`<option>.email2`; string, required) — Should match the value provided in `email`
- `name` (`<option>.name`; string, required) — Text not exceeding 255 characters. This field may be released by Cloudflare to third parties such as the Lumen Database (https://lumendatabase.org/).
  - maxLength: `255` · minLength: `1`
- `urls` (`<option>.urls`; string, required) — A list of valid URLs separated by ‘\n’ (new line character). The list of the URLs should not exceed 250 URLs. All URLs should have the same hostname. Each URL should be unique. This field may be released by Cloudflare to third parties such as the Lumen Database (https://lumendatabase.org/).
- `comments` (`<option>.comments`; string, optional) — Any additional comments about the infringement not exceeding 2000 characters. With the exception of delegated reports, comments are kept internal to Cloudflare and not shared with the host or customer as part of regular processing. For the limited circumstances where we delegate reports to customers with established abuse-handling programs, comments may be shared in full.
  - maxLength: `2000` · minLength: `1`
- `company` (`<option>.company`; string, optional) — Text not exceeding 100 characters. This field may be released by Cloudflare to third parties such as the Lumen Database (https://lumendatabase.org/).
  - maxLength: `100` · minLength: `1`
- `reported_country` (`<option>.reported_country`; string, optional) — Text containing 2 characters
  - maxLength: `2` · minLength: `2`
- `reported_user_agent` (`<option>.reported_user_agent`; string, optional) — Text not exceeding 255 characters
  - maxLength: `255` · minLength: `1`
- `tele` (`<option>.tele`; string, optional) — Text not exceeding 20 characters. This field may be released by Cloudflare to third parties such as the Lumen Database (https://lumendatabase.org/).
  - maxLength: `20` · minLength: `1`
- `title` (`<option>.title`; string, optional) — Text not exceeding 255 characters
  - maxLength: `255` · minLength: `1`

One of the following, each adding:

- `abuse-reports_CSAMReport` (`abuse_children`)
  - `act` (`abuse-reports_CSAMReport.act`; string, required)
    - one of `"abuse_children"`
  - `host_notification` (`abuse-reports_CSAMReport.host_notification`; string, required) — Notification type based on the abuse type. For delegated reports, the report—including contact information and comments—will be forwarded to the customer in full regardless of this value. NOTE: Copyright (DMCA) and Trademark reports cannot be anonymous.
    - one of `"send"`, `"send-anon"`
  - `justification` (`abuse-reports_CSAMReport.justification`; string, required) — A detailed description of the infringement, including any necessary access details and the exact steps needed to view the content, not exceeding 5000 characters.
    - maxLength: `5000` · minLength: `1`
  - `ncmec_notification` (`abuse-reports_CSAMReport.ncmec_notification`; string, required) — Notification type based on the abuse type. NOTE: Copyright (DMCA) and Trademark reports cannot be anonymous.
    - one of `"send"`, `"send-anon"`
  - `owner_notification` (`abuse-reports_CSAMReport.owner_notification`; string, required) — Notification type based on the abuse type. For delegated reports, the report—including contact information and comments—will be forwarded to the customer in full regardless of this value. NOTE: Copyright (DMCA) and Trademark reports cannot be anonymous.
    - one of `"send"`, `"send-anon"`, `"none"`
  - `country` (`abuse-reports_CSAMReport.country`; string, optional) — Text not exceeding 255 characters. This field may be released by Cloudflare to third parties such as the Lumen Database (https://lumendatabase.org/).
    - maxLength: `255` · minLength: `1`
- `abuse-reports_DMCAReport` (`abuse_dmca`)
  - `act` (`abuse-reports_DMCAReport.act`; string, required)
    - one of `"abuse_dmca"`
  - `address1` (`abuse-reports_DMCAReport.address1`; string, required) — Text not exceeding 100 characters. This field may be released by Cloudflare to third parties such as the Lumen Database (https://lumendatabase.org/).
    - maxLength: `100` · minLength: `1`
  - `agent_name` (`abuse-reports_DMCAReport.agent_name`; string, required) — The name of the copyright holder. Text not exceeding 60 characters. This field may be released by Cloudflare to third parties such as the Lumen Database (https://lumendatabase.org/).
    - maxLength: `60` · minLength: `1`
  - `agree` (`abuse-reports_DMCAReport.agree`; integer, required) — Can be `0` for false or `1` for true. Must be value: 1 for DMCA reports
    - one of `1`
  - `city` (`abuse-reports_DMCAReport.city`; string, required) — Text not exceeding 255 characters. This field may be released by Cloudflare to third parties such as the Lumen Database (https://lumendatabase.org/).
    - maxLength: `255` · minLength: `1`
  - `country` (`abuse-reports_DMCAReport.country`; string, required) — Text not exceeding 255 characters. This field may be released by Cloudflare to third parties such as the Lumen Database (https://lumendatabase.org/).
    - maxLength: `255` · minLength: `1`
  - `host_notification` (`abuse-reports_DMCAReport.host_notification`; string, required) — Notification type based on the abuse type. For delegated reports, the report—including contact information and comments—will be forwarded to the customer in full regardless of this value. NOTE: Copyright (DMCA) and Trademark reports cannot be anonymous.
    - one of `"send"`
  - `original_work` (`abuse-reports_DMCAReport.original_work`; string, required) — Text not exceeding 255 characters. This field may be released by Cloudflare to third parties such as the Lumen Database (https://lumendatabase.org/).
    - maxLength: `255` · minLength: `1`
  - `owner_notification` (`abuse-reports_DMCAReport.owner_notification`; string, required) — Notification type based on the abuse type. For delegated reports, the report—including contact information and comments—will be forwarded to the customer in full regardless of this value. NOTE: Copyright (DMCA) and Trademark reports cannot be anonymous.
    - one of `"send"`
  - `signature` (`abuse-reports_DMCAReport.signature`; string, required) — Required for DMCA reports, should be same as Name. An affirmation that all information in the report is true and accurate while agreeing to the policies of Cloudflare's abuse reports
  - `state` (`abuse-reports_DMCAReport.state`; string, required) — Text not exceeding 255 characters. This field may be released by Cloudflare to third parties such as the Lumen Database (https://lumendatabase.org/).
    - maxLength: `255` · minLength: `1`
- `abuse-reports_GeneralReport` (`abuse_general`)
  - `act` (`abuse-reports_GeneralReport.act`; string, required)
    - one of `"abuse_general"`
  - `host_notification` (`abuse-reports_GeneralReport.host_notification`; string, required) — Notification type based on the abuse type. For delegated reports, the report—including contact information and comments—will be forwarded to the customer in full regardless of this value. NOTE: Copyright (DMCA) and Trademark reports cannot be anonymous.
    - one of `"send"`, `"send-anon"`
  - `justification` (`abuse-reports_GeneralReport.justification`; string, required) — A detailed description of the infringement, including any necessary access details and the exact steps needed to view the content, not exceeding 5000 characters.
    - maxLength: `5000` · minLength: `1`
  - `owner_notification` (`abuse-reports_GeneralReport.owner_notification`; string, required) — Notification type based on the abuse type. For delegated reports, the report—including contact information and comments—will be forwarded to the customer in full regardless of this value. NOTE: Copyright (DMCA) and Trademark reports cannot be anonymous.
    - one of `"send"`, `"send-anon"`
  - `destination_ips` (`abuse-reports_GeneralReport.destination_ips`; string, optional) — A list of IP addresses separated by ‘\n’ (new line character). The list of destination IPs should not exceed 30 IP addresses. Each one of the IP addresses ought to be unique.
  - `ports_protocols` (`abuse-reports_GeneralReport.ports_protocols`; string, optional) — A comma separated list of ports and protocols e.g. 80/TCP, 22/UDP. The total size of the field should not exceed 2000 characters. Each individual port/protocol should not exceed 100 characters. The list should not have more than 30 unique ports and protocols.
  - `source_ips` (`abuse-reports_GeneralReport.source_ips`; string, optional) — A list of IP addresses separated by ‘\n’ (new line character). The list of source IPs should not exceed 30 IP addresses. Each one of the IP addresses ought to be unique.
- `abuse-reports_NCSEIReport` (`abuse_ncsei`)
  - `act` (`abuse-reports_NCSEIReport.act`; string, required)
    - one of `"abuse_ncsei"`
  - `host_notification` (`abuse-reports_NCSEIReport.host_notification`; string, required) — Notification type based on the abuse type. For delegated reports, the report—including contact information and comments—will be forwarded to the customer in full regardless of this value. NOTE: Copyright (DMCA) and Trademark reports cannot be anonymous.
    - one of `"send"`, `"send-anon"`
  - `ncsei_subject_representation` (`abuse-reports_NCSEIReport.ncsei_subject_representation`; boolean, required) — If the submitter is the target of NCSEI in the URLs of the abuse report.
  - `owner_notification` (`abuse-reports_NCSEIReport.owner_notification`; string, required) — Notification type based on the abuse type. For delegated reports, the report—including contact information and comments—will be forwarded to the customer in full regardless of this value. NOTE: Copyright (DMCA) and Trademark reports cannot be anonymous.
    - one of `"send"`, `"send-anon"`, `"none"`
  - `country` (`abuse-reports_NCSEIReport.country`; string, optional) — Text not exceeding 255 characters. This field may be released by Cloudflare to third parties such as the Lumen Database (https://lumendatabase.org/).
    - maxLength: `255` · minLength: `1`
- `abuse-reports_PhishingReport` (`abuse_phishing`)
  - `act` (`abuse-reports_PhishingReport.act`; string, required)
    - one of `"abuse_phishing"`
  - `host_notification` (`abuse-reports_PhishingReport.host_notification`; string, required) — Notification type based on the abuse type. For delegated reports, the report—including contact information and comments—will be forwarded to the customer in full regardless of this value. NOTE: Copyright (DMCA) and Trademark reports cannot be anonymous.
    - one of `"send"`, `"send-anon"`
  - `justification` (`abuse-reports_PhishingReport.justification`; string, required) — A detailed description of the infringement, including any necessary access details and the exact steps needed to view the content, not exceeding 5000 characters.
    - maxLength: `5000` · minLength: `20`
  - `owner_notification` (`abuse-reports_PhishingReport.owner_notification`; string, required) — Notification type based on the abuse type. For delegated reports, the report—including contact information and comments—will be forwarded to the customer in full regardless of this value. NOTE: Copyright (DMCA) and Trademark reports cannot be anonymous.
    - one of `"send"`, `"send-anon"`
  - `original_work` (`abuse-reports_PhishingReport.original_work`; string, optional) — Text not exceeding 255 characters. This field may be released by Cloudflare to third parties such as the Lumen Database (https://lumendatabase.org/).
    - maxLength: `255` · minLength: `1`
- `abuse-reports_RegistrarWhoisReport` (`abuse_registrar_whois`)
  - `act` (`abuse-reports_RegistrarWhoisReport.act`; string, required)
    - one of `"abuse_registrar_whois"`
  - `owner_notification` (`abuse-reports_RegistrarWhoisReport.owner_notification`; string, required) — Notification type based on the abuse type. For delegated reports, the report—including contact information and comments—will be forwarded to the customer in full regardless of this value. NOTE: Copyright (DMCA) and Trademark reports cannot be anonymous.
    - one of `"send"`, `"send-anon"`, `"none"`
  - `reg_who_request` (`abuse-reports_RegistrarWhoisReport.reg_who_request`; object, optional) — RDP-mandated fields for registrar WHOIS data disclosure requests.
    - `reg_who_good_faith_affirmation` (`abuse-reports_RegistrarWhoisReport.reg_who_request.reg_who_good_faith_affirmation`; boolean, required) — Affirmation that the request is made in good faith per RDP 10.2.4. Must be true.
    - `reg_who_lawful_processing_agreement` (`abuse-reports_RegistrarWhoisReport.reg_who_request.reg_who_lawful_processing_agreement`; boolean, required) — Agreement to process data lawfully per RDP 10.2.5. Must be true.
    - `reg_who_legal_basis` (`abuse-reports_RegistrarWhoisReport.reg_who_request.reg_who_legal_basis`; string, required) — Legal rights and rationale for the request per RDP 10.2.3. Required for all WHOIS requests.
      - maxLength: `5000`
    - `reg_who_request_type` (`abuse-reports_RegistrarWhoisReport.reg_who_request.reg_who_request_type`; string, required) — The type of WHOIS data request per RDP procedure.
      - one of `"disclosure"`, `"invalid_whois"`
    - `reg_who_requested_data_elements` (`abuse-reports_RegistrarWhoisReport.reg_who_request.reg_who_requested_data_elements`; array of string, required) — The specific WHOIS data elements being requested per RDP 10.2.2. Required for all WHOIS requests.
      - one of `"registrant_name"`, `"registrant_organization"`, `"registrant_email"`, `"registrant_phone"`, `"registrant_address"`, `"registrant_address_country"`, `"registrant_address_postal_code"`, `"admin_name"`, `"admin_organization"`, `"admin_email"`, `"admin_phone"`, `"admin_address"`, `"tech_name"`, `"tech_organization"`, `"tech_email"`, `"tech_phone"`, `"tech_address"`
    - `reg_who_authorization_statement` (`abuse-reports_RegistrarWhoisReport.reg_who_request.reg_who_authorization_statement`; string, optional) — Optional authorization statement or power of attorney per RDP 10.2.1.3.
      - maxLength: `5000`
    - `reg_who_requestor_type` (`abuse-reports_RegistrarWhoisReport.reg_who_request.reg_who_requestor_type`; string, optional) — The nature of the requestor per RDP 10.2.1.2.
      - one of `"government"`, `"corporation"`, `"individual"`
- `abuse-reports_ThreatReport` (`abuse_threat`)
  - `act` (`abuse-reports_ThreatReport.act`; string, required)
    - one of `"abuse_threat"`
  - `host_notification` (`abuse-reports_ThreatReport.host_notification`; string, required) — Notification type based on the abuse type. For delegated reports, the report—including contact information and comments—will be forwarded to the customer in full regardless of this value. NOTE: Copyright (DMCA) and Trademark reports cannot be anonymous.
    - one of `"send"`, `"send-anon"`
  - `justification` (`abuse-reports_ThreatReport.justification`; string, required) — A detailed description of the infringement, including any necessary access details and the exact steps needed to view the content, not exceeding 5000 characters.
    - maxLength: `5000` · minLength: `1`
  - `owner_notification` (`abuse-reports_ThreatReport.owner_notification`; string, required) — Notification type based on the abuse type. For delegated reports, the report—including contact information and comments—will be forwarded to the customer in full regardless of this value. NOTE: Copyright (DMCA) and Trademark reports cannot be anonymous.
    - one of `"send"`, `"send-anon"`
- `abuse-reports_TrademarkReport` (`abuse_trademark`)
  - `act` (`abuse-reports_TrademarkReport.act`; string, required)
    - one of `"abuse_trademark"`
  - `host_notification` (`abuse-reports_TrademarkReport.host_notification`; string, required) — Notification type based on the abuse type. For delegated reports, the report—including contact information and comments—will be forwarded to the customer in full regardless of this value. NOTE: Copyright (DMCA) and Trademark reports cannot be anonymous.
    - one of `"send"`
  - `justification` (`abuse-reports_TrademarkReport.justification`; string, required) — A detailed description of the infringement, including any necessary access details and the exact steps needed to view the content, not exceeding 5000 characters.
    - maxLength: `5000` · minLength: `1`
  - `owner_notification` (`abuse-reports_TrademarkReport.owner_notification`; string, required) — Notification type based on the abuse type. For delegated reports, the report—including contact information and comments—will be forwarded to the customer in full regardless of this value. NOTE: Copyright (DMCA) and Trademark reports cannot be anonymous.
    - one of `"send"`
  - `trademark_number` (`abuse-reports_TrademarkReport.trademark_number`; string, required) — Text not exceeding 1000 characters
    - maxLength: `1000` · minLength: `1`
  - `trademark_office` (`abuse-reports_TrademarkReport.trademark_office`; string, required) — Text not exceeding 1000 characters
    - maxLength: `1000` · minLength: `1`
  - `trademark_symbol` (`abuse-reports_TrademarkReport.trademark_symbol`; string, required) — Text not exceeding 1000 characters
    - maxLength: `1000` · minLength: `1`

Discriminator: `act`

## Example request

```json
{
  "act": "abuse_dmca",
  "comments": "string",
  "company": "string",
  "email": "string",
  "email2": "string",
  "name": "string",
  "reported_country": "st",
  "reported_user_agent": "string",
  "tele": "string",
  "title": "string",
  "urls": "string",
  "address1": "string",
  "agent_name": "string",
  "agree": 1,
  "city": "string",
  "country": "string",
  "host_notification": "send",
  "original_work": "string",
  "owner_notification": "send",
  "signature": "string",
  "state": "string"
}
```

## Code samples

### cf CLI

```cf
cf abuse-reports create <report-type> \
    --act <act> \
    --email <email> \
    --email2 <email2> \
    --name <name> \
    --urls <urls> \
    --owner-notification <owner-notification>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/abuse-reports/$REPORT_PARAM \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"act":"abuse_dmca","email":"<email>","email2":"<email2>","name":"<name>","urls":"<urls>","address1":"<address1>","agent_name":"<agent_name>","agree":1,"city":"<city>","country":"<country>","host_notification":"send","original_work":"<original_work>","owner_notification":"send","signature":"<signature>","state":"<state>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const abuseReport = await client.abuseReports.create('report_param', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  act: 'abuse_dmca',
  address1: 'x',
  agent_name: 'x',
  agree: 1,
  city: 'x',
  country: 'x',
  email: 'email',
  email2: 'email2',
  host_notification: 'send',
  name: 'x',
  original_work: 'x',
  owner_notification: 'send',
  signature: 'signature',
  state: 'x',
  urls: 'urls',
});

console.log(abuseReport);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
abuse_report = client.abuse_reports.create(
    report_param="report_param",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    act="abuse_dmca",
    address1="x",
    agent_name="x",
    agree=1,
    city="x",
    country="x",
    email="email",
    email2="email2",
    host_notification="send",
    name="x",
    original_work="x",
    owner_notification="send",
    signature="signature",
    state="x",
    urls="urls",
)
print(abuse_report)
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
  abuseReport, err := client.AbuseReports.New(
    context.TODO(),
    "report_param",
    abuse_reports.AbuseReportNewParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Body: abuse_reports.AbuseReportNewParamsBodyAbuseReportsDmcaReport{
        Act: cloudflare.F(abuse_reports.AbuseReportNewParamsBodyAbuseReportsDmcaReportActAbuseDmca),
        Address1: cloudflare.F("x"),
        AgentName: cloudflare.F("x"),
        Agree: cloudflare.F(abuse_reports.AbuseReportNewParamsBodyAbuseReportsDmcaReportAgree1),
        City: cloudflare.F("x"),
        Country: cloudflare.F("x"),
        Email: cloudflare.F("email"),
        Email2: cloudflare.F("email2"),
        HostNotification: cloudflare.F(abuse_reports.AbuseReportNewParamsBodyAbuseReportsDmcaReportHostNotificationSend),
        Name: cloudflare.F("x"),
        OriginalWork: cloudflare.F("x"),
        OwnerNotification: cloudflare.F(abuse_reports.AbuseReportNewParamsBodyAbuseReportsDmcaReportOwnerNotificationSend),
        Signature: cloudflare.F("signature"),
        State: cloudflare.F("x"),
        URLs: cloudflare.F("urls"),
      },
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", abuseReport)
}

```

## Responses

### 200

Report submitted successfully

#### Example

```json
{
  "abuse_rand": "string",
  "request": {
    "act": "string"
  },
  "result": "string"
}
```

- `abuse_rand` (`SubmitAbuseReport.response.200.abuse_rand`; string, required) — The identifier for the submitted abuse report.
- `request` (`SubmitAbuseReport.response.200.request`; object, required)
  - `act` (`SubmitAbuseReport.response.200.request.act`; string, required) — The report type for submitted reports.
- `result` (`SubmitAbuseReport.response.200.result`; string, required) — The result should be 'success' for successful response

### 400

Report submitted with an error

#### Example

```json
{
  "err_code": "string",
  "error_code": "string",
  "msg": "string",
  "request": {
    "act": "string"
  },
  "result": "string"
}
```

- `err_code` (`SubmitAbuseReport.response.400.err_code`; abuse-reports\_ErrorCode, required)
  - one of the following: `abuse-reports_BadActError`, `abuse-reports_BadAddressError`, `abuse-reports_BadAgentNameError`, `abuse-reports_BadCityError`, `abuse-reports_BadCountryError`, `abuse-reports_BadPortsProtocolError`, `abuse-reports_BadStateError`, `abuse-reports_MaxIPsError`, `abuse-reports_PortsProtocolError`, `abuse-reports_BadCommentsError`, `abuse-reports_BadEmailError`, `abuse-reports_BadIPError`, `abuse-reports_BadJustError`, `abuse-reports_BadNameError`, `abuse-reports_BadUrlsError`, `abuse-reports_DBError`, `abuse-reports_DedupeError`, `abuse-reports_DiffEmailError`, `abuse-reports_EmailError`, `abuse-reports_InternalError`, `abuse-reports_InvalidNotifyError`, `abuse-reports_MustNotifyError`, `abuse-reports_NoAgreeError`, `abuse-reports_NoOriginalWorkError`, `abuse-reports_NoSigError`, `abuse-reports_UnexpectedActError`, `abuse-reports_UnknownError`, `abuse-reports_UrlNotOrangeError`, `abuse-reports_UrlNotvalidError`
- `error_code` (`SubmitAbuseReport.response.400.error_code`; abuse-reports\_ErrorCode, required)
  - one of the following: `abuse-reports_BadActError`, `abuse-reports_BadAddressError`, `abuse-reports_BadAgentNameError`, `abuse-reports_BadCityError`, `abuse-reports_BadCountryError`, `abuse-reports_BadPortsProtocolError`, `abuse-reports_BadStateError`, `abuse-reports_MaxIPsError`, `abuse-reports_PortsProtocolError`, `abuse-reports_BadCommentsError`, `abuse-reports_BadEmailError`, `abuse-reports_BadIPError`, `abuse-reports_BadJustError`, `abuse-reports_BadNameError`, `abuse-reports_BadUrlsError`, `abuse-reports_DBError`, `abuse-reports_DedupeError`, `abuse-reports_DiffEmailError`, `abuse-reports_EmailError`, `abuse-reports_InternalError`, `abuse-reports_InvalidNotifyError`, `abuse-reports_MustNotifyError`, `abuse-reports_NoAgreeError`, `abuse-reports_NoOriginalWorkError`, `abuse-reports_NoSigError`, `abuse-reports_UnexpectedActError`, `abuse-reports_UnknownError`, `abuse-reports_UrlNotOrangeError`, `abuse-reports_UrlNotvalidError`
- `msg` (`SubmitAbuseReport.response.400.msg`; string, required) — The error message for the error
- `request` (`SubmitAbuseReport.response.400.request`; object, required)
  - `act` (`SubmitAbuseReport.response.400.request.act`; string, required) — The report type for submitted reports.
- `result` (`SubmitAbuseReport.response.400.result`; string, required) — The result should be 'error' for successful response

### 401

The request is not authorized to submit abuse reports. Missing or
invalid credentials may be rejected with the standard Cloudflare API
authentication error. If credentials are valid, this is most commonly
because the account does not have the abuse-reports entitlement
(Enterprise accounts have it by default; other accounts must request
access), or because the API token is missing the
`Trust and Safety Write` permission. Entitlement failures
return the message `Not entitled to use feature: Abuse Report API`.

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

- `errors` (`SubmitAbuseReport.response.403.errors`; array of object, required) — Cloudflare API error details.
  - example: `[{"code":10000,"message":"Authentication error"}]`
  - `message` (`SubmitAbuseReport.response.403.errors.message`; string, required)
  - `code` (`SubmitAbuseReport.response.403.errors.code`; one of, optional)
    - one of the following: `string`, `number`
- `messages` (`SubmitAbuseReport.response.403.messages`; array of object, required) — Informational messages.
  - example: `[]`
  - `message` (`SubmitAbuseReport.response.403.messages.message`; string, required)
- `result` (`SubmitAbuseReport.response.403.result`; object, required, nullable) — Always null for this error response.
- `success` (`SubmitAbuseReport.response.403.success`; boolean, required) — Whether the request succeeded.
  - example: `false`

### 429

The submitter is over an enforced intake rate limit; the report was not created

#### Example

```json
{
  "err_code": "string",
  "error_code": "string",
  "msg": "string",
  "request": {
    "act": "string"
  },
  "result": "string"
}
```

Headers:

- `Retry-After` (`SubmitAbuseReport.response.429.header.Retry-After`; integer, optional) — Seconds to wait before the next submission can be accepted.
  - minimum: `1`

Body:

- `err_code` (`SubmitAbuseReport.response.429.err_code`; string, required) — rate_limited: the submitter is over an enforced intake rate limit for its account or for a reported domain. The report was not created. Retry after the number of seconds in the Retry-After response header.
- `error_code` (`SubmitAbuseReport.response.429.error_code`; string, required) — rate_limited: the submitter is over an enforced intake rate limit for its account or for a reported domain. The report was not created. Retry after the number of seconds in the Retry-After response header.
- `msg` (`SubmitAbuseReport.response.429.msg`; string, required) — The error message for the error
- `request` (`SubmitAbuseReport.response.429.request`; object, required)
  - `act` (`SubmitAbuseReport.response.429.request.act`; string, required) — The report type for submitted reports.
- `result` (`SubmitAbuseReport.response.429.result`; string, required) — Always 'error'

### 500

Report submitted with an error

#### Example

```json
{
  "err_code": "string",
  "error_code": "string",
  "msg": "string",
  "request": {
    "act": "string"
  },
  "result": "string"
}
```

- `err_code` (`SubmitAbuseReport.response.500.err_code`; abuse-reports\_ErrorCode, required)
  - one of the following: `abuse-reports_BadActError`, `abuse-reports_BadAddressError`, `abuse-reports_BadAgentNameError`, `abuse-reports_BadCityError`, `abuse-reports_BadCountryError`, `abuse-reports_BadPortsProtocolError`, `abuse-reports_BadStateError`, `abuse-reports_MaxIPsError`, `abuse-reports_PortsProtocolError`, `abuse-reports_BadCommentsError`, `abuse-reports_BadEmailError`, `abuse-reports_BadIPError`, `abuse-reports_BadJustError`, `abuse-reports_BadNameError`, `abuse-reports_BadUrlsError`, `abuse-reports_DBError`, `abuse-reports_DedupeError`, `abuse-reports_DiffEmailError`, `abuse-reports_EmailError`, `abuse-reports_InternalError`, `abuse-reports_InvalidNotifyError`, `abuse-reports_MustNotifyError`, `abuse-reports_NoAgreeError`, `abuse-reports_NoOriginalWorkError`, `abuse-reports_NoSigError`, `abuse-reports_UnexpectedActError`, `abuse-reports_UnknownError`, `abuse-reports_UrlNotOrangeError`, `abuse-reports_UrlNotvalidError`
- `error_code` (`SubmitAbuseReport.response.500.error_code`; abuse-reports\_ErrorCode, required)
  - one of the following: `abuse-reports_BadActError`, `abuse-reports_BadAddressError`, `abuse-reports_BadAgentNameError`, `abuse-reports_BadCityError`, `abuse-reports_BadCountryError`, `abuse-reports_BadPortsProtocolError`, `abuse-reports_BadStateError`, `abuse-reports_MaxIPsError`, `abuse-reports_PortsProtocolError`, `abuse-reports_BadCommentsError`, `abuse-reports_BadEmailError`, `abuse-reports_BadIPError`, `abuse-reports_BadJustError`, `abuse-reports_BadNameError`, `abuse-reports_BadUrlsError`, `abuse-reports_DBError`, `abuse-reports_DedupeError`, `abuse-reports_DiffEmailError`, `abuse-reports_EmailError`, `abuse-reports_InternalError`, `abuse-reports_InvalidNotifyError`, `abuse-reports_MustNotifyError`, `abuse-reports_NoAgreeError`, `abuse-reports_NoOriginalWorkError`, `abuse-reports_NoSigError`, `abuse-reports_UnexpectedActError`, `abuse-reports_UnknownError`, `abuse-reports_UrlNotOrangeError`, `abuse-reports_UrlNotvalidError`
- `msg` (`SubmitAbuseReport.response.500.msg`; string, required) — The error message for the error
- `request` (`SubmitAbuseReport.response.500.request`; object, required)
  - `act` (`SubmitAbuseReport.response.500.request.act`; string, required) — The report type for submitted reports.
- `result` (`SubmitAbuseReport.response.500.result`; string, required) — The result should be 'error' for successful response


Source: https://docs.cf-api-docs.workers.dev/api/abuse-reports/methods/create/index.md
