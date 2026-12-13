---
title: "List Payment Methods"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Payment Methods

Path: API Reference › Accounts › Billing › Payment Methods

`GET /accounts/{account_id}/payment-methods`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/payment-methods`

Lists all payment methods for an account.

Accepted token permissions (at least one required): `Billing Write`, `Billing Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`account-billing-list-payment-methods.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `page` (`account-billing-list-payment-methods.query.page`; integer, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `per_page` (`account-billing-list-payment-methods.query.per_page`; integer, optional) — Number of items per page.
  - minimum: `1` · default: `20`

## Code samples

### cf CLI

```cf
cf accounts billing payment-methods list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/payment-methods \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const paymentMethodListResponse of client.accounts.paymentMethods.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(paymentMethodListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.accounts.payment_methods.list(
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
  "github.com/cloudflare/cloudflare-go/accounts"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Accounts.PaymentMethods.List(context.TODO(), accounts.PaymentMethodListParams{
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

List Payment Methods response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "address": "string",
      "address2": "string",
      "bank_account_type": "string",
      "bank_code": "string",
      "bank_country": "string",
      "bank_name": "string",
      "bank_routing_number": "string",
      "cashapp_cash_tag": "string",
      "city": "string",
      "country": "string",
      "default": true,
      "expiration_date": "string",
      "first_name": "string",
      "id": "string",
      "last_four": "4242",
      "last_name": "string",
      "nick_name": "string",
      "payment_account_email": "string",
      "payment_email": "string",
      "state": "string",
      "type": "CREDIT_CARD",
      "zipcode": "string"
    }
  ],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000
  }
}
```

- `errors` (`account-billing-list-payment-methods.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-billing-list-payment-methods.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-billing-list-payment-methods.response.200.errors.message`; string, required)
- `messages` (`account-billing-list-payment-methods.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-billing-list-payment-methods.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-billing-list-payment-methods.response.200.messages.message`; string, required)
- `result` (`account-billing-list-payment-methods.response.200.result`; array of object, required)
  - `address` (`account-billing-list-payment-methods.response.200.result.address`; string, optional) — Billing address line 1.
  - `address2` (`account-billing-list-payment-methods.response.200.result.address2`; string, optional) — Billing address line 2.
  - `bank_account_type` (`account-billing-list-payment-methods.response.200.result.bank_account_type`; string, optional) — Bank account type.
  - `bank_code` (`account-billing-list-payment-methods.response.200.result.bank_code`; string, optional) — Bank code.
  - `bank_country` (`account-billing-list-payment-methods.response.200.result.bank_country`; string, optional) — Bank country.
  - `bank_name` (`account-billing-list-payment-methods.response.200.result.bank_name`; string, optional) — Bank name for bank-based payment methods.
  - `bank_routing_number` (`account-billing-list-payment-methods.response.200.result.bank_routing_number`; string, optional) — Bank routing number.
  - `cashapp_cash_tag` (`account-billing-list-payment-methods.response.200.result.cashapp_cash_tag`; string, optional) — Cash App cash tag.
  - `city` (`account-billing-list-payment-methods.response.200.result.city`; string, optional) — Billing city.
  - `country` (`account-billing-list-payment-methods.response.200.result.country`; string, optional) — Billing country.
  - `default` (`account-billing-list-payment-methods.response.200.result.default`; boolean, optional) — Whether this is the default payment method.
  - `expiration_date` (`account-billing-list-payment-methods.response.200.result.expiration_date`; string, optional) — Card expiration date.
  - `first_name` (`account-billing-list-payment-methods.response.200.result.first_name`; string, optional) — Billing first name.
  - `id` (`account-billing-list-payment-methods.response.200.result.id`; string, optional) — Payment method identifier.
  - `last_four` (`account-billing-list-payment-methods.response.200.result.last_four`; string, optional) — Last four digits of the card number.
    - example: `"4242"`
  - `last_name` (`account-billing-list-payment-methods.response.200.result.last_name`; string, optional) — Billing last name.
  - `nick_name` (`account-billing-list-payment-methods.response.200.result.nick_name`; string, optional) — A nickname for the payment method.
  - `payment_account_email` (`account-billing-list-payment-methods.response.200.result.payment_account_email`; string, optional) — Email associated with the payment account.
  - `payment_email` (`account-billing-list-payment-methods.response.200.result.payment_email`; string, optional) — Payment email address.
  - `state` (`account-billing-list-payment-methods.response.200.result.state`; string, optional) — Billing state.
  - `type` (`account-billing-list-payment-methods.response.200.result.type`; string, optional) — The payment method type.
    - one of `"CREDIT_CARD"`, `"PAYPAL"`, `"CASHAPP"`, `"SEPA_DEBIT"`, `"LINK"`, `"ACH_DIRECT_DEBIT"` · example: `"CREDIT_CARD"`
  - `zipcode` (`account-billing-list-payment-methods.response.200.result.zipcode`; string, optional) — Billing zip code.
- `success` (`account-billing-list-payment-methods.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result_info` (`account-billing-list-payment-methods.response.200.result_info`; object, optional)
  - `count` (`account-billing-list-payment-methods.response.200.result_info.count`; number, optional) — Total number of results for the requested service
    - example: `1`
  - `page` (`account-billing-list-payment-methods.response.200.result_info.page`; number, optional) — Current page within paginated list of results
    - example: `1`
  - `per_page` (`account-billing-list-payment-methods.response.200.result_info.per_page`; number, optional) — Number of results per page of results
    - example: `20`
  - `total_count` (`account-billing-list-payment-methods.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters
    - example: `2000`

### 4XX

List Payment Methods response failure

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

- `errors` (`account-billing-list-payment-methods.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-billing-list-payment-methods.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-billing-list-payment-methods.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-billing-list-payment-methods.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/accounts/billing/payment-methods/methods/list/index.md
