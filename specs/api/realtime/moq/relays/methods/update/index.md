---
title: "Update a relay"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a relay

Path: API Reference › Realtime › Moq › Relays

`PUT /accounts/{account_id}/moq/relays/{relay_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/moq/relays/{relay_id}`

Updates a relay's name and/or configuration. The relay ID goes in
the URL path — `PUT /accounts/{account_id}/moq/relays/{relay_id}` —
not the request body; there is no collection-level update endpoint.
This is also the only way to set a relay's config (config cannot be
set at create time). Partial updates: omitted fields are preserved;
config sub-objects replace as whole objects when present.

Accepted token permissions (at least one required): `MoQ Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`moq-relays-update.path.account_id`; string, required) — Cloudflare account identifier.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `relay_id` (`moq-relays-update.path.relay_id`; string, required) — Relay unique identifier (32 hex characters).
  - pattern: `^[0-9a-f]{32}$` · example: `"a1b2c3d4e5f67890a1b2c3d4e5f67890"`

## Request body

_Required._

- `config` (`moq-relays-update.config`; object, optional) — Relay configuration. All sub-objects use whole-object replacement when present; omitted sub-objects preserve the existing value.
  - `upstreams` (`moq-relays-update.config.upstreams`; object, optional) — Upstreams are external MOQT server publishers that a relay falls back to when it has no local publisher for a requested namespace/track.
    - `enabled` (`moq-relays-update.config.upstreams.enabled`; boolean, optional)
      - default: `false`
    - `upstreams` (`moq-relays-update.config.upstreams.upstreams`; array of object, optional) — Ordered list of upstream MOQT server publishers. Each entry is an object (not a bare string) so per-upstream configuration can be added in the future without another breaking change.
      - default: `[]`
      - `url` (`moq-relays-update.config.upstreams.upstreams.url`; string, required) — Upstream MOQT server publisher URL. Must be an absolute URL with a host and a scheme the relay can dial: moqt:// (raw QUIC) or https:// (WebTransport). Validated on update (PUT); rejected with 21013.
        - format: `uri`
- `name` (`moq-relays-update.name`; string, optional)

## Example request

```json
{
  "config": {
    "upstreams": {
      "enabled": false,
      "upstreams": []
    }
  },
  "name": "string"
}
```

## Code samples

### cf CLI

```cf
cf realtime moq relays update <relay-id>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/moq/relays/$RELAY_ID \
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

const relay = await client.moq.relays.update('a1b2c3d4e5f67890a1b2c3d4e5f67890', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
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
relay = client.moq.relays.update(
    relay_id="a1b2c3d4e5f67890a1b2c3d4e5f67890",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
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
  relay, err := client.MoQ.Relays.Update(
    context.TODO(),
    "a1b2c3d4e5f67890a1b2c3d4e5f67890",
    moq.RelayUpdateParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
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

### 200

Relay updated successfully.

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
    "modified": "2019-08-24T14:15:22Z",
    "name": "Production Live Stream",
    "status": "connected",
    "uid": "a1b2c3d4e5f67890a1b2c3d4e5f67890"
  }
}
```

- `errors` (`moq-relays-update.response.200.errors`; array of object, required)
  - `code` (`moq-relays-update.response.200.errors.code`; integer, optional)
  - `message` (`moq-relays-update.response.200.errors.message`; string, optional)
- `messages` (`moq-relays-update.response.200.messages`; array of object, required)
  - `code` (`moq-relays-update.response.200.messages.code`; integer, optional)
  - `message` (`moq-relays-update.response.200.messages.message`; string, optional)
- `success` (`moq-relays-update.response.200.success`; boolean, required)
  - example: `true`
- `result` (`moq-relays-update.response.200.result`; object, optional) — Full relay details (no tokens).
  - `config` (`moq-relays-update.response.200.result.config`; object, required) — Relay configuration. All sub-objects use whole-object replacement when present; omitted sub-objects preserve the existing value.
    - `upstreams` (`moq-relays-update.response.200.result.config.upstreams`; object, optional) — Upstreams are external MOQT server publishers that a relay falls back to when it has no local publisher for a requested namespace/track.
      - `enabled` (`moq-relays-update.response.200.result.config.upstreams.enabled`; boolean, optional)
        - default: `false`
      - `upstreams` (`moq-relays-update.response.200.result.config.upstreams.upstreams`; array of object, optional) — Ordered list of upstream MOQT server publishers. Each entry is an object (not a bare string) so per-upstream configuration can be added in the future without another breaking change.
        - default: `[]`
        - `url` (`moq-relays-update.response.200.result.config.upstreams.upstreams.url`; string, required) — Upstream MOQT server publisher URL. Must be an absolute URL with a host and a scheme the relay can dial: moqt:// (raw QUIC) or https:// (WebTransport). Validated on update (PUT); rejected with 21013.
          - format: `uri`
  - `created` (`moq-relays-update.response.200.result.created`; string, required)
    - format: `date-time`
  - `modified` (`moq-relays-update.response.200.result.modified`; string, required)
    - format: `date-time`
  - `name` (`moq-relays-update.response.200.result.name`; string, required)
    - example: `"Production Live Stream"`
  - `uid` (`moq-relays-update.response.200.result.uid`; string, required)
    - example: `"a1b2c3d4e5f67890a1b2c3d4e5f67890"`
  - `status` (`moq-relays-update.response.200.result.status`; string, optional) — "connected" when active, omitted otherwise.
    - one of `"connected"`

### 400

Bad request. Possible errors:
- 21003: Relay ID should be 32 hex characters
- 21004: Failed to decode body — invalid JSON
- 21011: Name must not be empty
- 21013: Invalid upstream URL — must be an absolute moqt:// or https:// URL with a host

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

- `errors` (`moq-relays-update.response.400.errors`; array of object, required)
  - example: `[{"code":21007,"message":"A MoQ relay with this ID was not found."}]`
  - `code` (`moq-relays-update.response.400.errors.code`; integer, required) — Error codes: - 21001: Request body too large (HTTP 413) - 21002: Request body too small / missing name (HTTP 400) - 21003: Relay ID should be 32 hex characters (HTTP 400) - 21004: Failed to decode body — invalid JSON (HTTP 400) - 21005: Failed to read body (HTTP 400) - 21006: Unexpected server error (HTTP 500) - 21007: Relay not found (HTTP 404) - 21008: Relay limit exceeded for this account (HTTP 409) - 21009: Token limit reached — max 10 tokens per relay (HTTP 409) - 21010: Invalid operations — must be a non-empty subset of "publish" and "subscribe" (HTTP 400) - 21011: Invalid relay name — name must not be empty (HTTP 400) - 21012: Token expiry too long — expires must be no more than 1 year out (HTTP 400) - 21013: Invalid upstream URL — must be an absolute moqt:// or https:// URL with a host (HTTP 400) - 21014: Config cannot be set on create — set it via PUT after the relay exists (HTTP 400)
  - `message` (`moq-relays-update.response.400.errors.message`; string, required)
- `messages` (`moq-relays-update.response.400.messages`; array of object, required)
- `success` (`moq-relays-update.response.400.success`; boolean, required)
  - example: `false`
- `result` (`moq-relays-update.response.400.result`; object, optional, nullable)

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

- `errors` (`moq-relays-update.response.404.errors`; array of object, required)
  - example: `[{"code":21007,"message":"A MoQ relay with this ID was not found."}]`
  - `code` (`moq-relays-update.response.404.errors.code`; integer, required) — Error codes: - 21001: Request body too large (HTTP 413) - 21002: Request body too small / missing name (HTTP 400) - 21003: Relay ID should be 32 hex characters (HTTP 400) - 21004: Failed to decode body — invalid JSON (HTTP 400) - 21005: Failed to read body (HTTP 400) - 21006: Unexpected server error (HTTP 500) - 21007: Relay not found (HTTP 404) - 21008: Relay limit exceeded for this account (HTTP 409) - 21009: Token limit reached — max 10 tokens per relay (HTTP 409) - 21010: Invalid operations — must be a non-empty subset of "publish" and "subscribe" (HTTP 400) - 21011: Invalid relay name — name must not be empty (HTTP 400) - 21012: Token expiry too long — expires must be no more than 1 year out (HTTP 400) - 21013: Invalid upstream URL — must be an absolute moqt:// or https:// URL with a host (HTTP 400) - 21014: Config cannot be set on create — set it via PUT after the relay exists (HTTP 400)
  - `message` (`moq-relays-update.response.404.errors.message`; string, required)
- `messages` (`moq-relays-update.response.404.messages`; array of object, required)
- `success` (`moq-relays-update.response.404.success`; boolean, required)
  - example: `false`
- `result` (`moq-relays-update.response.404.result`; object, optional, nullable)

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

- `errors` (`moq-relays-update.response.500.errors`; array of object, required)
  - example: `[{"code":21007,"message":"A MoQ relay with this ID was not found."}]`
  - `code` (`moq-relays-update.response.500.errors.code`; integer, required) — Error codes: - 21001: Request body too large (HTTP 413) - 21002: Request body too small / missing name (HTTP 400) - 21003: Relay ID should be 32 hex characters (HTTP 400) - 21004: Failed to decode body — invalid JSON (HTTP 400) - 21005: Failed to read body (HTTP 400) - 21006: Unexpected server error (HTTP 500) - 21007: Relay not found (HTTP 404) - 21008: Relay limit exceeded for this account (HTTP 409) - 21009: Token limit reached — max 10 tokens per relay (HTTP 409) - 21010: Invalid operations — must be a non-empty subset of "publish" and "subscribe" (HTTP 400) - 21011: Invalid relay name — name must not be empty (HTTP 400) - 21012: Token expiry too long — expires must be no more than 1 year out (HTTP 400) - 21013: Invalid upstream URL — must be an absolute moqt:// or https:// URL with a host (HTTP 400) - 21014: Config cannot be set on create — set it via PUT after the relay exists (HTTP 400)
  - `message` (`moq-relays-update.response.500.errors.message`; string, required)
- `messages` (`moq-relays-update.response.500.messages`; array of object, required)
- `success` (`moq-relays-update.response.500.success`; boolean, required)
  - example: `false`
- `result` (`moq-relays-update.response.500.result`; object, optional, nullable)


Source: https://docs.cf-api-docs.workers.dev/api/realtime/moq/relays/methods/update/index.md
