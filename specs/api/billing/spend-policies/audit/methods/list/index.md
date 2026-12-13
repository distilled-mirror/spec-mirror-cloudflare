---
title: "List Spend Policy Audit Entries"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Spend Policy Audit Entries

Path: API Reference › Billing › Spend Policies › Audit

`GET /accounts/{account_id}/billing/spend-policies/{policy_id}/audit`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/billing/spend-policies/{policy_id}/audit`

Returns the policy's evaluation history, newest first. At most one threshold-crossing entry (`limit_reached`) is recorded per policy version and billing period, so a policy update can record a new entry without any change in balance. Disabled policies still return their history; deleted policies return `404`. There is no pagination: use `limit` to set how many entries come back. Defaults to `period=current_billing_cycle`, resolved from the product's canonical aggregates, not calendar months. Crossings match their recorded billing-period bounds, even if recorded late. Set `period=all` for history across cycles. Filtering happens before LIMIT. No current cycle returns an empty array; unavailable or disabled cycle resolution returns `503` with code `1013`, never an empty success.

Accepted token permissions (at least one required): `Billing Write`, `Billing Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`spend-policies-list-audit.path.account_id`; string, required) — Identifies the Cloudflare account (account tag).
  - maxLength: `32` · pattern: `^[0-9a-f]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `policy_id` (`spend-policies-list-audit.path.policy_id`; string, required) — Identifies the spend policy.
  - format: `uuid` · example: `"6f1c2b8e-3d4a-4f5b-9c6d-7e8f9a0b1c2d"`

## Query parameters

- `limit` (`spend-policies-list-audit.query.limit`; integer, optional) — Maximum number of audit entries to return. Defaults to 50. Values above 100 are capped at 100 rather than rejected.
  - minimum: `1` · default: `50` · example: `50`
- `period` (`spend-policies-list-audit.query.period`; string, optional) — Select current subscription billing-cycle history or history across all cycles.
  - one of `"current_billing_cycle"`, `"all"` · default: `"current_billing_cycle"`

## Code samples

### cf CLI

```cf
cf billing spend-policies audit list \
    --policy-id <policy-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/billing/spend-policies/$POLICY_ID/audit \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const auditListResponse of client.billing.spendPolicies.audit.list(
  '6f1c2b8e-3d4a-4f5b-9c6d-7e8f9a0b1c2d',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
)) {
  console.log(auditListResponse.action);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.billing.spend_policies.audit.list(
    policy_id="6f1c2b8e-3d4a-4f5b-9c6d-7e8f9a0b1c2d",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.action)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/billing"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Billing.SpendPolicies.Audit.List(
    context.TODO(),
    "6f1c2b8e-3d4a-4f5b-9c6d-7e8f9a0b1c2d",
    billing.SpendPolicyAuditListParams{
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

Audit entries were successfully retrieved.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "action": "notification",
      "balance_cents": 104,
      "billing_period_end": "2026-11-01T00:00:00Z",
      "billing_period_start": "2026-10-01T00:00:00Z",
      "created_at": "2026-10-14T12:34:56Z",
      "policy_version": 2,
      "reason": "balance reached or exceeded the configured threshold",
      "source": "kafka",
      "threshold_cents": 100,
      "trigger": "limit_reached"
    }
  ]
}
```

- `errors` (`spend-policies-list-audit.response.200.errors`; array of object, required) — Always empty on success.
  - example: `[]`
  - `message` (`spend-policies-list-audit.response.200.errors.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-list-audit.response.200.errors.code`; integer, optional) — Identifies the error or notice type.
- `messages` (`spend-policies-list-audit.response.200.messages`; array of object, required) — Contains informational notices about the response.
  - example: `[]`
  - `message` (`spend-policies-list-audit.response.200.messages.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-list-audit.response.200.messages.code`; integer, optional) — Identifies the error or notice type.
- `success` (`spend-policies-list-audit.response.200.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`spend-policies-list-audit.response.200.result`; array of object, required) — Audit entries, newest first. An empty array when there are none.
  - `action` (`spend-policies-list-audit.response.200.result.action`; string, required) — The action taken when the threshold is reached. `notification` sends an email to `notification_email`. `usage_block` blocks further usage of the product until the end of the billing period. Raising the threshold above the current balance, disabling the policy, or deleting it lifts the block early.
    - one of `"notification"`, `"usage_block"` · example: `"notification"`
  - `balance_cents` (`spend-policies-list-audit.response.200.result.balance_cents`; integer, required) — The account's balance for the product at evaluation time, in US cents.
    - format: `int64` · example: `104`
  - `billing_period_end` (`spend-policies-list-audit.response.200.result.billing_period_end`; string, required) — Exclusive end of the billing period that was evaluated.
    - format: `date-time` · example: `"2026-11-01T00:00:00Z"`
  - `billing_period_start` (`spend-policies-list-audit.response.200.result.billing_period_start`; string, required) — Inclusive start of the billing period that was evaluated.
    - format: `date-time` · example: `"2026-10-01T00:00:00Z"`
  - `created_at` (`spend-policies-list-audit.response.200.result.created_at`; string, required) — When the entry was recorded.
    - format: `date-time` · example: `"2026-10-14T12:34:56Z"`
  - `policy_version` (`spend-policies-list-audit.response.200.result.policy_version`; integer, required) — The policy `version` that was evaluated.
    - format: `int64` · example: `2`
  - `reason` (`spend-policies-list-audit.response.200.result.reason`; string, required) — A human-readable explanation of the trigger.
    - example: `"balance reached or exceeded the configured threshold"`
  - `source` (`spend-policies-list-audit.response.200.result.source`; string, required) — What caused the evaluation. `kafka` means a balance update. `policy_revision` means a change to the policy.
    - one of `"kafka"`, `"policy_revision"` · example: `"kafka"`
  - `threshold_cents` (`spend-policies-list-audit.response.200.result.threshold_cents`; integer, required) — The policy threshold at evaluation time, in US cents.
    - format: `int64` · example: `100`
  - `trigger` (`spend-policies-list-audit.response.200.result.trigger`; string, required) — The trigger recorded at evaluation time. New evaluations record `limit_reached` when the balance reaches or exceeds the configured threshold. Earlier entries retain their recorded trigger.
    - example: `"limit_reached"`

### 400

The request was malformed. Code `1004`: invalid account ID. Code `1006`: invalid limit. Code `1012`: period must be current_billing_cycle or all.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [],
  "result": {},
  "success": false
}
```

- `errors` (`spend-policies-list-audit.response.400.errors`; array of object, required) — Contains error details describing why the request failed.
  - `message` (`spend-policies-list-audit.response.400.errors.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-list-audit.response.400.errors.code`; integer, optional) — Identifies the error or notice type.
- `messages` (`spend-policies-list-audit.response.400.messages`; array of object, required) — Contains informational notices about the response.
  - example: `[]`
  - `message` (`spend-policies-list-audit.response.400.messages.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-list-audit.response.400.messages.code`; integer, optional) — Identifies the error or notice type.
- `result` (`spend-policies-list-audit.response.400.result`; object, required, nullable) — Contains the response payload (always null on failure).
- `success` (`spend-policies-list-audit.response.400.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`

### 401

Code `1000`. The caller could not be authenticated.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [],
  "result": {},
  "success": false
}
```

- `errors` (`spend-policies-list-audit.response.401.errors`; array of object, required) — Contains error details describing why the request failed.
  - `message` (`spend-policies-list-audit.response.401.errors.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-list-audit.response.401.errors.code`; integer, optional) — Identifies the error or notice type.
- `messages` (`spend-policies-list-audit.response.401.messages`; array of object, required) — Contains informational notices about the response.
  - example: `[]`
  - `message` (`spend-policies-list-audit.response.401.messages.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-list-audit.response.401.messages.code`; integer, optional) — Identifies the error or notice type.
- `result` (`spend-policies-list-audit.response.401.result`; object, required, nullable) — Contains the response payload (always null on failure).
- `success` (`spend-policies-list-audit.response.401.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`

### 403

Code `1002`. The caller lacks the required permission (`#billing:read` for reads, `#billing:edit` for writes), or the account in the path does not match the authenticated account.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [],
  "result": {},
  "success": false
}
```

- `errors` (`spend-policies-list-audit.response.403.errors`; array of object, required) — Contains error details describing why the request failed.
  - `message` (`spend-policies-list-audit.response.403.errors.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-list-audit.response.403.errors.code`; integer, optional) — Identifies the error or notice type.
- `messages` (`spend-policies-list-audit.response.403.messages`; array of object, required) — Contains informational notices about the response.
  - example: `[]`
  - `message` (`spend-policies-list-audit.response.403.messages.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-list-audit.response.403.messages.code`; integer, optional) — Identifies the error or notice type.
- `result` (`spend-policies-list-audit.response.403.result`; object, required, nullable) — Contains the response payload (always null on failure).
- `success` (`spend-policies-list-audit.response.403.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`

### 404

Code `1003`. Returned when the policy does not exist or was deleted, and also when the account is not allowlisted. The two cases return the same body.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [],
  "result": {},
  "success": false
}
```

- `errors` (`spend-policies-list-audit.response.404.errors`; array of object, required) — Contains error details describing why the request failed.
  - `message` (`spend-policies-list-audit.response.404.errors.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-list-audit.response.404.errors.code`; integer, optional) — Identifies the error or notice type.
- `messages` (`spend-policies-list-audit.response.404.messages`; array of object, required) — Contains informational notices about the response.
  - example: `[]`
  - `message` (`spend-policies-list-audit.response.404.messages.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-list-audit.response.404.messages.code`; integer, optional) — Identifies the error or notice type.
- `result` (`spend-policies-list-audit.response.404.result`; object, required, nullable) — Contains the response payload (always null on failure).
- `success` (`spend-policies-list-audit.response.404.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`

### 500

Code `1010`. An unexpected server error occurred.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [],
  "result": {},
  "success": false
}
```

- `errors` (`spend-policies-list-audit.response.500.errors`; array of object, required) — Contains error details describing why the request failed.
  - `message` (`spend-policies-list-audit.response.500.errors.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-list-audit.response.500.errors.code`; integer, optional) — Identifies the error or notice type.
- `messages` (`spend-policies-list-audit.response.500.messages`; array of object, required) — Contains informational notices about the response.
  - example: `[]`
  - `message` (`spend-policies-list-audit.response.500.messages.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-list-audit.response.500.messages.code`; integer, optional) — Identifies the error or notice type.
- `result` (`spend-policies-list-audit.response.500.result`; object, required, nullable) — Contains the response payload (always null on failure).
- `success` (`spend-policies-list-audit.response.500.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`

### 503

Code `1001`: authentication verification is unavailable. Code `1013`: current billing-cycle resolution is unavailable or disabled. Retry or request period=all, which does not require aggregate reads.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [],
  "result": {},
  "success": false
}
```

- `errors` (`spend-policies-list-audit.response.503.errors`; array of object, required) — Contains error details describing why the request failed.
  - `message` (`spend-policies-list-audit.response.503.errors.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-list-audit.response.503.errors.code`; integer, optional) — Identifies the error or notice type.
- `messages` (`spend-policies-list-audit.response.503.messages`; array of object, required) — Contains informational notices about the response.
  - example: `[]`
  - `message` (`spend-policies-list-audit.response.503.messages.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-list-audit.response.503.messages.code`; integer, optional) — Identifies the error or notice type.
- `result` (`spend-policies-list-audit.response.503.result`; object, required, nullable) — Contains the response payload (always null on failure).
- `success` (`spend-policies-list-audit.response.503.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/billing/spend-policies/audit/methods/list/index.md
