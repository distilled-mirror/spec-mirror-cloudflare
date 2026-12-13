---
title: "List Spend Policy Activity"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Spend Policy Activity

Path: API Reference › Billing › Spend Policies › Activity

`GET /accounts/{account_id}/billing/spend-policies/activity`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/billing/spend-policies/activity`

Returns configuration history from immutable policy revisions for the account, including deleted policies. Entries contain before/after values and verified actor attribution. Pages use descending revision IDs, not event or commit order; refresh the first page for new entries. This cursor is not an incremental consumer checkpoint. Defaults to `period=current_billing_cycle`: each revision's timestamp must be within its product's current subscription cycle (inclusive start, exclusive end). Each product's cycle is resolved independently from canonical aggregates, including for disabled or deleted policies. Set `period=all` for history across cycles. Filtering happens before pagination. No current cycles returns an empty page; unavailable or disabled cycle resolution returns `503` with code `1013`. Cursors pin resolved cycle bounds across pages and must be used with the same period selection. Cursors obtained before this filter was introduced must be refreshed.

Accepted token permissions (at least one required): `Billing Write`, `Billing Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`spend-policies-activity.path.account_id`; string, required) — Identifies the Cloudflare account (account tag).
  - maxLength: `32` · pattern: `^[0-9a-f]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `limit` (`spend-policies-activity.query.limit`; integer, optional) — Maximum number of audit entries to return. Defaults to 50. Values above 100 are capped at 100 rather than rejected.
  - minimum: `1` · default: `50` · example: `50`
- `period` (`spend-policies-activity.query.period`; string, optional) — Select current subscription billing-cycle history or history across all cycles.
  - one of `"current_billing_cycle"`, `"all"` · default: `"current_billing_cycle"`
- `cursor` (`spend-policies-activity.query.cursor`; string, optional) — Opaque token from the preceding response's result_info.cursor. Pass it unchanged to retrieve older entries.
  - maxLength: `1024`

## Code samples

### cf CLI

```cf
cf billing spend-policies activity list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/billing/spend-policies/activity \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const activityListResponse of client.billing.spendPolicies.activity.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(activityListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.billing.spend_policies.activity.list(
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
  "github.com/cloudflare/cloudflare-go/billing"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Billing.SpendPolicies.Activity.List(context.TODO(), billing.SpendPolicyActivityListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Activity was successfully retrieved.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "action": "created",
      "actor": "string",
      "details": {
        "after": {
          "account_id": 1234567,
          "action": "notification",
          "current_state": {
            "balance_cents": 0,
            "billing_period_end": "2019-08-24T14:15:22Z",
            "billing_period_start": "2019-08-24T14:15:22Z",
            "enforcement": {
              "applied_generation": 0,
              "delivery_status": "pending",
              "desired_generation": 0,
              "desired_state": "active",
              "expires_at": "2019-08-24T14:15:22Z"
            },
            "evaluated_at": "2019-08-24T14:15:22Z",
            "status": "disabled"
          },
          "enabled": true,
          "id": "6f1c2b8e-3d4a-4f5b-9c6d-7e8f9a0b1c2d",
          "name": "Workers cap",
          "notification_email": "billing@example.com",
          "product_id": "workers",
          "threshold_cents": 100,
          "version": 1
        },
        "before": {
          "account_id": 1234567,
          "action": "notification",
          "current_state": {
            "balance_cents": 0,
            "billing_period_end": "2019-08-24T14:15:22Z",
            "billing_period_start": "2019-08-24T14:15:22Z",
            "enforcement": {
              "applied_generation": 0,
              "delivery_status": "pending",
              "desired_generation": 0,
              "desired_state": "active",
              "expires_at": "2019-08-24T14:15:22Z"
            },
            "evaluated_at": "2019-08-24T14:15:22Z",
            "status": "disabled"
          },
          "enabled": true,
          "id": "6f1c2b8e-3d4a-4f5b-9c6d-7e8f9a0b1c2d",
          "name": "Workers cap",
          "notification_email": "billing@example.com",
          "product_id": "workers",
          "threshold_cents": 100,
          "version": 1
        }
      },
      "id": "string",
      "occurred_at": "2019-08-24T14:15:22Z",
      "policy_id": "6f1c2b8e-3d4a-4f5b-9c6d-7e8f9a0b1c2d",
      "policy_version": 1,
      "product_id": "string"
    }
  ],
  "result_info": {
    "count": 0,
    "cursor": "string"
  }
}
```

- `errors` (`spend-policies-activity.response.200.errors`; array of object, required) — Always empty on success.
  - example: `[]`
  - `message` (`spend-policies-activity.response.200.errors.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-activity.response.200.errors.code`; integer, optional) — Identifies the error or notice type.
- `messages` (`spend-policies-activity.response.200.messages`; array of object, required) — Contains informational notices about the response.
  - example: `[]`
  - `message` (`spend-policies-activity.response.200.messages.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-activity.response.200.messages.code`; integer, optional) — Identifies the error or notice type.
- `success` (`spend-policies-activity.response.200.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`spend-policies-activity.response.200.result`; array of object, required)
  - `action` (`spend-policies-activity.response.200.result.action`; string, required)
    - one of `"created"`, `"updated"`, `"enabled"`, `"disabled"`, `"deleted"`
  - `actor` (`spend-policies-activity.response.200.result.actor`; string, required) — Verified actor identifier, unknown when absent, or trusted internal actor.
  - `details` (`spend-policies-activity.response.200.result.details`; object, required)
    - `after` (`spend-policies-activity.response.200.result.details.after`; object, optional) — A spend policy.
      - `account_id` (`spend-policies-activity.response.200.result.details.after.account_id`; integer, required) — Internal numeric ID of the account that owns the policy. This is not the account tag used in the path.
        - format: `int64` · example: `1234567`
      - `action` (`spend-policies-activity.response.200.result.details.after.action`; string, required) — The action taken when the threshold is reached. `notification` sends an email to `notification_email`. `usage_block` blocks further usage of the product until the end of the billing period. Raising the threshold above the current balance, disabling the policy, or deleting it lifts the block early.
        - one of `"notification"`, `"usage_block"` · example: `"notification"`
      - `enabled` (`spend-policies-activity.response.200.result.details.after.enabled`; boolean, required) — Whether the policy is evaluated.
        - example: `true`
      - `id` (`spend-policies-activity.response.200.result.details.after.id`; string, required) — The unique identifier of the spend policy.
        - format: `uuid` · example: `"6f1c2b8e-3d4a-4f5b-9c6d-7e8f9a0b1c2d"`
      - `name` (`spend-policies-activity.response.200.result.details.after.name`; string, required) — Display name of the policy.
        - example: `"Workers cap"`
      - `notification_email` (`spend-policies-activity.response.200.result.details.after.notification_email`; string, required) — Email address that receives notifications. An empty string when none is set.
        - example: `"billing@example.com"`
      - `product_id` (`spend-policies-activity.response.200.result.details.after.product_id`; string, required) — The product the policy applies to: `workers` or `durable_objects`. Each product's balance and policies are separate. Both products support `notification` and `usage_block` policies on create and update.
        - one of `"workers"`, `"durable_objects"` · example: `"workers"`
      - `threshold_cents` (`spend-policies-activity.response.200.result.details.after.threshold_cents`; integer, required) — The spend threshold for the current billing period, in US cents.
        - format: `int64` · example: `100`
      - `version` (`spend-policies-activity.response.200.result.details.after.version`; integer, required) — Optimistic-concurrency version. It starts at 1 and goes up by one on every update or delete. This value is also returned in `ETag`.
        - format: `int64` · minimum: `1` · example: `1`
      - `current_state` (`spend-policies-activity.response.200.result.details.after.current_state`; object, optional) — Read-only state on list/get responses, evaluated from the latest owning projector snapshot at request time, independently of the API replica. Configuration enabled/version/ETag do not change when a cycle rolls over. Audit history remains unchanged. Missing during a rolling upgrade or on mutation responses; clients must treat missing state as unavailable. Balances are asynchronous estimates, not a synchronous usage read.
        - `balance_cents` (`spend-policies-activity.response.200.result.details.after.current_state.balance_cents`; integer, required, nullable)
          - format: `int64`
        - `billing_period_end` (`spend-policies-activity.response.200.result.details.after.current_state.billing_period_end`; string, required, nullable)
          - format: `date-time`
        - `billing_period_start` (`spend-policies-activity.response.200.result.details.after.current_state.billing_period_start`; string, required, nullable)
          - format: `date-time`
        - `enforcement` (`spend-policies-activity.response.200.result.details.after.current_state.enforcement`; object, required, nullable) — Durable desired cap and delivery bookkeeping for this policy, or null if no owned effect exists. Separate from threshold evaluation: pending/leased/retry can lag the new billing period. Succeeded with equal generations means delivery completed, not an EWC readback.
          - `applied_generation` (`spend-policies-activity.response.200.result.details.after.current_state.enforcement.applied_generation`; integer, required)
            - format: `int64`
          - `delivery_status` (`spend-policies-activity.response.200.result.details.after.current_state.enforcement.delivery_status`; string, required)
            - one of `"pending"`, `"leased"`, `"retry"`, `"succeeded"`
          - `desired_generation` (`spend-policies-activity.response.200.result.details.after.current_state.enforcement.desired_generation`; integer, required)
            - format: `int64`
          - `desired_state` (`spend-policies-activity.response.200.result.details.after.current_state.enforcement.desired_state`; string, required)
            - one of `"active"`, `"inactive"`
          - `expires_at` (`spend-policies-activity.response.200.result.details.after.current_state.enforcement.expires_at`; string, required, nullable)
            - format: `date-time`
        - `evaluated_at` (`spend-policies-activity.response.200.result.details.after.current_state.evaluated_at`; string, required) — Evaluation time; not the timestamp of the latest usage event.
          - format: `date-time`
        - `status` (`spend-policies-activity.response.200.result.details.after.current_state.status`; string, required) — Threshold evaluation, not proof of an edge cap. No current active period yields no_current_period for enabled policies; failed aggregate reads yield unavailable for enabled policies. Disabled policies report disabled. Neither no_current_period nor unavailable implies a zero balance or below-limit state. Operators may disable current-state reads, in which case current_state is omitted.
          - one of `"disabled"`, `"no_current_period"`, `"unavailable"`, `"below_limit"`, `"limit_reached"`
    - `before` (`spend-policies-activity.response.200.result.details.before`; object, optional, nullable) — Prior configuration; null on creation or if a previous revision is unavailable.
      - `account_id` (`spend-policies-activity.response.200.result.details.before.account_id`; integer, required) — Internal numeric ID of the account that owns the policy. This is not the account tag used in the path.
        - format: `int64` · example: `1234567`
      - `action` (`spend-policies-activity.response.200.result.details.before.action`; string, required) — The action taken when the threshold is reached. `notification` sends an email to `notification_email`. `usage_block` blocks further usage of the product until the end of the billing period. Raising the threshold above the current balance, disabling the policy, or deleting it lifts the block early.
        - one of `"notification"`, `"usage_block"` · example: `"notification"`
      - `enabled` (`spend-policies-activity.response.200.result.details.before.enabled`; boolean, required) — Whether the policy is evaluated.
        - example: `true`
      - `id` (`spend-policies-activity.response.200.result.details.before.id`; string, required) — The unique identifier of the spend policy.
        - format: `uuid` · example: `"6f1c2b8e-3d4a-4f5b-9c6d-7e8f9a0b1c2d"`
      - `name` (`spend-policies-activity.response.200.result.details.before.name`; string, required) — Display name of the policy.
        - example: `"Workers cap"`
      - `notification_email` (`spend-policies-activity.response.200.result.details.before.notification_email`; string, required) — Email address that receives notifications. An empty string when none is set.
        - example: `"billing@example.com"`
      - `product_id` (`spend-policies-activity.response.200.result.details.before.product_id`; string, required) — The product the policy applies to: `workers` or `durable_objects`. Each product's balance and policies are separate. Both products support `notification` and `usage_block` policies on create and update.
        - one of `"workers"`, `"durable_objects"` · example: `"workers"`
      - `threshold_cents` (`spend-policies-activity.response.200.result.details.before.threshold_cents`; integer, required) — The spend threshold for the current billing period, in US cents.
        - format: `int64` · example: `100`
      - `version` (`spend-policies-activity.response.200.result.details.before.version`; integer, required) — Optimistic-concurrency version. It starts at 1 and goes up by one on every update or delete. This value is also returned in `ETag`.
        - format: `int64` · minimum: `1` · example: `1`
      - `current_state` (`spend-policies-activity.response.200.result.details.before.current_state`; object, optional) — Read-only state on list/get responses, evaluated from the latest owning projector snapshot at request time, independently of the API replica. Configuration enabled/version/ETag do not change when a cycle rolls over. Audit history remains unchanged. Missing during a rolling upgrade or on mutation responses; clients must treat missing state as unavailable. Balances are asynchronous estimates, not a synchronous usage read.
        - `balance_cents` (`spend-policies-activity.response.200.result.details.before.current_state.balance_cents`; integer, required, nullable)
          - format: `int64`
        - `billing_period_end` (`spend-policies-activity.response.200.result.details.before.current_state.billing_period_end`; string, required, nullable)
          - format: `date-time`
        - `billing_period_start` (`spend-policies-activity.response.200.result.details.before.current_state.billing_period_start`; string, required, nullable)
          - format: `date-time`
        - `enforcement` (`spend-policies-activity.response.200.result.details.before.current_state.enforcement`; object, required, nullable) — Durable desired cap and delivery bookkeeping for this policy, or null if no owned effect exists. Separate from threshold evaluation: pending/leased/retry can lag the new billing period. Succeeded with equal generations means delivery completed, not an EWC readback.
          - `applied_generation` (`spend-policies-activity.response.200.result.details.before.current_state.enforcement.applied_generation`; integer, required)
            - format: `int64`
          - `delivery_status` (`spend-policies-activity.response.200.result.details.before.current_state.enforcement.delivery_status`; string, required)
            - one of `"pending"`, `"leased"`, `"retry"`, `"succeeded"`
          - `desired_generation` (`spend-policies-activity.response.200.result.details.before.current_state.enforcement.desired_generation`; integer, required)
            - format: `int64`
          - `desired_state` (`spend-policies-activity.response.200.result.details.before.current_state.enforcement.desired_state`; string, required)
            - one of `"active"`, `"inactive"`
          - `expires_at` (`spend-policies-activity.response.200.result.details.before.current_state.enforcement.expires_at`; string, required, nullable)
            - format: `date-time`
        - `evaluated_at` (`spend-policies-activity.response.200.result.details.before.current_state.evaluated_at`; string, required) — Evaluation time; not the timestamp of the latest usage event.
          - format: `date-time`
        - `status` (`spend-policies-activity.response.200.result.details.before.current_state.status`; string, required) — Threshold evaluation, not proof of an edge cap. No current active period yields no_current_period for enabled policies; failed aggregate reads yield unavailable for enabled policies. Disabled policies report disabled. Neither no_current_period nor unavailable implies a zero balance or below-limit state. Operators may disable current-state reads, in which case current_state is omitted.
          - one of `"disabled"`, `"no_current_period"`, `"unavailable"`, `"below_limit"`, `"limit_reached"`
  - `id` (`spend-policies-activity.response.200.result.id`; string, required)
    - pattern: `^[1-9][0-9]*$`
  - `occurred_at` (`spend-policies-activity.response.200.result.occurred_at`; string, required)
    - format: `date-time`
  - `policy_id` (`spend-policies-activity.response.200.result.policy_id`; string, required) — The unique identifier of the spend policy.
    - format: `uuid` · example: `"6f1c2b8e-3d4a-4f5b-9c6d-7e8f9a0b1c2d"`
  - `policy_version` (`spend-policies-activity.response.200.result.policy_version`; integer, required)
    - format: `int64` · minimum: `1`
  - `product_id` (`spend-policies-activity.response.200.result.product_id`; string, required)
- `result_info` (`spend-policies-activity.response.200.result_info`; object, required)
  - `count` (`spend-policies-activity.response.200.result_info.count`; integer, required) — Number of entries in this response.
    - minimum: `0`
  - `cursor` (`spend-policies-activity.response.200.result_info.cursor`; string, optional) — Opaque next-page token. Omitted when no older entries were visible at query time.

### 400

Invalid limit, pagination cursor, or period (error code 1006, 1011, or 1012).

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

- `errors` (`spend-policies-activity.response.400.errors`; array of object, required) — Contains error details describing why the request failed.
  - `message` (`spend-policies-activity.response.400.errors.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-activity.response.400.errors.code`; integer, optional) — Identifies the error or notice type.
- `messages` (`spend-policies-activity.response.400.messages`; array of object, required) — Contains informational notices about the response.
  - example: `[]`
  - `message` (`spend-policies-activity.response.400.messages.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-activity.response.400.messages.code`; integer, optional) — Identifies the error or notice type.
- `result` (`spend-policies-activity.response.400.result`; object, required, nullable) — Contains the response payload (always null on failure).
- `success` (`spend-policies-activity.response.400.success`; boolean, required) — Indicates whether the API call was successful.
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

- `errors` (`spend-policies-activity.response.401.errors`; array of object, required) — Contains error details describing why the request failed.
  - `message` (`spend-policies-activity.response.401.errors.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-activity.response.401.errors.code`; integer, optional) — Identifies the error or notice type.
- `messages` (`spend-policies-activity.response.401.messages`; array of object, required) — Contains informational notices about the response.
  - example: `[]`
  - `message` (`spend-policies-activity.response.401.messages.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-activity.response.401.messages.code`; integer, optional) — Identifies the error or notice type.
- `result` (`spend-policies-activity.response.401.result`; object, required, nullable) — Contains the response payload (always null on failure).
- `success` (`spend-policies-activity.response.401.success`; boolean, required) — Indicates whether the API call was successful.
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

- `errors` (`spend-policies-activity.response.403.errors`; array of object, required) — Contains error details describing why the request failed.
  - `message` (`spend-policies-activity.response.403.errors.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-activity.response.403.errors.code`; integer, optional) — Identifies the error or notice type.
- `messages` (`spend-policies-activity.response.403.messages`; array of object, required) — Contains informational notices about the response.
  - example: `[]`
  - `message` (`spend-policies-activity.response.403.messages.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-activity.response.403.messages.code`; integer, optional) — Identifies the error or notice type.
- `result` (`spend-policies-activity.response.403.result`; object, required, nullable) — Contains the response payload (always null on failure).
- `success` (`spend-policies-activity.response.403.success`; boolean, required) — Indicates whether the API call was successful.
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

- `errors` (`spend-policies-activity.response.404.errors`; array of object, required) — Contains error details describing why the request failed.
  - `message` (`spend-policies-activity.response.404.errors.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-activity.response.404.errors.code`; integer, optional) — Identifies the error or notice type.
- `messages` (`spend-policies-activity.response.404.messages`; array of object, required) — Contains informational notices about the response.
  - example: `[]`
  - `message` (`spend-policies-activity.response.404.messages.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-activity.response.404.messages.code`; integer, optional) — Identifies the error or notice type.
- `result` (`spend-policies-activity.response.404.result`; object, required, nullable) — Contains the response payload (always null on failure).
- `success` (`spend-policies-activity.response.404.success`; boolean, required) — Indicates whether the API call was successful.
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

- `errors` (`spend-policies-activity.response.500.errors`; array of object, required) — Contains error details describing why the request failed.
  - `message` (`spend-policies-activity.response.500.errors.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-activity.response.500.errors.code`; integer, optional) — Identifies the error or notice type.
- `messages` (`spend-policies-activity.response.500.messages`; array of object, required) — Contains informational notices about the response.
  - example: `[]`
  - `message` (`spend-policies-activity.response.500.messages.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-activity.response.500.messages.code`; integer, optional) — Identifies the error or notice type.
- `result` (`spend-policies-activity.response.500.result`; object, required, nullable) — Contains the response payload (always null on failure).
- `success` (`spend-policies-activity.response.500.success`; boolean, required) — Indicates whether the API call was successful.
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

- `errors` (`spend-policies-activity.response.503.errors`; array of object, required) — Contains error details describing why the request failed.
  - `message` (`spend-policies-activity.response.503.errors.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-activity.response.503.errors.code`; integer, optional) — Identifies the error or notice type.
- `messages` (`spend-policies-activity.response.503.messages`; array of object, required) — Contains informational notices about the response.
  - example: `[]`
  - `message` (`spend-policies-activity.response.503.messages.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-activity.response.503.messages.code`; integer, optional) — Identifies the error or notice type.
- `result` (`spend-policies-activity.response.503.result`; object, required, nullable) — Contains the response payload (always null on failure).
- `success` (`spend-policies-activity.response.503.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/billing/spend-policies/activity/methods/list/index.md
