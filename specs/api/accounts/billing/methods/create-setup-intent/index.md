---
title: "Create Setup Intent"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create Setup Intent

Path: API Reference › Accounts › Billing

`POST /accounts/{account_id}/client-secret`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/client-secret`

Creates a Stripe setup intent for adding a payment method to an account. Returns a client secret for frontend payment method collection.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`account-billing-create-setup-intent.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf accounts billing create-setup-intent
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/client-secret \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const clientSecret = await client.accounts.clientSecret.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(clientSecret.client_secret);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
client_secret = client.accounts.client_secret.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(client_secret.client_secret)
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
  clientSecret, err := client.Accounts.ClientSecret.New(context.TODO(), accounts.ClientSecretNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", clientSecret.ClientSecret)
}

```

## Responses

### 200

Create Setup Intent response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "client_secret": "string"
  },
  "success": true
}
```

- `errors` (`account-billing-create-setup-intent.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-billing-create-setup-intent.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-billing-create-setup-intent.response.200.errors.message`; string, required)
- `messages` (`account-billing-create-setup-intent.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-billing-create-setup-intent.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-billing-create-setup-intent.response.200.messages.message`; string, required)
- `result` (`account-billing-create-setup-intent.response.200.result`; object, required)
  - `client_secret` (`account-billing-create-setup-intent.response.200.result.client_secret`; string, optional) — The Stripe client secret for frontend payment confirmation.
- `success` (`account-billing-create-setup-intent.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Create Setup Intent response failure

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

- `errors` (`account-billing-create-setup-intent.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-billing-create-setup-intent.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-billing-create-setup-intent.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-billing-create-setup-intent.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/accounts/billing/methods/create-setup-intent/index.md
