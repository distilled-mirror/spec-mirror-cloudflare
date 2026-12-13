---
title: "Delete User Subscription"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete User Subscription

Path: API Reference › User › Subscriptions

`DELETE /user/subscriptions/{identifier}`

URL: `https://api.cloudflare.com/client/v4/user/subscriptions/{identifier}`

Deletes a user's subscription.

Accepted token permissions (at least one required): `Billing Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `identifier` (`user-subscription-delete-user-subscription.path.identifier`; string, required) — Subscription identifier tag.
  - maxLength: `32` · example: `"506e3185e9c882d175a2d0cb0093d9f2"`

## Code samples

### cf CLI

```cf
cf user subscriptions delete <identifier>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/user/subscriptions/$IDENTIFIER \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const subscription = await client.user.subscriptions.delete('506e3185e9c882d175a2d0cb0093d9f2');

console.log(subscription.subscription_id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
subscription = client.user.subscriptions.delete(
    "506e3185e9c882d175a2d0cb0093d9f2",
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
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  subscription, err := client.User.Subscriptions.Delete(context.TODO(), "506e3185e9c882d175a2d0cb0093d9f2")
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", subscription.SubscriptionID)
}

```

## Responses

### 200

Delete User Subscription response

#### Example

```json
{
  "subscription_id": "506e3185e9c882d175a2d0cb0093d9f2"
}
```

- `subscription_id` (`user-subscription-delete-user-subscription.response.200.subscription_id`; string, optional) — Subscription identifier tag.
  - maxLength: `32` · example: `"506e3185e9c882d175a2d0cb0093d9f2"`

### 4XX

Delete User Subscription response failure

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

- `errors` (`user-subscription-delete-user-subscription.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`user-subscription-delete-user-subscription.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`user-subscription-delete-user-subscription.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`user-subscription-delete-user-subscription.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/user/subscriptions/methods/delete/index.md
