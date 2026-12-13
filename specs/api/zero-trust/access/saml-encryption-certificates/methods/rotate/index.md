---
title: "Rotate SAML certificate"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Rotate SAML certificate

Path: API Reference › Zero Trust › Access › SAML Encryption Certificates

`POST /accounts/{account_id}/access/saml_certificates/{saml_cert_set_id}/rotate`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/saml_certificates/{saml_cert_set_id}/rotate`

Rotates the SAML encryption certificates within the specified certificate set. This generates a new
certificate and moves the current certificate to the previous slot. If a previous certificate exists,
it will be deactivated and removed.

This endpoint ensures zero-downtime rotation by maintaining both current and previous certificates 
during the transition period, allowing IdPs time to update their configurations. Automated rotation
happens 30 days before a current certificate's expiration.

Accepted token permissions (at least one required): `Access: SAML Certificates Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`access-saml-certificates-rotate-certificate.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `saml_cert_set_id` (`access-saml-certificates-rotate-certificate.path.saml_cert_set_id`; string, required) — UID of the SAML certificate set to rotate.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Code samples

### cf CLI

```cf
cf zero-trust access saml-encryption-certificates rotate <saml-cert-set-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/saml_certificates/$SAML_CERT_SET_ID/rotate \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.zeroTrust.access.samlCertificates.rotate(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(response.uid);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.zero_trust.access.saml_certificates.rotate(
    saml_cert_set_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response.uid)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.ZeroTrust.Access.SAMLCertificates.Rotate(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.AccessSAMLCertificateRotateParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.UID)
}

```

## Responses

### 200

Rotate SAML certificate response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created_at": "2024-03-21T10:30:00Z",
    "current_certificate": {
      "is_current": true,
      "not_after": "2027-03-21T12:00:00Z",
      "public_certificate": "-----BEGIN CERTIFICATE-----\nMIIGAjCCA+qgAwIBAgIJAI7kymlF7CWT...\n...certificate content...\n-----END CERTIFICATE-----\n",
      "uid": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
    },
    "previous_certificate": {},
    "uid": "a5bb4b3f-c2d1-4e6a-8f9b-1d3e4f5a6b7c",
    "updated_at": "2024-03-21T10:30:00Z"
  }
}
```

- `errors` (`access-saml-certificates-rotate-certificate.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-saml-certificates-rotate-certificate.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-saml-certificates-rotate-certificate.response.200.errors.message`; string, required)
  - `documentation_url` (`access-saml-certificates-rotate-certificate.response.200.errors.documentation_url`; string, optional)
  - `source` (`access-saml-certificates-rotate-certificate.response.200.errors.source`; object, optional)
    - `pointer` (`access-saml-certificates-rotate-certificate.response.200.errors.source.pointer`; string, optional)
- `messages` (`access-saml-certificates-rotate-certificate.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-saml-certificates-rotate-certificate.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-saml-certificates-rotate-certificate.response.200.messages.message`; string, required)
  - `documentation_url` (`access-saml-certificates-rotate-certificate.response.200.messages.documentation_url`; string, optional)
  - `source` (`access-saml-certificates-rotate-certificate.response.200.messages.source`; object, optional)
    - `pointer` (`access-saml-certificates-rotate-certificate.response.200.messages.source.pointer`; string, optional)
- `success` (`access-saml-certificates-rotate-certificate.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`access-saml-certificates-rotate-certificate.response.200.result`; object, optional)
  - `created_at` (`access-saml-certificates-rotate-certificate.response.200.result.created_at`; string, required) — When the certificate set was created
    - format: `date-time` · example: `"2024-03-21T10:30:00Z"`
  - `uid` (`access-saml-certificates-rotate-certificate.response.200.result.uid`; string, required) — Unique identifier for the certificate set
    - example: `"a5bb4b3f-c2d1-4e6a-8f9b-1d3e4f5a6b7c"`
  - `updated_at` (`access-saml-certificates-rotate-certificate.response.200.result.updated_at`; string, required) — When the certificate set was last updated
    - format: `date-time` · example: `"2024-03-21T10:30:00Z"`
  - `current_certificate` (`access-saml-certificates-rotate-certificate.response.200.result.current_certificate`; object, optional) — The current active certificate
    - `is_current` (`access-saml-certificates-rotate-certificate.response.200.result.current_certificate.is_current`; boolean, required) — Indicates whether the certificate can be used for IdP configuration.
      - example: `true`
    - `not_after` (`access-saml-certificates-rotate-certificate.response.200.result.current_certificate.not_after`; string, required) — Certificate expiration date
      - format: `date-time` · example: `"2027-03-21T12:00:00Z"`
    - `public_certificate` (`access-saml-certificates-rotate-certificate.response.200.result.current_certificate.public_certificate`; string, required) — The public certificate in PEM format
      - example: `"-----BEGIN CERTIFICATE-----\nMIIGAjCCA+qgAwIBAgIJAI7kymlF7CWT...\n...certificate content...\n-----END CERTIFICATE-----\n"`
    - `uid` (`access-saml-certificates-rotate-certificate.response.200.result.current_certificate.uid`; string, required) — Unique identifier for the certificate
      - example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `previous_certificate` (`access-saml-certificates-rotate-certificate.response.200.result.previous_certificate`; object, optional, nullable) — The previous certificate (maintained during rotation period). May be null when no rotation has occurred. Mirrors the structure of `saml_certificate`.

### 404

SAML certificate set does not exist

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
  "result": null,
  "success": false
}
```

- `errors` (`access-saml-certificates-rotate-certificate.response.404.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-saml-certificates-rotate-certificate.response.404.messages`; array of object, required)
  - example: `[]`
- `result` (`access-saml-certificates-rotate-certificate.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`access-saml-certificates-rotate-certificate.response.404.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 4XX

Rotate SAML certificate response failure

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
  "result": null,
  "success": false
}
```

- `errors` (`access-saml-certificates-rotate-certificate.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-saml-certificates-rotate-certificate.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-saml-certificates-rotate-certificate.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-saml-certificates-rotate-certificate.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/saml-encryption-certificates/methods/rotate/index.md
