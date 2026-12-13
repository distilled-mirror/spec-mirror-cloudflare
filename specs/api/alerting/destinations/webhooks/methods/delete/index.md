---
title: "Delete a webhook"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a webhook

Path: API Reference › Alerting › Destinations › Webhooks

`DELETE /accounts/{account_id}/alerting/v3/destinations/webhooks/{webhook_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/alerting/v3/destinations/webhooks/{webhook_id}`

Delete a configured webhook destination.

Accepted token permissions (at least one required): `Observability Write`, `Notifications Write`, `Account Settings Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `webhook_id` (`notification-webhooks-delete-a-webhook.path.webhook_id`; string, required) — The unique identifier of a webhook
  - maxLength: `32` · example: `"b115d5ec15c641ee8b7692c449b5227b"`
- `account_id` (`notification-webhooks-delete-a-webhook.path.account_id`; string, required) — The account id
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf alerting destinations webhooks delete <webhook-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/alerting/v3/destinations/webhooks/$WEBHOOK_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const webhook = await client.alerting.destinations.webhooks.delete(
  'b115d5ec15c641ee8b7692c449b5227b',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(webhook.errors);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
webhook = client.alerting.destinations.webhooks.delete(
    webhook_id="b115d5ec15c641ee8b7692c449b5227b",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(webhook.errors)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/alerting"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  webhook, err := client.Alerting.Destinations.Webhooks.Delete(
    context.TODO(),
    "b115d5ec15c641ee8b7692c449b5227b",
    alerting.DestinationWebhookDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", webhook.Errors)
}

```

### Terraform

```terraform
resource "cloudflare_notification_policy_webhooks" "example_notification_policy_webhooks" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  name = "Slack Webhook"
  url = "https://hooks.slack.com/services/Ds3fdBFbV/456464Gdd"
  secret = "secret"
}

# Import an existing cloudflare_notification_policy_webhooks:
# terraform import cloudflare_notification_policy_webhooks.example '<account_id>/<webhook_id>'
```

## Responses

### 200

Delete a webhook response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true
}
```

- `errors` (`notification-webhooks-delete-a-webhook.response.200.errors`; array of object, required)
  - example: `[]`
  - `message` (`notification-webhooks-delete-a-webhook.response.200.errors.message`; string, required)
  - `code` (`notification-webhooks-delete-a-webhook.response.200.errors.code`; integer, optional)
    - minimum: `1000`
- `messages` (`notification-webhooks-delete-a-webhook.response.200.messages`; array of object, required)
  - example: `[]`
  - `message` (`notification-webhooks-delete-a-webhook.response.200.messages.message`; string, required)
  - `code` (`notification-webhooks-delete-a-webhook.response.200.messages.code`; integer, optional)
    - minimum: `1000`
- `success` (`notification-webhooks-delete-a-webhook.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Delete a webhook response failure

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
  "success": false
}
```

- `errors` (`notification-webhooks-delete-a-webhook.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`notification-webhooks-delete-a-webhook.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`notification-webhooks-delete-a-webhook.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/alerting/destinations/webhooks/methods/delete/index.md
