---
title: "Create a relay"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a relay

Path: API Reference › Realtime › Moq › Relays

`POST /accounts/{account_id}/moq/relays`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/moq/relays`

Provisions a new MoQ relay instance. Auto-creates a publish+subscribe
token and a subscribe-only token. Token values are included in the
response (shown once). Config is always set to defaults (upstreams
off) and cannot be supplied here — sending a non-empty `config` is
rejected (21014); `null` or `{}` is accepted as absent. Use PUT to
configure the relay after it exists.

Accepted token permissions (at least one required): `MoQ Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`moq-relays-create.path.account_id`; string, required) — Cloudflare account identifier.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `name` (`moq-relays-create.name`; string, required) — Human-readable name for the relay.
  - minLength: `1` · example: `"Production Live Stream"`

## Example request

```json
{
  "name": "Production Live Stream"
}
```

## Code samples

### cf CLI

```cf
cf realtime moq relays create \
    --name <name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/moq/relays \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"Production Live Stream"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const relay = await client.moq.relays.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  name: 'Production Live Stream',
});

console.log(relay.uid);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
relay = client.moq.relays.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    name="Production Live Stream",
)
print(relay.uid)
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
  relay, err := client.MoQ.Relays.New(context.TODO(), moq.RelayNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Name: cloudflare.F("Production Live Stream"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", relay.UID)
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

### 201

Relay created successfully.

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
    "config": {
      "upstreams": {
        "enabled": false,
        "upstreams": []
      }
    },
    "created": "2019-08-24T14:15:22Z",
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
    ],
    "modified": "2019-08-24T14:15:22Z",
    "name": "Production Live Stream",
    "uid": "a1b2c3d4e5f67890a1b2c3d4e5f67890"
  }
}
```

- `errors` (`moq-relays-create.response.201.errors`; array of object, required)
  - `code` (`moq-relays-create.response.201.errors.code`; integer, optional)
  - `message` (`moq-relays-create.response.201.errors.message`; string, optional)
- `messages` (`moq-relays-create.response.201.messages`; array of object, required)
  - `code` (`moq-relays-create.response.201.messages.code`; integer, optional)
  - `message` (`moq-relays-create.response.201.messages.message`; string, optional)
- `success` (`moq-relays-create.response.201.success`; boolean, required)
  - example: `true`
- `result` (`moq-relays-create.response.201.result`; object, optional) — Relay with its auto-created default token pair (one full-access [publish, subscribe] and one [subscribe]-only), each with its one-time secret, wrapped in the issuers envelope.
  - `config` (`moq-relays-create.response.201.result.config`; object, required) — Relay configuration. All sub-objects use whole-object replacement when present; omitted sub-objects preserve the existing value.
    - `upstreams` (`moq-relays-create.response.201.result.config.upstreams`; object, optional) — Upstreams are external MOQT server publishers that a relay falls back to when it has no local publisher for a requested namespace/track.
      - `enabled` (`moq-relays-create.response.201.result.config.upstreams.enabled`; boolean, optional)
        - default: `false`
      - `upstreams` (`moq-relays-create.response.201.result.config.upstreams.upstreams`; array of object, optional) — Ordered list of upstream MOQT server publishers. Each entry is an object (not a bare string) so per-upstream configuration can be added in the future without another breaking change.
        - default: `[]`
        - `url` (`moq-relays-create.response.201.result.config.upstreams.upstreams.url`; string, required) — Upstream MOQT server publisher URL. Must be an absolute URL with a host and a scheme the relay can dial: moqt:// (raw QUIC) or https:// (WebTransport). Validated on update (PUT); rejected with 21013.
          - format: `uri`
  - `created` (`moq-relays-create.response.201.result.created`; string, required)
    - format: `date-time`
  - `issuers` (`moq-relays-create.response.201.result.issuers`; array of moq\_issuer, required) — Token collection (discriminated union on `type`). On create this holds the auto-created default pair, each including its one-time secret.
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
  - `modified` (`moq-relays-create.response.201.result.modified`; string, required)
    - format: `date-time`
  - `name` (`moq-relays-create.response.201.result.name`; string, required)
    - example: `"Production Live Stream"`
  - `uid` (`moq-relays-create.response.201.result.uid`; string, required) — Server-generated unique identifier (32 hex chars).
    - example: `"a1b2c3d4e5f67890a1b2c3d4e5f67890"`

### 400

Bad request. Possible errors:
- 21002: Request body too small
- 21004: Failed to decode body (invalid JSON)
- 21011: Invalid relay name (must not be empty)
- 21014: Config cannot be set on create (set it via PUT after the relay exists)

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

- `errors` (`moq-relays-create.response.400.errors`; array of object, required)
  - example: `[{"code":21007,"message":"A MoQ relay with this ID was not found."}]`
  - `code` (`moq-relays-create.response.400.errors.code`; integer, required) — Error codes: - 21001: Request body too large (HTTP 413) - 21002: Request body too small / missing name (HTTP 400) - 21003: Relay ID should be 32 hex characters (HTTP 400) - 21004: Failed to decode body — invalid JSON (HTTP 400) - 21005: Failed to read body (HTTP 400) - 21006: Unexpected server error (HTTP 500) - 21007: Relay not found (HTTP 404) - 21008: Relay limit exceeded for this account (HTTP 409) - 21009: Token limit reached — max 10 tokens per relay (HTTP 409) - 21010: Invalid operations — must be a non-empty subset of "publish" and "subscribe" (HTTP 400) - 21011: Invalid relay name — name must not be empty (HTTP 400) - 21012: Token expiry too long — expires must be no more than 1 year out (HTTP 400) - 21013: Invalid upstream URL — must be an absolute moqt:// or https:// URL with a host (HTTP 400) - 21014: Config cannot be set on create — set it via PUT after the relay exists (HTTP 400)
  - `message` (`moq-relays-create.response.400.errors.message`; string, required)
- `messages` (`moq-relays-create.response.400.messages`; array of object, required)
- `success` (`moq-relays-create.response.400.success`; boolean, required)
  - example: `false`
- `result` (`moq-relays-create.response.400.result`; object, optional, nullable)

### 409

Error 21008: Relay limit exceeded for this account.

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

- `errors` (`moq-relays-create.response.409.errors`; array of object, required)
  - example: `[{"code":21007,"message":"A MoQ relay with this ID was not found."}]`
  - `code` (`moq-relays-create.response.409.errors.code`; integer, required) — Error codes: - 21001: Request body too large (HTTP 413) - 21002: Request body too small / missing name (HTTP 400) - 21003: Relay ID should be 32 hex characters (HTTP 400) - 21004: Failed to decode body — invalid JSON (HTTP 400) - 21005: Failed to read body (HTTP 400) - 21006: Unexpected server error (HTTP 500) - 21007: Relay not found (HTTP 404) - 21008: Relay limit exceeded for this account (HTTP 409) - 21009: Token limit reached — max 10 tokens per relay (HTTP 409) - 21010: Invalid operations — must be a non-empty subset of "publish" and "subscribe" (HTTP 400) - 21011: Invalid relay name — name must not be empty (HTTP 400) - 21012: Token expiry too long — expires must be no more than 1 year out (HTTP 400) - 21013: Invalid upstream URL — must be an absolute moqt:// or https:// URL with a host (HTTP 400) - 21014: Config cannot be set on create — set it via PUT after the relay exists (HTTP 400)
  - `message` (`moq-relays-create.response.409.errors.message`; string, required)
- `messages` (`moq-relays-create.response.409.messages`; array of object, required)
- `success` (`moq-relays-create.response.409.success`; boolean, required)
  - example: `false`
- `result` (`moq-relays-create.response.409.result`; object, optional, nullable)

### 413

Error 21001: Request body too large.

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

- `errors` (`moq-relays-create.response.413.errors`; array of object, required)
  - example: `[{"code":21007,"message":"A MoQ relay with this ID was not found."}]`
  - `code` (`moq-relays-create.response.413.errors.code`; integer, required) — Error codes: - 21001: Request body too large (HTTP 413) - 21002: Request body too small / missing name (HTTP 400) - 21003: Relay ID should be 32 hex characters (HTTP 400) - 21004: Failed to decode body — invalid JSON (HTTP 400) - 21005: Failed to read body (HTTP 400) - 21006: Unexpected server error (HTTP 500) - 21007: Relay not found (HTTP 404) - 21008: Relay limit exceeded for this account (HTTP 409) - 21009: Token limit reached — max 10 tokens per relay (HTTP 409) - 21010: Invalid operations — must be a non-empty subset of "publish" and "subscribe" (HTTP 400) - 21011: Invalid relay name — name must not be empty (HTTP 400) - 21012: Token expiry too long — expires must be no more than 1 year out (HTTP 400) - 21013: Invalid upstream URL — must be an absolute moqt:// or https:// URL with a host (HTTP 400) - 21014: Config cannot be set on create — set it via PUT after the relay exists (HTTP 400)
  - `message` (`moq-relays-create.response.413.errors.message`; string, required)
- `messages` (`moq-relays-create.response.413.messages`; array of object, required)
- `success` (`moq-relays-create.response.413.success`; boolean, required)
  - example: `false`
- `result` (`moq-relays-create.response.413.result`; object, optional, nullable)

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

- `errors` (`moq-relays-create.response.500.errors`; array of object, required)
  - example: `[{"code":21007,"message":"A MoQ relay with this ID was not found."}]`
  - `code` (`moq-relays-create.response.500.errors.code`; integer, required) — Error codes: - 21001: Request body too large (HTTP 413) - 21002: Request body too small / missing name (HTTP 400) - 21003: Relay ID should be 32 hex characters (HTTP 400) - 21004: Failed to decode body — invalid JSON (HTTP 400) - 21005: Failed to read body (HTTP 400) - 21006: Unexpected server error (HTTP 500) - 21007: Relay not found (HTTP 404) - 21008: Relay limit exceeded for this account (HTTP 409) - 21009: Token limit reached — max 10 tokens per relay (HTTP 409) - 21010: Invalid operations — must be a non-empty subset of "publish" and "subscribe" (HTTP 400) - 21011: Invalid relay name — name must not be empty (HTTP 400) - 21012: Token expiry too long — expires must be no more than 1 year out (HTTP 400) - 21013: Invalid upstream URL — must be an absolute moqt:// or https:// URL with a host (HTTP 400) - 21014: Config cannot be set on create — set it via PUT after the relay exists (HTTP 400)
  - `message` (`moq-relays-create.response.500.errors.message`; string, required)
- `messages` (`moq-relays-create.response.500.messages`; array of object, required)
- `success` (`moq-relays-create.response.500.success`; boolean, required)
  - example: `false`
- `result` (`moq-relays-create.response.500.result`; object, optional, nullable)


Source: https://docs.cf-api-docs.workers.dev/api/realtime/moq/relays/methods/create/index.md
