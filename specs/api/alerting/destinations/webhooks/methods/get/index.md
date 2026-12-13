---
title: "Get a webhook"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a webhook

Path: API Reference › Alerting › Destinations › Webhooks

`GET /accounts/{account_id}/alerting/v3/destinations/webhooks/{webhook_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/alerting/v3/destinations/webhooks/{webhook_id}`

Get details for a single webhooks destination.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Zero Trust: PII Read`, `Notifications Write`, `Notifications Read`, `Account Settings Write`, `Account Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`notification-webhooks-get-a-webhook.path.account_id`; string, required) — The account id
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `webhook_id` (`notification-webhooks-get-a-webhook.path.webhook_id`; string, required) — The unique identifier of a webhook
  - maxLength: `32` · example: `"b115d5ec15c641ee8b7692c449b5227b"`

## Code samples

### cf CLI

```cf
cf alerting destinations webhooks get <webhook-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/alerting/v3/destinations/webhooks/$WEBHOOK_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const webhooks = await client.alerting.destinations.webhooks.get(
  'b115d5ec15c641ee8b7692c449b5227b',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(webhooks.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
webhooks = client.alerting.destinations.webhooks.get(
    webhook_id="b115d5ec15c641ee8b7692c449b5227b",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(webhooks.id)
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
  webhooks, err := client.Alerting.Destinations.Webhooks.Get(
    context.TODO(),
    "b115d5ec15c641ee8b7692c449b5227b",
    alerting.DestinationWebhookGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", webhooks.ID)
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

data "cloudflare_notification_policy_webhooks" "example_notification_policy_webhooks" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  webhook_id = "b115d5ec15c641ee8b7692c449b5227b"
}
```

## Responses

### 200

Get a webhook response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created_at": "2020-10-26T18:25:04.532316Z",
    "id": "b115d5ec15c641ee8b7692c449b5227b",
    "last_failure": "2020-10-26T18:25:04.532316Z",
    "last_success": "2020-10-26T18:25:04.532316Z",
    "name": "Slack Webhook",
    "type": "slack",
    "url": "https://hooks.slack.com/services/Ds3fdBFbV/456464Gdd"
  }
}
```

- `errors` (`notification-webhooks-get-a-webhook.response.200.errors`; array of object, required)
  - example: `[]`
  - `message` (`notification-webhooks-get-a-webhook.response.200.errors.message`; string, required)
  - `code` (`notification-webhooks-get-a-webhook.response.200.errors.code`; integer, optional)
    - minimum: `1000`
- `messages` (`notification-webhooks-get-a-webhook.response.200.messages`; array of object, required)
  - example: `[]`
  - `message` (`notification-webhooks-get-a-webhook.response.200.messages.message`; string, required)
  - `code` (`notification-webhooks-get-a-webhook.response.200.messages.code`; integer, optional)
    - minimum: `1000`
- `success` (`notification-webhooks-get-a-webhook.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result` (`notification-webhooks-get-a-webhook.response.200.result`; object, optional)
  - `created_at` (`notification-webhooks-get-a-webhook.response.200.result.created_at`; string, optional) — Timestamp of when the webhook destination was created.
    - format: `date-time` · example: `"2020-10-26T18:25:04.532316Z"`
  - `id` (`notification-webhooks-get-a-webhook.response.200.result.id`; string, optional) — The unique identifier of a webhook
    - maxLength: `32` · example: `"b115d5ec15c641ee8b7692c449b5227b"`
  - `last_failure` (`notification-webhooks-get-a-webhook.response.200.result.last_failure`; string, optional) — Timestamp of the last time an attempt to dispatch a notification to this webhook failed.
    - format: `date-time` · example: `"2020-10-26T18:25:04.532316Z"`
  - `last_success` (`notification-webhooks-get-a-webhook.response.200.result.last_success`; string, optional) — Timestamp of the last time Cloudflare was able to successfully dispatch a notification using this webhook.
    - format: `date-time` · example: `"2020-10-26T18:25:04.532316Z"`
  - `name` (`notification-webhooks-get-a-webhook.response.200.result.name`; string, optional) — The name of the webhook destination. This will be included in the request body when you receive a webhook notification.
    - example: `"Slack Webhook"`
  - `type` (`notification-webhooks-get-a-webhook.response.200.result.type`; string, optional) — Type of webhook endpoint.
    - one of `"datadog"`, `"discord"`, `"feishu"`, `"gchat"`, `"generic"`, `"opsgenie"`, `"slack"`, `"splunk"` · example: `"slack"`
  - `url` (`notification-webhooks-get-a-webhook.response.200.result.url`; string, optional) — The POST endpoint to call when dispatching a notification.
    - example: `"https://hooks.slack.com/services/Ds3fdBFbV/456464Gdd"`

### 4XX

Get a webhook response failure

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
  "success": false,
  "result": {
    "created_at": "2020-10-26T18:25:04.532316Z",
    "id": "b115d5ec15c641ee8b7692c449b5227b",
    "last_failure": "2020-10-26T18:25:04.532316Z",
    "last_success": "2020-10-26T18:25:04.532316Z",
    "name": "Slack Webhook",
    "type": "slack",
    "url": "https://hooks.slack.com/services/Ds3fdBFbV/456464Gdd"
  }
}
```

- `errors` (`notification-webhooks-get-a-webhook.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`notification-webhooks-get-a-webhook.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`notification-webhooks-get-a-webhook.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`
- `result` (`notification-webhooks-get-a-webhook.response.4XX.result`; object, optional)
  - `created_at` (`notification-webhooks-get-a-webhook.response.4XX.result.created_at`; string, optional) — Timestamp of when the webhook destination was created.
    - format: `date-time` · example: `"2020-10-26T18:25:04.532316Z"`
  - `id` (`notification-webhooks-get-a-webhook.response.4XX.result.id`; string, optional) — The unique identifier of a webhook
    - maxLength: `32` · example: `"b115d5ec15c641ee8b7692c449b5227b"`
  - `last_failure` (`notification-webhooks-get-a-webhook.response.4XX.result.last_failure`; string, optional) — Timestamp of the last time an attempt to dispatch a notification to this webhook failed.
    - format: `date-time` · example: `"2020-10-26T18:25:04.532316Z"`
  - `last_success` (`notification-webhooks-get-a-webhook.response.4XX.result.last_success`; string, optional) — Timestamp of the last time Cloudflare was able to successfully dispatch a notification using this webhook.
    - format: `date-time` · example: `"2020-10-26T18:25:04.532316Z"`
  - `name` (`notification-webhooks-get-a-webhook.response.4XX.result.name`; string, optional) — The name of the webhook destination. This will be included in the request body when you receive a webhook notification.
    - example: `"Slack Webhook"`
  - `type` (`notification-webhooks-get-a-webhook.response.4XX.result.type`; string, optional) — Type of webhook endpoint.
    - one of `"datadog"`, `"discord"`, `"feishu"`, `"gchat"`, `"generic"`, `"opsgenie"`, `"slack"`, `"splunk"` · example: `"slack"`
  - `url` (`notification-webhooks-get-a-webhook.response.4XX.result.url`; string, optional) — The POST endpoint to call when dispatching a notification.
    - example: `"https://hooks.slack.com/services/Ds3fdBFbV/456464Gdd"`


Source: https://docs.cf-api-docs.workers.dev/api/alerting/destinations/webhooks/methods/get/index.md
