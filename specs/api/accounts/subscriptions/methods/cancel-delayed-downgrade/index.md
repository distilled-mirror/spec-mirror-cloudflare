---
title: "Cancel Delayed Downgrade"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Cancel Delayed Downgrade

Path: API Reference › Accounts › Subscriptions

`POST /accounts/{account_id}/subscriptions/cancel-downgrade`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/subscriptions/cancel-downgrade`

Cancels pending delayed downgrades for the specified subscriptions.

Accepted token permissions (at least one required): `Billing Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`account-subscriptions-cancel-delayed-downgrade.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `subscription_ids` (`account-subscriptions-cancel-delayed-downgrade.subscription_ids`; array of string, optional) — List of subscription identifiers to cancel downgrades for.

## Example request

```json
{
  "subscription_ids": [
    "string"
  ]
}
```

## Code samples

### cf CLI

```cf
cf accounts subscriptions cancel-delayed-downgrade
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/subscriptions/cancel-downgrade \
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

const response = await client.accounts.subscriptions.cancelDowngrade({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(response);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.accounts.subscriptions.cancel_downgrade(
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
  response, err := client.Accounts.Subscriptions.CancelDowngrade(context.TODO(), accounts.SubscriptionCancelDowngradeParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response)
}

```

## Responses

### 200

Cancel Delayed Downgrade response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {},
  "success": true
}
```

- `errors` (`account-subscriptions-cancel-delayed-downgrade.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-subscriptions-cancel-delayed-downgrade.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-subscriptions-cancel-delayed-downgrade.response.200.errors.message`; string, required)
- `messages` (`account-subscriptions-cancel-delayed-downgrade.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-subscriptions-cancel-delayed-downgrade.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-subscriptions-cancel-delayed-downgrade.response.200.messages.message`; string, required)
- `result` (`account-subscriptions-cancel-delayed-downgrade.response.200.result`; any of, required)
  - any of the following: `object`, `string`
- `success` (`account-subscriptions-cancel-delayed-downgrade.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 204

Cancel Delayed Downgrade response (no content)

### 4XX

Cancel Delayed Downgrade response failure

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

- `errors` (`account-subscriptions-cancel-delayed-downgrade.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-subscriptions-cancel-delayed-downgrade.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-subscriptions-cancel-delayed-downgrade.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-subscriptions-cancel-delayed-downgrade.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/accounts/subscriptions/methods/cancel-delayed-downgrade/index.md
