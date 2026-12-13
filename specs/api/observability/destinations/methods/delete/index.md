---
title: "Delete Destination"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Destination

Path: API Reference › Observability › Destinations

`DELETE /accounts/{account_id}/workers/observability/destinations/{slug}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/observability/destinations/{slug}`

Delete a Workers Observability Telemetry Destination.

Accepted token permissions (at least one required): `Observability Write`, `Workers Observability Write`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`destinations.delete.path.account_id`; string, required) — Your Cloudflare account ID.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `slug` (`destinations.delete.path.slug`; string, required)

## Code samples

### cf CLI

```cf
cf o11y destinations delete <slug>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/observability/destinations/$SLUG \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const destination = await client.workers.observability.destinations.delete('slug', {
  account_id: 'account_id',
});

console.log(destination.configuration);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
destination = client.workers.observability.destinations.delete(
    slug="slug",
    account_id="account_id",
)
print(destination.configuration)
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
  destination, err := client.Workers.Observability.Destinations.Delete(
    context.TODO(),
    "slug",
    workers.ObservabilityDestinationDeleteParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", destination.Configuration)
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
  "result": {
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
  },
  "success": true
}
```

- `errors` (`destinations.delete.response.200.errors`; array of object, required)
  - `message` (`destinations.delete.response.200.errors.message`; string, required)
- `messages` (`destinations.delete.response.200.messages`; array of object, required)
  - `message` (`destinations.delete.response.200.messages.message`; string, required)
    - one of `"Successful request"`
- `success` (`destinations.delete.response.200.success`; boolean, required)
  - one of `true`
- `result` (`destinations.delete.response.200.result`; object, optional)
  - `configuration` (`destinations.delete.response.200.result.configuration`; object, required)
    - `headers` (`destinations.delete.response.200.result.configuration.headers`; map of string, required)
    - `jobStatus` (`destinations.delete.response.200.result.configuration.jobStatus`; object, required)
      - `error_message` (`destinations.delete.response.200.result.configuration.jobStatus.error_message`; string, required)
      - `last_complete` (`destinations.delete.response.200.result.configuration.jobStatus.last_complete`; string, required)
      - `last_error` (`destinations.delete.response.200.result.configuration.jobStatus.last_error`; string, required)
    - `logpushDataset` (`destinations.delete.response.200.result.configuration.logpushDataset`; any of, required)
      - any of the following:
        - `string`: one of `"opentelemetry-traces"`
        - `string`: one of `"opentelemetry-logs"`
        - `string`: one of `"opentelemetry-metrics"`
    - `type` (`destinations.delete.response.200.result.configuration.type`; string, required)
      - one of `"logpush"`
    - `url` (`destinations.delete.response.200.result.configuration.url`; string, required)
  - `enabled` (`destinations.delete.response.200.result.enabled`; boolean, required)
  - `name` (`destinations.delete.response.200.result.name`; string, required)
    - pattern: `^[a-z0-9][a-z0-9-]*[a-z0-9]$`
  - `scripts` (`destinations.delete.response.200.result.scripts`; array of string, required)
  - `slug` (`destinations.delete.response.200.result.slug`; string, required)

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

- `errors` (`destinations.delete.response.401.errors`; array of object, required)
  - `message` (`destinations.delete.response.401.errors.message`; string, required)
    - one of `"Unauthorized"`
  - `detail` (`destinations.delete.response.401.errors.detail`; string, optional)
- `messages` (`destinations.delete.response.401.messages`; array of object, required)
  - `message` (`destinations.delete.response.401.messages.message`; string, required)
- `success` (`destinations.delete.response.401.success`; boolean, required)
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

- `errors` (`destinations.delete.response.404.errors`; array of object, required)
  - `message` (`destinations.delete.response.404.errors.message`; string, required)
    - one of `"Not found"`
  - `detail` (`destinations.delete.response.404.errors.detail`; string, optional)
- `messages` (`destinations.delete.response.404.messages`; array of object, required)
  - `message` (`destinations.delete.response.404.messages.message`; string, required)
- `success` (`destinations.delete.response.404.success`; boolean, required)
  - one of `false`

### 409

Conflict

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Conflict"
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

- `errors` (`destinations.delete.response.409.errors`; array of object, required)
  - `message` (`destinations.delete.response.409.errors.message`; string, required)
    - one of `"Conflict"`
  - `detail` (`destinations.delete.response.409.errors.detail`; string, optional)
- `messages` (`destinations.delete.response.409.messages`; array of object, required)
  - `message` (`destinations.delete.response.409.messages.message`; string, required)
- `success` (`destinations.delete.response.409.success`; boolean, required)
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

- `errors` (`destinations.delete.response.500.errors`; array of object, required)
  - `message` (`destinations.delete.response.500.errors.message`; string, required)
    - one of `"Internal error"`
  - `detail` (`destinations.delete.response.500.errors.detail`; string, optional)
- `messages` (`destinations.delete.response.500.messages`; array of object, required)
  - `message` (`destinations.delete.response.500.messages.message`; string, required)
- `success` (`destinations.delete.response.500.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/observability/destinations/methods/delete/index.md
