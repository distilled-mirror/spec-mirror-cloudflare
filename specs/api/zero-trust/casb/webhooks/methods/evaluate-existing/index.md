---
title: "Test an existing webhook configuration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Test an existing webhook configuration

Path: API Reference › Zero Trust › CASB › Webhooks

`POST /accounts/{account_id}/data-security/posture/webhooks/{webhook_id}/evaluate`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/data-security/posture/webhooks/{webhook_id}/evaluate`

Sends a test webhook event using an existing webhook configuration.
This allows customers to verify their webhook endpoint is still reachable and properly 
configured after creating the webhook resource.

The test payload includes:
- event_type: "webhook.test"
- timestamp: Current UTC timestamp
- message: Test message indicating this is from Cloudflare CASB
- data: Object with test: true

Accepted token permissions (at least one required): `CASB Write`, `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`EvaluateExistingWebhook.path.account_id`; string, required) — Cloudflare account ID for the user making the request.
  - example: `"46148281d8a93d002ef242d8b0d5f9f6"`
- `webhook_id` (`EvaluateExistingWebhook.path.webhook_id`; string, required) — A UUID identifying the webhook configuration.
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf zero-trust casb webhooks evaluate-existing <webhook-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/data-security/posture/webhooks/$WEBHOOK_ID/evaluate \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.zeroTrust.casb.posture.webhooks.evaluateExisting(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: '46148281d8a93d002ef242d8b0d5f9f6' },
);

console.log(response.message);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.zero_trust.casb.posture.webhooks.evaluate_existing(
    webhook_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="46148281d8a93d002ef242d8b0d5f9f6",
)
print(response.message)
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
  response, err := client.ZeroTrust.Casb.Posture.Webhooks.EvaluateExisting(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    zero_trust.CasbPostureWebhookEvaluateExistingParams{
      AccountID: cloudflare.F("46148281d8a93d002ef242d8b0d5f9f6"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Message)
}

```

## Responses

### 200

OK: Webhook test completed (check success field for result)

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "message": "Webhook test successful",
    "status_code": 200,
    "success": true
  }
}
```

- `errors` (`EvaluateExistingWebhook.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`EvaluateExistingWebhook.response.200.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`EvaluateExistingWebhook.response.200.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`EvaluateExistingWebhook.response.200.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`EvaluateExistingWebhook.response.200.errors.source`; object, optional)
    - `pointer` (`EvaluateExistingWebhook.response.200.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`EvaluateExistingWebhook.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`EvaluateExistingWebhook.response.200.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`EvaluateExistingWebhook.response.200.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`EvaluateExistingWebhook.response.200.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`EvaluateExistingWebhook.response.200.messages.source`; object, optional)
    - `pointer` (`EvaluateExistingWebhook.response.200.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`EvaluateExistingWebhook.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`EvaluateExistingWebhook.response.200.result`; object, optional) — Response body for webhook evaluation test results.
  - `message` (`EvaluateExistingWebhook.response.200.result.message`; string, required) — Human-readable message describing the test result.
    - example: `"Webhook test successful"`
  - `status_code` (`EvaluateExistingWebhook.response.200.result.status_code`; integer, required) — HTTP status code returned by the webhook endpoint. 0 if connection failed.
    - example: `200`
  - `success` (`EvaluateExistingWebhook.response.200.result.success`; boolean, required) — Whether the webhook test was successful (received 2xx response).
    - example: `true`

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

- `errors` (`EvaluateExistingWebhook.response.400.errors`; array of object, required)
  - example: `[]`
  - `code` (`EvaluateExistingWebhook.response.400.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`EvaluateExistingWebhook.response.400.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`EvaluateExistingWebhook.response.400.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`EvaluateExistingWebhook.response.400.errors.source`; object, optional)
    - `pointer` (`EvaluateExistingWebhook.response.400.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`EvaluateExistingWebhook.response.400.messages`; array of object, required)
  - example: `[]`
  - `code` (`EvaluateExistingWebhook.response.400.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`EvaluateExistingWebhook.response.400.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`EvaluateExistingWebhook.response.400.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`EvaluateExistingWebhook.response.400.messages.source`; object, optional)
    - `pointer` (`EvaluateExistingWebhook.response.400.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`EvaluateExistingWebhook.response.400.success`; boolean, required) — Indicates the request failed.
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

- `errors` (`EvaluateExistingWebhook.response.401.errors`; array of object, required)
  - example: `[]`
  - `code` (`EvaluateExistingWebhook.response.401.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`EvaluateExistingWebhook.response.401.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`EvaluateExistingWebhook.response.401.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`EvaluateExistingWebhook.response.401.errors.source`; object, optional)
    - `pointer` (`EvaluateExistingWebhook.response.401.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`EvaluateExistingWebhook.response.401.messages`; array of object, required)
  - example: `[]`
  - `code` (`EvaluateExistingWebhook.response.401.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`EvaluateExistingWebhook.response.401.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`EvaluateExistingWebhook.response.401.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`EvaluateExistingWebhook.response.401.messages.source`; object, optional)
    - `pointer` (`EvaluateExistingWebhook.response.401.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`EvaluateExistingWebhook.response.401.success`; boolean, required) — Indicates the request failed.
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

- `errors` (`EvaluateExistingWebhook.response.403.errors`; array of object, required)
  - example: `[]`
  - `code` (`EvaluateExistingWebhook.response.403.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`EvaluateExistingWebhook.response.403.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`EvaluateExistingWebhook.response.403.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`EvaluateExistingWebhook.response.403.errors.source`; object, optional)
    - `pointer` (`EvaluateExistingWebhook.response.403.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`EvaluateExistingWebhook.response.403.messages`; array of object, required)
  - example: `[]`
  - `code` (`EvaluateExistingWebhook.response.403.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`EvaluateExistingWebhook.response.403.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`EvaluateExistingWebhook.response.403.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`EvaluateExistingWebhook.response.403.messages.source`; object, optional)
    - `pointer` (`EvaluateExistingWebhook.response.403.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`EvaluateExistingWebhook.response.403.success`; boolean, required) — Indicates the request failed.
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

- `errors` (`EvaluateExistingWebhook.response.404.errors`; array of object, required)
  - example: `[]`
  - `code` (`EvaluateExistingWebhook.response.404.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`EvaluateExistingWebhook.response.404.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`EvaluateExistingWebhook.response.404.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`EvaluateExistingWebhook.response.404.errors.source`; object, optional)
    - `pointer` (`EvaluateExistingWebhook.response.404.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`EvaluateExistingWebhook.response.404.messages`; array of object, required)
  - example: `[]`
  - `code` (`EvaluateExistingWebhook.response.404.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`EvaluateExistingWebhook.response.404.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`EvaluateExistingWebhook.response.404.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`EvaluateExistingWebhook.response.404.messages.source`; object, optional)
    - `pointer` (`EvaluateExistingWebhook.response.404.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`EvaluateExistingWebhook.response.404.success`; boolean, required) — Indicates the request failed.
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

- `Retry-After` (`EvaluateExistingWebhook.response.429.header.Retry-After`; integer, optional) — Number of seconds to wait before retrying the request.
  - minimum: `1`

Body:

- `errors` (`EvaluateExistingWebhook.response.429.errors`; array of object, required)
  - example: `[]`
  - `code` (`EvaluateExistingWebhook.response.429.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`EvaluateExistingWebhook.response.429.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`EvaluateExistingWebhook.response.429.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`EvaluateExistingWebhook.response.429.errors.source`; object, optional)
    - `pointer` (`EvaluateExistingWebhook.response.429.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`EvaluateExistingWebhook.response.429.messages`; array of object, required)
  - example: `[]`
  - `code` (`EvaluateExistingWebhook.response.429.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`EvaluateExistingWebhook.response.429.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`EvaluateExistingWebhook.response.429.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`EvaluateExistingWebhook.response.429.messages.source`; object, optional)
    - `pointer` (`EvaluateExistingWebhook.response.429.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`EvaluateExistingWebhook.response.429.success`; boolean, required) — Whether the API call was successful.
  - example: `true`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/casb/webhooks/methods/evaluate-existing/index.md
