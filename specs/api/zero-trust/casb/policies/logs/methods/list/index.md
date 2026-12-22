---
title: "List policy invocation logs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List policy invocation logs

Path: API Reference › Zero Trust › CASB › Policies › Logs

`GET /accounts/{account_id}/data-security/posture/policy_logs`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/data-security/posture/policy_logs`

Returns a list of policy invocation logs for the given account, sourced from ClickHouse via Ready Analytics. Each entry represents one execution of a policy against a finding instance, including the actions (remediation jobs and webhooks) it dispatched.

Results are scoped to the requesting account's CASB integrations. The `integration_id` query parameter, when supplied, is intersected against the account's integration allowlist; values outside the allowlist are silently dropped.

Pagination is offset-based. The response does not include a total row count; clients should treat a result with fewer than `per_page` entries as the end of the list.

Accepted token permissions (at least one required): `CASB Write`, `CASB Read`, `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`ListPolicyLogEntries.path.account_id`; string, required) — Cloudflare account ID for the user making the request.
  - example: `"46148281d8a93d002ef242d8b0d5f9f6"`

## Query parameters

- `since` (`ListPolicyLogEntries.query.since`; string, optional) — Lower bound on the log entry timestamp. Accepts ISO 8601 / RFC3339 or epoch seconds. Defaults to 7 days before `until`. The window between `since` and `until` cannot exceed 180 days.
  - format: `date-time` · example: `"2026-04-01T00:00:00Z"`
- `until` (`ListPolicyLogEntries.query.until`; string, optional) — Upper bound on the log entry timestamp. Accepts ISO 8601 / RFC3339 or epoch seconds. Defaults to the current time. Must be greater than or equal to `since`.
  - format: `date-time` · example: `"2026-04-08T00:00:00Z"`
- `integration_id` (`ListPolicyLogEntries.query.integration_id`; string, optional) — Comma-separated list of CASB integration IDs to filter by. At most 100 values, each at most 128 characters. Values outside the account's tenancy allowlist are silently ignored. When omitted, results are scoped to the full allowlist.
  - example: `"497f6eca-6276-4993-bfeb-53cbbbba6f08"`
- `policy_name` (`ListPolicyLogEntries.query.policy_name`; string, optional) — Comma-separated list of policy display names to filter by. At most 100 values, each at most 255 characters.
  - example: `"Auto-remediate publicly shared files"`
- `page` (`ListPolicyLogEntries.query.page`; integer, optional) — A page number within the paginated result set.
- `per_page` (`ListPolicyLogEntries.query.per_page`; integer, optional) — Number of results to return per page.
  - minimum: `1`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/data-security/posture/policy_logs \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

OK: Policy logs retrieved successfully

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result_info": {
    "count": 1,
    "cursor": "eyJpZCI6IjAwMDAwMDAwLTAwMDAtMDAwMC0wMDAwLTAwMDAwMDAwMDAwMCIsImFmZmxpY3Rpb25fZGF0ZSI6IjE5NzAtMDEtMDFUMDA6MDA6MDAuMDAwMDAwWiJ9",
    "next": "http://example.com",
    "page": 1,
    "per_page": 20,
    "previous": "http://example.com",
    "total_count": 2000
  },
  "success": true,
  "result": [
    {
      "actions": {
        "remediations": [
          {
            "id": "rj_001",
            "type": "Revoke External Sharing",
            "url": "/one/casb/remediations/rj_001"
          }
        ],
        "webhooks": [
          {
            "nickname": "SOC alerting",
            "url": "/one/casb/webhooks/wh_001"
          }
        ]
      },
      "policy": {
        "name": "Auto-remediate publicly shared files",
        "url": ""
      },
      "timestamp": "2026-04-07 13:00:00",
      "trigger": {
        "date_detected": "2026-04-07T13:00:00Z",
        "fields_of_interest": {
          "owner": "alice@company.com",
          "sharing": "public"
        },
        "finding_type_name": "GW: File publicly accessible",
        "instance_asset": "Q4_Financials.pdf",
        "integration_name": "Finance GW",
        "integration_url": "/one/casb/integrations/int_001"
      }
    }
  ]
}
```

- `errors` (`ListPolicyLogEntries.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`ListPolicyLogEntries.response.200.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListPolicyLogEntries.response.200.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListPolicyLogEntries.response.200.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListPolicyLogEntries.response.200.errors.source`; object, optional)
    - `pointer` (`ListPolicyLogEntries.response.200.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`ListPolicyLogEntries.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`ListPolicyLogEntries.response.200.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListPolicyLogEntries.response.200.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListPolicyLogEntries.response.200.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListPolicyLogEntries.response.200.messages.source`; object, optional)
    - `pointer` (`ListPolicyLogEntries.response.200.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `result_info` (`ListPolicyLogEntries.response.200.result_info`; object, required) — Pagination and result information.
  - `count` (`ListPolicyLogEntries.response.200.result_info.count`; integer, optional) — Total number of results for the requested service.
    - example: `1`
  - `cursor` (`ListPolicyLogEntries.response.200.result_info.cursor`; string, optional, nullable) — Cursor for cursor-based pagination.
    - example: `"eyJpZCI6IjAwMDAwMDAwLTAwMDAtMDAwMC0wMDAwLTAwMDAwMDAwMDAwMCIsImFmZmxpY3Rpb25fZGF0ZSI6IjE5NzAtMDEtMDFUMDA6MDA6MDAuMDAwMDAwWiJ9"`
  - `next` (`ListPolicyLogEntries.response.200.result_info.next`; string, optional, nullable) — URL to the next page of results.
    - format: `uri`
  - `page` (`ListPolicyLogEntries.response.200.result_info.page`; integer, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`ListPolicyLogEntries.response.200.result_info.per_page`; integer, optional) — Number of results per page of results.
    - example: `20`
  - `previous` (`ListPolicyLogEntries.response.200.result_info.previous`; string, optional, nullable) — URL to the previous page of results.
    - format: `uri`
  - `total_count` (`ListPolicyLogEntries.response.200.result_info.total_count`; integer, optional) — Total results available without any search parameters.
    - example: `2000`
- `success` (`ListPolicyLogEntries.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`ListPolicyLogEntries.response.200.result`; array of object, optional)
  - `actions` (`ListPolicyLogEntries.response.200.result.actions`; object, required) — Actions dispatched by the policy consumer for this invocation. Both arrays are always present and may be empty.
    - `remediations` (`ListPolicyLogEntries.response.200.result.actions.remediations`; array of object, required) — Remediation jobs spawned by this policy invocation.
      - `id` (`ListPolicyLogEntries.response.200.result.actions.remediations.id`; string, required) — Identifier of the remediation job, suitable for cross-referencing with the remediations API.
        - example: `"rj_001"`
      - `type` (`ListPolicyLogEntries.response.200.result.actions.remediations.type`; string, required) — Display name of the remediation type that ran.
        - example: `"Revoke External Sharing"`
      - `url` (`ListPolicyLogEntries.response.200.result.actions.remediations.url`; string, required) — Path to the remediation job in the dashboard.
        - example: `"/one/casb/remediations/rj_001"`
    - `webhooks` (`ListPolicyLogEntries.response.200.result.actions.webhooks`; array of object, required) — Webhook jobs dispatched by this policy invocation.
      - `nickname` (`ListPolicyLogEntries.response.200.result.actions.webhooks.nickname`; string, required) — User-set nickname of the webhook configuration that fired.
        - example: `"SOC alerting"`
      - `url` (`ListPolicyLogEntries.response.200.result.actions.webhooks.url`; string, required) — Path to the webhook configuration in the dashboard.
        - example: `"/one/casb/webhooks/wh_001"`
  - `policy` (`ListPolicyLogEntries.response.200.result.policy`; object, required) — The policy configuration that fired.
    - `name` (`ListPolicyLogEntries.response.200.result.policy.name`; string, required) — Display name of the policy at the time it ran.
      - example: `"Auto-remediate publicly shared files"`
    - `url` (`ListPolicyLogEntries.response.200.result.policy.url`; string, required) — URL to the policy configuration in the dashboard. Currently always an empty string; populated in a future revision once the upstream view exposes the policy configuration ID.
      - example: `""`
  - `timestamp` (`ListPolicyLogEntries.response.200.result.timestamp`; string, required) — When the policy invocation was recorded by ClickHouse, in ClickHouse DateTime format (UTC).
    - example: `"2026-04-07 13:00:00"`
  - `trigger` (`ListPolicyLogEntries.response.200.result.trigger`; object, required) — The finding instance that caused the policy to fire.
    - `date_detected` (`ListPolicyLogEntries.response.200.result.trigger.date_detected`; string, required) — When the finding was first detected, in ISO 8601 / RFC3339 format.
      - example: `"2026-04-07T13:00:00Z"`
    - `fields_of_interest` (`ListPolicyLogEntries.response.200.result.trigger.fields_of_interest`; object, required, nullable) — Free-form JSON object containing finding-type-specific context fields (e.g. file owner, sharing scope). Schema varies per finding type; consumers should treat unknown keys defensively. Null when the upstream row had no fields_of_interest.
      - example: `{"owner":"alice@company.com","sharing":"public"}`
    - `finding_type_name` (`ListPolicyLogEntries.response.200.result.trigger.finding_type_name`; string, required) — Display name of the finding type that triggered the policy.
      - example: `"GW: File publicly accessible"`
    - `instance_asset` (`ListPolicyLogEntries.response.200.result.trigger.instance_asset`; string, required) — Name of the specific resource (file, drive item, etc.) the finding was raised against.
      - example: `"Q4_Financials.pdf"`
    - `integration_name` (`ListPolicyLogEntries.response.200.result.trigger.integration_name`; string, required) — Display name of the CASB integration that produced the finding.
      - example: `"Finance GW"`
    - `integration_url` (`ListPolicyLogEntries.response.200.result.trigger.integration_url`; string, required) — Path to the integration in the dashboard.
      - example: `"/one/casb/integrations/int_001"`

### 400

Bad Request: Invalid query parameters

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": false
}
```

- `errors` (`ListPolicyLogEntries.response.400.errors`; array of object, required)
  - example: `[]`
  - `code` (`ListPolicyLogEntries.response.400.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListPolicyLogEntries.response.400.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListPolicyLogEntries.response.400.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListPolicyLogEntries.response.400.errors.source`; object, optional)
    - `pointer` (`ListPolicyLogEntries.response.400.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`ListPolicyLogEntries.response.400.messages`; array of object, required)
  - example: `[]`
  - `code` (`ListPolicyLogEntries.response.400.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListPolicyLogEntries.response.400.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListPolicyLogEntries.response.400.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListPolicyLogEntries.response.400.messages.source`; object, optional)
    - `pointer` (`ListPolicyLogEntries.response.400.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`ListPolicyLogEntries.response.400.success`; boolean, required) — Indicates the request failed.
  - one of `false` · example: `false`

### 401

Unauthorized: Authentication required

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": false
}
```

- `errors` (`ListPolicyLogEntries.response.401.errors`; array of object, required)
  - example: `[]`
  - `code` (`ListPolicyLogEntries.response.401.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListPolicyLogEntries.response.401.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListPolicyLogEntries.response.401.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListPolicyLogEntries.response.401.errors.source`; object, optional)
    - `pointer` (`ListPolicyLogEntries.response.401.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`ListPolicyLogEntries.response.401.messages`; array of object, required)
  - example: `[]`
  - `code` (`ListPolicyLogEntries.response.401.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListPolicyLogEntries.response.401.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListPolicyLogEntries.response.401.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListPolicyLogEntries.response.401.messages.source`; object, optional)
    - `pointer` (`ListPolicyLogEntries.response.401.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`ListPolicyLogEntries.response.401.success`; boolean, required) — Indicates the request failed.
  - one of `false` · example: `false`

### 403

Forbidden: Insufficient permissions

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": false
}
```

- `errors` (`ListPolicyLogEntries.response.403.errors`; array of object, required)
  - example: `[]`
  - `code` (`ListPolicyLogEntries.response.403.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListPolicyLogEntries.response.403.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListPolicyLogEntries.response.403.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListPolicyLogEntries.response.403.errors.source`; object, optional)
    - `pointer` (`ListPolicyLogEntries.response.403.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`ListPolicyLogEntries.response.403.messages`; array of object, required)
  - example: `[]`
  - `code` (`ListPolicyLogEntries.response.403.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListPolicyLogEntries.response.403.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListPolicyLogEntries.response.403.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListPolicyLogEntries.response.403.messages.source`; object, optional)
    - `pointer` (`ListPolicyLogEntries.response.403.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`ListPolicyLogEntries.response.403.success`; boolean, required) — Indicates the request failed.
  - one of `false` · example: `false`

### 429

Too Many Requests: the request was rate limited. Retry after the number of
seconds in the `Retry-After` header (always present; 1 when no more specific
delay is known).
Errors contain code 11024 (`posture.api.rate_limited`).

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true
}
```

Headers:

- `Retry-After` (`ListPolicyLogEntries.response.429.header.Retry-After`; integer, optional) — Number of seconds to wait before retrying the request.
  - minimum: `1`

Body:

- `errors` (`ListPolicyLogEntries.response.429.errors`; array of object, required)
  - example: `[]`
  - `code` (`ListPolicyLogEntries.response.429.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListPolicyLogEntries.response.429.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListPolicyLogEntries.response.429.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListPolicyLogEntries.response.429.errors.source`; object, optional)
    - `pointer` (`ListPolicyLogEntries.response.429.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`ListPolicyLogEntries.response.429.messages`; array of object, required)
  - example: `[]`
  - `code` (`ListPolicyLogEntries.response.429.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListPolicyLogEntries.response.429.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListPolicyLogEntries.response.429.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListPolicyLogEntries.response.429.messages.source`; object, optional)
    - `pointer` (`ListPolicyLogEntries.response.429.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`ListPolicyLogEntries.response.429.success`; boolean, required) — Whether the API call was successful.
  - example: `true`

### 502

Bad Gateway: Policy logs backend (ClickHouse) is unavailable

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": false
}
```

- `errors` (`ListPolicyLogEntries.response.502.errors`; array of object, required)
  - example: `[]`
  - `code` (`ListPolicyLogEntries.response.502.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListPolicyLogEntries.response.502.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListPolicyLogEntries.response.502.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListPolicyLogEntries.response.502.errors.source`; object, optional)
    - `pointer` (`ListPolicyLogEntries.response.502.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`ListPolicyLogEntries.response.502.messages`; array of object, required)
  - example: `[]`
  - `code` (`ListPolicyLogEntries.response.502.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListPolicyLogEntries.response.502.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListPolicyLogEntries.response.502.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListPolicyLogEntries.response.502.messages.source`; object, optional)
    - `pointer` (`ListPolicyLogEntries.response.502.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`ListPolicyLogEntries.response.502.success`; boolean, required) — Indicates the request failed.
  - one of `false` · example: `false`

### 504

Gateway Timeout: Policy logs query timed out

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": false
}
```

- `errors` (`ListPolicyLogEntries.response.504.errors`; array of object, required)
  - example: `[]`
  - `code` (`ListPolicyLogEntries.response.504.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListPolicyLogEntries.response.504.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListPolicyLogEntries.response.504.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListPolicyLogEntries.response.504.errors.source`; object, optional)
    - `pointer` (`ListPolicyLogEntries.response.504.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`ListPolicyLogEntries.response.504.messages`; array of object, required)
  - example: `[]`
  - `code` (`ListPolicyLogEntries.response.504.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListPolicyLogEntries.response.504.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListPolicyLogEntries.response.504.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListPolicyLogEntries.response.504.messages.source`; object, optional)
    - `pointer` (`ListPolicyLogEntries.response.504.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`ListPolicyLogEntries.response.504.success`; boolean, required) — Indicates the request failed.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/casb/policies/logs/methods/list/index.md
