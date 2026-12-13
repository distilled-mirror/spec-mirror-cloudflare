---
title: "Get Cancel Reason"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Cancel Reason

Path: API Reference › Accounts › Subscriptions

`GET /accounts/{account_id}/subscriptions/{subscription_identifier}/cancel-reason`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/subscriptions/{subscription_identifier}/cancel-reason`

Gets the cancellation reason for an account subscription.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `subscription_identifier` (`account-subscriptions-get-cancel-reason.path.subscription_identifier`; string, required) — Subscription identifier tag.
  - maxLength: `32` · example: `"506e3185e9c882d175a2d0cb0093d9f2"`
- `account_id` (`account-subscriptions-get-cancel-reason.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf accounts subscriptions get-cancel-reason <subscription-identifier>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/subscriptions/$SUBSCRIPTION_IDENTIFIER/cancel-reason \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const cancelReason = await client.accounts.subscriptions.cancelReason.get(
  '506e3185e9c882d175a2d0cb0093d9f2',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(cancelReason.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
cancel_reason = client.accounts.subscriptions.cancel_reason.get(
    subscription_identifier="506e3185e9c882d175a2d0cb0093d9f2",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(cancel_reason.id)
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
  cancelReason, err := client.Accounts.Subscriptions.CancelReason.Get(
    context.TODO(),
    "506e3185e9c882d175a2d0cb0093d9f2",
    accounts.SubscriptionCancelReasonGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", cancelReason.ID)
}

```

## Responses

### 200

Get Cancel Reason response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "id": "string",
    "other": "string",
    "reason_code": [
      "string"
    ],
    "submitted": "2019-08-24T14:15:22Z",
    "subscription_id": "string"
  },
  "success": true
}
```

- `errors` (`account-subscriptions-get-cancel-reason.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-subscriptions-get-cancel-reason.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-subscriptions-get-cancel-reason.response.200.errors.message`; string, required)
- `messages` (`account-subscriptions-get-cancel-reason.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-subscriptions-get-cancel-reason.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-subscriptions-get-cancel-reason.response.200.messages.message`; string, required)
- `result` (`account-subscriptions-get-cancel-reason.response.200.result`; object, required)
  - `id` (`account-subscriptions-get-cancel-reason.response.200.result.id`; string, optional) — The cancel reason identifier.
  - `other` (`account-subscriptions-get-cancel-reason.response.200.result.other`; string, optional) — Additional cancellation details.
  - `reason_code` (`account-subscriptions-get-cancel-reason.response.200.result.reason_code`; array of string, optional) — The cancellation reason codes.
  - `submitted` (`account-subscriptions-get-cancel-reason.response.200.result.submitted`; string, optional) — When the cancel reason was submitted.
    - format: `date-time`
  - `subscription_id` (`account-subscriptions-get-cancel-reason.response.200.result.subscription_id`; string, optional) — The subscription identifier.
- `success` (`account-subscriptions-get-cancel-reason.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Get Cancel Reason response failure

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

- `errors` (`account-subscriptions-get-cancel-reason.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-subscriptions-get-cancel-reason.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-subscriptions-get-cancel-reason.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-subscriptions-get-cancel-reason.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/accounts/subscriptions/methods/get-cancel-reason/index.md
