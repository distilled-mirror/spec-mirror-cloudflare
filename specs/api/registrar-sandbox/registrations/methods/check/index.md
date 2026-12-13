---
title: "Check domain availability"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Check domain availability

Path: API Reference › Registrar Sandbox › Registrations

`POST /accounts/{account_id}/registrar-sandbox/domain-check`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/registrar-sandbox/domain-check`

Performs real-time, authoritative availability checks directly against domain
registries. Use this endpoint to verify a domain is available before attempting
registration via `POST /registrations`.

**Important:** Unlike the Search endpoint, these results are authoritative and
reflect current registry status. Always check availability immediately before
registration as domain status can change rapidly.

**Note:** This endpoint uses POST to accept a list of domains in the request
body. It is a read-only operation — it does not create, modify, or reserve
any domains.

### Extension support

Only domains on extensions supported for programmatic registration by this API
can be registered. If you check a domain on an unsupported extension, the response
will include `registrable: false` with a `reason` field explaining why:

- `extension_not_supported_via_api` — Cloudflare Registrar supports this extension
  in the dashboard, but it is not yet available for programmatic registration via
  this API. Register via `https://dash.cloudflare.com/{account_id}/domains/registrations` instead.
- `extension_not_supported` — This extension is not supported by Cloudflare
  Registrar.
- `extension_disallows_registration` — The extension's registry has temporarily
  or permanently frozen new registrations. No registrar can register domains on
  this extension at this time.
- `domain_premium` — The domain is premium priced. Premium registration is not
  currently supported by this API.
- `domain_unavailable` — The domain is already registered, reserved, or otherwise
  not available for registration on a supported extension.

The `reason` field is only present when `registrable` is `false`.

### Behavior
- Maximum 20 domains per request
- Pricing is only returned for domains where `registrable: true`
- Results are not cached; each request queries the registry

### Workflow
1. Call this endpoint with domains the user wants to register.
2. For each domain where `registrable: true`, present pricing to the user.
3. If `tier: premium`, note that premium registration is not currently
   supported by this API and do not proceed to `POST /registrations`.
4. Proceed to `POST /registrations` only for supported non-premium domains.

Accepted token permissions (at least one required): `Registrar Sandbox Domains Read`, `Registrar Sandbox Domains Admin`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`sandbox-registrar-domain-discovery-check.path.account_id`; string, required) — Cloudflare account ID. Required for all Registrar API operations.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

List of fully qualified domain names (FQDNs) to check. Each domain must include the extension (e.g., "example.com", not "example").

- `domains` (`sandbox-registrar-domain-discovery-check.domains`; array of string, required) — List of fully qualified domain names (FQDNs) to check for availability. Each domain must include the extension. - Minimum: 1 domain. - Maximum: 20 domains per request. - The response returns domains on unsupported extensions with `registrable: false` and a `reason` field. - The response may omit malformed domain names (e.g., names missing an extension).
  - example: `["example.com","example.net"]`

## Example requests

### Bulk check across domain extensions

Check the same name across multiple supported extensions.

```json
{
  "domains": [
    "myawesomebrand.com",
    "myawesomebrand.net",
    "myawesomebrand.org",
    "myawesomebrand.app",
    "myawesomebrand.dev"
  ]
}
```

### Check multiple domains

```json
{
  "domains": [
    "example.com",
    "example.net",
    "mycompany.dev"
  ]
}
```

### Check single domain

```json
{
  "domains": [
    "example.com"
  ]
}
```

## Code samples

### cf CLI

```cf
cf registrar-sandbox registrations check <domains>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/registrar-sandbox/domain-check \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"domains":["myawesomebrand.com","myawesomebrand.net","myawesomebrand.org","myawesomebrand.app","myawesomebrand.dev"]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.registrarSandbox.check({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  domains: [
    'myawesomebrand.com',
    'myawesomebrand.net',
    'myawesomebrand.org',
    'myawesomebrand.app',
    'myawesomebrand.dev',
  ],
});

console.log(response.domains);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.registrar_sandbox.check(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    domains=["myawesomebrand.com", "myawesomebrand.net", "myawesomebrand.org", "myawesomebrand.app", "myawesomebrand.dev"],
)
print(response.domains)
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
  response, err := client.RegistrarSandbox.Check(context.TODO(), registrar_sandbox.RegistrarSandboxCheckParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Domains: cloudflare.F([]string{"myawesomebrand.com", "myawesomebrand.net", "myawesomebrand.org", "myawesomebrand.app", "myawesomebrand.dev"}),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Domains)
}

```

## Responses

### 200

Successfully returned availability results. Each requested domain appears in the `domains` array with its current availability status and pricing (if available).

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "domains": [
      {
        "name": "xq7mz9brand.com",
        "pricing": {
          "currency": "USD",
          "registration_cost": "8.57",
          "renewal_cost": "8.57"
        },
        "registrable": true,
        "tier": "standard"
      },
      {
        "name": "xq7mz9brand.net",
        "pricing": {
          "currency": "USD",
          "registration_cost": "9.95",
          "renewal_cost": "9.95"
        },
        "registrable": true,
        "tier": "standard"
      }
    ]
  },
  "success": true
}
```

- `errors` (`sandbox-registrar-domain-discovery-check.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`sandbox-registrar-domain-discovery-check.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`sandbox-registrar-domain-discovery-check.response.200.errors.message`; string, required)
  - `source` (`sandbox-registrar-domain-discovery-check.response.200.errors.source`; object, optional) — Location of the invalid value that caused the error.
    - `pointer` (`sandbox-registrar-domain-discovery-check.response.200.errors.source.pointer`; string, required) — JSON Pointer to the invalid or missing request value.
- `messages` (`sandbox-registrar-domain-discovery-check.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`sandbox-registrar-domain-discovery-check.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`sandbox-registrar-domain-discovery-check.response.200.messages.message`; string, required)
  - `source` (`sandbox-registrar-domain-discovery-check.response.200.messages.source`; object, optional) — Location of the invalid value that caused the error.
    - `pointer` (`sandbox-registrar-domain-discovery-check.response.200.messages.source.pointer`; string, required) — JSON Pointer to the invalid or missing request value.
- `result` (`sandbox-registrar-domain-discovery-check.response.200.result`; object, required) — Contains the availability check results.
  - `domains` (`sandbox-registrar-domain-discovery-check.response.200.result.domains`; array of object, required) — Array of domain availability results. Results for unsupported extensions contain `registrable: false` and a `reason` field. The response may omit malformed domain names.
    - `name` (`sandbox-registrar-domain-discovery-check.response.200.result.domains.name`; string, required) — The fully qualified domain name (FQDN) in punycode format for internationalized domain names (IDNs).
      - example: `"example.com"`
    - `registrable` (`sandbox-registrar-domain-discovery-check.response.200.result.domains.registrable`; boolean, required) — Indicates programmatic registration eligibility according to a real-time registry check. - `true`: The domain is available for registration. The response includes the `pricing` object. - `false`: A restriction prevents registration. See the `reason` field for details. Some results, such as premium domains, may still include `tier`.
      - example: `true`
    - `pricing` (`sandbox-registrar-domain-discovery-check.response.200.result.domains.pricing`; object, optional) — Provides annual pricing information for a given domain. The API returns all per-year prices as strings to preserve decimal precision. `renewal_cost` and `registration_cost` or `transfer_cost` are frequently the same value, but may differ due to premium rates for certain domains. For a multi-year operations, the operation's cost applies to the first year and `renewal_cost` applies to each subsequent year. The values reflect the current registry rate, which can change over time.
      - `currency` (`sandbox-registrar-domain-discovery-check.response.200.result.domains.pricing.currency`; string, required) — ISO-4217 currency code for the prices (e.g., "USD", "EUR", "GBP").
        - example: `"USD"`
      - `renewal_cost` (`sandbox-registrar-domain-discovery-check.response.200.result.domains.pricing.renewal_cost`; string, required) — Per-year renewal cost for this domain. Applied to each year beyond the first year of a multi-year registration, and to each annual auto-renewal thereafter. May differ from `registration_cost`, especially for premium domains where initial registration often costs more than renewals.
        - example: `"8.57"`
      - `registration_cost` (`sandbox-registrar-domain-discovery-check.response.200.result.domains.pricing.registration_cost`; string, required) — The first-year cost to register this domain.
        - example: `"8.57"`
    - `reason` (`sandbox-registrar-domain-discovery-check.response.200.result.domains.reason`; string, optional) — Appears only when `registrable` is `false` and explains the result. - `extension_not_supported_via_api`: Cloudflare Registrar supports this extension in the dashboard but currently excludes it from programmatic registration through this API. The user can register via `https://dash.cloudflare.com/{account_id}/domains/registrations`. - `extension_not_supported`: Cloudflare Registrar excludes this extension entirely. - `extension_disallows_registration`: The extension's registry temporarily or permanently freezes new registrations. Registrars currently cannot register domains on this extension. - `domain_premium`: The domain carries premium pricing. This API currently supports standard registrations only. - `domain_unavailable`: An existing registration, reservation, or other registry restriction makes the domain unavailable on a supported extension.
      - one of `"extension_not_supported_via_api"`, `"extension_not_supported"`, `"extension_disallows_registration"`, `"domain_premium"`, `"domain_unavailable"` · example: `"domain_unavailable"`
    - `tier` (`sandbox-registrar-domain-discovery-check.response.200.result.domains.tier`; string, optional) — The pricing tier for this domain. A `registrable` value of `true` always includes this field, which defaults to `standard` for most domains. A `registrable` value of `false` may omit it. - `standard`: Standard registry pricing. - `premium`: Premium domain with higher pricing from the registry.
      - one of `"standard"`, `"premium"` · example: `"standard"`
- `success` (`sandbox-registrar-domain-discovery-check.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 400

Invalid request parameters.
Common causes include:
- Empty `domains` array.
- More than 20 domains per request.
- Malformed request body.
- Zero valid domains after validation.

#### Example

```json
{
  "errors": [
    {
      "code": 1006,
      "message": "domains array must contain at least one domain"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`sandbox-registrar-domain-discovery-check.response.400.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`sandbox-registrar-domain-discovery-check.response.400.messages`; array of object, required)
  - example: `[]`
- `result` (`sandbox-registrar-domain-discovery-check.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`sandbox-registrar-domain-discovery-check.response.400.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/registrar-sandbox/registrations/methods/check/index.md
