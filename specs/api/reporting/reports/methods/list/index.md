---
title: "List generated reports"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List generated reports

Path: API Reference › Reporting › Reports

`GET /accounts/{account_id}/reporting/reports`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/reporting/reports`

Lists all generated reports for an account.

Accepted token permissions (at least one required): `#reports:read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`reporting-reports-list.path.account_id`; string, required) — Cloudflare public account ID (32-character hexadecimal string)
  - maxLength: `32` · minLength: `32` · pattern: `^[a-f0-9]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf reporting reports list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/reporting/reports \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List of reports retrieved successfully

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "generated_on": "2024-01-15T09:05:23Z",
      "generation_id": "c3d4e5f6-g7h8-9012-cdef-345678901234",
      "policy_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
      "policy_version": 1,
      "reason": "invalid_entitlements",
      "report_id": "b2c3d4e5-f6g7-8901-bcde-f23456789012",
      "report_settings": {
        "type": "application_security_report_v1",
        "value": {
          "time_range": {
            "end_time": "2024-01-08T00:00:00Z",
            "start_time": "2024-01-01T00:00:00Z"
          }
        }
      },
      "report_status": "scheduled",
      "scheduled_for": "2024-01-15T09:00:00Z",
      "scheduled_on": "2024-01-15T08:30:00Z"
    }
  ],
  "success": true
}
```

- `result` (`reporting-reports-list.response.200.result`; array of object, required, nullable)
  - `generation_id` (`reporting-reports-list.response.200.result.generation_id`; string, required) — Unique identifier for this generation attempt (for retry/deduplication)
    - format: `uuid` · example: `"c3d4e5f6-g7h8-9012-cdef-345678901234"`
  - `policy_id` (`reporting-reports-list.response.200.result.policy_id`; string, required) — Reference to the policy that generated this report
    - format: `uuid` · example: `"a1b2c3d4-e5f6-7890-abcd-ef1234567890"`
  - `policy_version` (`reporting-reports-list.response.200.result.policy_version`; integer, required) — Version of the policy that was used to generate this report (positive integer starting at 1)
    - minimum: `0` · example: `1`
  - `report_id` (`reporting-reports-list.response.200.result.report_id`; string, required) — Unique identifier for this specific report instance
    - format: `uuid` · example: `"b2c3d4e5-f6g7-8901-bcde-f23456789012"`
  - `report_status` (`reporting-reports-list.response.200.result.report_status`; any of, required) — The generation status of the report.
    - example: `"scheduled"`
    - any of the following:
      - `Unspecified`: one of `"unspecified"` — The report status is unspecified.
      - `Scheduled`: one of `"scheduled"` — The report is scheduled for generation.
      - `Generating`: one of `"generating"` — The report is currently being generated.
      - `Finished`: one of `"finished"` — The report has finished generating.
      - `Cancelled`: one of `"cancelled"` — The report was cancelled and will not be generated.
  - `scheduled_for` (`reporting-reports-list.response.200.result.scheduled_for`; string, required, nullable) — When this report should actually run (execution timestamp)
    - format: `date-time` · example: `"2024-01-15T09:00:00Z"`
  - `scheduled_on` (`reporting-reports-list.response.200.result.scheduled_on`; string, required, nullable) — When this report was scheduled (creation timestamp)
    - format: `date-time` · example: `"2024-01-15T08:30:00Z"`
  - `generated_on` (`reporting-reports-list.response.200.result.generated_on`; string, optional, nullable) — When this report was actually completed (only present when report is finished)
    - example: `"2024-01-15T09:05:23Z"`
  - `reason` (`reporting-reports-list.response.200.result.reason`; any of, optional) — Optional reason enum providing additional context about the report status (e.g., cancellation reason, error details)
    - example: `"invalid_entitlements"`
    - any of the following:
      - `Unspecified`: one of `"unspecified"` — No specific reason provided.
      - `Invalid Entitlements`: one of `"invalid_entitlements"` — Report cancelled due to invalid or missing entitlements (e.g., no zones analyzed).
      - `Policy Disabled`: one of `"policy_disabled"` — Report cancelled because the policy was disabled.
  - `report_settings` (`reporting-reports-list.response.200.result.report_settings`; one of, optional) — Configuration settings used to generate this report, including report type and parameters (may be missing for older reports)
    - one of the following:
      - `Application Security Report V1 Settings`
        - `type` (`reporting-reports-list.response.200.result.report_settings.1.type`; string, required)
          - one of `"application_security_report_v1"`
        - `value` (`reporting-reports-list.response.200.result.report_settings.1.value`; object, required)
          - `time_range` (`reporting-reports-list.response.200.result.report_settings.1.value.time_range`; object, required) — Time range that the report covers
            - `end_time` (`reporting-reports-list.response.200.result.report_settings.1.value.time_range.end_time`; string, required, nullable) — End timestamp for the time range (exclusive). Must be after start_time. Accepts ISO 8601 date strings or Date objects.
              - format: `date-time` · example: `"2024-01-08T00:00:00Z"`
            - `start_time` (`reporting-reports-list.response.200.result.report_settings.1.value.time_range.start_time`; string, required, nullable) — Start timestamp for the time range (inclusive). Accepts ISO 8601 date strings or Date objects.
              - format: `date-time` · example: `"2024-01-01T00:00:00Z"`
    - discriminator: `type`
- `success` (`reporting-reports-list.response.200.success`; boolean, required)
  - one of `true`
- `errors` (`reporting-reports-list.response.200.errors`; array of object, optional)
  - default: `[]`
  - `code` (`reporting-reports-list.response.200.errors.code`; number, required)
    - example: `10000`
  - `message` (`reporting-reports-list.response.200.errors.message`; string, required)
    - example: `"Authentication error"`
- `messages` (`reporting-reports-list.response.200.messages`; array of object, optional)
  - default: `[]`
  - `code` (`reporting-reports-list.response.200.messages.code`; number, required)
    - example: `10000`
  - `message` (`reporting-reports-list.response.200.messages.message`; string, required)
    - example: `"This is an example message"`

### 400

Bad request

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
  "result": {},
  "success": false
}
```

- `errors` (`reporting-reports-list.response.400.errors`; array of object, required)
  - `code` (`reporting-reports-list.response.400.errors.code`; number, required)
    - example: `10000`
  - `message` (`reporting-reports-list.response.400.errors.message`; string, required)
    - example: `"Authentication error"`
- `result` (`reporting-reports-list.response.400.result`; object, required, nullable)
- `success` (`reporting-reports-list.response.400.success`; boolean, required)
  - one of `false`
- `messages` (`reporting-reports-list.response.400.messages`; array of object, optional)
  - default: `[]`
  - `code` (`reporting-reports-list.response.400.messages.code`; number, required)
    - example: `10000`
  - `message` (`reporting-reports-list.response.400.messages.message`; string, required)
    - example: `"This is an example message"`


Source: https://docs.cf-api-docs.workers.dev/api/reporting/reports/methods/list/index.md
