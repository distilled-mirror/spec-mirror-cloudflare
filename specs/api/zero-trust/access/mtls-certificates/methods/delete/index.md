---
title: "Delete an mTLS certificate"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete an mTLS certificate

Path: API Reference › Zero Trust › Access › Mtls Certificates

`DELETE /{account_or_zone}/{account_or_zone_id}/access/certificates/{certificate_id}`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/access/certificates/{certificate_id}`

Deletes an mTLS certificate.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_or_zone` (`access-mtls-authentication-delete-an-mtls-certificate.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `certificate_id` (`access-mtls-authentication-delete-an-mtls-certificate.path.certificate_id`; string, required) — UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `account_or_zone_id` (`access-mtls-authentication-delete-an-mtls-certificate.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf zero-trust access mtls-certificates delete <certificate-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/access/certificates/$CERTIFICATE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const certificate = await client.zeroTrust.access.certificates.delete(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { account_id: 'account_id' },
);

console.log(certificate.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
certificate = client.zero_trust.access.certificates.delete(
    certificate_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="account_id",
)
print(certificate.id)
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
  certificate, err := client.ZeroTrust.Access.Certificates.Delete(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.AccessCertificateDeleteParams{

    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", certificate.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_access_mtls_certificate" "example_zero_trust_access_mtls_certificate" {
  certificate = <<EOT
  -----BEGIN CERTIFICATE-----
  MIIGAjCCA+qgAwIBAgIJAI7kymlF7CWT...N4RI7KKB7nikiuUf8vhULKy5IX10
  DrUtmu/B
  -----END CERTIFICATE-----
  EOT
  name = "Allow devs"
  zone_id = "zone_id"
  associated_hostnames = ["admin.example.com"]
}

# Import an existing cloudflare_zero_trust_access_mtls_certificate:
# terraform import cloudflare_zero_trust_access_mtls_certificate.example '<{accounts|zones}/{account_id|zone_id}>/<certificate_id>'
```

## Responses

### 200

Delete an mTLS certificate response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
  }
}
```

- `errors` (`access-mtls-authentication-delete-an-mtls-certificate.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-mtls-authentication-delete-an-mtls-certificate.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-mtls-authentication-delete-an-mtls-certificate.response.200.errors.message`; string, required)
  - `documentation_url` (`access-mtls-authentication-delete-an-mtls-certificate.response.200.errors.documentation_url`; string, optional)
  - `source` (`access-mtls-authentication-delete-an-mtls-certificate.response.200.errors.source`; object, optional)
    - `pointer` (`access-mtls-authentication-delete-an-mtls-certificate.response.200.errors.source.pointer`; string, optional)
- `messages` (`access-mtls-authentication-delete-an-mtls-certificate.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-mtls-authentication-delete-an-mtls-certificate.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-mtls-authentication-delete-an-mtls-certificate.response.200.messages.message`; string, required)
  - `documentation_url` (`access-mtls-authentication-delete-an-mtls-certificate.response.200.messages.documentation_url`; string, optional)
  - `source` (`access-mtls-authentication-delete-an-mtls-certificate.response.200.messages.source`; object, optional)
    - `pointer` (`access-mtls-authentication-delete-an-mtls-certificate.response.200.messages.source.pointer`; string, optional)
- `success` (`access-mtls-authentication-delete-an-mtls-certificate.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`access-mtls-authentication-delete-an-mtls-certificate.response.200.result`; object, optional)
  - `id` (`access-mtls-authentication-delete-an-mtls-certificate.response.200.result.id`; string, optional) — UUID.
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

### 4XX

Delete an mTLS certificate response failure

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

- `errors` (`access-mtls-authentication-delete-an-mtls-certificate.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-mtls-authentication-delete-an-mtls-certificate.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-mtls-authentication-delete-an-mtls-certificate.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-mtls-authentication-delete-an-mtls-certificate.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/mtls-certificates/methods/delete/index.md
