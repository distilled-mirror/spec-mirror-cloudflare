---
title: "Delete Payment Method"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Payment Method

Path: API Reference › Accounts › Billing › Payment Methods

`DELETE /accounts/{account_id}/payment-methods/{payment_method_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/payment-methods/{payment_method_id}`

Deletes a payment method from an account.

Accepted token permissions (at least one required): `Billing Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`account-billing-delete-payment-method.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `payment_method_id` (`account-billing-delete-payment-method.path.payment_method_id`; string, required) — Payment method identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf accounts billing payment-methods delete <payment-method-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/payment-methods/$PAYMENT_METHOD_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const paymentMethod = await client.accounts.paymentMethods.delete(
  '023e105f4ecef8ad9ca31a8372d0c353',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(paymentMethod);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
payment_method = client.accounts.payment_methods.delete(
    payment_method_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(payment_method)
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
  paymentMethod, err := client.Accounts.PaymentMethods.Delete(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    accounts.PaymentMethodDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", paymentMethod)
}

```

## Responses

### 200

Delete Payment Method response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {},
  "success": true
}
```

- `errors` (`account-billing-delete-payment-method.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-billing-delete-payment-method.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-billing-delete-payment-method.response.200.errors.message`; string, required)
- `messages` (`account-billing-delete-payment-method.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-billing-delete-payment-method.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-billing-delete-payment-method.response.200.messages.message`; string, required)
- `result` (`account-billing-delete-payment-method.response.200.result`; any of, required)
  - any of the following: `object`, `string`
- `success` (`account-billing-delete-payment-method.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 204

Delete Payment Method response (no content)

### 4XX

Delete Payment Method response failure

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

- `errors` (`account-billing-delete-payment-method.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-billing-delete-payment-method.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-billing-delete-payment-method.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-billing-delete-payment-method.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/accounts/billing/payment-methods/methods/delete/index.md
