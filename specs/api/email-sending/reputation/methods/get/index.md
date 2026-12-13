---
title: "Get account reputation"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get account reputation

Path: API Reference › Email Sending › Reputation

`GET /accounts/{account_id}/email/sending/reputation`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email/sending/reputation`

Returns the authoritative Email Sending reputation state and active evaluation policy. Accounts without an evaluation are Healthy with null evaluation timestamps.

Accepted token permissions (at least one required): `Email Sending Write`, `Email Sending Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email-sending-get-reputation.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf email-sending reputation get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email/sending/reputation \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Get account reputation response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "active_policy": {
      "complaint": {
        "at_risk_at": 0.05,
        "minimum_denominator": 100,
        "warning_at": 0.02
      },
      "customer_bounce": {
        "at_risk_at": 0.05,
        "minimum_denominator": 100,
        "warning_at": 0.02
      },
      "spam_rejection": {
        "at_risk_at": 0.05,
        "minimum_denominator": 100,
        "warning_at": 0.02
      },
      "suspension_after_hours": 168
    },
    "evaluated_at": "2026-07-08T00:00:00Z",
    "grace_started_at": "2026-07-09T00:00:00Z",
    "status": "healthy",
    "status_since": "2026-07-08T00:00:00Z"
  }
}
```

- `errors` (`email-sending-get-reputation.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email-sending-get-reputation.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email-sending-get-reputation.response.200.errors.message`; string, required)
  - `documentation_url` (`email-sending-get-reputation.response.200.errors.documentation_url`; string, optional)
  - `source` (`email-sending-get-reputation.response.200.errors.source`; object, optional)
    - `pointer` (`email-sending-get-reputation.response.200.errors.source.pointer`; string, optional)
- `messages` (`email-sending-get-reputation.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email-sending-get-reputation.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email-sending-get-reputation.response.200.messages.message`; string, required)
  - `documentation_url` (`email-sending-get-reputation.response.200.messages.documentation_url`; string, optional)
  - `source` (`email-sending-get-reputation.response.200.messages.source`; object, optional)
    - `pointer` (`email-sending-get-reputation.response.200.messages.source.pointer`; string, optional)
- `success` (`email-sending-get-reputation.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email-sending-get-reputation.response.200.result`; object, optional)
  - `active_policy` (`email-sending-get-reputation.response.200.result.active_policy`; object, required) — The reputation policy thresholds currently applied to the account.
    - `complaint` (`email-sending-get-reputation.response.200.result.active_policy.complaint`; object, required) — Complaint-rate thresholds used to evaluate reputation status.
      - `at_risk_at` (`email-sending-get-reputation.response.200.result.active_policy.complaint.at_risk_at`; number, required) — The rate at or above which the metric enters the at-risk band. A fraction between 0 and 1.
        - format: `double` · maximum: `1` · minimum: `0` · example: `0.05`
      - `minimum_denominator` (`email-sending-get-reputation.response.200.result.active_policy.complaint.minimum_denominator`; integer, required) — The smallest eligible event count for this metric. Below this, the metric is skipped and cannot affect the account's status.
        - format: `int64` · minimum: `1` · example: `100`
      - `warning_at` (`email-sending-get-reputation.response.200.result.active_policy.complaint.warning_at`; number, required) — The rate at or above which the metric enters the warning band. A fraction between 0 and 1.
        - format: `double` · maximum: `1` · minimum: `0` · example: `0.02`
    - `customer_bounce` (`email-sending-get-reputation.response.200.result.active_policy.customer_bounce`; object, required) — Bounce-rate thresholds used to evaluate reputation status.
      - `at_risk_at` (`email-sending-get-reputation.response.200.result.active_policy.customer_bounce.at_risk_at`; number, required) — The rate at or above which the metric enters the at-risk band. A fraction between 0 and 1.
        - format: `double` · maximum: `1` · minimum: `0` · example: `0.05`
      - `minimum_denominator` (`email-sending-get-reputation.response.200.result.active_policy.customer_bounce.minimum_denominator`; integer, required) — The smallest eligible event count for this metric. Below this, the metric is skipped and cannot affect the account's status.
        - format: `int64` · minimum: `1` · example: `100`
      - `warning_at` (`email-sending-get-reputation.response.200.result.active_policy.customer_bounce.warning_at`; number, required) — The rate at or above which the metric enters the warning band. A fraction between 0 and 1.
        - format: `double` · maximum: `1` · minimum: `0` · example: `0.02`
    - `spam_rejection` (`email-sending-get-reputation.response.200.result.active_policy.spam_rejection`; object, required) — Spam-rejection-rate thresholds used to evaluate reputation status.
      - `at_risk_at` (`email-sending-get-reputation.response.200.result.active_policy.spam_rejection.at_risk_at`; number, required) — The rate at or above which the metric enters the at-risk band. A fraction between 0 and 1.
        - format: `double` · maximum: `1` · minimum: `0` · example: `0.05`
      - `minimum_denominator` (`email-sending-get-reputation.response.200.result.active_policy.spam_rejection.minimum_denominator`; integer, required) — The smallest eligible event count for this metric. Below this, the metric is skipped and cannot affect the account's status.
        - format: `int64` · minimum: `1` · example: `100`
      - `warning_at` (`email-sending-get-reputation.response.200.result.active_policy.spam_rejection.warning_at`; number, required) — The rate at or above which the metric enters the warning band. A fraction between 0 and 1.
        - format: `double` · maximum: `1` · minimum: `0` · example: `0.02`
    - `suspension_after_hours` (`email-sending-get-reputation.response.200.result.active_policy.suspension_after_hours`; integer, required) — The grace period before suspension. The value must be a whole number of days. It applies only while grace_started_at is set; when grace_started_at is null, the account is not counting down to an automatic suspension.
      - format: `int64` · minimum: `24` · example: `168`
  - `evaluated_at` (`email-sending-get-reputation.response.200.result.evaluated_at`; string, required, nullable) — When the account's reputation was last evaluated. Null when the account has never been evaluated.
    - format: `date-time` · example: `"2026-07-08T00:00:00Z"`
  - `grace_started_at` (`email-sending-get-reputation.response.200.result.grace_started_at`; string, required, nullable) — When the current At Risk suspension grace period started. This can be later than status_since if the grace period was restarted. Null outside At Risk, and null when the account cannot be suspended automatically.
    - format: `date-time` · example: `"2026-07-09T00:00:00Z"`
  - `status` (`email-sending-get-reputation.response.200.result.status`; string, required) — The account's current reputation status.
    - one of `"healthy"`, `"warning"`, `"at_risk"`, `"suspended"` · example: `"healthy"`
  - `status_since` (`email-sending-get-reputation.response.200.result.status_since`; string, required, nullable) — When the account most recently transitioned into its current status. Null if the account has been Healthy since it was first tracked and has never changed status.
    - format: `date-time` · example: `"2026-07-08T00:00:00Z"`

### 403

Authentication error or missing email sending read permission.


Source: https://docs.cf-api-docs.workers.dev/api/email-sending/reputation/methods/get/index.md
