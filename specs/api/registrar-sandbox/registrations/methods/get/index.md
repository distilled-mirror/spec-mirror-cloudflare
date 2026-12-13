---
title: "Get Registration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Registration

Path: API Reference › Registrar Sandbox › Registrations

`GET /accounts/{account_id}/registrar-sandbox/registrations/{domain_name}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/registrar-sandbox/registrations/{domain_name}`

Returns the current state of a domain registration.

This is the canonical read endpoint for a domain you own. It returns
the full registration resource including current settings and expiration.
When the registration resource is ready, both `created_at` and `expires_at`
are present in the response.

Accepted token permissions (at least one required): `Registrar Sandbox Domains Read`, `Registrar Sandbox Domains Admin`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`sandbox-registrar-domain-registration-get.path.account_id`; string, required) — Cloudflare account ID.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `domain_name` (`sandbox-registrar-domain-registration-get.path.domain_name`; string, required) — Domain name to retrieve.
  - example: `"example.com"`

## Code samples

### cf CLI

```cf
cf registrar-sandbox registrations get <domain-name>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/registrar-sandbox/registrations/$DOMAIN_NAME \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const registration = await client.registrarSandbox.registrations.get('example.com', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(registration.auto_renew);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
registration = client.registrar_sandbox.registrations.get(
    domain_name="example.com",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(registration.auto_renew)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/registrar_sandbox"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  registration, err := client.RegistrarSandbox.Registrations.Get(
    context.TODO(),
    "example.com",
    registrar_sandbox.RegistrationGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", registration.AutoRenew)
}

```

## Responses

### 200

Registration details.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "auto_renew": true,
    "created_at": "2025-01-15T10:00:00Z",
    "domain_name": "example.com",
    "expires_at": "2026-01-15T10:00:00Z",
    "locked": true,
    "privacy_mode": "redaction",
    "status": "active"
  },
  "success": true
}
```

- `errors` (`sandbox-registrar-domain-registration-get.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`sandbox-registrar-domain-registration-get.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`sandbox-registrar-domain-registration-get.response.200.errors.message`; string, required)
  - `source` (`sandbox-registrar-domain-registration-get.response.200.errors.source`; object, optional) — Location of the invalid value that caused the error.
    - `pointer` (`sandbox-registrar-domain-registration-get.response.200.errors.source.pointer`; string, required) — JSON Pointer to the invalid or missing request value.
- `messages` (`sandbox-registrar-domain-registration-get.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`sandbox-registrar-domain-registration-get.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`sandbox-registrar-domain-registration-get.response.200.messages.message`; string, required)
  - `source` (`sandbox-registrar-domain-registration-get.response.200.messages.source`; object, optional) — Location of the invalid value that caused the error.
    - `pointer` (`sandbox-registrar-domain-registration-get.response.200.messages.source.pointer`; string, required) — JSON Pointer to the invalid or missing request value.
- `result` (`sandbox-registrar-domain-registration-get.response.200.result`; object, required) — A domain registration resource representing the current state of a registered domain.
  - `auto_renew` (`sandbox-registrar-domain-registration-get.response.200.result.auto_renew`; boolean, required) — Whether automatic renewal occurs before expiration.
    - example: `true`
  - `created_at` (`sandbox-registrar-domain-registration-get.response.200.result.created_at`; string, required) — When the domain was registered. Present when the registration resource exists.
    - format: `date-time` · example: `"2025-01-15T10:00:00Z"`
  - `domain_name` (`sandbox-registrar-domain-registration-get.response.200.result.domain_name`; string, required) — Provides a fully qualified domain name (FQDN), including the extension (e.g., `example.com`, `mybrand.app`). The domain name uniquely identifies a registration. Cloudflare permits only one registration per domain, making the domain name a natural idempotency key for registration requests.
    - example: `"example.com"`
  - `expires_at` (`sandbox-registrar-domain-registration-get.response.200.result.expires_at`; string, required, nullable) — When the domain registration expires. Ready registrations include this value; only `registration_pending` and `transfer_pending` may return null.
    - format: `date-time` · example: `"2026-01-15T10:00:00Z"`
  - `locked` (`sandbox-registrar-domain-registration-get.response.200.result.locked`; boolean, required) — Whether the domain is locked for transfer.
    - example: `true`
  - `privacy_mode` (`sandbox-registrar-domain-registration-get.response.200.result.privacy_mode`; string, required) — Current WHOIS privacy mode for the registration.
    - one of `"off"`, `"redaction"` · example: `"redaction"`
  - `status` (`sandbox-registrar-domain-registration-get.response.200.result.status`; string, required) — Current registration status. - `active`: The domain operates with an active registration. - `registration_pending`: Registration remains in progress. - `transfer_pending`: Domain transfer is in progress. - `expired`: The domain registration expired. - `suspended`: The registry suspended the domain. - `redemption_period`: The domain entered the redemption grace period. - `pending_delete`: The registry scheduled the domain for deletion.
    - one of `"active"`, `"registration_pending"`, `"transfer_pending"`, `"expired"`, `"suspended"`, `"redemption_period"`, `"pending_delete"` · example: `"active"`
- `success` (`sandbox-registrar-domain-registration-get.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Get registration failure.

#### Example

```json
{
  "errors": [
    {
      "code": 10000,
      "message": "Domain not found"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`sandbox-registrar-domain-registration-get.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`sandbox-registrar-domain-registration-get.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`sandbox-registrar-domain-registration-get.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`sandbox-registrar-domain-registration-get.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/registrar-sandbox/registrations/methods/get/index.md
