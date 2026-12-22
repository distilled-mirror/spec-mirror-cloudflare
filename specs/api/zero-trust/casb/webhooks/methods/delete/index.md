---
title: "Delete a webhook configuration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a webhook configuration

Path: API Reference › Zero Trust › CASB › Webhooks

`DELETE /accounts/{account_id}/data-security/posture/webhooks/{webhook_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/data-security/posture/webhooks/{webhook_id}`

Soft deletes a webhook configuration by its unique identifier.
The webhook will be marked as deleted and will no longer be available for use.

Accepted token permissions (at least one required): `CASB Write`, `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`DeleteWebhook.path.account_id`; string, required) — Cloudflare account ID for the user making the request.
  - example: `"46148281d8a93d002ef242d8b0d5f9f6"`
- `webhook_id` (`DeleteWebhook.path.webhook_id`; string, required) — A UUID identifying the webhook configuration.
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf zero-trust casb webhooks delete <webhook-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/data-security/posture/webhooks/$WEBHOOK_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const webhook = await client.zeroTrust.casb.posture.webhooks.delete(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: '46148281d8a93d002ef242d8b0d5f9f6' },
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
webhook = client.zero_trust.casb.posture.webhooks.delete(
    webhook_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="46148281d8a93d002ef242d8b0d5f9f6",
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
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  webhook, err := client.ZeroTrust.Casb.Posture.Webhooks.Delete(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    zero_trust.CasbPostureWebhookDeleteParams{
      AccountID: cloudflare.F("46148281d8a93d002ef242d8b0d5f9f6"),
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
```

## Responses

### 200

OK: Webhook successfully deleted

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true
}
```

- `errors` (`DeleteWebhook.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`DeleteWebhook.response.200.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`DeleteWebhook.response.200.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`DeleteWebhook.response.200.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`DeleteWebhook.response.200.errors.source`; object, optional)
    - `pointer` (`DeleteWebhook.response.200.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`DeleteWebhook.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`DeleteWebhook.response.200.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`DeleteWebhook.response.200.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`DeleteWebhook.response.200.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`DeleteWebhook.response.200.messages.source`; object, optional)
    - `pointer` (`DeleteWebhook.response.200.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`DeleteWebhook.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`

### 400

Bad Request: Invalid webhook ID or webhook already deleted

### 409

Conflict: webhook is associated with one or more policies and cannot be deleted

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": false
}
```

- `errors` (`DeleteWebhook.response.409.errors`; array of object, required)
  - example: `[]`
  - `code` (`DeleteWebhook.response.409.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`DeleteWebhook.response.409.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`DeleteWebhook.response.409.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`DeleteWebhook.response.409.errors.source`; object, optional)
    - `pointer` (`DeleteWebhook.response.409.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`DeleteWebhook.response.409.messages`; array of object, required)
  - example: `[]`
  - `code` (`DeleteWebhook.response.409.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`DeleteWebhook.response.409.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`DeleteWebhook.response.409.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`DeleteWebhook.response.409.messages.source`; object, optional)
    - `pointer` (`DeleteWebhook.response.409.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`DeleteWebhook.response.409.success`; boolean, required) — Indicates the request failed.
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

- `Retry-After` (`DeleteWebhook.response.429.header.Retry-After`; integer, optional) — Number of seconds to wait before retrying the request.
  - minimum: `1`

Body:

- `errors` (`DeleteWebhook.response.429.errors`; array of object, required)
  - example: `[]`
  - `code` (`DeleteWebhook.response.429.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`DeleteWebhook.response.429.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`DeleteWebhook.response.429.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`DeleteWebhook.response.429.errors.source`; object, optional)
    - `pointer` (`DeleteWebhook.response.429.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`DeleteWebhook.response.429.messages`; array of object, required)
  - example: `[]`
  - `code` (`DeleteWebhook.response.429.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`DeleteWebhook.response.429.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`DeleteWebhook.response.429.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`DeleteWebhook.response.429.messages.source`; object, optional)
    - `pointer` (`DeleteWebhook.response.429.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`DeleteWebhook.response.429.success`; boolean, required) — Whether the API call was successful.
  - example: `true`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/casb/webhooks/methods/delete/index.md
