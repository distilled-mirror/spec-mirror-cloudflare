---
title: "Set Default Payment Method"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Set Default Payment Method

Path: API Reference › Accounts › Billing › Payment Methods

`POST /accounts/{account_id}/payment-methods/{payment_method_id}/set-as-default`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/payment-methods/{payment_method_id}/set-as-default`

Sets a payment method as the default for an account.

Accepted token permissions (at least one required): `Billing Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`account-billing-set-default-payment-method.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `payment_method_id` (`account-billing-set-default-payment-method.path.payment_method_id`; string, required) — Payment method identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf accounts billing payment-methods set-default <payment-method-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/payment-methods/$PAYMENT_METHOD_ID/set-as-default \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.accounts.paymentMethods.setAsDefault(
  '023e105f4ecef8ad9ca31a8372d0c353',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(response);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.accounts.payment_methods.set_as_default(
    payment_method_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response)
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
  response, err := client.Accounts.PaymentMethods.SetAsDefault(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    accounts.PaymentMethodSetAsDefaultParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response)
}

```

## Responses

### 200

Set Default Payment Method response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {},
  "success": true
}
```

- `errors` (`account-billing-set-default-payment-method.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-billing-set-default-payment-method.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-billing-set-default-payment-method.response.200.errors.message`; string, required)
- `messages` (`account-billing-set-default-payment-method.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-billing-set-default-payment-method.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-billing-set-default-payment-method.response.200.messages.message`; string, required)
- `result` (`account-billing-set-default-payment-method.response.200.result`; any of, required)
  - any of the following: `object`, `string`
- `success` (`account-billing-set-default-payment-method.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 204

Set Default Payment Method response (no content)

### 4XX

Set Default Payment Method response failure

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

- `errors` (`account-billing-set-default-payment-method.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-billing-set-default-payment-method.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-billing-set-default-payment-method.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-billing-set-default-payment-method.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/accounts/billing/payment-methods/methods/set-default/index.md
