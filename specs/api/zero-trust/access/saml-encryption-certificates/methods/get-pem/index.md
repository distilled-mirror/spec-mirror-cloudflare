---
title: "Download current certificate in PEM format"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Download current certificate in PEM format

Path: API Reference › Zero Trust › Access › SAML Encryption Certificates

`GET /accounts/{account_id}/access/saml_certificates/{saml_cert_set_id}/pem`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/saml_certificates/{saml_cert_set_id}/pem`

Downloads the current SAML encryption certificate's public key in PEM format for the specified certificate set. This endpoint is useful for providing the certificate to Identity Providers for SAML assertion encryption configuration.

Accepted token permissions (at least one required): `Access: SAML Certificates Write`, `Access: SAML Certificates Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`access-saml-certificates-get-pem.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `saml_cert_set_id` (`access-saml-certificates-get-pem.path.saml_cert_set_id`; string, required) — UID of the SAML certificate set.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Code samples

### cf CLI

```cf
cf zero-trust access saml-encryption-certificates get-pem <saml-cert-set-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/saml_certificates/$SAML_CERT_SET_ID/pem \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.zeroTrust.access.samlCertificates.getPem(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(response);

const content = await response.blob();
console.log(content);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.zero_trust.access.saml_certificates.get_pem(
    saml_cert_set_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response)
content = response.read()
print(content)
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
  response, err := client.ZeroTrust.Access.SAMLCertificates.GetPem(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.AccessSAMLCertificateGetPemParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response)
}

```

## Responses

### 200

PEM certificate file

#### Example

```text
-----BEGIN CERTIFICATE-----
MIIGAjCCA+qgAwIBAgIJAI7kymlF7CWT...
...certificate content...
-----END CERTIFICATE-----

```

Headers:

- `Content-Disposition` (`access-saml-certificates-get-pem.response.200.header.Content-Disposition`; string, optional)
  - example: `"attachment; filename=\"saml_certificate.pem\""`

#### Body (application/x-pem-file)

Type: `string`

- example: `"-----BEGIN CERTIFICATE-----\nMIIGAjCCA+qgAwIBAgIJAI7kymlF7CWT...\n...certificate content...\n-----END CERTIFICATE-----\n"`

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

- `errors` (`access-saml-certificates-get-pem.response.404.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-saml-certificates-get-pem.response.404.messages`; array of object, required)
  - example: `[]`
- `result` (`access-saml-certificates-get-pem.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`access-saml-certificates-get-pem.response.404.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 4XX

Get PEM certificate response failure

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

- `errors` (`access-saml-certificates-get-pem.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-saml-certificates-get-pem.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-saml-certificates-get-pem.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-saml-certificates-get-pem.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/saml-encryption-certificates/methods/get-pem/index.md
