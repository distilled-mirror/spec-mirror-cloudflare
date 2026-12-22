---
title: "Get Spend Policy"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Spend Policy

Path: API Reference › Billing › Spend Policies

`GET /accounts/{account_id}/billing/spend-policies/{policy_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/billing/spend-policies/{policy_id}`

Returns one spend policy. The `ETag` response header holds the current `version`; send it as `If-Match` on a later update or delete.

Accepted token permissions (at least one required): `Billing Write`, `Billing Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`spend-policies-get.path.account_id`; string, required) — Identifies the Cloudflare account (account tag).
  - maxLength: `32` · pattern: `^[0-9a-f]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `policy_id` (`spend-policies-get.path.policy_id`; string, required) — Identifies the spend policy.
  - format: `uuid` · example: `"6f1c2b8e-3d4a-4f5b-9c6d-7e8f9a0b1c2d"`

## Code samples

### cf CLI

```cf
cf billing spend-policies get <policy-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/billing/spend-policies/$POLICY_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const spendPolicy = await client.billing.spendPolicies.get('6f1c2b8e-3d4a-4f5b-9c6d-7e8f9a0b1c2d', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(spendPolicy.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
spend_policy = client.billing.spend_policies.get(
    policy_id="6f1c2b8e-3d4a-4f5b-9c6d-7e8f9a0b1c2d",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(spend_policy.id)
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
  spendPolicy, err := client.Billing.SpendPolicies.Get(
    context.TODO(),
    "6f1c2b8e-3d4a-4f5b-9c6d-7e8f9a0b1c2d",
    billing.SpendPolicyGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", spendPolicy.ID)
}

```

## Responses

### 200

The spend policy was successfully retrieved.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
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
}
```

Headers:

- `ETag` (`spend-policies-get.response.200.header.ETag`; string, optional) — The policy `version`, quoted, for use in `If-Match`.
  - example: `"\"3\""`

Body:

- `errors` (`spend-policies-get.response.200.errors`; array of object, required) — Always empty on success.
  - example: `[]`
  - `message` (`spend-policies-get.response.200.errors.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-get.response.200.errors.code`; integer, optional) — Identifies the error or notice type.
- `messages` (`spend-policies-get.response.200.messages`; array of object, required) — Contains informational notices about the response.
  - example: `[]`
  - `message` (`spend-policies-get.response.200.messages.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-get.response.200.messages.code`; integer, optional) — Identifies the error or notice type.
- `success` (`spend-policies-get.response.200.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`spend-policies-get.response.200.result`; object, required) — A spend policy.
  - `account_id` (`spend-policies-get.response.200.result.account_id`; integer, required) — Internal numeric ID of the account that owns the policy. This is not the account tag used in the path.
    - format: `int64` · example: `1234567`
  - `action` (`spend-policies-get.response.200.result.action`; string, required) — The action taken when the threshold is reached. `notification` sends an email to `notification_email`. `usage_block` blocks further usage of the product until the end of the billing period. Raising the threshold above the current balance, disabling the policy, or deleting it lifts the block early.
    - one of `"notification"`, `"usage_block"` · example: `"notification"`
  - `enabled` (`spend-policies-get.response.200.result.enabled`; boolean, required) — Whether the policy is evaluated.
    - example: `true`
  - `id` (`spend-policies-get.response.200.result.id`; string, required) — The unique identifier of the spend policy.
    - format: `uuid` · example: `"6f1c2b8e-3d4a-4f5b-9c6d-7e8f9a0b1c2d"`
  - `name` (`spend-policies-get.response.200.result.name`; string, required) — Display name of the policy.
    - example: `"Workers cap"`
  - `notification_email` (`spend-policies-get.response.200.result.notification_email`; string, required) — Email address that receives notifications. An empty string when none is set.
    - example: `"billing@example.com"`
  - `product_id` (`spend-policies-get.response.200.result.product_id`; string, required) — The product the policy applies to: `workers` or `durable_objects`. Each product's balance and policies are separate. Both products support `notification` and `usage_block` policies on create and update.
    - one of `"workers"`, `"durable_objects"` · example: `"workers"`
  - `threshold_cents` (`spend-policies-get.response.200.result.threshold_cents`; integer, required) — The spend threshold for the current billing period, in US cents.
    - format: `int64` · example: `100`
  - `version` (`spend-policies-get.response.200.result.version`; integer, required) — Optimistic-concurrency version. It starts at 1 and goes up by one on every update or delete. This value is also returned in `ETag`.
    - format: `int64` · minimum: `1` · example: `1`
  - `current_state` (`spend-policies-get.response.200.result.current_state`; object, optional) — Read-only state on list/get responses, evaluated from the latest owning projector snapshot at request time, independently of the API replica. Configuration enabled/version/ETag do not change when a cycle rolls over. Audit history remains unchanged. Missing during a rolling upgrade or on mutation responses; clients must treat missing state as unavailable. Balances are asynchronous estimates, not a synchronous usage read.
    - `balance_cents` (`spend-policies-get.response.200.result.current_state.balance_cents`; integer, required, nullable)
      - format: `int64`
    - `billing_period_end` (`spend-policies-get.response.200.result.current_state.billing_period_end`; string, required, nullable)
      - format: `date-time`
    - `billing_period_start` (`spend-policies-get.response.200.result.current_state.billing_period_start`; string, required, nullable)
      - format: `date-time`
    - `enforcement` (`spend-policies-get.response.200.result.current_state.enforcement`; object, required, nullable) — Durable desired cap and delivery bookkeeping for this policy, or null if no owned effect exists. Separate from threshold evaluation: pending/leased/retry can lag the new billing period. Succeeded with equal generations means delivery completed, not an EWC readback.
      - `applied_generation` (`spend-policies-get.response.200.result.current_state.enforcement.applied_generation`; integer, required)
        - format: `int64`
      - `delivery_status` (`spend-policies-get.response.200.result.current_state.enforcement.delivery_status`; string, required)
        - one of `"pending"`, `"leased"`, `"retry"`, `"succeeded"`
      - `desired_generation` (`spend-policies-get.response.200.result.current_state.enforcement.desired_generation`; integer, required)
        - format: `int64`
      - `desired_state` (`spend-policies-get.response.200.result.current_state.enforcement.desired_state`; string, required)
        - one of `"active"`, `"inactive"`
      - `expires_at` (`spend-policies-get.response.200.result.current_state.enforcement.expires_at`; string, required, nullable)
        - format: `date-time`
    - `evaluated_at` (`spend-policies-get.response.200.result.current_state.evaluated_at`; string, required) — Evaluation time; not the timestamp of the latest usage event.
      - format: `date-time`
    - `status` (`spend-policies-get.response.200.result.current_state.status`; string, required) — Threshold evaluation, not proof of an edge cap. No current active period yields no_current_period for enabled policies; failed aggregate reads yield unavailable for enabled policies. Disabled policies report disabled. Neither no_current_period nor unavailable implies a zero balance or below-limit state. Operators may disable current-state reads, in which case current_state is omitted.
      - one of `"disabled"`, `"no_current_period"`, `"unavailable"`, `"below_limit"`, `"limit_reached"`

### 400

The request was malformed. Code `1004`: the account ID is invalid.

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

- `errors` (`spend-policies-get.response.400.errors`; array of object, required) — Contains error details describing why the request failed.
  - `message` (`spend-policies-get.response.400.errors.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-get.response.400.errors.code`; integer, optional) — Identifies the error or notice type.
- `messages` (`spend-policies-get.response.400.messages`; array of object, required) — Contains informational notices about the response.
  - example: `[]`
  - `message` (`spend-policies-get.response.400.messages.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-get.response.400.messages.code`; integer, optional) — Identifies the error or notice type.
- `result` (`spend-policies-get.response.400.result`; object, required, nullable) — Contains the response payload (always null on failure).
- `success` (`spend-policies-get.response.400.success`; boolean, required) — Indicates whether the API call was successful.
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

- `errors` (`spend-policies-get.response.401.errors`; array of object, required) — Contains error details describing why the request failed.
  - `message` (`spend-policies-get.response.401.errors.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-get.response.401.errors.code`; integer, optional) — Identifies the error or notice type.
- `messages` (`spend-policies-get.response.401.messages`; array of object, required) — Contains informational notices about the response.
  - example: `[]`
  - `message` (`spend-policies-get.response.401.messages.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-get.response.401.messages.code`; integer, optional) — Identifies the error or notice type.
- `result` (`spend-policies-get.response.401.result`; object, required, nullable) — Contains the response payload (always null on failure).
- `success` (`spend-policies-get.response.401.success`; boolean, required) — Indicates whether the API call was successful.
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

- `errors` (`spend-policies-get.response.403.errors`; array of object, required) — Contains error details describing why the request failed.
  - `message` (`spend-policies-get.response.403.errors.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-get.response.403.errors.code`; integer, optional) — Identifies the error or notice type.
- `messages` (`spend-policies-get.response.403.messages`; array of object, required) — Contains informational notices about the response.
  - example: `[]`
  - `message` (`spend-policies-get.response.403.messages.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-get.response.403.messages.code`; integer, optional) — Identifies the error or notice type.
- `result` (`spend-policies-get.response.403.result`; object, required, nullable) — Contains the response payload (always null on failure).
- `success` (`spend-policies-get.response.403.success`; boolean, required) — Indicates whether the API call was successful.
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

- `errors` (`spend-policies-get.response.404.errors`; array of object, required) — Contains error details describing why the request failed.
  - `message` (`spend-policies-get.response.404.errors.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-get.response.404.errors.code`; integer, optional) — Identifies the error or notice type.
- `messages` (`spend-policies-get.response.404.messages`; array of object, required) — Contains informational notices about the response.
  - example: `[]`
  - `message` (`spend-policies-get.response.404.messages.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-get.response.404.messages.code`; integer, optional) — Identifies the error or notice type.
- `result` (`spend-policies-get.response.404.result`; object, required, nullable) — Contains the response payload (always null on failure).
- `success` (`spend-policies-get.response.404.success`; boolean, required) — Indicates whether the API call was successful.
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

- `errors` (`spend-policies-get.response.500.errors`; array of object, required) — Contains error details describing why the request failed.
  - `message` (`spend-policies-get.response.500.errors.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-get.response.500.errors.code`; integer, optional) — Identifies the error or notice type.
- `messages` (`spend-policies-get.response.500.messages`; array of object, required) — Contains informational notices about the response.
  - example: `[]`
  - `message` (`spend-policies-get.response.500.messages.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-get.response.500.messages.code`; integer, optional) — Identifies the error or notice type.
- `result` (`spend-policies-get.response.500.result`; object, required, nullable) — Contains the response payload (always null on failure).
- `success` (`spend-policies-get.response.500.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`

### 503

Code `1001`. The service could not load the gateway signing keys. Retry later.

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

- `errors` (`spend-policies-get.response.503.errors`; array of object, required) — Contains error details describing why the request failed.
  - `message` (`spend-policies-get.response.503.errors.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-get.response.503.errors.code`; integer, optional) — Identifies the error or notice type.
- `messages` (`spend-policies-get.response.503.messages`; array of object, required) — Contains informational notices about the response.
  - example: `[]`
  - `message` (`spend-policies-get.response.503.messages.message`; string, required) — Describes the error or notice.
  - `code` (`spend-policies-get.response.503.messages.code`; integer, optional) — Identifies the error or notice type.
- `result` (`spend-policies-get.response.503.result`; object, required, nullable) — Contains the response payload (always null on failure).
- `success` (`spend-policies-get.response.503.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/billing/spend-policies/methods/get/index.md
