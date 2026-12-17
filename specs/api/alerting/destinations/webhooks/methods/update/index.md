---
title: "Update a webhook"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a webhook

Path: API Reference › Alerting › Destinations › Webhooks

`PUT /accounts/{account_id}/alerting/v3/destinations/webhooks/{webhook_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/alerting/v3/destinations/webhooks/{webhook_id}`

Update a webhook destination. Only `name` and `headers` can be updated. `url` and `secret` are immutable; to change them, delete the webhook and create a new one.

Accepted token permissions (at least one required): `Observability Write`, `Notifications Write`, `Account Settings Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `webhook_id` (`notification-webhooks-update-a-webhook.path.webhook_id`; string, required) — The unique identifier of a webhook
  - maxLength: `32` · example: `"b115d5ec15c641ee8b7692c449b5227b"`
- `account_id` (`notification-webhooks-update-a-webhook.path.account_id`; string, required) — The account id
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `name` (`notification-webhooks-update-a-webhook.name`; string, required) — The name of the webhook destination. This will be included in the request body when you receive a webhook notification.
  - example: `"Slack Webhook"`
- `headers` (`notification-webhooks-update-a-webhook.headers`; array of object, optional) — Custom HTTP headers for a `generic` webhook. Omit to keep the current headers. A list replaces them. An empty list removes them all. A secret header sent without `value` keeps its stored value.

## Example request

```json
{
  "headers": [
    {
      "name": "X-MCP-Subscription-Id",
      "secret": false,
      "value": "0b9c2a4e-5d1f-4c3b-9f2e-1a7d6e8c4b10"
    }
  ],
  "name": "Slack Webhook"
}
```

## Code samples

### cf CLI

```cf
cf alerting destinations webhooks update <webhook-id> \
    --name <name>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/alerting/v3/destinations/webhooks/$WEBHOOK_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"Slack Webhook"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const webhook = await client.alerting.destinations.webhooks.update(
  'b115d5ec15c641ee8b7692c449b5227b',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353', name: 'Slack Webhook' },
);

console.log(webhook.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
webhook = client.alerting.destinations.webhooks.update(
    webhook_id="b115d5ec15c641ee8b7692c449b5227b",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    name="Slack Webhook",
)
print(webhook.id)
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
  webhook, err := client.Alerting.Destinations.Webhooks.Update(
    context.TODO(),
    "b115d5ec15c641ee8b7692c449b5227b",
    alerting.DestinationWebhookUpdateParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Name: cloudflare.F("Slack Webhook"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", webhook.ID)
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

Update a webhook response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "f174e90afafe4643bbbc4a0ed4fc8415"
  }
}
```

- `errors` (`notification-webhooks-update-a-webhook.response.200.errors`; array of object, required)
  - example: `[]`
  - `message` (`notification-webhooks-update-a-webhook.response.200.errors.message`; string, required)
  - `code` (`notification-webhooks-update-a-webhook.response.200.errors.code`; integer, optional)
    - minimum: `1000`
- `messages` (`notification-webhooks-update-a-webhook.response.200.messages`; array of object, required)
  - example: `[]`
  - `message` (`notification-webhooks-update-a-webhook.response.200.messages.message`; string, required)
  - `code` (`notification-webhooks-update-a-webhook.response.200.messages.code`; integer, optional)
    - minimum: `1000`
- `success` (`notification-webhooks-update-a-webhook.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result` (`notification-webhooks-update-a-webhook.response.200.result`; object, optional)
  - `id` (`notification-webhooks-update-a-webhook.response.200.result.id`; string, optional) — UUID
    - maxLength: `32` · example: `"f174e90afafe4643bbbc4a0ed4fc8415"`

### 4XX

Update a webhook response failure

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

- `errors` (`notification-webhooks-update-a-webhook.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`notification-webhooks-update-a-webhook.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`notification-webhooks-update-a-webhook.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/alerting/destinations/webhooks/methods/update/index.md
