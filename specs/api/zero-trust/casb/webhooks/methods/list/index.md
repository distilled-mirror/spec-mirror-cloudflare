---
title: "List webhook configurations"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List webhook configurations

Path: API Reference › Zero Trust › CASB › Webhooks

`GET /accounts/{account_id}/data-security/posture/webhooks`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/data-security/posture/webhooks`

Retrieves all webhook configurations for the authenticated account.
Returns an array of webhook configurations that can be used to send finding notifications.

Accepted token permissions (at least one required): `CASB Write`, `CASB Read`, `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`ListWebhooks.path.account_id`; string, required) — Cloudflare account ID for the user making the request.
  - example: `"46148281d8a93d002ef242d8b0d5f9f6"`

## Code samples

### cf CLI

```cf
cf zero-trust casb webhooks list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/data-security/posture/webhooks \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const webhookListResponse of client.zeroTrust.casb.posture.webhooks.list({
  account_id: '46148281d8a93d002ef242d8b0d5f9f6',
})) {
  console.log(webhookListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.casb.posture.webhooks.list(
    account_id="46148281d8a93d002ef242d8b0d5f9f6",
)
page = page.result[0]
print(page.id)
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
  page, err := client.ZeroTrust.Casb.Posture.Webhooks.List(context.TODO(), zero_trust.CasbPostureWebhookListParams{
    AccountID: cloudflare.F("46148281d8a93d002ef242d8b0d5f9f6"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_zero_trust_casb_webhooks" "example_zero_trust_casb_webhooks" {
  account_id = "46148281d8a93d002ef242d8b0d5f9f6"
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
  "result": [
    {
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
  ]
}
```

- `errors` (`ListWebhooks.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`ListWebhooks.response.200.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListWebhooks.response.200.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListWebhooks.response.200.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListWebhooks.response.200.errors.source`; object, optional)
    - `pointer` (`ListWebhooks.response.200.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`ListWebhooks.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`ListWebhooks.response.200.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListWebhooks.response.200.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListWebhooks.response.200.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListWebhooks.response.200.messages.source`; object, optional)
    - `pointer` (`ListWebhooks.response.200.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`ListWebhooks.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`ListWebhooks.response.200.result`; array of object, optional) — List of webhook configurations.
  - `authentication_type` (`ListWebhooks.response.200.result.authentication_type`; string, required) — Type of authentication used for the webhook.
    - one of `"Basic Auth"`, `"None"`, `"Bearer Auth"`, `"Static Headers"`, `"HMAC-Signing"` · example: `"HMAC-Signing"`
  - `created_at` (`ListWebhooks.response.200.result.created_at`; string, required) — Timestamp when the webhook configuration was created.
    - format: `date-time` · example: `"2024-01-15T10:30:00Z"`
  - `destination_url` (`ListWebhooks.response.200.result.destination_url`; string, required) — Target URL for the webhook configuration. Where resulting data will be sent.
    - format: `uri` · example: `"https://example.com/webhook"`
  - `id` (`ListWebhooks.response.200.result.id`; string, required) — Unique identifier for the specific webhook configuration.
    - format: `uuid` · example: `"550e8400-e29b-41d4-a716-446655440000"`
  - `label` (`ListWebhooks.response.200.result.label`; string, required) — Account-specified display label for the webhook configuration.
    - example: `"Send to Gmail"`
  - `status` (`ListWebhooks.response.200.result.status`; string, required) — Current status of the webhook configuration. If disabled, data cannot be sent through this configuration.
    - one of `"enabled"`, `"disabled"` · example: `"enabled"`
  - `updated_at` (`ListWebhooks.response.200.result.updated_at`; string, required) — Timestamp when the webhook configuration was last updated.
    - format: `date-time` · example: `"2024-01-20T14:45:00Z"`
  - `version` (`ListWebhooks.response.200.result.version`; integer, required) — Version number of the configuration.
    - format: `uint32` · example: `1`
  - `headers` (`ListWebhooks.response.200.result.headers`; array of object, optional) — List of header keys configured for this webhook. Values are not included for security reasons.
    - `key` (`ListWebhooks.response.200.result.headers.key`; string, optional) — Header key name (lowercase).
      - example: `"x-custom-header"`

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

- `errors` (`ListWebhooks.response.401.errors`; array of object, required)
  - example: `[]`
  - `code` (`ListWebhooks.response.401.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListWebhooks.response.401.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListWebhooks.response.401.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListWebhooks.response.401.errors.source`; object, optional)
    - `pointer` (`ListWebhooks.response.401.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`ListWebhooks.response.401.messages`; array of object, required)
  - example: `[]`
  - `code` (`ListWebhooks.response.401.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListWebhooks.response.401.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListWebhooks.response.401.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListWebhooks.response.401.messages.source`; object, optional)
    - `pointer` (`ListWebhooks.response.401.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`ListWebhooks.response.401.success`; boolean, required) — Indicates the request failed.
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

- `errors` (`ListWebhooks.response.403.errors`; array of object, required)
  - example: `[]`
  - `code` (`ListWebhooks.response.403.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListWebhooks.response.403.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListWebhooks.response.403.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListWebhooks.response.403.errors.source`; object, optional)
    - `pointer` (`ListWebhooks.response.403.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`ListWebhooks.response.403.messages`; array of object, required)
  - example: `[]`
  - `code` (`ListWebhooks.response.403.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListWebhooks.response.403.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListWebhooks.response.403.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListWebhooks.response.403.messages.source`; object, optional)
    - `pointer` (`ListWebhooks.response.403.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`ListWebhooks.response.403.success`; boolean, required) — Indicates the request failed.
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

- `Retry-After` (`ListWebhooks.response.429.header.Retry-After`; integer, optional) — Number of seconds to wait before retrying the request.
  - minimum: `1`

Body:

- `errors` (`ListWebhooks.response.429.errors`; array of object, required)
  - example: `[]`
  - `code` (`ListWebhooks.response.429.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListWebhooks.response.429.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListWebhooks.response.429.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListWebhooks.response.429.errors.source`; object, optional)
    - `pointer` (`ListWebhooks.response.429.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`ListWebhooks.response.429.messages`; array of object, required)
  - example: `[]`
  - `code` (`ListWebhooks.response.429.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`ListWebhooks.response.429.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`ListWebhooks.response.429.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`ListWebhooks.response.429.messages.source`; object, optional)
    - `pointer` (`ListWebhooks.response.429.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`ListWebhooks.response.429.success`; boolean, required) — Whether the API call was successful.
  - example: `true`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/casb/webhooks/methods/list/index.md
