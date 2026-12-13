---
title: "Create Interrupt"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create Interrupt

Path: API Reference › Connector Interrupts

`POST /accounts/{account_id}/magic/connectors/{connector_id}/interrupts`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/connectors/{connector_id}/interrupts`

Creates an interrupt for a Magic WAN Connector.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`mconn-connector-interrupts-create.path.account_id`; string, required)
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `connector_id` (`mconn-connector-interrupts-create.path.connector_id`; string, required)

## Request body

_Required._

- `reboot` (`mconn-connector-interrupts-create.reboot`; object, optional)
  - `purge` (`mconn-connector-interrupts-create.reboot.purge`; boolean, optional) — Purge connector state.
    - default: `false`
- `restart` (`mconn-connector-interrupts-create.restart`; object, optional)
  - `purge` (`mconn-connector-interrupts-create.restart.purge`; boolean, optional) — Purge connector state.
    - default: `false`
- `shutdown` (`mconn-connector-interrupts-create.shutdown`; object, optional)
  - `purge` (`mconn-connector-interrupts-create.shutdown.purge`; boolean, optional) — Purge connector state.
    - default: `false`

## Example request

```json
{
  "reboot": {
    "purge": false
  }
}
```

## Code samples

### cf CLI

```cf
cf connector-interrupts create <connector-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/connectors/$CONNECTOR_ID/interrupts \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const interrupt = await client.magicTransit.connectors.interrupts.create('connector_id', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(interrupt.submitted_at);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
interrupt = client.magic_transit.connectors.interrupts.create(
    connector_id="connector_id",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(interrupt.submitted_at)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/magic_transit"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  interrupt, err := client.MagicTransit.Connectors.Interrupts.New(
    context.TODO(),
    "connector_id",
    magic_transit.ConnectorInterruptNewParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", interrupt.SubmittedAt)
}

```

## Responses

### 200

OK

#### Example

```json
{
  "messages": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "success": true,
  "errors": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "result": {
    "reboot": {
      "purge": false
    },
    "submitted_at": "string",
    "triggered_at": "string"
  }
}
```

- `messages` (`mconn-connector-interrupts-create.response.200.messages`; array of object, required)
  - `code` (`mconn-connector-interrupts-create.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`mconn-connector-interrupts-create.response.200.messages.message`; string, required)
- `success` (`mconn-connector-interrupts-create.response.200.success`; boolean, required)
- `errors` (`mconn-connector-interrupts-create.response.200.errors`; array of object, required)
  - maxLength: `0`
  - `code` (`mconn-connector-interrupts-create.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`mconn-connector-interrupts-create.response.200.errors.message`; string, required)
- `result` (`mconn-connector-interrupts-create.response.200.result`; object, required) — Interrupt action for a connector.
  - `submitted_at` (`mconn-connector-interrupts-create.response.200.result.submitted_at`; string, required)
  - `reboot` (`mconn-connector-interrupts-create.response.200.result.reboot`; object, optional)
    - `purge` (`mconn-connector-interrupts-create.response.200.result.reboot.purge`; boolean, optional) — Purge connector state.
      - default: `false`
  - `restart` (`mconn-connector-interrupts-create.response.200.result.restart`; object, optional)
    - `purge` (`mconn-connector-interrupts-create.response.200.result.restart.purge`; boolean, optional) — Purge connector state.
      - default: `false`
  - `shutdown` (`mconn-connector-interrupts-create.response.200.result.shutdown`; object, optional)
    - `purge` (`mconn-connector-interrupts-create.response.200.result.shutdown.purge`; boolean, optional) — Purge connector state.
      - default: `false`
  - `triggered_at` (`mconn-connector-interrupts-create.response.200.result.triggered_at`; string, optional)

### 400

Bad Request

#### Example

```json
{
  "messages": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "success": true,
  "errors": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "result": {}
}
```

- `messages` (`mconn-connector-interrupts-create.response.400.messages`; array of object, required)
  - `code` (`mconn-connector-interrupts-create.response.400.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`mconn-connector-interrupts-create.response.400.messages.message`; string, required)
- `success` (`mconn-connector-interrupts-create.response.400.success`; boolean, required)
- `errors` (`mconn-connector-interrupts-create.response.400.errors`; array of object, required)
  - minLength: `1`
  - `code` (`mconn-connector-interrupts-create.response.400.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`mconn-connector-interrupts-create.response.400.errors.message`; string, required)
- `result` (`mconn-connector-interrupts-create.response.400.result`; object, required, nullable)

### 401

Unauthorized

#### Example

```json
{
  "messages": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "success": true,
  "errors": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "result": {}
}
```

- `messages` (`mconn-connector-interrupts-create.response.401.messages`; array of object, required)
  - `code` (`mconn-connector-interrupts-create.response.401.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`mconn-connector-interrupts-create.response.401.messages.message`; string, required)
- `success` (`mconn-connector-interrupts-create.response.401.success`; boolean, required)
- `errors` (`mconn-connector-interrupts-create.response.401.errors`; array of object, required)
  - minLength: `1`
  - `code` (`mconn-connector-interrupts-create.response.401.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`mconn-connector-interrupts-create.response.401.errors.message`; string, required)
- `result` (`mconn-connector-interrupts-create.response.401.result`; object, required, nullable)

### 403

Forbidden

#### Example

```json
{
  "messages": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "success": true,
  "errors": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "result": {}
}
```

- `messages` (`mconn-connector-interrupts-create.response.403.messages`; array of object, required)
  - `code` (`mconn-connector-interrupts-create.response.403.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`mconn-connector-interrupts-create.response.403.messages.message`; string, required)
- `success` (`mconn-connector-interrupts-create.response.403.success`; boolean, required)
- `errors` (`mconn-connector-interrupts-create.response.403.errors`; array of object, required)
  - minLength: `1`
  - `code` (`mconn-connector-interrupts-create.response.403.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`mconn-connector-interrupts-create.response.403.errors.message`; string, required)
- `result` (`mconn-connector-interrupts-create.response.403.result`; object, required, nullable)

### 404

Not Found

#### Example

```json
{
  "messages": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "success": true,
  "errors": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "result": {}
}
```

- `messages` (`mconn-connector-interrupts-create.response.404.messages`; array of object, required)
  - `code` (`mconn-connector-interrupts-create.response.404.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`mconn-connector-interrupts-create.response.404.messages.message`; string, required)
- `success` (`mconn-connector-interrupts-create.response.404.success`; boolean, required)
- `errors` (`mconn-connector-interrupts-create.response.404.errors`; array of object, required)
  - minLength: `1`
  - `code` (`mconn-connector-interrupts-create.response.404.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`mconn-connector-interrupts-create.response.404.errors.message`; string, required)
- `result` (`mconn-connector-interrupts-create.response.404.result`; object, required, nullable)

### 409

Conflict

#### Example

```json
{
  "messages": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "success": true,
  "errors": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "result": {}
}
```

- `messages` (`mconn-connector-interrupts-create.response.409.messages`; array of object, required)
  - `code` (`mconn-connector-interrupts-create.response.409.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`mconn-connector-interrupts-create.response.409.messages.message`; string, required)
- `success` (`mconn-connector-interrupts-create.response.409.success`; boolean, required)
- `errors` (`mconn-connector-interrupts-create.response.409.errors`; array of object, required)
  - minLength: `1`
  - `code` (`mconn-connector-interrupts-create.response.409.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`mconn-connector-interrupts-create.response.409.errors.message`; string, required)
- `result` (`mconn-connector-interrupts-create.response.409.result`; object, required, nullable)

### 500

Internal Server Error

#### Example

```json
{
  "messages": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "success": true,
  "errors": [
    {
      "code": 1000,
      "message": "string"
    }
  ],
  "result": {}
}
```

- `messages` (`mconn-connector-interrupts-create.response.500.messages`; array of object, required)
  - `code` (`mconn-connector-interrupts-create.response.500.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`mconn-connector-interrupts-create.response.500.messages.message`; string, required)
- `success` (`mconn-connector-interrupts-create.response.500.success`; boolean, required)
- `errors` (`mconn-connector-interrupts-create.response.500.errors`; array of object, required)
  - minLength: `1`
  - `code` (`mconn-connector-interrupts-create.response.500.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`mconn-connector-interrupts-create.response.500.errors.message`; string, required)
- `result` (`mconn-connector-interrupts-create.response.500.result`; object, required, nullable)


Source: https://docs.cf-api-docs.workers.dev/api/connector-interrupts/methods/create/index.md
