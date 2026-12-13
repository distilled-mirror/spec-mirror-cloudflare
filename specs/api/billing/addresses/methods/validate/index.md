---
title: "Validate Billing Address"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Validate Billing Address

Path: API Reference › Billing › Addresses

`POST /billing/address-validation`

URL: `https://api.cloudflare.com/client/v4/billing/address-validation`

Validates a billing address and returns validated address suggestions. Authentication is not enforced to support pre-signup address validation flows, so credentials are accepted but not required.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key` **and** `api_token`, http bearer, header `Authorization`
- 

## Request body

_Required._

- `address` (`billing-validate-address.address`; string, optional) — Address line 1.
- `address2` (`billing-validate-address.address2`; string, optional) — Address line 2.
- `city` (`billing-validate-address.city`; string, optional) — City.
- `country` (`billing-validate-address.country`; string, optional) — Country code.
- `state` (`billing-validate-address.state`; string, optional) — State or province.
- `zipcode` (`billing-validate-address.zipcode`; string, optional) — Postal or zip code.

## Example request

```json
{
  "address": "string",
  "address2": "string",
  "city": "string",
  "country": "string",
  "state": "string",
  "zipcode": "string"
}
```

## Code samples

### cf CLI

```cf
cf billing addresses validate
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/billing/address-validation \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.billing.addressValidation();

console.log(response.validated_addresses);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.billing.address_validation()
print(response.validated_addresses)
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
  response, err := client.Billing.AddressValidation(context.TODO(), billing.BillingAddressValidationParams{

  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ValidatedAddresses)
}

```

## Responses

### 200

Validate Billing Address response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "validated_addresses": [
      {
        "address": "string",
        "address2": "string",
        "city": "string",
        "country": "string",
        "state": "string",
        "validation_code": "string",
        "zipcode": "string"
      }
    ]
  },
  "success": true
}
```

- `errors` (`billing-validate-address.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`billing-validate-address.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`billing-validate-address.response.200.errors.message`; string, required)
- `messages` (`billing-validate-address.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`billing-validate-address.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`billing-validate-address.response.200.messages.message`; string, required)
- `result` (`billing-validate-address.response.200.result`; object, required)
  - `validated_addresses` (`billing-validate-address.response.200.result.validated_addresses`; array of object, optional) — List of validated address suggestions.
    - `address` (`billing-validate-address.response.200.result.validated_addresses.address`; string, optional) — Validated address line 1.
    - `address2` (`billing-validate-address.response.200.result.validated_addresses.address2`; string, optional) — Validated address line 2.
    - `city` (`billing-validate-address.response.200.result.validated_addresses.city`; string, optional) — Validated city.
    - `country` (`billing-validate-address.response.200.result.validated_addresses.country`; string, optional) — Validated country code.
    - `state` (`billing-validate-address.response.200.result.validated_addresses.state`; string, optional) — Validated state or province.
    - `validation_code` (`billing-validate-address.response.200.result.validated_addresses.validation_code`; string, optional) — The validation result code.
    - `zipcode` (`billing-validate-address.response.200.result.validated_addresses.zipcode`; string, optional) — Validated postal or zip code.
- `success` (`billing-validate-address.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Validate Billing Address response failure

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

- `errors` (`billing-validate-address.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`billing-validate-address.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`billing-validate-address.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`billing-validate-address.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/billing/addresses/methods/validate/index.md
