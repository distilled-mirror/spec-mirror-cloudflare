---
title: "Delete Subscription"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Subscription

Path: API Reference › Accounts › Subscriptions

`DELETE /accounts/{account_id}/subscriptions/{subscription_identifier}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/subscriptions/{subscription_identifier}`

Deletes an account's subscription.

Accepted token permissions (at least one required): `Billing Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `subscription_identifier` (`account-subscriptions-delete-subscription.path.subscription_identifier`; string, required) — Subscription identifier tag.
  - maxLength: `32` · example: `"506e3185e9c882d175a2d0cb0093d9f2"`
- `account_id` (`account-subscriptions-delete-subscription.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf accounts subscriptions delete <subscription-identifier>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/subscriptions/$SUBSCRIPTION_IDENTIFIER \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const subscription = await client.accounts.subscriptions.delete(
  '506e3185e9c882d175a2d0cb0093d9f2',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(subscription.subscription_id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
subscription = client.accounts.subscriptions.delete(
    subscription_identifier="506e3185e9c882d175a2d0cb0093d9f2",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(subscription.subscription_id)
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
  subscription, err := client.Accounts.Subscriptions.Delete(
    context.TODO(),
    "506e3185e9c882d175a2d0cb0093d9f2",
    accounts.SubscriptionDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", subscription.SubscriptionID)
}

```

### Terraform

```terraform
resource "cloudflare_account_subscription" "example_account_subscription" {
  account_id = "account_id"
  frequency = "monthly"
  rate_plan = {
    id = "free"
    currency = "USD"
    externally_managed = false
    is_contract = false
    public_name = "Business Plan"
    scope = "zone"
    sets = ["string"]
  }
}

# Import an existing cloudflare_account_subscription:
# terraform import cloudflare_account_subscription.example '<account_id>/<subscription_id>'
```

## Responses

### 200

Delete Subscription response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "subscription_id": "506e3185e9c882d175a2d0cb0093d9f2"
  },
  "success": true
}
```

- `errors` (`account-subscriptions-delete-subscription.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-subscriptions-delete-subscription.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-subscriptions-delete-subscription.response.200.errors.message`; string, required)
- `messages` (`account-subscriptions-delete-subscription.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-subscriptions-delete-subscription.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-subscriptions-delete-subscription.response.200.messages.message`; string, required)
- `result` (`account-subscriptions-delete-subscription.response.200.result`; object, required)
  - `subscription_id` (`account-subscriptions-delete-subscription.response.200.result.subscription_id`; string, optional) — Subscription identifier tag.
    - maxLength: `32` · example: `"506e3185e9c882d175a2d0cb0093d9f2"`
- `success` (`account-subscriptions-delete-subscription.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Delete Subscription response failure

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

- `errors` (`account-subscriptions-delete-subscription.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-subscriptions-delete-subscription.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-subscriptions-delete-subscription.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-subscriptions-delete-subscription.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/accounts/subscriptions/methods/delete/index.md
