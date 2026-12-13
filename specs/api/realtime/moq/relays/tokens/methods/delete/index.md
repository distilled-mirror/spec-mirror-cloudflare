---
title: "Revoke a token"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Revoke a token

Path: API Reference › Realtime › Moq › Relays › Tokens

`DELETE /accounts/{account_id}/moq/relays/{relay_id}/tokens/{jti}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/moq/relays/{relay_id}/tokens/{jti}`

Revokes a token by removing it from the set the relay accepts. Relays
cache that set, so revocation takes effect within seconds rather than
instantly, and connections already established with the token are not
closed. Revoking an unknown token succeeds, so the call is idempotent.

Accepted token permissions (at least one required): `MoQ Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`moq-relays-tokens-delete.path.account_id`; string, required) — Cloudflare account identifier.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `relay_id` (`moq-relays-tokens-delete.path.relay_id`; string, required) — Relay unique identifier (32 hex characters).
  - pattern: `^[0-9a-f]{32}$` · example: `"a1b2c3d4e5f67890a1b2c3d4e5f67890"`
- `jti` (`moq-relays-tokens-delete.path.jti`; string, required) — Token identifier (jti — 32 hex characters).
  - pattern: `^[0-9a-f]{32}$` · example: `"f3a1b2c3d4e5f67890a1b2c3d4e5f678"`

## Code samples

### cf CLI

```cf
cf realtime moq relays tokens delete <jti> \
    --relay-id <relay-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/moq/relays/$RELAY_ID/tokens/$JTI \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const token = await client.moq.relays.tokens.delete('f3a1b2c3d4e5f67890a1b2c3d4e5f678', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  relay_id: 'a1b2c3d4e5f67890a1b2c3d4e5f67890',
});

console.log(token.errors);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
token = client.moq.relays.tokens.delete(
    jti="f3a1b2c3d4e5f67890a1b2c3d4e5f678",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    relay_id="a1b2c3d4e5f67890a1b2c3d4e5f67890",
)
print(token.errors)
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
  token, err := client.MoQ.Relays.Tokens.Delete(
    context.TODO(),
    "a1b2c3d4e5f67890a1b2c3d4e5f67890",
    "f3a1b2c3d4e5f67890a1b2c3d4e5f678",
    moq.RelayTokenDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", token.Errors)
}

```

## Responses

### 200

Token revoked.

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
  "success": true
}
```

- `errors` (`moq-relays-tokens-delete.response.200.errors`; array of object, required)
  - `code` (`moq-relays-tokens-delete.response.200.errors.code`; integer, optional)
  - `message` (`moq-relays-tokens-delete.response.200.errors.message`; string, optional)
- `messages` (`moq-relays-tokens-delete.response.200.messages`; array of object, required)
  - `code` (`moq-relays-tokens-delete.response.200.messages.code`; integer, optional)
  - `message` (`moq-relays-tokens-delete.response.200.messages.message`; string, optional)
- `success` (`moq-relays-tokens-delete.response.200.success`; boolean, required)
  - example: `true`

### 400

Bad request. Possible errors: 21003 (relay ID should be 32 hex characters), invalid token id.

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

- `errors` (`moq-relays-tokens-delete.response.400.errors`; array of object, required)
  - example: `[{"code":21007,"message":"A MoQ relay with this ID was not found."}]`
  - `code` (`moq-relays-tokens-delete.response.400.errors.code`; integer, required) — Error codes: - 21001: Request body too large (HTTP 413) - 21002: Request body too small / missing name (HTTP 400) - 21003: Relay ID should be 32 hex characters (HTTP 400) - 21004: Failed to decode body — invalid JSON (HTTP 400) - 21005: Failed to read body (HTTP 400) - 21006: Unexpected server error (HTTP 500) - 21007: Relay not found (HTTP 404) - 21008: Relay limit exceeded for this account (HTTP 409) - 21009: Token limit reached — max 10 tokens per relay (HTTP 409) - 21010: Invalid operations — must be a non-empty subset of "publish" and "subscribe" (HTTP 400) - 21011: Invalid relay name — name must not be empty (HTTP 400) - 21012: Token expiry too long — expires must be no more than 1 year out (HTTP 400) - 21013: Invalid upstream URL — must be an absolute moqt:// or https:// URL with a host (HTTP 400) - 21014: Config cannot be set on create — set it via PUT after the relay exists (HTTP 400)
  - `message` (`moq-relays-tokens-delete.response.400.errors.message`; string, required)
- `messages` (`moq-relays-tokens-delete.response.400.messages`; array of object, required)
- `success` (`moq-relays-tokens-delete.response.400.success`; boolean, required)
  - example: `false`
- `result` (`moq-relays-tokens-delete.response.400.result`; object, optional, nullable)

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

- `errors` (`moq-relays-tokens-delete.response.404.errors`; array of object, required)
  - example: `[{"code":21007,"message":"A MoQ relay with this ID was not found."}]`
  - `code` (`moq-relays-tokens-delete.response.404.errors.code`; integer, required) — Error codes: - 21001: Request body too large (HTTP 413) - 21002: Request body too small / missing name (HTTP 400) - 21003: Relay ID should be 32 hex characters (HTTP 400) - 21004: Failed to decode body — invalid JSON (HTTP 400) - 21005: Failed to read body (HTTP 400) - 21006: Unexpected server error (HTTP 500) - 21007: Relay not found (HTTP 404) - 21008: Relay limit exceeded for this account (HTTP 409) - 21009: Token limit reached — max 10 tokens per relay (HTTP 409) - 21010: Invalid operations — must be a non-empty subset of "publish" and "subscribe" (HTTP 400) - 21011: Invalid relay name — name must not be empty (HTTP 400) - 21012: Token expiry too long — expires must be no more than 1 year out (HTTP 400) - 21013: Invalid upstream URL — must be an absolute moqt:// or https:// URL with a host (HTTP 400) - 21014: Config cannot be set on create — set it via PUT after the relay exists (HTTP 400)
  - `message` (`moq-relays-tokens-delete.response.404.errors.message`; string, required)
- `messages` (`moq-relays-tokens-delete.response.404.messages`; array of object, required)
- `success` (`moq-relays-tokens-delete.response.404.success`; boolean, required)
  - example: `false`
- `result` (`moq-relays-tokens-delete.response.404.result`; object, optional, nullable)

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

- `errors` (`moq-relays-tokens-delete.response.500.errors`; array of object, required)
  - example: `[{"code":21007,"message":"A MoQ relay with this ID was not found."}]`
  - `code` (`moq-relays-tokens-delete.response.500.errors.code`; integer, required) — Error codes: - 21001: Request body too large (HTTP 413) - 21002: Request body too small / missing name (HTTP 400) - 21003: Relay ID should be 32 hex characters (HTTP 400) - 21004: Failed to decode body — invalid JSON (HTTP 400) - 21005: Failed to read body (HTTP 400) - 21006: Unexpected server error (HTTP 500) - 21007: Relay not found (HTTP 404) - 21008: Relay limit exceeded for this account (HTTP 409) - 21009: Token limit reached — max 10 tokens per relay (HTTP 409) - 21010: Invalid operations — must be a non-empty subset of "publish" and "subscribe" (HTTP 400) - 21011: Invalid relay name — name must not be empty (HTTP 400) - 21012: Token expiry too long — expires must be no more than 1 year out (HTTP 400) - 21013: Invalid upstream URL — must be an absolute moqt:// or https:// URL with a host (HTTP 400) - 21014: Config cannot be set on create — set it via PUT after the relay exists (HTTP 400)
  - `message` (`moq-relays-tokens-delete.response.500.errors.message`; string, required)
- `messages` (`moq-relays-tokens-delete.response.500.messages`; array of object, required)
- `success` (`moq-relays-tokens-delete.response.500.success`; boolean, required)
  - example: `false`
- `result` (`moq-relays-tokens-delete.response.500.result`; object, optional, nullable)


Source: https://docs.cf-api-docs.workers.dev/api/realtime/moq/relays/tokens/methods/delete/index.md
