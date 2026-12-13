---
title: "Check whether a report can be appealed"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Check whether a report can be appealed

Path: API Reference › Abuse Reports › Appeals

`GET /accounts/{account_id}/abuse-reports/{report_id}/appeals/eligibility`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/abuse-reports/{report_id}/appeals/eligibility`

Returns whether the report is currently appealable, along with the signals behind that decision: whether it already has an open appeal, how many appeals have been submitted against it, and whether it has at least one mitigation that an appeal could reverse.
Report-level appeals are available for DMCA (copyright) reports, and for trademark reports where enabled. For other report types this operation returns the same `404 Report not found` response as a report that does not exist for the account.

Accepted token permissions (at least one required): `Trust and Safety Write`, `Trust and Safety Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`CheckAppealEligibility.path.account_id`; string, required) — Cloudflare Account ID
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `report_id` (`CheckAppealEligibility.path.report_id`; string, required) — Abuse Report ID

## Code samples

### cf CLI

```cf
cf abuse-reports appeals eligibility <report-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/abuse-reports/$REPORT_ID/appeals/eligibility \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Appeal eligibility for the report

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
    "allowed_types": [
      "counter_notice"
    ],
    "appeal_count": 0,
    "appealable": true,
    "has_appealable_mitigations": true,
    "has_open_appeal": true,
    "has_pending_notice": true,
    "max_appeals": 0,
    "notice_deadline": "2009-11-10T23:00:00Z"
  },
  "success": true
}
```

- `success` (`CheckAppealEligibility.response.200.success`; boolean, required)
- `errors` (`CheckAppealEligibility.response.200.errors`; array of object, optional)
  - `message` (`CheckAppealEligibility.response.200.errors.message`; string, required)
- `messages` (`CheckAppealEligibility.response.200.messages`; array of object, optional)
  - `message` (`CheckAppealEligibility.response.200.messages.message`; string, required)
- `result` (`CheckAppealEligibility.response.200.result`; object, optional)
  - `allowed_types` (`CheckAppealEligibility.response.200.result.allowed_types`; array of string, required) — Appeal types the report accepts right now, given its report type and notice period. Listed even when `appealable` is false, and empty when the report accepts no type.
    - one of `"counter_notice"`, `"content_removed"`, `"misclassified"`
  - `appeal_count` (`CheckAppealEligibility.response.200.result.appeal_count`; integer, required) — Number of appeals submitted against the report so far.
  - `appealable` (`CheckAppealEligibility.response.200.result.appealable`; boolean, required) — Whether the report can currently be appealed under the policy applied to it.
  - `has_appealable_mitigations` (`CheckAppealEligibility.response.200.result.has_appealable_mitigations`; boolean, required) — Whether the report has at least one mitigation an appeal could reverse.
  - `has_open_appeal` (`CheckAppealEligibility.response.200.result.has_open_appeal`; boolean, required) — Whether the report already has an open (undecided) appeal.
  - `has_pending_notice` (`CheckAppealEligibility.response.200.result.has_pending_notice`; boolean, required) — Whether the report is in its Notice and Takedown notice period. No mitigation is applied yet, but one will be applied at `notice_deadline` unless the report is resolved first.
  - `max_appeals` (`CheckAppealEligibility.response.200.result.max_appeals`; integer, required) — Maximum number of appeals allowed per report.
  - `notice_deadline` (`CheckAppealEligibility.response.200.result.notice_deadline`; string, optional) — When the notice period ends and the mitigation is applied. Present only when `has_pending_notice` is true. Time in RFC 3339 format (https://www.rfc-editor.org/rfc/rfc3339.html)
    - format: `date-time` · example: `"2009-11-10T23:00:00Z"`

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

- `errors` (`CheckAppealEligibility.response.403.errors`; array of object, required) — Cloudflare API error details.
  - example: `[{"code":10000,"message":"Authentication error"}]`
  - `message` (`CheckAppealEligibility.response.403.errors.message`; string, required)
  - `code` (`CheckAppealEligibility.response.403.errors.code`; one of, optional)
    - one of the following: `string`, `number`
- `messages` (`CheckAppealEligibility.response.403.messages`; array of object, required) — Informational messages.
  - example: `[]`
  - `message` (`CheckAppealEligibility.response.403.messages.message`; string, required)
- `result` (`CheckAppealEligibility.response.403.result`; object, required, nullable) — Always null for this error response.
- `success` (`CheckAppealEligibility.response.403.success`; boolean, required) — Whether the request succeeded.
  - example: `false`

### 404

The report was not found for this account, or its type does not support report-level appeals (DMCA reports, and trademark reports where enabled).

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

- `success` (`CheckAppealEligibility.response.404.success`; boolean, required)
- `errors` (`CheckAppealEligibility.response.404.errors`; array of object, optional)
  - `message` (`CheckAppealEligibility.response.404.errors.message`; string, required)

### 500

Failed to check appeal eligibility.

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

- `success` (`CheckAppealEligibility.response.500.success`; boolean, required)
- `errors` (`CheckAppealEligibility.response.500.errors`; array of object, optional)
  - `message` (`CheckAppealEligibility.response.500.errors.message`; string, required)


Source: https://docs.cf-api-docs.workers.dev/api/abuse-reports/appeals/methods/eligibility/index.md
