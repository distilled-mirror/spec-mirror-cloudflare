---
title: "Create a token"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a token

Path: API Reference › Realtime › Moq › Relays › Tokens

`POST /accounts/{account_id}/moq/relays/{relay_id}/tokens`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/moq/relays/{relay_id}/tokens`

Mints a new relay-scoped token and adds it to the relay's accepted-auth
registry. The token value (secret) is shown once in the response. A relay
may hold up to 10 tokens; creating an 11th is rejected.

Accepted token permissions (at least one required): `MoQ Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`moq-relays-tokens-create.path.account_id`; string, required) — Cloudflare account identifier.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `relay_id` (`moq-relays-tokens-create.path.relay_id`; string, required) — Relay unique identifier (32 hex characters).
  - pattern: `^[0-9a-f]{32}$` · example: `"a1b2c3d4e5f67890a1b2c3d4e5f67890"`

## Request body

_Required._

- `operations` (`moq-relays-tokens-create.operations`; array of string, required) — Non-empty subset of the V1 roles the token is allowed to perform. Signed into the token.
  - one of `"publish"`, `"subscribe"` · example: `["publish","subscribe"]`
- `expires` (`moq-relays-tokens-create.expires`; string, optional) — Optional expiry (RFC 3339). Defaults to 1 year from creation; rejected if more than 1 year in the future.
  - format: `date-time` · example: `"2027-03-27T15:00:00Z"`
- `label` (`moq-relays-tokens-create.label`; string, optional) — Optional, customer-set label.
  - example: `"primary-encoder"`

## Example request

```json
{
  "expires": "2027-03-27T15:00:00Z",
  "label": "primary-encoder",
  "operations": [
    "publish",
    "subscribe"
  ]
}
```

## Code samples

### cf CLI

```cf
cf realtime moq relays tokens create <relay-id> \
    --operations <operations>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/moq/relays/$RELAY_ID/tokens \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"operations":["publish","subscribe"]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const token = await client.moq.relays.tokens.create('a1b2c3d4e5f67890a1b2c3d4e5f67890', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  operations: ['publish', 'subscribe'],
});

console.log(token.issuers);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
token = client.moq.relays.tokens.create(
    relay_id="a1b2c3d4e5f67890a1b2c3d4e5f67890",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    operations=["publish", "subscribe"],
)
print(token.issuers)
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
  token, err := client.MoQ.Relays.Tokens.New(
    context.TODO(),
    "a1b2c3d4e5f67890a1b2c3d4e5f67890",
    moq.RelayTokenNewParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Operations: cloudflare.F([]moq.RelayTokenNewParamsOperation{moq.RelayTokenNewParamsOperationPublish, moq.RelayTokenNewParamsOperationSubscribe}),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", token.Issuers)
}

```

## Responses

### 201

Token created. The secret is shown once.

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
  "result": {
    "issuers": [
      {
        "cloudflare_tokens": [
          {
            "created": "2019-08-24T14:15:22Z",
            "expires": "2019-08-24T14:15:22Z",
            "jti": "f3a1b2c3d4e5f67890a1b2c3d4e5f678",
            "label": "primary-encoder",
            "operations": [
              "publish",
              "subscribe"
            ],
            "secret": "eyJhbGciOiJFZDI1NTE5..."
          }
        ],
        "issuer": "cloudflare",
        "type": "cloudflare_jwt"
      }
    ]
  }
}
```

- `errors` (`moq-relays-tokens-create.response.201.errors`; array of object, required)
  - `code` (`moq-relays-tokens-create.response.201.errors.code`; integer, optional)
  - `message` (`moq-relays-tokens-create.response.201.errors.message`; string, optional)
- `messages` (`moq-relays-tokens-create.response.201.messages`; array of object, required)
  - `code` (`moq-relays-tokens-create.response.201.messages.code`; integer, optional)
  - `message` (`moq-relays-tokens-create.response.201.messages.message`; string, optional)
- `success` (`moq-relays-tokens-create.response.201.success`; boolean, required)
  - example: `true`
- `result` (`moq-relays-tokens-create.response.201.result`; object, optional) — A relay's token collection, keyed on issuer `type` (a discriminated union). V1 ships exactly one arm (`cloudflare_jwt`). Clients iterate `issuers`, switch on `type`, and ignore unknown types — that contract is what makes adding or removing an arm non-breaking.
  - `issuers` (`moq-relays-tokens-create.response.201.result.issuers`; array of moq\_issuer, required)
    - one of the following:
      - `moq_cloudflare_jwt_issuer` (`cloudflare_jwt`)
        - `cloudflare_tokens` (`moq_cloudflare_jwt_issuer.cloudflare_tokens`; array of object, required) — Always present ([] when empty).
          - `created` (`moq_cloudflare_jwt_issuer.cloudflare_tokens.created`; string, required)
            - format: `date-time`
          - `expires` (`moq_cloudflare_jwt_issuer.cloudflare_tokens.expires`; string, required) — Mandatory; no more than 1 year after `created`.
            - format: `date-time`
          - `jti` (`moq_cloudflare_jwt_issuer.cloudflare_tokens.jti`; string, required) — Token identity and registry key (32 hex chars).
            - example: `"f3a1b2c3d4e5f67890a1b2c3d4e5f678"`
          - `operations` (`moq_cloudflare_jwt_issuer.cloudflare_tokens.operations`; array of string, required) — Signed allowlist of what the token may do. V1 coarse roles; the array form extends to fine-grained MoQT message names later without a breaking change.
            - one of `"publish"`, `"subscribe"` · example: `["publish","subscribe"]`
          - `label` (`moq_cloudflare_jwt_issuer.cloudflare_tokens.label`; string, optional) — Optional, customer-set.
            - example: `"primary-encoder"`
          - `secret` (`moq_cloudflare_jwt_issuer.cloudflare_tokens.secret`; string, optional) — The signed JWT. Present ONLY in create / auto-create responses (shown once); never returned by list, never stored.
            - example: `"eyJhbGciOiJFZDI1NTE5..."`
        - `issuer` (`moq_cloudflare_jwt_issuer.issuer`; string, required)
          - one of `"cloudflare"`
        - `type` (`moq_cloudflare_jwt_issuer.type`; string, required)
          - one of `"cloudflare_jwt"`
    - discriminator: `type`

### 400

Bad request. Possible errors: 21003 (relay ID should be 32 hex characters), 21004 (failed to decode body, invalid JSON), 21010 (invalid operations), 21012 (expires more than 1 year out).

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

- `errors` (`moq-relays-tokens-create.response.400.errors`; array of object, required)
  - example: `[{"code":21007,"message":"A MoQ relay with this ID was not found."}]`
  - `code` (`moq-relays-tokens-create.response.400.errors.code`; integer, required) — Error codes: - 21001: Request body too large (HTTP 413) - 21002: Request body too small / missing name (HTTP 400) - 21003: Relay ID should be 32 hex characters (HTTP 400) - 21004: Failed to decode body — invalid JSON (HTTP 400) - 21005: Failed to read body (HTTP 400) - 21006: Unexpected server error (HTTP 500) - 21007: Relay not found (HTTP 404) - 21008: Relay limit exceeded for this account (HTTP 409) - 21009: Token limit reached — max 10 tokens per relay (HTTP 409) - 21010: Invalid operations — must be a non-empty subset of "publish" and "subscribe" (HTTP 400) - 21011: Invalid relay name — name must not be empty (HTTP 400) - 21012: Token expiry too long — expires must be no more than 1 year out (HTTP 400) - 21013: Invalid upstream URL — must be an absolute moqt:// or https:// URL with a host (HTTP 400) - 21014: Config cannot be set on create — set it via PUT after the relay exists (HTTP 400)
  - `message` (`moq-relays-tokens-create.response.400.errors.message`; string, required)
- `messages` (`moq-relays-tokens-create.response.400.messages`; array of object, required)
- `success` (`moq-relays-tokens-create.response.400.success`; boolean, required)
  - example: `false`
- `result` (`moq-relays-tokens-create.response.400.result`; object, optional, nullable)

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

- `errors` (`moq-relays-tokens-create.response.404.errors`; array of object, required)
  - example: `[{"code":21007,"message":"A MoQ relay with this ID was not found."}]`
  - `code` (`moq-relays-tokens-create.response.404.errors.code`; integer, required) — Error codes: - 21001: Request body too large (HTTP 413) - 21002: Request body too small / missing name (HTTP 400) - 21003: Relay ID should be 32 hex characters (HTTP 400) - 21004: Failed to decode body — invalid JSON (HTTP 400) - 21005: Failed to read body (HTTP 400) - 21006: Unexpected server error (HTTP 500) - 21007: Relay not found (HTTP 404) - 21008: Relay limit exceeded for this account (HTTP 409) - 21009: Token limit reached — max 10 tokens per relay (HTTP 409) - 21010: Invalid operations — must be a non-empty subset of "publish" and "subscribe" (HTTP 400) - 21011: Invalid relay name — name must not be empty (HTTP 400) - 21012: Token expiry too long — expires must be no more than 1 year out (HTTP 400) - 21013: Invalid upstream URL — must be an absolute moqt:// or https:// URL with a host (HTTP 400) - 21014: Config cannot be set on create — set it via PUT after the relay exists (HTTP 400)
  - `message` (`moq-relays-tokens-create.response.404.errors.message`; string, required)
- `messages` (`moq-relays-tokens-create.response.404.messages`; array of object, required)
- `success` (`moq-relays-tokens-create.response.404.success`; boolean, required)
  - example: `false`
- `result` (`moq-relays-tokens-create.response.404.result`; object, optional, nullable)

### 409

Error 21009: Token limit reached (a relay may hold at most 10 tokens).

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

- `errors` (`moq-relays-tokens-create.response.409.errors`; array of object, required)
  - example: `[{"code":21007,"message":"A MoQ relay with this ID was not found."}]`
  - `code` (`moq-relays-tokens-create.response.409.errors.code`; integer, required) — Error codes: - 21001: Request body too large (HTTP 413) - 21002: Request body too small / missing name (HTTP 400) - 21003: Relay ID should be 32 hex characters (HTTP 400) - 21004: Failed to decode body — invalid JSON (HTTP 400) - 21005: Failed to read body (HTTP 400) - 21006: Unexpected server error (HTTP 500) - 21007: Relay not found (HTTP 404) - 21008: Relay limit exceeded for this account (HTTP 409) - 21009: Token limit reached — max 10 tokens per relay (HTTP 409) - 21010: Invalid operations — must be a non-empty subset of "publish" and "subscribe" (HTTP 400) - 21011: Invalid relay name — name must not be empty (HTTP 400) - 21012: Token expiry too long — expires must be no more than 1 year out (HTTP 400) - 21013: Invalid upstream URL — must be an absolute moqt:// or https:// URL with a host (HTTP 400) - 21014: Config cannot be set on create — set it via PUT after the relay exists (HTTP 400)
  - `message` (`moq-relays-tokens-create.response.409.errors.message`; string, required)
- `messages` (`moq-relays-tokens-create.response.409.messages`; array of object, required)
- `success` (`moq-relays-tokens-create.response.409.success`; boolean, required)
  - example: `false`
- `result` (`moq-relays-tokens-create.response.409.result`; object, optional, nullable)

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

- `errors` (`moq-relays-tokens-create.response.500.errors`; array of object, required)
  - example: `[{"code":21007,"message":"A MoQ relay with this ID was not found."}]`
  - `code` (`moq-relays-tokens-create.response.500.errors.code`; integer, required) — Error codes: - 21001: Request body too large (HTTP 413) - 21002: Request body too small / missing name (HTTP 400) - 21003: Relay ID should be 32 hex characters (HTTP 400) - 21004: Failed to decode body — invalid JSON (HTTP 400) - 21005: Failed to read body (HTTP 400) - 21006: Unexpected server error (HTTP 500) - 21007: Relay not found (HTTP 404) - 21008: Relay limit exceeded for this account (HTTP 409) - 21009: Token limit reached — max 10 tokens per relay (HTTP 409) - 21010: Invalid operations — must be a non-empty subset of "publish" and "subscribe" (HTTP 400) - 21011: Invalid relay name — name must not be empty (HTTP 400) - 21012: Token expiry too long — expires must be no more than 1 year out (HTTP 400) - 21013: Invalid upstream URL — must be an absolute moqt:// or https:// URL with a host (HTTP 400) - 21014: Config cannot be set on create — set it via PUT after the relay exists (HTTP 400)
  - `message` (`moq-relays-tokens-create.response.500.errors.message`; string, required)
- `messages` (`moq-relays-tokens-create.response.500.messages`; array of object, required)
- `success` (`moq-relays-tokens-create.response.500.success`; boolean, required)
  - example: `false`
- `result` (`moq-relays-tokens-create.response.500.result`; object, optional, nullable)


Source: https://docs.cf-api-docs.workers.dev/api/realtime/moq/relays/tokens/methods/create/index.md
