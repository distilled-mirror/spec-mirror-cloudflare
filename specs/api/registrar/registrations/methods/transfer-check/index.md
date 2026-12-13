---
title: "Check domain transfer eligibility"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Check domain transfer eligibility

Path: API Reference › Registrar › Registrations

`POST /accounts/{account_id}/registrar/domain-transfer-check`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/registrar/domain-transfer-check`

Performs real-time, authoritative eligibility checks directly against needed requirements.
Use this endpoint to verify a domain is available before
attempting a transfer via `POST /registrations/:domain_name/transfer-in`.

**Note:** This endpoint uses POST to accept a list of domains in the request
body. It is a read-only operation — it does not create, modify, or reserve
any domains.

#### Behavior
- Maximum 10 domains per request
- Pricing is only returned for domains where `transferable: true`
- Results are not cached; each request queries the registry & other needed upstreams

### Extension Support

All `.uk` extensions (`.uk`, `.co.uk`, etc) do not support auth codes. As such,
Cloudflare will ignore the `auth_code` section of this request for `.uk` domains.

This means that a `.uk` domain depends on public data to obtain domain information,
so it might be a few minutes outdated.

#### Workflow
1. Call this endpoint with domains the user wants to transfer.
2. For each domain where `transferable: true`, present pricing to the user.
3. For each domain where `transferable: false`, present reasons to the user
4. Proceed to `POST /registrations/:domain_name/transfer-in` only for the `transferable: true` domains.

Accepted token permissions (at least one required): `Registrar Domains Admin`, `Registrar Domains Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`registrar-domain-discovery-transfer-check.path.account_id`; string, required) — Cloudflare account ID. Required for all Registrar API operations.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

List of transferable domain objects to check.

- `domains` (`registrar-domain-discovery-transfer-check.domains`; array of object, required) — List of domain objects to evaluate for transfer eligibility.
  - `domain_name` (`registrar-domain-discovery-transfer-check.domains.domain_name`; string, required) — Fully qualified domain name (FQDN) to check for transfer eligibility.
    - example: `"example.com"`
  - `auth_code` (`registrar-domain-discovery-transfer-check.domains.auth_code`; string, optional) — Base64-encoded auth/EPP code from the current registrar. Required for most TLDs. `.uk` namespaces do not use auth codes.
    - format: `byte` · example: `"YmFzZTY0LWF1dGgtY29kZQ=="`

## Example requests

### Check a single `.uk` domain

Nominet, which is the `.uk` registry, does not support auth codes.

```json
{
  "domains": [
    {
      "domain_name": "example.co.uk"
    }
  ]
}
```

### Check multiple domains

```json
{
  "domains": [
    {
      "auth_code": "YXV0aF9jb2RlCg==",
      "domain_name": "example.com"
    },
    {
      "domain_name": "example.uk"
    },
    {
      "auth_code": "U2xlZXB5IEhvcnNlcwo=",
      "domain_name": "example.horse"
    }
  ]
}
```

### Check single domain

```json
{
  "domains": [
    {
      "auth_code": "SSdtIGEgc2VjcmV0IDozCg==",
      "domain_name": "example.com"
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf registrar registrations transfer-check \
    --domains <domains>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/registrar/domain-transfer-check \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"domains":[{"domain_name":"example.co.uk"}]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.registrar.transferCheck({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  domains: [{ domain_name: 'example.co.uk' }],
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
response = client.registrar.transfer_check(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    domains=[{
        "domain_name": "example.co.uk"
    }],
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
  "github.com/cloudflare/cloudflare-go/registrar"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.Registrar.TransferCheck(context.TODO(), registrar.RegistrarTransferCheckParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Domains: cloudflare.F([]registrar.RegistrarTransferCheckParamsDomain{registrar.RegistrarTransferCheckParamsDomain{
      DomainName: cloudflare.F("example.co.uk"),
    }}),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Domains)
}

```

## Responses

### 200

Successfully returned transfer eligibility results.
Each requested domain appears in `result.domains` keyed by domain
name. A domain result includes `name`, `transferable`, and `reasons`.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "domains": {
      "example.com": {
        "name": "example.com",
        "pricing": {
          "currency": "USD",
          "renewal_cost": "10.11",
          "transfer_cost": "8.57"
        },
        "reasons": [],
        "transferable": true
      },
      "mybrand.net": {
        "name": "mybrand.net",
        "pricing": {
          "currency": "USD",
          "renewal_cost": "12.50",
          "transfer_cost": "9.99"
        },
        "reasons": [],
        "transferable": true
      }
    }
  },
  "success": true
}
```

- `errors` (`registrar-domain-discovery-transfer-check.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`registrar-domain-discovery-transfer-check.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`registrar-domain-discovery-transfer-check.response.200.errors.message`; string, required)
  - `source` (`registrar-domain-discovery-transfer-check.response.200.errors.source`; object, optional) — Location of the invalid value that caused the error.
    - `pointer` (`registrar-domain-discovery-transfer-check.response.200.errors.source.pointer`; string, required) — JSON Pointer to the invalid or missing request value.
- `messages` (`registrar-domain-discovery-transfer-check.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`registrar-domain-discovery-transfer-check.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`registrar-domain-discovery-transfer-check.response.200.messages.message`; string, required)
  - `source` (`registrar-domain-discovery-transfer-check.response.200.messages.source`; object, optional) — Location of the invalid value that caused the error.
    - `pointer` (`registrar-domain-discovery-transfer-check.response.200.messages.source.pointer`; string, required) — JSON Pointer to the invalid or missing request value.
- `result` (`registrar-domain-discovery-transfer-check.response.200.result`; object, required) — Contains the transfer eligibility results.
  - `domains` (`registrar-domain-discovery-transfer-check.response.200.result.domains`; map of registrar\_domain\_transfer\_check\_result, required) — Maps domain names to transfer eligibility results. Each value contains `name`, `transferable`, and `reasons`.
- `success` (`registrar-domain-discovery-transfer-check.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 400

Invalid request body.
Common causes include:
- Missing `domains` array.
- Empty `domains` array.
- More than 10 domains in one request.
- Missing `domain_name` in a domain object.
- Duplicate domain names in the request list.
- Unexpected properties in the payload.

#### Example

```json
{
  "errors": [
    {
      "code": 10000,
      "message": "object at root is missing required properties: domains",
      "source": {
        "pointer": "/domains"
      }
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`registrar-domain-discovery-transfer-check.response.400.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`registrar-domain-discovery-transfer-check.response.400.messages`; array of object, required)
  - example: `[]`
- `result` (`registrar-domain-discovery-transfer-check.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`registrar-domain-discovery-transfer-check.response.400.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 503

Transfer checks failed for all requested domains due to internal
upstream errors.

#### Example

```json
{
  "errors": [
    {
      "code": 10000,
      "message": "Internal API failure for domain example.com",
      "source": {
        "pointer": "/domains/0"
      }
    },
    {
      "code": 10000,
      "message": "Internal API failure for domain mybrand.net",
      "source": {
        "pointer": "/domains/1"
      }
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`registrar-domain-discovery-transfer-check.response.503.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`registrar-domain-discovery-transfer-check.response.503.messages`; array of object, required)
  - example: `[]`
- `result` (`registrar-domain-discovery-transfer-check.response.503.result`; object, required, nullable)
  - one of `null`
- `success` (`registrar-domain-discovery-transfer-check.response.503.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/registrar/registrations/methods/transfer-check/index.md
