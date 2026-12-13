---
title: "Create SAML encryption certificate for Identity Provider"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create SAML encryption certificate for Identity Provider

Path: API Reference › Zero Trust › Identity Providers › SAML Certificate

`POST /accounts/{account_id}/access/identity_providers/{identity_provider_id}/saml_certificate`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/identity_providers/{identity_provider_id}/saml_certificate`

Creates a new SAML encryption certificate set and assigns it to the specified 
SAML Identity Provider. This endpoint is idempotent - if the IdP already has 
a certificate set assigned, the existing certificate set is returned with a 200 status.

**Workflow for enabling SAML encryption:**
1. Call this endpoint to create and assign a certificate set to the IdP
2. Update the IdP configuration (PUT `/identity_providers/{id}`) with:
   - `config.enable_encryption: true`
   - `saml_certificate_set_id: <uid from step 1>`
3. Configure the certificate's public key in your external SAML Identity Provider

Accepted token permissions (at least one required): `Access: Identity Providers Write`, `Zero Trust Write`, `Access: Organizations, Identity Providers, and Groups Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`access-identity-providers-create-saml-certificate-for-identity-provider.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `identity_provider_id` (`access-identity-providers-create-saml-certificate-for-identity-provider.path.identity_provider_id`; string, required) — UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Code samples

### cf CLI

```cf
cf zero-trust identity-providers saml-certificate create <identity-provider-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/identity_providers/$IDENTITY_PROVIDER_ID/saml_certificate \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const samlCertificate = await client.zeroTrust.identityProviders.samlCertificate.create(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(samlCertificate.uid);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
saml_certificate = client.zero_trust.identity_providers.saml_certificate.create(
    identity_provider_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(saml_certificate.uid)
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
  samlCertificate, err := client.ZeroTrust.IdentityProviders.SAMLCertificate.New(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.IdentityProviderSAMLCertificateNewParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", samlCertificate.UID)
}

```

## Responses

### 200

IdP already has a certificate set assigned (idempotent)

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created_at": "2026-05-07T19:16:19.821162Z",
    "current_certificate": {
      "is_current": true,
      "not_after": "2027-05-07T19:11:00Z",
      "public_certificate": "-----BEGIN CERTIFICATE-----\nMIIEpzCCA4+gAwIBAgIUTh2VSDDJ0oB/gabio6j1L9QwWoUwDQYJKoZIhvcNAQEL\n...\n-----END CERTIFICATE-----\n",
      "uid": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
    },
    "previous_certificate": {},
    "uid": "c409ef44-e72c-41c8-8c0b-278c8a6f4fd8",
    "updated_at": "2026-05-07T19:16:19.821162Z"
  }
}
```

- `errors` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.200.errors.message`; string, required)
  - `documentation_url` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.200.errors.documentation_url`; string, optional)
  - `source` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.200.errors.source`; object, optional)
    - `pointer` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.200.errors.source.pointer`; string, optional)
- `messages` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.200.messages.message`; string, required)
  - `documentation_url` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.200.messages.documentation_url`; string, optional)
  - `source` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.200.messages.source`; object, optional)
    - `pointer` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.200.messages.source.pointer`; string, optional)
- `success` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.200.result`; object, optional) — A SAML encryption certificate set containing current and optionally previous certificates for encryption key rotation.
  - `created_at` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.200.result.created_at`; string, required) — Timestamp when the certificate set was created
    - format: `date-time` · example: `"2026-05-07T19:16:19.821162Z"`
  - `uid` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.200.result.uid`; string, required) — Unique identifier for the certificate set
    - format: `uuid` · example: `"c409ef44-e72c-41c8-8c0b-278c8a6f4fd8"`
  - `updated_at` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.200.result.updated_at`; string, required) — Timestamp when the certificate set was last updated (e.g., during rotation)
    - format: `date-time` · example: `"2026-05-07T19:16:19.821162Z"`
  - `current_certificate` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.200.result.current_certificate`; object, optional) — The currently active certificate used for encrypting SAML assertions
    - `is_current` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.200.result.current_certificate.is_current`; boolean, required) — Indicates whether this is the currently active certificate
      - example: `true`
    - `not_after` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.200.result.current_certificate.not_after`; string, required) — Certificate expiration date. Certificates are automatically rotated 30 days before expiration.
      - format: `date-time` · example: `"2027-05-07T19:11:00Z"`
    - `public_certificate` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.200.result.current_certificate.public_certificate`; string, required) — PEM-encoded X.509 certificate containing the public key. Configure this certificate in your external SAML Identity Provider to enable encryption.
      - example: `"-----BEGIN CERTIFICATE-----\nMIIEpzCCA4+gAwIBAgIUTh2VSDDJ0oB/gabio6j1L9QwWoUwDQYJKoZIhvcNAQEL\n...\n-----END CERTIFICATE-----\n"`
    - `uid` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.200.result.current_certificate.uid`; string, required) — Unique identifier for the certificate
      - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `previous_certificate` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.200.result.previous_certificate`; object, optional, nullable) — The previous certificate, maintained during rotation to ensure continuity. Null if no rotation has occurred. Mirrors the structure of `saml_certificate`.

### 201

SAML certificate set created and assigned to IdP

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created_at": "2026-05-07T19:16:19.821162Z",
    "current_certificate": {
      "is_current": true,
      "not_after": "2027-05-07T19:11:00Z",
      "public_certificate": "-----BEGIN CERTIFICATE-----\nMIIEpzCCA4+gAwIBAgIUTh2VSDDJ0oB/gabio6j1L9QwWoUwDQYJKoZIhvcNAQEL\n...\n-----END CERTIFICATE-----\n",
      "uid": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
    },
    "previous_certificate": {},
    "uid": "c409ef44-e72c-41c8-8c0b-278c8a6f4fd8",
    "updated_at": "2026-05-07T19:16:19.821162Z"
  }
}
```

- `errors` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.201.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.201.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.201.errors.message`; string, required)
  - `documentation_url` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.201.errors.documentation_url`; string, optional)
  - `source` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.201.errors.source`; object, optional)
    - `pointer` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.201.errors.source.pointer`; string, optional)
- `messages` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.201.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.201.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.201.messages.message`; string, required)
  - `documentation_url` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.201.messages.documentation_url`; string, optional)
  - `source` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.201.messages.source`; object, optional)
    - `pointer` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.201.messages.source.pointer`; string, optional)
- `success` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.201.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.201.result`; object, optional) — A SAML encryption certificate set containing current and optionally previous certificates for encryption key rotation.
  - `created_at` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.201.result.created_at`; string, required) — Timestamp when the certificate set was created
    - format: `date-time` · example: `"2026-05-07T19:16:19.821162Z"`
  - `uid` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.201.result.uid`; string, required) — Unique identifier for the certificate set
    - format: `uuid` · example: `"c409ef44-e72c-41c8-8c0b-278c8a6f4fd8"`
  - `updated_at` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.201.result.updated_at`; string, required) — Timestamp when the certificate set was last updated (e.g., during rotation)
    - format: `date-time` · example: `"2026-05-07T19:16:19.821162Z"`
  - `current_certificate` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.201.result.current_certificate`; object, optional) — The currently active certificate used for encrypting SAML assertions
    - `is_current` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.201.result.current_certificate.is_current`; boolean, required) — Indicates whether this is the currently active certificate
      - example: `true`
    - `not_after` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.201.result.current_certificate.not_after`; string, required) — Certificate expiration date. Certificates are automatically rotated 30 days before expiration.
      - format: `date-time` · example: `"2027-05-07T19:11:00Z"`
    - `public_certificate` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.201.result.current_certificate.public_certificate`; string, required) — PEM-encoded X.509 certificate containing the public key. Configure this certificate in your external SAML Identity Provider to enable encryption.
      - example: `"-----BEGIN CERTIFICATE-----\nMIIEpzCCA4+gAwIBAgIUTh2VSDDJ0oB/gabio6j1L9QwWoUwDQYJKoZIhvcNAQEL\n...\n-----END CERTIFICATE-----\n"`
    - `uid` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.201.result.current_certificate.uid`; string, required) — Unique identifier for the certificate
      - format: `uuid` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `previous_certificate` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.201.result.previous_certificate`; object, optional, nullable) — The previous certificate, maintained during rotation to ensure continuity. Null if no rotation has occurred. Mirrors the structure of `saml_certificate`.

### 403

SAML encryption not enabled for organization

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

- `errors` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.403.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.403.messages`; array of object, required)
  - example: `[]`
- `result` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.403.result`; object, required, nullable)
  - one of `null`
- `success` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.403.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 404

Identity provider not found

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

- `errors` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.404.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.404.messages`; array of object, required)
  - example: `[]`
- `result` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.404.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 4XX

Create SAML certificate for IdP response failure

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

- `errors` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-identity-providers-create-saml-certificate-for-identity-provider.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/identity-providers/saml-certificate/methods/create/index.md
