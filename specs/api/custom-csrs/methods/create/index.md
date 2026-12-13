---
title: "Create Custom CSR"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create Custom CSR

Path: API Reference › Custom CSRs

`POST /{account_or_zone}/{account_or_zone_id}/custom_csrs`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/custom_csrs`

Generate a new custom Certificate Signing Request (CSR) for an account or zone. Cloudflare generates and securely stores the private key associated with the CSR.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_or_zone` (`custom-csrs-for-an-account-create-custom-csr.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `account_or_zone_id` (`custom-csrs-for-an-account-create-custom-csr.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `common_name` (`custom-csrs-for-an-account-create-custom-csr.common_name`; string, required) — The common name (domain) for the CSR. Must be at most 64 characters.
  - maxLength: `64` · example: `"example.com"`
- `country` (`custom-csrs-for-an-account-create-custom-csr.country`; string, required) — Two-letter ISO 3166-1 alpha-2 country code.
  - example: `"US"`
- `locality` (`custom-csrs-for-an-account-create-custom-csr.locality`; string, required) — City or locality name.
  - example: `"San Francisco"`
- `organization` (`custom-csrs-for-an-account-create-custom-csr.organization`; string, required) — Organization name.
  - example: `"Cloudflare, Inc."`
- `sans` (`custom-csrs-for-an-account-create-custom-csr.sans`; array of string, required) — Subject Alternative Names for the CSR. At least one SAN is required.
  - maxLength: `256` · example: `["example.com","www.example.com"]`
- `state` (`custom-csrs-for-an-account-create-custom-csr.state`; string, required) — State or province name.
  - example: `"California"`
- `description` (`custom-csrs-for-an-account-create-custom-csr.description`; string, optional) — Optional description for the CSR.
  - example: `"CSR for example.com wildcard"`
- `key_type` (`custom-csrs-for-an-account-create-custom-csr.key_type`; string, optional) — Key algorithm to use for the CSR. Defaults to rsa2048 if not specified.
  - one of `"rsa2048"`, `"p256v1"` · default: `"rsa2048"` · example: `"rsa2048"`
- `name` (`custom-csrs-for-an-account-create-custom-csr.name`; string, optional) — Human-readable name for the CSR.
  - example: `"My Custom CSR"`
- `organizational_unit` (`custom-csrs-for-an-account-create-custom-csr.organizational_unit`; string, optional) — Organizational unit name.
  - example: `"Engineering"`

## Example request

```json
{
  "common_name": "example.com",
  "country": "US",
  "description": "CSR for example.com wildcard",
  "key_type": "rsa2048",
  "locality": "San Francisco",
  "name": "My Custom CSR",
  "organization": "Cloudflare, Inc.",
  "organizational_unit": "Engineering",
  "sans": [
    "example.com",
    "www.example.com"
  ],
  "state": "California"
}
```

## Code samples

### cf CLI

```cf
cf custom-csrs create \
    --common-name <common-name> \
    --country <country> \
    --locality <locality> \
    --organization <organization> \
    --sans <sans> \
    --state <state>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/custom_csrs \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"common_name":"example.com","country":"US","locality":"San Francisco","organization":"Cloudflare, Inc.","sans":["example.com","www.example.com"],"state":"California"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const customCsr = await client.customCsrs.create({
  common_name: 'example.com',
  country: 'US',
  locality: 'San Francisco',
  organization: 'Cloudflare, Inc.',
  sans: ['example.com', 'www.example.com'],
  state: 'California',
  account_id: 'account_id',
});

console.log(customCsr.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
custom_csr = client.custom_csrs.create(
    common_name="example.com",
    country="US",
    locality="San Francisco",
    organization="Cloudflare, Inc.",
    sans=["example.com", "www.example.com"],
    state="California",
    account_id="account_id",
)
print(custom_csr.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/custom_csrs"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  customCsr, err := client.CustomCsrs.New(context.TODO(), custom_csrs.CustomCsrNewParams{
    CommonName: cloudflare.F("example.com"),
    Country: cloudflare.F("US"),
    Locality: cloudflare.F("San Francisco"),
    Organization: cloudflare.F("Cloudflare, Inc."),
    Sans: cloudflare.F([]string{"example.com", "www.example.com"}),
    State: cloudflare.F("California"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", customCsr.ID)
}

```

### Terraform

```terraform
resource "cloudflare_custom_csr" "example_custom_csr" {
  common_name = "example.com"
  country = "US"
  locality = "San Francisco"
  organization = "Cloudflare, Inc."
  sans = ["example.com", "www.example.com"]
  state = "California"
  zone_id = "zone_id"
  description = "CSR for example.com wildcard"
  key_type = "rsa2048"
  name = "My Custom CSR"
  organizational_unit = "Engineering"
}

# Import an existing cloudflare_custom_csr:
# terraform import cloudflare_custom_csr.example '<{accounts|zones}/{account_id|zone_id}>/<custom_csr_id>'
```

## Responses

### 201

Create Custom CSR response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "account_tag": "23e087bd19bc1d40ae95b6f297263ceb",
    "common_name": "example.com",
    "country": "US",
    "created_at": "2024-01-15T10:30:00Z",
    "csr": "-----BEGIN CERTIFICATE REQUEST-----\nMIICYzCCAUsCAQAwHj...",
    "description": "CSR for example.com wildcard",
    "id": "7b163417-1d2b-4c84-a38a-2fb7a0cd7752",
    "key_type": "rsa2048",
    "locality": "San Francisco",
    "name": "My Custom CSR",
    "organization": "Cloudflare, Inc.",
    "organizational_unit": "Engineering",
    "sans": [
      "example.com",
      "www.example.com"
    ],
    "state": "California"
  }
}
```

- `errors` (`custom-csrs-for-an-account-create-custom-csr.response.201.errors`; array of object, required)
  - example: `[]`
  - `code` (`custom-csrs-for-an-account-create-custom-csr.response.201.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-csrs-for-an-account-create-custom-csr.response.201.errors.message`; string, required)
  - `documentation_url` (`custom-csrs-for-an-account-create-custom-csr.response.201.errors.documentation_url`; string, optional)
  - `source` (`custom-csrs-for-an-account-create-custom-csr.response.201.errors.source`; object, optional)
    - `pointer` (`custom-csrs-for-an-account-create-custom-csr.response.201.errors.source.pointer`; string, optional)
- `messages` (`custom-csrs-for-an-account-create-custom-csr.response.201.messages`; array of object, required)
  - example: `[]`
  - `code` (`custom-csrs-for-an-account-create-custom-csr.response.201.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-csrs-for-an-account-create-custom-csr.response.201.messages.message`; string, required)
  - `documentation_url` (`custom-csrs-for-an-account-create-custom-csr.response.201.messages.documentation_url`; string, optional)
  - `source` (`custom-csrs-for-an-account-create-custom-csr.response.201.messages.source`; object, optional)
    - `pointer` (`custom-csrs-for-an-account-create-custom-csr.response.201.messages.source.pointer`; string, optional)
- `success` (`custom-csrs-for-an-account-create-custom-csr.response.201.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`custom-csrs-for-an-account-create-custom-csr.response.201.result`; object, optional) — A custom Certificate Signing Request (CSR).
  - `created_at` (`custom-csrs-for-an-account-create-custom-csr.response.201.result.created_at`; string, required) — When the CSR was created.
    - format: `date-time` · example: `"2024-01-15T10:30:00Z"`
  - `id` (`custom-csrs-for-an-account-create-custom-csr.response.201.result.id`; string, required) — Custom CSR identifier tag.
    - maxLength: `36` · example: `"7b163417-1d2b-4c84-a38a-2fb7a0cd7752"`
  - `key_type` (`custom-csrs-for-an-account-create-custom-csr.response.201.result.key_type`; string, required) — The key algorithm used to generate the CSR.
    - one of `"rsa2048"`, `"p256v1"` · example: `"rsa2048"`
  - `account_tag` (`custom-csrs-for-an-account-create-custom-csr.response.201.result.account_tag`; string, optional) — Account identifier associated with this CSR.
    - example: `"23e087bd19bc1d40ae95b6f297263ceb"`
  - `common_name` (`custom-csrs-for-an-account-create-custom-csr.response.201.result.common_name`; string, optional) — The common name (domain) for the CSR.
    - maxLength: `64` · example: `"example.com"`
  - `country` (`custom-csrs-for-an-account-create-custom-csr.response.201.result.country`; string, optional) — Two-letter ISO 3166-1 alpha-2 country code.
    - example: `"US"`
  - `csr` (`custom-csrs-for-an-account-create-custom-csr.response.201.result.csr`; string, optional) — The PEM-encoded Certificate Signing Request.
    - example: `"-----BEGIN CERTIFICATE REQUEST-----\nMIICYzCCAUsCAQAwHj..."`
  - `description` (`custom-csrs-for-an-account-create-custom-csr.response.201.result.description`; string, optional) — Optional description for the CSR.
    - example: `"CSR for example.com wildcard"`
  - `locality` (`custom-csrs-for-an-account-create-custom-csr.response.201.result.locality`; string, optional) — City or locality name.
    - example: `"San Francisco"`
  - `name` (`custom-csrs-for-an-account-create-custom-csr.response.201.result.name`; string, optional) — Human-readable name for the CSR.
    - example: `"My Custom CSR"`
  - `organization` (`custom-csrs-for-an-account-create-custom-csr.response.201.result.organization`; string, optional) — Organization name.
    - example: `"Cloudflare, Inc."`
  - `organizational_unit` (`custom-csrs-for-an-account-create-custom-csr.response.201.result.organizational_unit`; string, optional) — Organizational unit name.
    - example: `"Engineering"`
  - `sans` (`custom-csrs-for-an-account-create-custom-csr.response.201.result.sans`; array of string, optional) — Subject Alternative Names included in the CSR.
    - example: `["example.com","www.example.com"]`
  - `state` (`custom-csrs-for-an-account-create-custom-csr.response.201.result.state`; string, optional) — State or province name.
    - example: `"California"`

### 4XX

Create Custom CSR response failure.

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "success": false,
  "result": null
}
```

- `errors` (`custom-csrs-for-an-account-create-custom-csr.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`custom-csrs-for-an-account-create-custom-csr.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`custom-csrs-for-an-account-create-custom-csr.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`custom-csrs-for-an-account-create-custom-csr.response.4XX.result`; object, required, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/custom-csrs/methods/create/index.md
