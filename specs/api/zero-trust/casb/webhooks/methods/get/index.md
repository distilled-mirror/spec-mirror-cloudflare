---
title: "Get webhook configuration by ID"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get webhook configuration by ID

Path: API Reference › Zero Trust › CASB › Webhooks

`GET /accounts/{account_id}/data-security/posture/webhooks/{webhook_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/data-security/posture/webhooks/{webhook_id}`

Retrieves a specific webhook configuration by its unique identifier.

Accepted token permissions (at least one required): `CASB Write`, `CASB Read`, `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`GetWebhookConfigByID.path.account_id`; string, required) — Cloudflare account ID for the user making the request.
  - example: `"46148281d8a93d002ef242d8b0d5f9f6"`
- `webhook_id` (`GetWebhookConfigByID.path.webhook_id`; string, required) — A UUID identifying the webhook configuration.
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf zero-trust casb webhooks get <webhook-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/data-security/posture/webhooks/$WEBHOOK_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const webhook = await client.zeroTrust.casb.posture.webhooks.get(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: '46148281d8a93d002ef242d8b0d5f9f6' },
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
webhook = client.zero_trust.casb.posture.webhooks.get(
    webhook_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="46148281d8a93d002ef242d8b0d5f9f6",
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
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  webhook, err := client.ZeroTrust.Casb.Posture.Webhooks.Get(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    zero_trust.CasbPostureWebhookGetParams{
      AccountID: cloudflare.F("46148281d8a93d002ef242d8b0d5f9f6"),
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
resource "cloudflare_zero_trust_casb_webhook" "example_zero_trust_casb_webhook" {
  account_id = "46148281d8a93d002ef242d8b0d5f9f6"
  authentication_type = "HMAC-Signing"
  destination_url = "https://example.com/webhook"
  label = "Send to Slack"
  headers = [{
    key = "X-Custom-Header"
    value = "value"
  }]
  signing_secret = "my-secret-key"
  status = "enabled"
}

# Import an existing cloudflare_zero_trust_casb_webhook:
# terraform import cloudflare_zero_trust_casb_webhook.example '<account_id>/<webhook_id>'

data "cloudflare_zero_trust_casb_webhook" "example_zero_trust_casb_webhook" {
  account_id = "46148281d8a93d002ef242d8b0d5f9f6"
  webhook_id = "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
}
```

## Responses

### 200

OK: Successful HTTP request

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "authentication_type": "HMAC-Signing",
    "created_at": "2024-01-15T10:30:00Z",
    "destination_url": "https://example.com/webhook",
    "headers": [
      {
        "key": "x-custom-header"
      }
    ],
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "label": "Send to Gmail",
    "status": "enabled",
    "updated_at": "2024-01-20T14:45:00Z",
    "version": 1
  }
}
```

- `errors` (`GetWebhookConfigByID.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`GetWebhookConfigByID.response.200.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`GetWebhookConfigByID.response.200.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`GetWebhookConfigByID.response.200.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`GetWebhookConfigByID.response.200.errors.source`; object, optional)
    - `pointer` (`GetWebhookConfigByID.response.200.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`GetWebhookConfigByID.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`GetWebhookConfigByID.response.200.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`GetWebhookConfigByID.response.200.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`GetWebhookConfigByID.response.200.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`GetWebhookConfigByID.response.200.messages.source`; object, optional)
    - `pointer` (`GetWebhookConfigByID.response.200.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`GetWebhookConfigByID.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`GetWebhookConfigByID.response.200.result`; object, optional) — Webhook configuration for sending finding notifications.
  - `authentication_type` (`GetWebhookConfigByID.response.200.result.authentication_type`; string, required) — Type of authentication used for the webhook.
    - one of `"Basic Auth"`, `"None"`, `"Bearer Auth"`, `"Static Headers"`, `"HMAC-Signing"` · example: `"HMAC-Signing"`
  - `created_at` (`GetWebhookConfigByID.response.200.result.created_at`; string, required) — Timestamp when the webhook configuration was created.
    - format: `date-time` · example: `"2024-01-15T10:30:00Z"`
  - `destination_url` (`GetWebhookConfigByID.response.200.result.destination_url`; string, required) — Target URL for the webhook configuration. Where resulting data will be sent.
    - format: `uri` · example: `"https://example.com/webhook"`
  - `id` (`GetWebhookConfigByID.response.200.result.id`; string, required) — Unique identifier for the specific webhook configuration.
    - format: `uuid` · example: `"550e8400-e29b-41d4-a716-446655440000"`
  - `label` (`GetWebhookConfigByID.response.200.result.label`; string, required) — Account-specified display label for the webhook configuration.
    - example: `"Send to Gmail"`
  - `status` (`GetWebhookConfigByID.response.200.result.status`; string, required) — Current status of the webhook configuration. If disabled, data cannot be sent through this configuration.
    - one of `"enabled"`, `"disabled"` · example: `"enabled"`
  - `updated_at` (`GetWebhookConfigByID.response.200.result.updated_at`; string, required) — Timestamp when the webhook configuration was last updated.
    - format: `date-time` · example: `"2024-01-20T14:45:00Z"`
  - `version` (`GetWebhookConfigByID.response.200.result.version`; integer, required) — Version number of the configuration.
    - format: `uint32` · example: `1`
  - `headers` (`GetWebhookConfigByID.response.200.result.headers`; array of object, optional) — List of header keys configured for this webhook. Values are not included for security reasons.
    - `key` (`GetWebhookConfigByID.response.200.result.headers.key`; string, optional) — Header key name (lowercase).
      - example: `"x-custom-header"`

### 400

Bad Request: Invalid webhook ID

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": false
}
```

- `errors` (`GetWebhookConfigByID.response.400.errors`; array of object, required)
  - example: `[]`
  - `code` (`GetWebhookConfigByID.response.400.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`GetWebhookConfigByID.response.400.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`GetWebhookConfigByID.response.400.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`GetWebhookConfigByID.response.400.errors.source`; object, optional)
    - `pointer` (`GetWebhookConfigByID.response.400.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`GetWebhookConfigByID.response.400.messages`; array of object, required)
  - example: `[]`
  - `code` (`GetWebhookConfigByID.response.400.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`GetWebhookConfigByID.response.400.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`GetWebhookConfigByID.response.400.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`GetWebhookConfigByID.response.400.messages.source`; object, optional)
    - `pointer` (`GetWebhookConfigByID.response.400.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`GetWebhookConfigByID.response.400.success`; boolean, required) — Indicates the request failed.
  - one of `false` · example: `false`

### 401

Unauthorized: Authentication required

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": false
}
```

- `errors` (`GetWebhookConfigByID.response.401.errors`; array of object, required)
  - example: `[]`
  - `code` (`GetWebhookConfigByID.response.401.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`GetWebhookConfigByID.response.401.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`GetWebhookConfigByID.response.401.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`GetWebhookConfigByID.response.401.errors.source`; object, optional)
    - `pointer` (`GetWebhookConfigByID.response.401.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`GetWebhookConfigByID.response.401.messages`; array of object, required)
  - example: `[]`
  - `code` (`GetWebhookConfigByID.response.401.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`GetWebhookConfigByID.response.401.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`GetWebhookConfigByID.response.401.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`GetWebhookConfigByID.response.401.messages.source`; object, optional)
    - `pointer` (`GetWebhookConfigByID.response.401.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`GetWebhookConfigByID.response.401.success`; boolean, required) — Indicates the request failed.
  - one of `false` · example: `false`

### 403

Forbidden: Insufficient permissions

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": false
}
```

- `errors` (`GetWebhookConfigByID.response.403.errors`; array of object, required)
  - example: `[]`
  - `code` (`GetWebhookConfigByID.response.403.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`GetWebhookConfigByID.response.403.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`GetWebhookConfigByID.response.403.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`GetWebhookConfigByID.response.403.errors.source`; object, optional)
    - `pointer` (`GetWebhookConfigByID.response.403.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`GetWebhookConfigByID.response.403.messages`; array of object, required)
  - example: `[]`
  - `code` (`GetWebhookConfigByID.response.403.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`GetWebhookConfigByID.response.403.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`GetWebhookConfigByID.response.403.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`GetWebhookConfigByID.response.403.messages.source`; object, optional)
    - `pointer` (`GetWebhookConfigByID.response.403.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`GetWebhookConfigByID.response.403.success`; boolean, required) — Indicates the request failed.
  - one of `false` · example: `false`

### 404

Not Found: Webhook not found

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": false
}
```

- `errors` (`GetWebhookConfigByID.response.404.errors`; array of object, required)
  - example: `[]`
  - `code` (`GetWebhookConfigByID.response.404.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`GetWebhookConfigByID.response.404.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`GetWebhookConfigByID.response.404.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`GetWebhookConfigByID.response.404.errors.source`; object, optional)
    - `pointer` (`GetWebhookConfigByID.response.404.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`GetWebhookConfigByID.response.404.messages`; array of object, required)
  - example: `[]`
  - `code` (`GetWebhookConfigByID.response.404.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`GetWebhookConfigByID.response.404.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`GetWebhookConfigByID.response.404.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`GetWebhookConfigByID.response.404.messages.source`; object, optional)
    - `pointer` (`GetWebhookConfigByID.response.404.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`GetWebhookConfigByID.response.404.success`; boolean, required) — Indicates the request failed.
  - one of `false` · example: `false`

### 429

Too Many Requests: the request was rate limited. Retry after the number of
seconds in the `Retry-After` header (always present; 1 when no more specific
delay is known).
Errors contain code 11024 (`posture.api.rate_limited`).

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true
}
```

Headers:

- `Retry-After` (`GetWebhookConfigByID.response.429.header.Retry-After`; integer, optional) — Number of seconds to wait before retrying the request.
  - minimum: `1`

Body:

- `errors` (`GetWebhookConfigByID.response.429.errors`; array of object, required)
  - example: `[]`
  - `code` (`GetWebhookConfigByID.response.429.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`GetWebhookConfigByID.response.429.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`GetWebhookConfigByID.response.429.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`GetWebhookConfigByID.response.429.errors.source`; object, optional)
    - `pointer` (`GetWebhookConfigByID.response.429.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`GetWebhookConfigByID.response.429.messages`; array of object, required)
  - example: `[]`
  - `code` (`GetWebhookConfigByID.response.429.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`GetWebhookConfigByID.response.429.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`GetWebhookConfigByID.response.429.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`GetWebhookConfigByID.response.429.messages.source`; object, optional)
    - `pointer` (`GetWebhookConfigByID.response.429.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`GetWebhookConfigByID.response.429.success`; boolean, required) — Whether the API call was successful.
  - example: `true`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/casb/webhooks/methods/get/index.md
