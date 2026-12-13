---
title: "Get Destinations"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Destinations

Path: API Reference › Observability › Destinations

`GET /accounts/{account_id}/workers/observability/destinations`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/observability/destinations`

List your Workers Observability Telemetry Destinations.

Accepted token permissions (at least one required): `Observability Write`, `Observability Read`, `Workers Metadata Read-Only`, `Workers Observability Write`, `Workers Observability Read`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`destination.list.path.account_id`; string, required) — Your Cloudflare account ID.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `page` (`destination.list.query.page`; number, optional)
  - minimum: `1` · default: `1`
- `perPage` (`destination.list.query.perPage`; number, optional)
  - maximum: `50` · minimum: `5` · default: `20`
- `order` (`destination.list.query.order`; string, optional)
  - one of `"asc"`, `"desc"` · default: `"desc"`
- `orderBy` (`destination.list.query.orderBy`; string, optional)
  - one of `"created"`, `"updated"` · default: `"updated"`

## Code samples

### cf CLI

```cf
cf o11y destinations list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/observability/destinations \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const destinationListResponse of client.workers.observability.destinations.list({
  account_id: 'account_id',
})) {
  console.log(destinationListResponse.configuration);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
page = client.workers.observability.destinations.list(
    account_id="account_id",
)
page = page.result[0]
print(page.configuration)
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
  page, err := client.Workers.Observability.Destinations.List(context.TODO(), workers.ObservabilityDestinationListParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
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
  "result": [
    {
      "configuration": {
        "headers": {
          "property1": "string",
          "property2": "string"
        },
        "jobStatus": {
          "error_message": "string",
          "last_complete": "string",
          "last_error": "string"
        },
        "logpushDataset": "opentelemetry-traces",
        "type": "logpush",
        "url": "string"
      },
      "enabled": true,
      "name": "string",
      "scripts": [
        "string"
      ],
      "slug": "string"
    }
  ],
  "success": true
}
```

- `errors` (`destination.list.response.200.errors`; array of object, required)
  - `message` (`destination.list.response.200.errors.message`; string, required)
- `messages` (`destination.list.response.200.messages`; array of object, required)
  - `message` (`destination.list.response.200.messages.message`; string, required)
    - one of `"Successful request"`
- `result` (`destination.list.response.200.result`; array of object, required)
  - `configuration` (`destination.list.response.200.result.configuration`; object, required)
    - `headers` (`destination.list.response.200.result.configuration.headers`; map of string, required)
    - `jobStatus` (`destination.list.response.200.result.configuration.jobStatus`; object, required)
      - `error_message` (`destination.list.response.200.result.configuration.jobStatus.error_message`; string, required)
      - `last_complete` (`destination.list.response.200.result.configuration.jobStatus.last_complete`; string, required)
      - `last_error` (`destination.list.response.200.result.configuration.jobStatus.last_error`; string, required)
    - `logpushDataset` (`destination.list.response.200.result.configuration.logpushDataset`; any of, required)
      - any of the following:
        - `string`: one of `"opentelemetry-traces"`
        - `string`: one of `"opentelemetry-logs"`
        - `string`: one of `"opentelemetry-metrics"`
    - `type` (`destination.list.response.200.result.configuration.type`; string, required)
      - one of `"logpush"`
    - `url` (`destination.list.response.200.result.configuration.url`; string, required)
  - `enabled` (`destination.list.response.200.result.enabled`; boolean, required)
  - `name` (`destination.list.response.200.result.name`; string, required)
    - pattern: `^[a-z0-9][a-z0-9-]*[a-z0-9]$`
  - `scripts` (`destination.list.response.200.result.scripts`; array of string, required)
  - `slug` (`destination.list.response.200.result.slug`; string, required)
- `success` (`destination.list.response.200.success`; boolean, required)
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

- `errors` (`destination.list.response.401.errors`; array of object, required)
  - `message` (`destination.list.response.401.errors.message`; string, required)
    - one of `"Unauthorized"`
  - `detail` (`destination.list.response.401.errors.detail`; string, optional)
- `messages` (`destination.list.response.401.messages`; array of object, required)
  - `message` (`destination.list.response.401.messages.message`; string, required)
- `success` (`destination.list.response.401.success`; boolean, required)
  - one of `false`

### 404

Not found

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Not found"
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

- `errors` (`destination.list.response.404.errors`; array of object, required)
  - `message` (`destination.list.response.404.errors.message`; string, required)
    - one of `"Not found"`
  - `detail` (`destination.list.response.404.errors.detail`; string, optional)
- `messages` (`destination.list.response.404.messages`; array of object, required)
  - `message` (`destination.list.response.404.messages.message`; string, required)
- `success` (`destination.list.response.404.success`; boolean, required)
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

- `errors` (`destination.list.response.500.errors`; array of object, required)
  - `message` (`destination.list.response.500.errors.message`; string, required)
    - one of `"Internal error"`
  - `detail` (`destination.list.response.500.errors.detail`; string, optional)
- `messages` (`destination.list.response.500.messages`; array of object, required)
  - `message` (`destination.list.response.500.messages.message`; string, required)
- `success` (`destination.list.response.500.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/observability/destinations/methods/list/index.md
