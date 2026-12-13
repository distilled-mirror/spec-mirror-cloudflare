---
title: "Create Payment Intent for Billing Profile"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create Payment Intent for Billing Profile

Path: API Reference › Billing › Profiles

`POST /accounts/{account_id}/billing/profile/payment-method`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/billing/profile/payment-method`

Creates a Stripe payment intent for adding or updating a payment method on the account's billing profile. Returns a client secret for frontend payment method collection.

Accepted token permissions (at least one required): `Billing Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`account-billing-create-payment-intent.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf billing profiles create-payment-intent
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/billing/profile/payment-method \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const paymentMethod = await client.billing.profiles.paymentMethod.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(paymentMethod.client_secret);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
payment_method = client.billing.profiles.payment_method.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(payment_method.client_secret)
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
  paymentMethod, err := client.Billing.Profiles.PaymentMethod.New(context.TODO(), billing.ProfilePaymentMethodNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", paymentMethod.ClientSecret)
}

```

## Responses

### 200

Create Payment Intent response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "client_secret": "string",
    "intent_type": "string"
  },
  "success": true
}
```

- `errors` (`account-billing-create-payment-intent.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-billing-create-payment-intent.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-billing-create-payment-intent.response.200.errors.message`; string, required)
- `messages` (`account-billing-create-payment-intent.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-billing-create-payment-intent.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-billing-create-payment-intent.response.200.messages.message`; string, required)
- `result` (`account-billing-create-payment-intent.response.200.result`; object, required)
  - `client_secret` (`account-billing-create-payment-intent.response.200.result.client_secret`; string, optional) — The Stripe client secret for frontend payment method collection.
  - `intent_type` (`account-billing-create-payment-intent.response.200.result.intent_type`; string, optional) — The type of Stripe intent created.
- `success` (`account-billing-create-payment-intent.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Create Payment Intent response failure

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

- `errors` (`account-billing-create-payment-intent.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-billing-create-payment-intent.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-billing-create-payment-intent.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-billing-create-payment-intent.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/billing/profiles/methods/create-payment-intent/index.md
