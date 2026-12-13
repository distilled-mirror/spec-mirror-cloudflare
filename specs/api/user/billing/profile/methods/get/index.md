---
title: "Billing Profile Details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Billing Profile Details

> **Deprecated.**

Path: API Reference › User › Billing › Profile

`GET /user/billing/profile`

URL: `https://api.cloudflare.com/client/v4/user/billing/profile`

Accesses your billing profile object.

Accepted token permissions (at least one required): `Billing Write`, `Billing Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Code samples

### cf CLI

```cf
cf user billing profile get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/user/billing/profile \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const profile = await client.user.billing.profile.get();

console.log(profile.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
profile = client.user.billing.profile.get()
print(profile.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  profile, err := client.User.Billing.Profile.Get(context.TODO())
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", profile.ID)
}

```

## Responses

### 200

Billing Profile Details response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "account_type": "type",
    "address": "123 Main Street",
    "address2": "Apt 1",
    "balance": 0,
    "card_expiry_month": 12,
    "card_expiry_year": 2099,
    "card_number": 4242424242424242,
    "city": "Anytown",
    "company": "Company",
    "country": "Anycountry",
    "created_on": "2014-03-01T12:21:59.3456Z",
    "edited_on": "2014-03-01T12:21:59.3456Z",
    "enterprise_billing_email": "johndoe@gmail.com",
    "enterprise_primary_email": "johndoe@gmail.com",
    "first_name": "John",
    "id": "b69a9f3492637782896352daae219e7d",
    "is_partner": false,
    "last_name": "Doe",
    "next_bill_date": "2014-03-01T12:21:59.3456Z",
    "payment_address": "123 Main Street",
    "payment_address2": "Apt 1",
    "payment_city": "Anytown",
    "payment_country": "Anycountry",
    "payment_email": "johndoe@gmail.com",
    "payment_first_name": "John",
    "payment_last_name": "Doe",
    "payment_state": "state",
    "payment_zipcode": 12345,
    "primary_email": "johndoe@gmail.com",
    "state": "AnyState",
    "tax_id_type": "type",
    "telephone": 1234567899,
    "validation_code": 1111,
    "vat": "GB123456789",
    "zipcode": 12345
  },
  "success": true
}
```

- `errors` (`user-billing-profile-(-deprecated)-billing-profile-details.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`user-billing-profile-(-deprecated)-billing-profile-details.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`user-billing-profile-(-deprecated)-billing-profile-details.response.200.errors.message`; string, required)
- `messages` (`user-billing-profile-(-deprecated)-billing-profile-details.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`user-billing-profile-(-deprecated)-billing-profile-details.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`user-billing-profile-(-deprecated)-billing-profile-details.response.200.messages.message`; string, required)
- `result` (`user-billing-profile-(-deprecated)-billing-profile-details.response.200.result`; object, required)
  - `account_type` (`user-billing-profile-(-deprecated)-billing-profile-details.response.200.result.account_type`; string, optional)
    - example: `"type"`
  - `address` (`user-billing-profile-(-deprecated)-billing-profile-details.response.200.result.address`; string, optional)
    - example: `"123 Main Street"`
  - `address2` (`user-billing-profile-(-deprecated)-billing-profile-details.response.200.result.address2`; string, optional)
    - example: `"Apt 1"`
  - `balance` (`user-billing-profile-(-deprecated)-billing-profile-details.response.200.result.balance`; string, optional)
    - example: `0`
  - `card_expiry_month` (`user-billing-profile-(-deprecated)-billing-profile-details.response.200.result.card_expiry_month`; integer, optional)
    - example: `12`
  - `card_expiry_year` (`user-billing-profile-(-deprecated)-billing-profile-details.response.200.result.card_expiry_year`; integer, optional)
    - example: `2099`
  - `card_number` (`user-billing-profile-(-deprecated)-billing-profile-details.response.200.result.card_number`; string, optional)
    - example: `4242424242424242`
  - `city` (`user-billing-profile-(-deprecated)-billing-profile-details.response.200.result.city`; string, optional)
    - example: `"Anytown"`
  - `company` (`user-billing-profile-(-deprecated)-billing-profile-details.response.200.result.company`; string, optional)
    - example: `"Company"`
  - `country` (`user-billing-profile-(-deprecated)-billing-profile-details.response.200.result.country`; string, optional)
    - example: `"Anycountry"`
  - `created_on` (`user-billing-profile-(-deprecated)-billing-profile-details.response.200.result.created_on`; string, optional)
    - format: `date-time` · example: `"2014-03-01T12:21:59.3456Z"`
  - `edited_on` (`user-billing-profile-(-deprecated)-billing-profile-details.response.200.result.edited_on`; string, optional)
    - format: `date-time` · example: `"2014-03-01T12:21:59.3456Z"`
  - `enterprise_billing_email` (`user-billing-profile-(-deprecated)-billing-profile-details.response.200.result.enterprise_billing_email`; string, optional)
    - example: `"johndoe@gmail.com"`
  - `enterprise_primary_email` (`user-billing-profile-(-deprecated)-billing-profile-details.response.200.result.enterprise_primary_email`; string, optional)
    - example: `"johndoe@gmail.com"`
  - `first_name` (`user-billing-profile-(-deprecated)-billing-profile-details.response.200.result.first_name`; string, optional)
    - example: `"John"`
  - `id` (`user-billing-profile-(-deprecated)-billing-profile-details.response.200.result.id`; string, optional) — Billing item identifier tag.
    - maxLength: `32` · example: `"b69a9f3492637782896352daae219e7d"`
  - `is_partner` (`user-billing-profile-(-deprecated)-billing-profile-details.response.200.result.is_partner`; boolean, optional)
    - example: `false`
  - `last_name` (`user-billing-profile-(-deprecated)-billing-profile-details.response.200.result.last_name`; string, optional)
    - example: `"Doe"`
  - `next_bill_date` (`user-billing-profile-(-deprecated)-billing-profile-details.response.200.result.next_bill_date`; string, optional)
    - format: `date-time` · example: `"2014-03-01T12:21:59.3456Z"`
  - `payment_address` (`user-billing-profile-(-deprecated)-billing-profile-details.response.200.result.payment_address`; string, optional)
    - example: `"123 Main Street"`
  - `payment_address2` (`user-billing-profile-(-deprecated)-billing-profile-details.response.200.result.payment_address2`; string, optional)
    - example: `"Apt 1"`
  - `payment_city` (`user-billing-profile-(-deprecated)-billing-profile-details.response.200.result.payment_city`; string, optional)
    - example: `"Anytown"`
  - `payment_country` (`user-billing-profile-(-deprecated)-billing-profile-details.response.200.result.payment_country`; string, optional)
    - example: `"Anycountry"`
  - `payment_email` (`user-billing-profile-(-deprecated)-billing-profile-details.response.200.result.payment_email`; string, optional)
    - example: `"johndoe@gmail.com"`
  - `payment_first_name` (`user-billing-profile-(-deprecated)-billing-profile-details.response.200.result.payment_first_name`; string, optional)
    - example: `"John"`
  - `payment_last_name` (`user-billing-profile-(-deprecated)-billing-profile-details.response.200.result.payment_last_name`; string, optional)
    - example: `"Doe"`
  - `payment_state` (`user-billing-profile-(-deprecated)-billing-profile-details.response.200.result.payment_state`; string, optional)
    - example: `"state"`
  - `payment_zipcode` (`user-billing-profile-(-deprecated)-billing-profile-details.response.200.result.payment_zipcode`; string, optional)
    - example: `12345`
  - `primary_email` (`user-billing-profile-(-deprecated)-billing-profile-details.response.200.result.primary_email`; string, optional)
    - example: `"johndoe@gmail.com"`
  - `state` (`user-billing-profile-(-deprecated)-billing-profile-details.response.200.result.state`; string, optional)
    - example: `"AnyState"`
  - `tax_id_type` (`user-billing-profile-(-deprecated)-billing-profile-details.response.200.result.tax_id_type`; string, optional)
    - example: `"type"`
  - `telephone` (`user-billing-profile-(-deprecated)-billing-profile-details.response.200.result.telephone`; string, optional)
    - example: `1234567899`
  - `validation_code` (`user-billing-profile-(-deprecated)-billing-profile-details.response.200.result.validation_code`; string, optional)
    - example: `1111`
  - `vat` (`user-billing-profile-(-deprecated)-billing-profile-details.response.200.result.vat`; string, optional)
    - example: `"GB123456789"`
  - `zipcode` (`user-billing-profile-(-deprecated)-billing-profile-details.response.200.result.zipcode`; string, optional)
    - example: `12345`
- `success` (`user-billing-profile-(-deprecated)-billing-profile-details.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Billing Profile Details response failure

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

- `errors` (`user-billing-profile-(-deprecated)-billing-profile-details.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`user-billing-profile-(-deprecated)-billing-profile-details.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`user-billing-profile-(-deprecated)-billing-profile-details.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`user-billing-profile-(-deprecated)-billing-profile-details.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/user/billing/profile/methods/get/index.md
