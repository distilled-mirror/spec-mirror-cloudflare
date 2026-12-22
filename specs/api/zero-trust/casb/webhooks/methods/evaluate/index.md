---
title: "Test a webhook configuration before creating it"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Test a webhook configuration before creating it

Path: API Reference › Zero Trust › CASB › Webhooks

`POST /accounts/{account_id}/data-security/posture/webhooks/evaluate`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/data-security/posture/webhooks/evaluate`

Sends a test webhook event to the specified destination URL to verify the webhook endpoint 
is reachable and properly configured. This allows customers to validate their webhook 
configuration before creating the actual webhook resource.

The test payload includes:
- event_type: "webhook.test"
- timestamp: Current UTC timestamp
- message: Test message indicating this is from Cloudflare CASB
- data: Object with test: true

Accepted token permissions (at least one required): `CASB Write`, `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`EvaluateNewWebhook.path.account_id`; string, required) — Cloudflare account ID for the user making the request.
  - example: `"46148281d8a93d002ef242d8b0d5f9f6"`

## Request body

_Required._

- `authentication_type` (`EvaluateNewWebhook.authentication_type`; string, required) — Type of authentication to use for the test webhook request.
  - one of `"Basic Auth"`, `"None"`, `"Bearer Auth"`, `"Static Headers"`, `"HMAC-Signing"` · example: `"HMAC-Signing"`
- `destination_url` (`EvaluateNewWebhook.destination_url`; string, required) — Target URL to send the test webhook event to.
  - format: `uri` · example: `"https://example.com/webhook"`
- `headers` (`EvaluateNewWebhook.headers`; array of object, optional) — List of custom headers to include in the test webhook request.
  - example: `[{"key":"X-Custom-Header","value":"value"}]`
  - `key` (`EvaluateNewWebhook.headers.key`; string, required) — Header key name.
    - maxLength: `255` · example: `"Authorization"`
  - `value` (`EvaluateNewWebhook.headers.value`; string, optional, nullable) — Header value. Required on Create and Evaluate. On Update, omit or set to null to keep existing value.
    - maxLength: `4096` · example: `"Bearer token123"`
- `signing_secret` (`EvaluateNewWebhook.signing_secret`; string, optional) — Secret key used for HMAC signing when authentication_type is "HMAC-Signing".
  - example: `"my-secret-key"`

## Example request

```json
{
  "authentication_type": "HMAC-Signing",
  "destination_url": "https://example.com/webhook",
  "headers": [
    {
      "key": "X-Custom-Header",
      "value": "value"
    }
  ],
  "signing_secret": "my-secret-key"
}
```

## Code samples

### cf CLI

```cf
cf zero-trust casb webhooks evaluate \
    --authentication-type <authentication-type> \
    --destination-url <destination-url>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/data-security/posture/webhooks/evaluate \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"authentication_type":"HMAC-Signing","destination_url":"https://example.com/webhook"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.zeroTrust.casb.posture.webhooks.evaluate({
  account_id: '46148281d8a93d002ef242d8b0d5f9f6',
  authentication_type: 'HMAC-Signing',
  destination_url: 'https://example.com/webhook',
});

console.log(response.message);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.zero_trust.casb.posture.webhooks.evaluate(
    account_id="46148281d8a93d002ef242d8b0d5f9f6",
    authentication_type="HMAC-Signing",
    destination_url="https://example.com/webhook",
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
  response, err := client.ZeroTrust.Casb.Posture.Webhooks.Evaluate(context.TODO(), zero_trust.CasbPostureWebhookEvaluateParams{
    AccountID: cloudflare.F("46148281d8a93d002ef242d8b0d5f9f6"),
    AuthenticationType: cloudflare.F(zero_trust.CasbPostureWebhookEvaluateParamsAuthenticationTypeHmacSigning),
    DestinationURL: cloudflare.F("https://example.com/webhook"),
  })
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

- `errors` (`EvaluateNewWebhook.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`EvaluateNewWebhook.response.200.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`EvaluateNewWebhook.response.200.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`EvaluateNewWebhook.response.200.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`EvaluateNewWebhook.response.200.errors.source`; object, optional)
    - `pointer` (`EvaluateNewWebhook.response.200.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`EvaluateNewWebhook.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`EvaluateNewWebhook.response.200.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`EvaluateNewWebhook.response.200.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`EvaluateNewWebhook.response.200.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`EvaluateNewWebhook.response.200.messages.source`; object, optional)
    - `pointer` (`EvaluateNewWebhook.response.200.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`EvaluateNewWebhook.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`EvaluateNewWebhook.response.200.result`; object, optional) — Response body for webhook evaluation test results.
  - `message` (`EvaluateNewWebhook.response.200.result.message`; string, required) — Human-readable message describing the test result.
    - example: `"Webhook test successful"`
  - `status_code` (`EvaluateNewWebhook.response.200.result.status_code`; integer, required) — HTTP status code returned by the webhook endpoint. 0 if connection failed.
    - example: `200`
  - `success` (`EvaluateNewWebhook.response.200.result.success`; boolean, required) — Whether the webhook test was successful (received 2xx response).
    - example: `true`

### 400

Bad Request: Invalid request parameters

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": false
}
```

- `errors` (`EvaluateNewWebhook.response.400.errors`; array of object, required)
  - example: `[]`
  - `code` (`EvaluateNewWebhook.response.400.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`EvaluateNewWebhook.response.400.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`EvaluateNewWebhook.response.400.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`EvaluateNewWebhook.response.400.errors.source`; object, optional)
    - `pointer` (`EvaluateNewWebhook.response.400.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`EvaluateNewWebhook.response.400.messages`; array of object, required)
  - example: `[]`
  - `code` (`EvaluateNewWebhook.response.400.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`EvaluateNewWebhook.response.400.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`EvaluateNewWebhook.response.400.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`EvaluateNewWebhook.response.400.messages.source`; object, optional)
    - `pointer` (`EvaluateNewWebhook.response.400.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`EvaluateNewWebhook.response.400.success`; boolean, required) — Indicates the request failed.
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

- `errors` (`EvaluateNewWebhook.response.401.errors`; array of object, required)
  - example: `[]`
  - `code` (`EvaluateNewWebhook.response.401.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`EvaluateNewWebhook.response.401.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`EvaluateNewWebhook.response.401.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`EvaluateNewWebhook.response.401.errors.source`; object, optional)
    - `pointer` (`EvaluateNewWebhook.response.401.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`EvaluateNewWebhook.response.401.messages`; array of object, required)
  - example: `[]`
  - `code` (`EvaluateNewWebhook.response.401.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`EvaluateNewWebhook.response.401.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`EvaluateNewWebhook.response.401.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`EvaluateNewWebhook.response.401.messages.source`; object, optional)
    - `pointer` (`EvaluateNewWebhook.response.401.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`EvaluateNewWebhook.response.401.success`; boolean, required) — Indicates the request failed.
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

- `errors` (`EvaluateNewWebhook.response.403.errors`; array of object, required)
  - example: `[]`
  - `code` (`EvaluateNewWebhook.response.403.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`EvaluateNewWebhook.response.403.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`EvaluateNewWebhook.response.403.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`EvaluateNewWebhook.response.403.errors.source`; object, optional)
    - `pointer` (`EvaluateNewWebhook.response.403.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`EvaluateNewWebhook.response.403.messages`; array of object, required)
  - example: `[]`
  - `code` (`EvaluateNewWebhook.response.403.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`EvaluateNewWebhook.response.403.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`EvaluateNewWebhook.response.403.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`EvaluateNewWebhook.response.403.messages.source`; object, optional)
    - `pointer` (`EvaluateNewWebhook.response.403.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`EvaluateNewWebhook.response.403.success`; boolean, required) — Indicates the request failed.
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

- `Retry-After` (`EvaluateNewWebhook.response.429.header.Retry-After`; integer, optional) — Number of seconds to wait before retrying the request.
  - minimum: `1`

Body:

- `errors` (`EvaluateNewWebhook.response.429.errors`; array of object, required)
  - example: `[]`
  - `code` (`EvaluateNewWebhook.response.429.errors.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`EvaluateNewWebhook.response.429.errors.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`EvaluateNewWebhook.response.429.errors.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`EvaluateNewWebhook.response.429.errors.source`; object, optional)
    - `pointer` (`EvaluateNewWebhook.response.429.errors.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `messages` (`EvaluateNewWebhook.response.429.messages`; array of object, required)
  - example: `[]`
  - `code` (`EvaluateNewWebhook.response.429.messages.code`; integer, required) — Error or message code.
    - minimum: `1000` · example: `1000`
  - `message` (`EvaluateNewWebhook.response.429.messages.message`; string, required) — Human-readable message.
    - example: `"Request processed successfully"`
  - `documentation_url` (`EvaluateNewWebhook.response.429.messages.documentation_url`; string, optional) — Link to relevant documentation.
    - format: `uri` · example: `"https://developers.cloudflare.com/api/operations/list-findings"`
  - `source` (`EvaluateNewWebhook.response.429.messages.source`; object, optional)
    - `pointer` (`EvaluateNewWebhook.response.429.messages.source.pointer`; string, optional) — JSON pointer to the source of the error.
      - example: `"/data/attributes/name"`
- `success` (`EvaluateNewWebhook.response.429.success`; boolean, required) — Whether the API call was successful.
  - example: `true`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/casb/webhooks/methods/evaluate/index.md
