---
title: "Live tail heartbeat"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Live tail heartbeat

Path: API Reference › Observability › Telemetry

`POST /accounts/{account_id}/workers/observability/telemetry/live-tail/heartbeat`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/observability/telemetry/live-tail/heartbeat`

Notify live tail that user is still eligible to receive live events.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Workers Metadata Read-Only`, `Workers Observability Write`, `Workers Observability Read`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`telemetry.live-tail.heartbeat.get.path.account_id`; string, required) — Your Cloudflare account ID.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

Keep your live tail connection alive.

- `scriptId` (`telemetry.live-tail.heartbeat.get.scriptId`; string, optional)

## Example request

```json
{
  "scriptId": "string"
}
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/observability/telemetry/live-tail/heartbeat \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const response = await client.workers.observability.telemetry.liveTailHeartbeat({
  account_id: 'account_id',
});

console.log(response);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
response = client.workers.observability.telemetry.live_tail_heartbeat(
    account_id="account_id",
)
print(response)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/workers"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIKey("144c9defac04969c7bfad8efaa8ea194"),
    option.WithAPIEmail("user@example.com"),
  )
  response, err := client.Workers.Observability.Telemetry.LiveTailHeartbeat(context.TODO(), workers.ObservabilityTelemetryLiveTailHeartbeatParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response)
}

```

## Responses

### 200

Successful request

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "messages": [
    {
      "message": "Successful request"
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`telemetry.live-tail.heartbeat.get.response.200.errors`; array of object, required)
  - `message` (`telemetry.live-tail.heartbeat.get.response.200.errors.message`; string, required)
- `messages` (`telemetry.live-tail.heartbeat.get.response.200.messages`; array of object, required)
  - `message` (`telemetry.live-tail.heartbeat.get.response.200.messages.message`; string, required)
    - one of `"Successful request"`
- `result` (`telemetry.live-tail.heartbeat.get.response.200.result`; object, required)
- `success` (`telemetry.live-tail.heartbeat.get.response.200.success`; boolean, required)
  - one of `true`

### 401

Unauthorized

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Unauthorized"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`telemetry.live-tail.heartbeat.get.response.401.errors`; array of object, required)
  - `message` (`telemetry.live-tail.heartbeat.get.response.401.errors.message`; string, required)
    - one of `"Unauthorized"`
  - `detail` (`telemetry.live-tail.heartbeat.get.response.401.errors.detail`; string, optional)
- `messages` (`telemetry.live-tail.heartbeat.get.response.401.messages`; array of object, required)
  - `message` (`telemetry.live-tail.heartbeat.get.response.401.messages.message`; string, required)
- `success` (`telemetry.live-tail.heartbeat.get.response.401.success`; boolean, required)
  - one of `false`

### 403

Forbidden

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Forbidden"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`telemetry.live-tail.heartbeat.get.response.403.errors`; array of object, required)
  - `message` (`telemetry.live-tail.heartbeat.get.response.403.errors.message`; string, required)
    - one of `"Forbidden"`
  - `detail` (`telemetry.live-tail.heartbeat.get.response.403.errors.detail`; string, optional)
- `messages` (`telemetry.live-tail.heartbeat.get.response.403.messages`; array of object, required)
  - `message` (`telemetry.live-tail.heartbeat.get.response.403.messages.message`; string, required)
- `success` (`telemetry.live-tail.heartbeat.get.response.403.success`; boolean, required)
  - one of `false`

### 500

Internal error

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Internal error"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`telemetry.live-tail.heartbeat.get.response.500.errors`; array of object, required)
  - `message` (`telemetry.live-tail.heartbeat.get.response.500.errors.message`; string, required)
    - one of `"Internal error"`
  - `detail` (`telemetry.live-tail.heartbeat.get.response.500.errors.detail`; string, optional)
- `messages` (`telemetry.live-tail.heartbeat.get.response.500.messages`; array of object, required)
  - `message` (`telemetry.live-tail.heartbeat.get.response.500.messages.message`; string, required)
- `success` (`telemetry.live-tail.heartbeat.get.response.500.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/observability/telemetry/methods/heartbeat/index.md
