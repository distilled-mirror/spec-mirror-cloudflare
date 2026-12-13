---
title: "Get usage history"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get usage history

Path: API Reference › AI Gateway › Billing

`GET /accounts/{account_id}/ai-gateway/billing/usage-history`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/billing/usage-history`

Retrieve AI Gateway usage cost, in US dollars, aggregated by hour or day for the given time range.

Accepted token permissions (at least one required): `AI Gateway Metadata Read`, `AI Search Index Engine`, `Auto Rag Write Run Engine`, `AI Gateway Write`, `AI Gateway Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`aig-billing-get-usage-history.path.account_id`; string, required) — Cloudflare account ID.

## Query parameters

- `value_grouping_window` (`aig-billing-get-usage-history.query.value_grouping_window`; string, required) — Grouping window for usage data.
  - one of `"day"`, `"hour"` · example: `"day"`
- `start_time` (`aig-billing-get-usage-history.query.start_time`; number, optional) — Start time as Unix timestamp in milliseconds.
  - example: `1700000000000`
- `end_time` (`aig-billing-get-usage-history.query.end_time`; number, optional) — End time as Unix timestamp in milliseconds.
  - example: `1700086400000`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/billing/usage-history \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "value_grouping_window=$VALUE_GROUPING_WINDOW"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.aiGateway.billing.usageHistory({
  account_id: 'account_id',
  value_grouping_window: 'day',
});

console.log(response.history);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.ai_gateway.billing.usage_history(
    account_id="account_id",
    value_grouping_window="day",
)
print(response.history)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/ai_gateway"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.AIGateway.Billing.UsageHistory(context.TODO(), ai_gateway.BillingUsageHistoryParams{
    AccountID: cloudflare.F("account_id"),
    ValueGroupingWindow: cloudflare.F(ai_gateway.BillingUsageHistoryParamsValueGroupingWindowDay),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.History)
}

```

## Responses

### 200

Usage history retrieved.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {
    "history": [
      {
        "aggregated_value": 0,
        "end_time": 1700086400,
        "id": "string",
        "start_time": 1700000000
      }
    ]
  },
  "result_info": {
    "has_more": true,
    "page": 0,
    "per_page": 0,
    "total_count": 0
  },
  "success": true
}
```

- `errors` (`aig-billing-get-usage-history.response.200.errors`; array of object, required)
  - `code` (`aig-billing-get-usage-history.response.200.errors.code`; number, required)
  - `message` (`aig-billing-get-usage-history.response.200.errors.message`; string, required)
- `messages` (`aig-billing-get-usage-history.response.200.messages`; array of object, required)
  - `code` (`aig-billing-get-usage-history.response.200.messages.code`; number, required)
  - `message` (`aig-billing-get-usage-history.response.200.messages.message`; string, required)
- `result` (`aig-billing-get-usage-history.response.200.result`; object, required)
  - `history` (`aig-billing-get-usage-history.response.200.result.history`; array of object, required) — Usage cost per window of `value_grouping_window`.
    - `aggregated_value` (`aig-billing-get-usage-history.response.200.result.history.aggregated_value`; number, required) — AI Gateway usage cost in the window, in US dollars.
    - `end_time` (`aig-billing-get-usage-history.response.200.result.history.end_time`; number, required) — End of the window (exclusive), as a Unix timestamp in seconds.
      - example: `1700086400`
    - `id` (`aig-billing-get-usage-history.response.200.result.history.id`; string, required) — Usage summary identifier.
    - `start_time` (`aig-billing-get-usage-history.response.200.result.history.start_time`; number, required) — Start of the window, as a Unix timestamp in seconds.
      - example: `1700000000`
- `success` (`aig-billing-get-usage-history.response.200.success`; boolean, required)
  - one of `true`
- `result_info` (`aig-billing-get-usage-history.response.200.result_info`; object, optional)
  - `has_more` (`aig-billing-get-usage-history.response.200.result_info.has_more`; boolean, required)
  - `page` (`aig-billing-get-usage-history.response.200.result_info.page`; number, required)
  - `per_page` (`aig-billing-get-usage-history.response.200.result_info.per_page`; number, required)
  - `total_count` (`aig-billing-get-usage-history.response.200.result_info.total_count`; number, required)

### 400

Bad request.

#### Example

```json
{
  "errors": [
    {
      "action": "contact_support",
      "code": 0,
      "message": "string",
      "reason": "no_default_card"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`aig-billing-get-usage-history.response.400.errors`; array of object, required)
  - `code` (`aig-billing-get-usage-history.response.400.errors.code`; number, required)
  - `message` (`aig-billing-get-usage-history.response.400.errors.message`; string, required)
  - `action` (`aig-billing-get-usage-history.response.400.errors.action`; string, optional)
    - one of `"contact_support"`, `"contact_bank"`, `"change_payment_method"`, `"update_payment_details"`, `"authenticate"`, `"retry_authentication"`, `"restart_card_setup"`, `"wait"`, `"retry_later"`
  - `reason` (`aig-billing-get-usage-history.response.400.errors.reason`; string, optional)
    - one of `"no_default_card"`, `"payment_declined"`, `"issuer_declined"`, `"insufficient_funds"`, `"expired_card"`, `"incorrect_cvc"`, `"incorrect_postal_code"`, `"incorrect_address"`, `"incorrect_card_number"`, `"invalid_expiry"`, `"card_limit_exceeded"`, `"card_not_supported"`, `"currency_not_supported"`, `"prepaid_card_not_supported"`, `"payment_method_not_supported"`, `"authentication_required"`, `"authentication_failed"`, `"card_not_3ds_capable"`, `"card_setup_canceled"`, `"card_setup_processing"`, `"card_setup_incomplete"`, `"card_setup_not_started"`, `"payment_temporarily_unavailable"`
- `result` (`aig-billing-get-usage-history.response.400.result`; object, required, nullable)
- `success` (`aig-billing-get-usage-history.response.400.success`; boolean, required)
  - one of `false`

### 403

Forbidden.

#### Example

```json
{
  "errors": [
    {
      "action": "contact_support",
      "code": 0,
      "message": "string",
      "reason": "no_default_card"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`aig-billing-get-usage-history.response.403.errors`; array of object, required)
  - `code` (`aig-billing-get-usage-history.response.403.errors.code`; number, required)
  - `message` (`aig-billing-get-usage-history.response.403.errors.message`; string, required)
  - `action` (`aig-billing-get-usage-history.response.403.errors.action`; string, optional)
    - one of `"contact_support"`, `"contact_bank"`, `"change_payment_method"`, `"update_payment_details"`, `"authenticate"`, `"retry_authentication"`, `"restart_card_setup"`, `"wait"`, `"retry_later"`
  - `reason` (`aig-billing-get-usage-history.response.403.errors.reason`; string, optional)
    - one of `"no_default_card"`, `"payment_declined"`, `"issuer_declined"`, `"insufficient_funds"`, `"expired_card"`, `"incorrect_cvc"`, `"incorrect_postal_code"`, `"incorrect_address"`, `"incorrect_card_number"`, `"invalid_expiry"`, `"card_limit_exceeded"`, `"card_not_supported"`, `"currency_not_supported"`, `"prepaid_card_not_supported"`, `"payment_method_not_supported"`, `"authentication_required"`, `"authentication_failed"`, `"card_not_3ds_capable"`, `"card_setup_canceled"`, `"card_setup_processing"`, `"card_setup_incomplete"`, `"card_setup_not_started"`, `"payment_temporarily_unavailable"`
- `result` (`aig-billing-get-usage-history.response.403.result`; object, required, nullable)
- `success` (`aig-billing-get-usage-history.response.403.success`; boolean, required)
  - one of `false`

### 404

Not found.

#### Example

```json
{
  "errors": [
    {
      "action": "contact_support",
      "code": 0,
      "message": "string",
      "reason": "no_default_card"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`aig-billing-get-usage-history.response.404.errors`; array of object, required)
  - `code` (`aig-billing-get-usage-history.response.404.errors.code`; number, required)
  - `message` (`aig-billing-get-usage-history.response.404.errors.message`; string, required)
  - `action` (`aig-billing-get-usage-history.response.404.errors.action`; string, optional)
    - one of `"contact_support"`, `"contact_bank"`, `"change_payment_method"`, `"update_payment_details"`, `"authenticate"`, `"retry_authentication"`, `"restart_card_setup"`, `"wait"`, `"retry_later"`
  - `reason` (`aig-billing-get-usage-history.response.404.errors.reason`; string, optional)
    - one of `"no_default_card"`, `"payment_declined"`, `"issuer_declined"`, `"insufficient_funds"`, `"expired_card"`, `"incorrect_cvc"`, `"incorrect_postal_code"`, `"incorrect_address"`, `"incorrect_card_number"`, `"invalid_expiry"`, `"card_limit_exceeded"`, `"card_not_supported"`, `"currency_not_supported"`, `"prepaid_card_not_supported"`, `"payment_method_not_supported"`, `"authentication_required"`, `"authentication_failed"`, `"card_not_3ds_capable"`, `"card_setup_canceled"`, `"card_setup_processing"`, `"card_setup_incomplete"`, `"card_setup_not_started"`, `"payment_temporarily_unavailable"`
- `result` (`aig-billing-get-usage-history.response.404.result`; object, required, nullable)
- `success` (`aig-billing-get-usage-history.response.404.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/billing/methods/usage-history/index.md
