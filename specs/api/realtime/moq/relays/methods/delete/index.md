---
title: "Delete a relay"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a relay

Path: API Reference › Realtime › Moq › Relays

`DELETE /accounts/{account_id}/moq/relays/{relay_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/moq/relays/{relay_id}`

Soft-deletes a MoQ relay. The relay ID goes in the URL path —
`DELETE /accounts/{account_id}/moq/relays/{relay_id}` — not the
request body; there is no collection-level delete endpoint.

Accepted token permissions (at least one required): `MoQ Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`moq-relays-delete.path.account_id`; string, required) — Cloudflare account identifier.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `relay_id` (`moq-relays-delete.path.relay_id`; string, required) — Relay unique identifier (32 hex characters).
  - pattern: `^[0-9a-f]{32}$` · example: `"a1b2c3d4e5f67890a1b2c3d4e5f67890"`

## Code samples

### cf CLI

```cf
cf realtime moq relays delete <relay-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/moq/relays/$RELAY_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const relay = await client.moq.relays.delete('a1b2c3d4e5f67890a1b2c3d4e5f67890', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(relay);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
relay = client.moq.relays.delete(
    relay_id="a1b2c3d4e5f67890a1b2c3d4e5f67890",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(relay)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/moq"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  relay, err := client.MoQ.Relays.Delete(
    context.TODO(),
    "a1b2c3d4e5f67890a1b2c3d4e5f67890",
    moq.RelayDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", relay)
}

```

### Terraform

```terraform
resource "cloudflare_moq_relay" "example_moq_relay" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  name = "Production Live Stream"
}

# Import an existing cloudflare_moq_relay:
# terraform import cloudflare_moq_relay.example '<account_id>/<relay_id>'
```

## Responses

### 200

Relay deleted successfully.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": true,
  "result": {}
}
```

- `errors` (`moq-relays-delete.response.200.errors`; array of object, required)
  - `code` (`moq-relays-delete.response.200.errors.code`; integer, optional)
  - `message` (`moq-relays-delete.response.200.errors.message`; string, optional)
- `messages` (`moq-relays-delete.response.200.messages`; array of object, required)
  - `code` (`moq-relays-delete.response.200.messages.code`; integer, optional)
  - `message` (`moq-relays-delete.response.200.messages.message`; string, optional)
- `success` (`moq-relays-delete.response.200.success`; boolean, required)
  - example: `true`
- `result` (`moq-relays-delete.response.200.result`; object, optional, nullable)

### 400

Error 21003: Relay ID should be 32 hex characters.

#### Example

```json
{
  "errors": [
    {
      "code": 21007,
      "message": "A MoQ relay with this ID was not found."
    }
  ],
  "messages": [
    {}
  ],
  "result": {},
  "success": false
}
```

- `errors` (`moq-relays-delete.response.400.errors`; array of object, required)
  - example: `[{"code":21007,"message":"A MoQ relay with this ID was not found."}]`
  - `code` (`moq-relays-delete.response.400.errors.code`; integer, required) — Error codes: - 21001: Request body too large (HTTP 413) - 21002: Request body too small / missing name (HTTP 400) - 21003: Relay ID should be 32 hex characters (HTTP 400) - 21004: Failed to decode body — invalid JSON (HTTP 400) - 21005: Failed to read body (HTTP 400) - 21006: Unexpected server error (HTTP 500) - 21007: Relay not found (HTTP 404) - 21008: Relay limit exceeded for this account (HTTP 409) - 21009: Token limit reached — max 10 tokens per relay (HTTP 409) - 21010: Invalid operations — must be a non-empty subset of "publish" and "subscribe" (HTTP 400) - 21011: Invalid relay name — name must not be empty (HTTP 400) - 21012: Token expiry too long — expires must be no more than 1 year out (HTTP 400) - 21013: Invalid upstream URL — must be an absolute moqt:// or https:// URL with a host (HTTP 400) - 21014: Config cannot be set on create — set it via PUT after the relay exists (HTTP 400)
  - `message` (`moq-relays-delete.response.400.errors.message`; string, required)
- `messages` (`moq-relays-delete.response.400.messages`; array of object, required)
- `success` (`moq-relays-delete.response.400.success`; boolean, required)
  - example: `false`
- `result` (`moq-relays-delete.response.400.result`; object, optional, nullable)

### 404

Error 21007: Relay not found.

#### Example

```json
{
  "errors": [
    {
      "code": 21007,
      "message": "A MoQ relay with this ID was not found."
    }
  ],
  "messages": [
    {}
  ],
  "result": {},
  "success": false
}
```

- `errors` (`moq-relays-delete.response.404.errors`; array of object, required)
  - example: `[{"code":21007,"message":"A MoQ relay with this ID was not found."}]`
  - `code` (`moq-relays-delete.response.404.errors.code`; integer, required) — Error codes: - 21001: Request body too large (HTTP 413) - 21002: Request body too small / missing name (HTTP 400) - 21003: Relay ID should be 32 hex characters (HTTP 400) - 21004: Failed to decode body — invalid JSON (HTTP 400) - 21005: Failed to read body (HTTP 400) - 21006: Unexpected server error (HTTP 500) - 21007: Relay not found (HTTP 404) - 21008: Relay limit exceeded for this account (HTTP 409) - 21009: Token limit reached — max 10 tokens per relay (HTTP 409) - 21010: Invalid operations — must be a non-empty subset of "publish" and "subscribe" (HTTP 400) - 21011: Invalid relay name — name must not be empty (HTTP 400) - 21012: Token expiry too long — expires must be no more than 1 year out (HTTP 400) - 21013: Invalid upstream URL — must be an absolute moqt:// or https:// URL with a host (HTTP 400) - 21014: Config cannot be set on create — set it via PUT after the relay exists (HTTP 400)
  - `message` (`moq-relays-delete.response.404.errors.message`; string, required)
- `messages` (`moq-relays-delete.response.404.messages`; array of object, required)
- `success` (`moq-relays-delete.response.404.success`; boolean, required)
  - example: `false`
- `result` (`moq-relays-delete.response.404.result`; object, optional, nullable)

### 500

Error 21006: Unexpected server error.

#### Example

```json
{
  "errors": [
    {
      "code": 21007,
      "message": "A MoQ relay with this ID was not found."
    }
  ],
  "messages": [
    {}
  ],
  "result": {},
  "success": false
}
```

- `errors` (`moq-relays-delete.response.500.errors`; array of object, required)
  - example: `[{"code":21007,"message":"A MoQ relay with this ID was not found."}]`
  - `code` (`moq-relays-delete.response.500.errors.code`; integer, required) — Error codes: - 21001: Request body too large (HTTP 413) - 21002: Request body too small / missing name (HTTP 400) - 21003: Relay ID should be 32 hex characters (HTTP 400) - 21004: Failed to decode body — invalid JSON (HTTP 400) - 21005: Failed to read body (HTTP 400) - 21006: Unexpected server error (HTTP 500) - 21007: Relay not found (HTTP 404) - 21008: Relay limit exceeded for this account (HTTP 409) - 21009: Token limit reached — max 10 tokens per relay (HTTP 409) - 21010: Invalid operations — must be a non-empty subset of "publish" and "subscribe" (HTTP 400) - 21011: Invalid relay name — name must not be empty (HTTP 400) - 21012: Token expiry too long — expires must be no more than 1 year out (HTTP 400) - 21013: Invalid upstream URL — must be an absolute moqt:// or https:// URL with a host (HTTP 400) - 21014: Config cannot be set on create — set it via PUT after the relay exists (HTTP 400)
  - `message` (`moq-relays-delete.response.500.errors.message`; string, required)
- `messages` (`moq-relays-delete.response.500.messages`; array of object, required)
- `success` (`moq-relays-delete.response.500.success`; boolean, required)
  - example: `false`
- `result` (`moq-relays-delete.response.500.result`; object, optional, nullable)


Source: https://docs.cf-api-docs.workers.dev/api/realtime/moq/relays/methods/delete/index.md
