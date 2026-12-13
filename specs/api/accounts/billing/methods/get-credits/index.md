---
title: "Get Account Credits"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Account Credits

Path: API Reference › Accounts › Billing

`GET /accounts/{account_id}/billing/credits`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/billing/credits`

Gets the credit balance and eligibility for an account.

Accepted token permissions (at least one required): `Billing Write`, `Billing Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`account-billing-get-credits.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf accounts billing get-credits
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/billing/credits \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const credit = await client.billing.credits.get({ account_id: '023e105f4ecef8ad9ca31a8372d0c353' });

console.log(credit.valid_from);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
credit = client.billing.credits.get(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(credit.valid_from)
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
  credit, err := client.Billing.Credits.Get(context.TODO(), billing.CreditGetParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", credit.ValidFrom)
}

```

## Responses

### 200

Get Account Credits response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "confirmed_balance_cents": 5000,
    "currency": "USD",
    "days_remaining": 180,
    "eligible": true,
    "has_record": true,
    "original_amount_cents": 10000,
    "percent_consumed": 50,
    "projected_depletion_date": "2024-07-01T00:00:00Z",
    "valid_from": "2024-01-01T00:00:00Z",
    "valid_to": "2025-01-01T00:00:00Z"
  },
  "success": true
}
```

- `errors` (`account-billing-get-credits.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-billing-get-credits.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-billing-get-credits.response.200.errors.message`; string, required)
- `messages` (`account-billing-get-credits.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-billing-get-credits.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-billing-get-credits.response.200.messages.message`; string, required)
- `result` (`account-billing-get-credits.response.200.result`; object, required)
  - `confirmed_balance_cents` (`account-billing-get-credits.response.200.result.confirmed_balance_cents`; integer, optional) — The confirmed credit balance in cents.
    - format: `int64` · example: `5000`
  - `currency` (`account-billing-get-credits.response.200.result.currency`; string, optional) — Currency of the credit balance.
    - example: `"USD"`
  - `days_remaining` (`account-billing-get-credits.response.200.result.days_remaining`; integer, optional) — Days remaining until the credits expire.
    - format: `int64` · example: `180`
  - `eligible` (`account-billing-get-credits.response.200.result.eligible`; boolean, optional) — Whether the account is eligible to receive credits.
    - example: `true`
  - `has_record` (`account-billing-get-credits.response.200.result.has_record`; boolean, optional) — Whether a credit record exists for the account.
    - example: `true`
  - `original_amount_cents` (`account-billing-get-credits.response.200.result.original_amount_cents`; integer, optional) — The original credit amount in cents.
    - format: `int64` · example: `10000`
  - `percent_consumed` (`account-billing-get-credits.response.200.result.percent_consumed`; number, optional) — Percentage of the original credit amount consumed.
    - format: `double` · example: `50`
  - `projected_depletion_date` (`account-billing-get-credits.response.200.result.projected_depletion_date`; string, optional) — Projected date when the credits will be depleted.
    - format: `date-time` · example: `"2024-07-01T00:00:00Z"`
  - `valid_from` (`account-billing-get-credits.response.200.result.valid_from`; string, optional) — When the credits become valid.
    - format: `date-time` · example: `"2024-01-01T00:00:00Z"`
  - `valid_to` (`account-billing-get-credits.response.200.result.valid_to`; string, optional) — When the credits expire.
    - format: `date-time` · example: `"2025-01-01T00:00:00Z"`
- `success` (`account-billing-get-credits.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Get Account Credits response failure

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`account-billing-get-credits.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-billing-get-credits.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-billing-get-credits.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-billing-get-credits.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/accounts/billing/methods/get-credits/index.md
