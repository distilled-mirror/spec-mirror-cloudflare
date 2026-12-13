---
title: "Create Destination"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create Destination

Path: API Reference › Observability › Destinations

`POST /accounts/{account_id}/workers/observability/destinations`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/observability/destinations`

Create a new Workers Observability Telemetry Destination.

Accepted token permissions (at least one required): `Observability Write`, `Workers Observability Write`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`destination.create.path.account_id`; string, required) — Your Cloudflare account ID.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

- `configuration` (`destination.create.configuration`; object, required)
  - `headers` (`destination.create.configuration.headers`; map of string, required)
  - `logpushDataset` (`destination.create.configuration.logpushDataset`; any of, required)
    - any of the following:
      - `string`: one of `"opentelemetry-traces"`
      - `string`: one of `"opentelemetry-logs"`
      - `string`: one of `"opentelemetry-metrics"`
  - `type` (`destination.create.configuration.type`; string, required)
    - one of `"logpush"`
  - `url` (`destination.create.configuration.url`; string, required)
- `enabled` (`destination.create.enabled`; boolean, required)
- `name` (`destination.create.name`; string, required)
  - pattern: `^[a-z0-9][a-z0-9-]*[a-z0-9]$`
- `skipPreflightCheck` (`destination.create.skipPreflightCheck`; boolean, optional)

## Example request

```json
{
  "configuration": {
    "headers": {
      "property1": "string",
      "property2": "string"
    },
    "logpushDataset": "opentelemetry-traces",
    "type": "logpush",
    "url": "string"
  },
  "enabled": true,
  "name": "string",
  "skipPreflightCheck": true
}
```

## Code samples

### cf CLI

```cf
cf o11y destinations create \
    --configuration-headers <configuration-headers> \
    --configuration-logpush-dataset <configuration-logpush-dataset> \
    --configuration-type <configuration-type> \
    --configuration-url <configuration-url> \
    --enabled \
    --name <name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/observability/destinations \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"configuration":{"headers":{},"logpushDataset":"opentelemetry-traces","type":"logpush","url":"<url>"},"enabled":true,"name":"<name>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const destination = await client.workers.observability.destinations.create({
  account_id: 'account_id',
  configuration: {
    headers: { foo: 'string' },
    logpushDataset: 'opentelemetry-traces',
    type: 'logpush',
    url: 'url',
  },
  enabled: true,
  name: 'name',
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
destination = client.workers.observability.destinations.create(
    account_id="account_id",
    configuration={
        "headers": {
            "foo": "string"
        },
        "logpush_dataset": "opentelemetry-traces",
        "type": "logpush",
        "url": "url",
    },
    enabled=True,
    name="name",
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
  destination, err := client.Workers.Observability.Destinations.New(context.TODO(), workers.ObservabilityDestinationNewParams{
    AccountID: cloudflare.F("account_id"),
    Configuration: cloudflare.F(workers.ObservabilityDestinationNewParamsConfiguration{
      Headers: cloudflare.F(map[string]string{
      "foo": "string",
      }),
      LogpushDataset: cloudflare.F(workers.ObservabilityDestinationNewParamsConfigurationLogpushDatasetOpentelemetryTraces),
      Type: cloudflare.F(workers.ObservabilityDestinationNewParamsConfigurationTypeLogpush),
      URL: cloudflare.F("url"),
    }),
    Enabled: cloudflare.F(true),
    Name: cloudflare.F("name"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", destination.Configuration)
}

```

## Responses

### 201

Resource created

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
      "message": "Resource created"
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

- `errors` (`destination.create.response.201.errors`; array of object, required)
  - `message` (`destination.create.response.201.errors.message`; string, required)
- `messages` (`destination.create.response.201.messages`; array of object, required)
  - `message` (`destination.create.response.201.messages.message`; string, required)
    - one of `"Resource created"`
- `result` (`destination.create.response.201.result`; object, required)
  - `configuration` (`destination.create.response.201.result.configuration`; object, required)
    - `headers` (`destination.create.response.201.result.configuration.headers`; map of string, required)
    - `jobStatus` (`destination.create.response.201.result.configuration.jobStatus`; object, required)
      - `error_message` (`destination.create.response.201.result.configuration.jobStatus.error_message`; string, required)
      - `last_complete` (`destination.create.response.201.result.configuration.jobStatus.last_complete`; string, required)
      - `last_error` (`destination.create.response.201.result.configuration.jobStatus.last_error`; string, required)
    - `logpushDataset` (`destination.create.response.201.result.configuration.logpushDataset`; any of, required)
      - any of the following:
        - `string`: one of `"opentelemetry-traces"`
        - `string`: one of `"opentelemetry-logs"`
        - `string`: one of `"opentelemetry-metrics"`
    - `type` (`destination.create.response.201.result.configuration.type`; string, required)
      - one of `"logpush"`
    - `url` (`destination.create.response.201.result.configuration.url`; string, required)
  - `enabled` (`destination.create.response.201.result.enabled`; boolean, required)
  - `name` (`destination.create.response.201.result.name`; string, required)
    - pattern: `^[a-z0-9][a-z0-9-]*[a-z0-9]$`
  - `scripts` (`destination.create.response.201.result.scripts`; array of string, required)
  - `slug` (`destination.create.response.201.result.slug`; string, required)
- `success` (`destination.create.response.201.success`; boolean, required)
  - one of `true`

### 400

Bad Request

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "message": "Bad Request"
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

- `errors` (`destination.create.response.400.errors`; array of object, required)
  - `message` (`destination.create.response.400.errors.message`; string, required)
    - one of `"Bad Request"`
  - `detail` (`destination.create.response.400.errors.detail`; string, optional)
- `messages` (`destination.create.response.400.messages`; array of object, required)
  - `message` (`destination.create.response.400.messages.message`; string, required)
- `success` (`destination.create.response.400.success`; boolean, required)
  - one of `false`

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

- `errors` (`destination.create.response.401.errors`; array of object, required)
  - `message` (`destination.create.response.401.errors.message`; string, required)
    - one of `"Unauthorized"`
  - `detail` (`destination.create.response.401.errors.detail`; string, optional)
- `messages` (`destination.create.response.401.messages`; array of object, required)
  - `message` (`destination.create.response.401.messages.message`; string, required)
- `success` (`destination.create.response.401.success`; boolean, required)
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

- `errors` (`destination.create.response.403.errors`; array of object, required)
  - `message` (`destination.create.response.403.errors.message`; string, required)
    - one of `"Forbidden"`
  - `detail` (`destination.create.response.403.errors.detail`; string, optional)
- `messages` (`destination.create.response.403.messages`; array of object, required)
  - `message` (`destination.create.response.403.messages.message`; string, required)
- `success` (`destination.create.response.403.success`; boolean, required)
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

- `errors` (`destination.create.response.500.errors`; array of object, required)
  - `message` (`destination.create.response.500.errors.message`; string, required)
    - one of `"Internal error"`
  - `detail` (`destination.create.response.500.errors.detail`; string, optional)
- `messages` (`destination.create.response.500.messages`; array of object, required)
  - `message` (`destination.create.response.500.messages.message`; string, required)
- `success` (`destination.create.response.500.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/observability/destinations/methods/create/index.md
