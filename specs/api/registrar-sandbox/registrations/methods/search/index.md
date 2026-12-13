---
title: "Search for available domains"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Search for available domains

Path: API Reference › Registrar Sandbox › Registrations

`GET /accounts/{account_id}/registrar-sandbox/domain-search`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/registrar-sandbox/domain-search`

Searches for domain name suggestions based on a keyword, phrase, or partial domain name.
Returns a list of potentially available domains with pricing information.

**Important:** Results are non-authoritative and based on cached data. Always use the
`/domain-check` endpoint to verify real-time availability before attempting registration.

Suggestions are scoped to extensions supported for programmatic registration
via this API (`POST /registrations`). Domains on unsupported extensions will
not appear in results, even if they are available at the registry level.

### Use cases
- Brand name discovery (e.g., "acme corp" → acmecorp.com, acmecorp.dev)
- Keyword-based suggestions (e.g., "coffee shop" → coffeeshop.com, mycoffeeshop.net)
- Alternative extension discovery (e.g., "example.com" → example.com, example.app, example.xyz)

### Workflow
1. Call this endpoint with a keyword or domain name.
2. Present suggestions to the user.
3. Call `/domain-check` with the user's chosen domains to confirm real-time availability and pricing.
4. Proceed to `POST /registrations` only for supported non-premium domains
   where the Check response returns `registrable: true`.

**Note:** Searching with just a domain extension (e.g., "com" or ".app") is not supported. Provide a keyword or domain name.

Accepted token permissions (at least one required): `Registrar Sandbox Domains Read`, `Registrar Sandbox Domains Admin`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`sandbox-registrar-domain-discovery-search.path.account_id`; string, required) — Cloudflare account ID. Required for all Registrar API operations.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `q` (`sandbox-registrar-domain-discovery-search.query.q`; string, required) — The search term to find domain suggestions. Accepts keywords, phrases, or full domain names. - Phrases: "coffee shop" returns coffeeshop.com, mycoffeeshop.net, etc. - Domain names: "example.com" returns example.com and variations across extensions
  - maxLength: `100` · minLength: `1` · example: `"coffee shop"`
- `extensions` (`sandbox-registrar-domain-discovery-search.query.extensions`; array of string, optional) — Limits results to specific domain extensions from the supported set. If not specified, returns results across all supported extensions. Extensions not in the supported set are silently ignored.
  - example: `["com","net","org"]`
- `limit` (`sandbox-registrar-domain-discovery-search.query.limit`; integer, optional) — Maximum number of domain suggestions to return. Defaults to 20 if not specified.
  - maximum: `50` · minimum: `1` · default: `20` · example: `20`

## Code samples

### cf CLI

```cf
cf registrar-sandbox registrations search \
    --query <query>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/registrar-sandbox/domain-search \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "q=$Q"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.registrarSandbox.search({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  q: 'x',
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
response = client.registrar_sandbox.search(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    q="x",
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
  response, err := client.RegistrarSandbox.Search(context.TODO(), registrar_sandbox.RegistrarSandboxSearchParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Q: cloudflare.F("x"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Domains)
}

```

## Responses

### 200

Successfully returned domain search results.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "domains": [
      {
        "name": "acmecorp.com",
        "pricing": {
          "currency": "USD",
          "registration_cost": "8.57",
          "renewal_cost": "8.57"
        },
        "registrable": true,
        "tier": "standard"
      },
      {
        "name": "acmecorp.dev",
        "pricing": {
          "currency": "USD",
          "registration_cost": "10.11",
          "renewal_cost": "10.11"
        },
        "registrable": true,
        "tier": "standard"
      },
      {
        "name": "acmecorp.app",
        "pricing": {
          "currency": "USD",
          "registration_cost": "11.00",
          "renewal_cost": "11.00"
        },
        "registrable": true,
        "tier": "standard"
      }
    ]
  },
  "success": true
}
```

- `errors` (`sandbox-registrar-domain-discovery-search.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`sandbox-registrar-domain-discovery-search.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`sandbox-registrar-domain-discovery-search.response.200.errors.message`; string, required)
  - `source` (`sandbox-registrar-domain-discovery-search.response.200.errors.source`; object, optional) — Location of the invalid value that caused the error.
    - `pointer` (`sandbox-registrar-domain-discovery-search.response.200.errors.source.pointer`; string, required) — JSON Pointer to the invalid or missing request value.
- `messages` (`sandbox-registrar-domain-discovery-search.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`sandbox-registrar-domain-discovery-search.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`sandbox-registrar-domain-discovery-search.response.200.messages.message`; string, required)
  - `source` (`sandbox-registrar-domain-discovery-search.response.200.messages.source`; object, optional) — Location of the invalid value that caused the error.
    - `pointer` (`sandbox-registrar-domain-discovery-search.response.200.messages.source.pointer`; string, required) — JSON Pointer to the invalid or missing request value.
- `result` (`sandbox-registrar-domain-discovery-search.response.200.result`; object, required) — Contains the search results.
  - `domains` (`sandbox-registrar-domain-discovery-search.response.200.result.domains`; array of object, required) — Lists domain suggestions in relevance order. An empty array indicates that the search criteria matched zero domains.
    - `name` (`sandbox-registrar-domain-discovery-search.response.200.result.domains.name`; string, required) — The fully qualified domain name (FQDN) in punycode format for internationalized domain names (IDNs).
      - example: `"example.com"`
    - `registrable` (`sandbox-registrar-domain-discovery-search.response.200.result.domains.registrable`; boolean, required) — Indicates domain availability according to potentially stale, non-authoritative search data. - `true`: The domain appears available. Use POST /domain-check to confirm before registration. - `false`: Search results mark the domain ineligible for registration through this API. See `reason` for details.
      - example: `true`
    - `pricing` (`sandbox-registrar-domain-discovery-search.response.200.result.domains.pricing`; object, optional) — Provides annual pricing information for a given domain. The API returns all per-year prices as strings to preserve decimal precision. `renewal_cost` and `registration_cost` or `transfer_cost` are frequently the same value, but may differ due to premium rates for certain domains. For a multi-year operations, the operation's cost applies to the first year and `renewal_cost` applies to each subsequent year. The values reflect the current registry rate, which can change over time.
      - `currency` (`sandbox-registrar-domain-discovery-search.response.200.result.domains.pricing.currency`; string, required) — ISO-4217 currency code for the prices (e.g., "USD", "EUR", "GBP").
        - example: `"USD"`
      - `renewal_cost` (`sandbox-registrar-domain-discovery-search.response.200.result.domains.pricing.renewal_cost`; string, required) — Per-year renewal cost for this domain. Applied to each year beyond the first year of a multi-year registration, and to each annual auto-renewal thereafter. May differ from `registration_cost`, especially for premium domains where initial registration often costs more than renewals.
        - example: `"8.57"`
      - `registration_cost` (`sandbox-registrar-domain-discovery-search.response.200.result.domains.pricing.registration_cost`; string, required) — The first-year cost to register this domain.
        - example: `"8.57"`
    - `reason` (`sandbox-registrar-domain-discovery-search.response.200.result.domains.reason`; string, optional) — Appears only when `registrable` is `false` and explains the advisory search result. Use POST /domain-check for authoritative status. - `extension_not_supported_via_api`: Cloudflare Registrar supports this extension in the dashboard but currently excludes it from programmatic registration through this API. - `extension_not_supported`: Cloudflare Registrar excludes this extension entirely. - `extension_disallows_registration`: The extension's registry temporarily or permanently freezes new registrations. - `domain_premium`: The domain carries premium pricing. This API currently supports standard registrations only. - `domain_unavailable`: The domain appears unavailable.
      - one of `"extension_not_supported_via_api"`, `"extension_not_supported"`, `"extension_disallows_registration"`, `"domain_premium"`, `"domain_unavailable"` · example: `"domain_unavailable"`
    - `tier` (`sandbox-registrar-domain-discovery-search.response.200.result.domains.tier`; string, optional) — The pricing tier for this domain. A `registrable` value of `true` always includes this field, which defaults to `standard` for most domains. A `registrable` value of `false` may omit it. - `standard`: Standard registry pricing. - `premium`: Premium domain with higher pricing from the registry.
      - one of `"standard"`, `"premium"` · example: `"standard"`
- `success` (`sandbox-registrar-domain-discovery-search.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 400

Invalid request parameters.
Common causes include:
- Missing required `q` parameter.
- Query exceeds 100 character limit.
- Invalid extension format.

#### Example

```json
{
  "errors": [
    {
      "code": 1002,
      "message": "Parameter q exceeds maximum length of 100 characters"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`sandbox-registrar-domain-discovery-search.response.400.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`sandbox-registrar-domain-discovery-search.response.400.messages`; array of object, required)
  - example: `[]`
- `result` (`sandbox-registrar-domain-discovery-search.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`sandbox-registrar-domain-discovery-search.response.400.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/registrar-sandbox/registrations/methods/search/index.md
