---
title: "Revoke Certificate"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Revoke Certificate

Path: API Reference › SSL › Origin CA Certificates

`DELETE /certificates/{certificate_id}`

URL: `https://api.cloudflare.com/client/v4/certificates/{certificate_id}`

Revoke an existing Origin CA certificate by its serial number. You can use an Origin CA Key as your User Service Key or an API token when calling this endpoint ([see above](#requests)).

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `certificate_id` (`origin-ca-revoke-certificate.path.certificate_id`; string, required) — The x509 serial number of the Origin CA certificate.
  - example: `"328578533902268680212849205732770752308931942346"`

## Code samples

### cf CLI

```cf
cf ssl origin-ca-certificates delete <certificate-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/certificates/$CERTIFICATE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const originCACertificate = await client.originCACertificates.delete(
  '328578533902268680212849205732770752308931942346',
);

console.log(originCACertificate.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
origin_ca_certificate = client.origin_ca_certificates.delete(
    "328578533902268680212849205732770752308931942346",
)
print(origin_ca_certificate.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  originCACertificate, err := client.OriginCACertificates.Delete(context.TODO(), "328578533902268680212849205732770752308931942346")
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", originCACertificate.ID)
}

```

### Terraform

```terraform
resource "cloudflare_origin_ca_certificate" "example_origin_ca_certificate" {
  csr = <<EOT
  -----BEGIN CERTIFICATE REQUEST-----
  MIICxzCCAa8CAQAwSDELMAkGA1UEBhMCVVMxFjAUBgNVBAgTDVNhbiBGcmFuY2lz
  Y28xCzAJBgNVBAcTAkNBMRQwEgYDVQQDEwtleGFtcGxlLm5ldDCCASIwDQYJKoZI
  hvcNAQEBBQADggEPADCCAQoCggEBALxejtu4b+jPdFeFi6OUsye8TYJQBm3WfCvL
  Hu5EvijMO/4Z2TImwASbwUF7Ir8OLgH+mGlQZeqyNvGoSOMEaZVXcYfpR1hlVak8
  4GGVr+04IGfOCqaBokaBFIwzclGZbzKmLGwIQioNxGfqFm6RGYGA3be2Je2iseBc
  N8GV1wYmvYE0RR+yWweJCTJ157exyRzu7sVxaEW9F87zBQLyOnwXc64rflXslRqi
  g7F7w5IaQYOl8yvmk/jEPCAha7fkiUfEpj4N12+oPRiMvleJF98chxjD4MH39c5I
  uOslULhrWunfh7GB1jwWNA9y44H0snrf+xvoy2TcHmxvma9Eln8CAwEAAaA6MDgG
  CSqGSIb3DQEJDjErMCkwJwYDVR0RBCAwHoILZXhhbXBsZS5uZXSCD3d3dy5leGFt
  cGxlLm5ldDANBgkqhkiG9w0BAQsFAAOCAQEAcBaX6dOnI8ncARrI9ZSF2AJX+8mx
  pTHY2+Y2C0VvrVDGMtbBRH8R9yMbqWtlxeeNGf//LeMkSKSFa4kbpdx226lfui8/
  auRDBTJGx2R1ccUxmLZXx4my0W5iIMxunu+kez+BDlu7bTT2io0uXMRHue4i6quH
  yc5ibxvbJMjR7dqbcanVE10/34oprzXQsJ/VmSuZNXtjbtSKDlmcpw6To/eeAJ+J
  hXykcUihvHyG4A1m2R6qpANBjnA0pHexfwM/SgfzvpbvUg0T1ubmer8BgTwCKIWs
  dcWYTthM51JIqRBfNqy4QcBnX+GY05yltEEswQI55wdiS3CjTTA67sdbcQ==
  -----END CERTIFICATE REQUEST-----
  EOT
  hostnames = ["example.com", "*.example.com", "sub.example.com"]
  request_type = "origin-rsa"
  requested_validity = 5475
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
}

# Import an existing cloudflare_origin_ca_certificate:
# terraform import cloudflare_origin_ca_certificate.example '<certificate_id>'
```

## Responses

### 200

Revoke Certificate response.

#### Example

```json
{
  "result": {
    "id": "328578533902268680212849205732770752308931942346",
    "revoked_at": "2024-09-06T18:43:47.928893Z"
  }
}
```

- `result` (`origin-ca-revoke-certificate.response.200.result`; object, optional)
  - `id` (`origin-ca-revoke-certificate.response.200.result.id`; string, optional) — The x509 serial number of the Origin CA certificate.
    - example: `"328578533902268680212849205732770752308931942346"`
  - `revoked_at` (`origin-ca-revoke-certificate.response.200.result.revoked_at`; string, optional) — When the certificate was revoked.
    - format: `date-time` · example: `"2024-09-06T18:43:47.928893Z"`

### 4XX

Revoke Certificate response failure.

#### Example

```json
{
  "result": null,
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "success": false
}
```

- `result` (`origin-ca-revoke-certificate.response.4XX.result`; object, required, nullable)
  - one of `null`
- `errors` (`origin-ca-revoke-certificate.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`origin-ca-revoke-certificate.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`origin-ca-revoke-certificate.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 5XX

Revoke Certificate response failure.

#### Example

```json
{
  "result": null,
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "success": false
}
```

- `result` (`origin-ca-revoke-certificate.response.5XX.result`; object, required, nullable)
  - one of `null`
- `errors` (`origin-ca-revoke-certificate.response.5XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`origin-ca-revoke-certificate.response.5XX.messages`; array of object, required)
  - example: `[]`
- `success` (`origin-ca-revoke-certificate.response.5XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/ssl/origin-ca-certificates/methods/delete/index.md
