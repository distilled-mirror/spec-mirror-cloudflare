---
title: "View webhook"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# View webhook

Path: API Reference › Stream › Webhooks

`GET /accounts/{account_id}/stream/webhook`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/stream/webhook`

Retrieve current on-demand webhook information.

Accepted token permissions (at least one required): `Stream Metadata Read`, `Stream Write`, `Stream Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`stream-webhook-view-webhooks.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf stream webhooks get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/stream/webhook \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const webhook = await client.stream.webhooks.get({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(webhook.modified);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
webhook = client.stream.webhooks.get(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(webhook.modified)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/stream"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  webhook, err := client.Stream.Webhooks.Get(context.TODO(), stream.WebhookGetParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", webhook.Modified)
}

```

### Terraform

```terraform
resource "cloudflare_stream_webhook" "example_stream_webhook" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  notification_url = "https://example.com"
}

data "cloudflare_stream_webhook" "example_stream_webhook" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

View webhooks response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "modified": "2014-01-02T02:20:00Z",
    "notificationUrl": "https://example.com",
    "notification_url": "https://example.com",
    "secret": "string"
  }
}
```

- `errors` (`stream-webhook-view-webhooks.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`stream-webhook-view-webhooks.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`stream-webhook-view-webhooks.response.200.errors.message`; string, required)
  - `documentation_url` (`stream-webhook-view-webhooks.response.200.errors.documentation_url`; string, optional)
  - `source` (`stream-webhook-view-webhooks.response.200.errors.source`; object, optional)
    - `pointer` (`stream-webhook-view-webhooks.response.200.errors.source.pointer`; string, optional)
- `messages` (`stream-webhook-view-webhooks.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`stream-webhook-view-webhooks.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`stream-webhook-view-webhooks.response.200.messages.message`; string, required)
  - `documentation_url` (`stream-webhook-view-webhooks.response.200.messages.documentation_url`; string, optional)
  - `source` (`stream-webhook-view-webhooks.response.200.messages.source`; object, optional)
    - `pointer` (`stream-webhook-view-webhooks.response.200.messages.source.pointer`; string, optional)
- `success` (`stream-webhook-view-webhooks.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`stream-webhook-view-webhooks.response.200.result`; object, optional)
  - `modified` (`stream-webhook-view-webhooks.response.200.result.modified`; string, optional) — The date and time the webhook was last modified.
    - format: `date-time` · example: `"2014-01-02T02:20:00Z"`
  - `notificationUrl` (`stream-webhook-view-webhooks.response.200.result.notificationUrl`; string, optional) — The URL where webhooks will be sent.
    - format: `uri` · example: `"https://example.com"`
  - `notification_url` (`stream-webhook-view-webhooks.response.200.result.notification_url`; string, optional) — The URL where webhooks will be sent.
    - format: `uri` · example: `"https://example.com"`
  - `secret` (`stream-webhook-view-webhooks.response.200.result.secret`; string, optional) — The secret used to verify webhook signatures.

### 4XX

View webhooks response failure.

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

- `errors` (`stream-webhook-view-webhooks.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`stream-webhook-view-webhooks.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`stream-webhook-view-webhooks.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`stream-webhook-view-webhooks.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/stream/webhooks/methods/get/index.md
