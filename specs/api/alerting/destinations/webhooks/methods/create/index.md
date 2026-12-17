---
title: "Create a webhook"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a webhook

Path: API Reference › Alerting › Destinations › Webhooks

`POST /accounts/{account_id}/alerting/v3/destinations/webhooks`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/alerting/v3/destinations/webhooks`

Creates a new webhook destination.

Accepted token permissions (at least one required): `Observability Write`, `Notifications Write`, `Account Settings Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`notification-webhooks-create-a-webhook.path.account_id`; string, required) — The account id
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `name` (`notification-webhooks-create-a-webhook.name`; string, required) — The name of the webhook destination. This will be included in the request body when you receive a webhook notification.
  - example: `"Slack Webhook"`
- `url` (`notification-webhooks-create-a-webhook.url`; string, required) — The POST endpoint to call when dispatching a notification.
  - example: `"https://hooks.slack.com/services/Ds3fdBFbV/456464Gdd"`
- `headers` (`notification-webhooks-create-a-webhook.headers`; array of object, optional) — Custom HTTP headers sent on every delivery attempt, retries included. Only supported for `generic` webhooks. At most 10 headers with at most 8 KiB of names and values combined. When custom headers are set, redirects are not followed and a 3xx response is a failed delivery.
- `secret` (`notification-webhooks-create-a-webhook.secret`; string, optional) — Optional secret that will be passed in the `cf-webhook-auth` header when dispatching generic webhook notifications or formatted for supported destinations. Secrets are not returned in any API response body.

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
  "name": "Slack Webhook",
  "secret": "string",
  "url": "https://hooks.slack.com/services/Ds3fdBFbV/456464Gdd"
}
```

## Code samples

### cf CLI

```cf
cf alerting destinations webhooks create \
    --name <name> \
    --url <url>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/alerting/v3/destinations/webhooks \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"Slack Webhook","url":"https://hooks.slack.com/services/Ds3fdBFbV/456464Gdd"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const webhook = await client.alerting.destinations.webhooks.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  name: 'Slack Webhook',
  url: 'https://hooks.slack.com/services/Ds3fdBFbV/456464Gdd',
});

console.log(webhook.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
webhook = client.alerting.destinations.webhooks.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    name="Slack Webhook",
    url="https://hooks.slack.com/services/Ds3fdBFbV/456464Gdd",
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
  webhook, err := client.Alerting.Destinations.Webhooks.New(context.TODO(), alerting.DestinationWebhookNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Name: cloudflare.F("Slack Webhook"),
    URL: cloudflare.F("https://hooks.slack.com/services/Ds3fdBFbV/456464Gdd"),
  })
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

### 201

Create a webhook response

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

- `errors` (`notification-webhooks-create-a-webhook.response.201.errors`; array of object, required)
  - example: `[]`
  - `message` (`notification-webhooks-create-a-webhook.response.201.errors.message`; string, required)
  - `code` (`notification-webhooks-create-a-webhook.response.201.errors.code`; integer, optional)
    - minimum: `1000`
- `messages` (`notification-webhooks-create-a-webhook.response.201.messages`; array of object, required)
  - example: `[]`
  - `message` (`notification-webhooks-create-a-webhook.response.201.messages.message`; string, required)
  - `code` (`notification-webhooks-create-a-webhook.response.201.messages.code`; integer, optional)
    - minimum: `1000`
- `success` (`notification-webhooks-create-a-webhook.response.201.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result` (`notification-webhooks-create-a-webhook.response.201.result`; object, optional)
  - `id` (`notification-webhooks-create-a-webhook.response.201.result.id`; string, optional) — UUID
    - maxLength: `32` · example: `"f174e90afafe4643bbbc4a0ed4fc8415"`

### 4XX

Create a webhook response failure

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

- `errors` (`notification-webhooks-create-a-webhook.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`notification-webhooks-create-a-webhook.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`notification-webhooks-create-a-webhook.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/alerting/destinations/webhooks/methods/create/index.md
