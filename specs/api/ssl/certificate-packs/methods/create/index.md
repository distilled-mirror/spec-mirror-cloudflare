---
title: "Order Advanced Certificate Manager Certificate Pack"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Order Advanced Certificate Manager Certificate Pack

Path: API Reference › SSL › Certificate Packs

`POST /zones/{zone_id}/ssl/certificate_packs/order`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/ssl/certificate_packs/order`

For a given zone, order an advanced certificate pack.

Accepted token permissions (at least one required): `SSL and Certificates Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`certificate-packs-order-advanced-certificate-manager-certificate-pack.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `certificate_authority` (`certificate-packs-order-advanced-certificate-manager-certificate-pack.certificate_authority`; string, required) — Certificate Authority selected for the order. For information on any certificate authority specific details or restrictions [see this page for more details](https://developers.cloudflare.com/ssl/reference/certificate-authorities).
  - one of `"google"`, `"lets_encrypt"`, `"ssl_com"` · example: `"lets_encrypt"`
- `hosts` (`certificate-packs-order-advanced-certificate-manager-certificate-pack.hosts`; array of string, required) — Comma separated list of valid host names for the certificate packs. Must contain the zone apex, may not contain more than 50 hosts, and may not be empty.
  - example: `["example.com","*.example.com","www.example.com"]`
- `type` (`certificate-packs-order-advanced-certificate-manager-certificate-pack.type`; string, required) — Type of certificate pack.
  - one of `"advanced"` · example: `"advanced"`
- `validation_method` (`certificate-packs-order-advanced-certificate-manager-certificate-pack.validation_method`; string, required) — Validation Method selected for the order.
  - one of `"txt"`, `"http"`, `"email"` · example: `"txt"`
- `validity_days` (`certificate-packs-order-advanced-certificate-manager-certificate-pack.validity_days`; integer, required) — Validity Days selected for the order.
  - one of `14`, `30`, `90`, `365`
- `cloudflare_branding` (`certificate-packs-order-advanced-certificate-manager-certificate-pack.cloudflare_branding`; boolean, optional) — Whether or not to add Cloudflare Branding for the order. This will add a subdomain of sni.cloudflaressl.com as the Common Name if set to true.
  - example: `false`

## Example request

```json
{
  "certificate_authority": "lets_encrypt",
  "cloudflare_branding": false,
  "hosts": [
    "example.com",
    "*.example.com",
    "www.example.com"
  ],
  "type": "advanced",
  "validation_method": "txt",
  "validity_days": 14
}
```

## Code samples

### cf CLI

```cf
cf ssl certificate-packs create \
    --certificate-authority <certificate-authority> \
    --hosts <hosts> \
    --type <type> \
    --validation-method <validation-method> \
    --validity-days <validity-days>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/zones/$ZONE_ID/ssl/certificate_packs/order \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"certificate_authority":"lets_encrypt","hosts":["example.com","*.example.com","www.example.com"],"type":"advanced","validation_method":"txt","validity_days":14}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const certificatePack = await client.ssl.certificatePacks.create({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  certificate_authority: 'lets_encrypt',
  hosts: ['example.com', '*.example.com', 'www.example.com'],
  type: 'advanced',
  validation_method: 'txt',
  validity_days: 14,
});

console.log(certificatePack.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
certificate_pack = client.ssl.certificate_packs.create(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    certificate_authority="lets_encrypt",
    hosts=["example.com", "*.example.com", "www.example.com"],
    type="advanced",
    validation_method="txt",
    validity_days=14,
)
print(certificate_pack.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/ssl"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  certificatePack, err := client.SSL.CertificatePacks.New(context.TODO(), ssl.CertificatePackNewParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    CertificateAuthority: cloudflare.F(ssl.CertificatePackNewParamsCertificateAuthorityLetsEncrypt),
    Hosts: cloudflare.F([]ssl.HostParam{"example.com", "*.example.com", "www.example.com"}),
    Type: cloudflare.F(ssl.CertificatePackNewParamsTypeAdvanced),
    ValidationMethod: cloudflare.F(ssl.CertificatePackNewParamsValidationMethodTXT),
    ValidityDays: cloudflare.F(ssl.CertificatePackNewParamsValidityDays14),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", certificatePack.ID)
}

```

### Terraform

```terraform
resource "cloudflare_certificate_pack" "example_certificate_pack" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  certificate_authority = "lets_encrypt"
  hosts = ["example.com", "*.example.com", "www.example.com"]
  type = "advanced"
  validation_method = "txt"
  validity_days = 14
  cloudflare_branding = false
}

# Import an existing cloudflare_certificate_pack:
# terraform import cloudflare_certificate_pack.example '<zone_id>/<certificate_pack_id>'
```

## Responses

### 200

Order Advanced Certificate Manager Certificate Pack response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "certificate_authority": "lets_encrypt",
    "hosts": [
      "example.com",
      "*.example.com",
      "www.example.com"
    ],
    "id": "3822ff90-ea29-44df-9e55-21300bb9419b",
    "status": "initializing",
    "type": "universal",
    "validation_method": "txt",
    "validity_days": 14
  }
}
```

- `errors` (`certificate-packs-order-advanced-certificate-manager-certificate-pack.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`certificate-packs-order-advanced-certificate-manager-certificate-pack.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`certificate-packs-order-advanced-certificate-manager-certificate-pack.response.200.errors.message`; string, required)
  - `documentation_url` (`certificate-packs-order-advanced-certificate-manager-certificate-pack.response.200.errors.documentation_url`; string, optional)
  - `source` (`certificate-packs-order-advanced-certificate-manager-certificate-pack.response.200.errors.source`; object, optional)
    - `pointer` (`certificate-packs-order-advanced-certificate-manager-certificate-pack.response.200.errors.source.pointer`; string, optional)
- `messages` (`certificate-packs-order-advanced-certificate-manager-certificate-pack.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`certificate-packs-order-advanced-certificate-manager-certificate-pack.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`certificate-packs-order-advanced-certificate-manager-certificate-pack.response.200.messages.message`; string, required)
  - `documentation_url` (`certificate-packs-order-advanced-certificate-manager-certificate-pack.response.200.messages.documentation_url`; string, optional)
  - `source` (`certificate-packs-order-advanced-certificate-manager-certificate-pack.response.200.messages.source`; object, optional)
    - `pointer` (`certificate-packs-order-advanced-certificate-manager-certificate-pack.response.200.messages.source.pointer`; string, optional)
- `success` (`certificate-packs-order-advanced-certificate-manager-certificate-pack.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`certificate-packs-order-advanced-certificate-manager-certificate-pack.response.200.result`; object, optional) — A newly ordered certificate pack. Certificates are not included until they are issued; get the certificate pack to retrieve them.
  - `hosts` (`certificate-packs-order-advanced-certificate-manager-certificate-pack.response.200.result.hosts`; array of string, required) — Comma separated list of valid host names for the certificate packs. Must contain the zone apex, may not contain more than 50 hosts, and may not be empty.
    - example: `["example.com","*.example.com","www.example.com"]`
  - `id` (`certificate-packs-order-advanced-certificate-manager-certificate-pack.response.200.result.id`; string, required) — The unique identifier for a certificate_pack.
    - example: `"3822ff90-ea29-44df-9e55-21300bb9419b"`
  - `status` (`certificate-packs-order-advanced-certificate-manager-certificate-pack.response.200.result.status`; string, required) — Status of certificate pack.
    - one of `"initializing"`, `"pending_validation"`, `"deleted"`, `"pending_issuance"`, `"pending_deployment"`, `"pending_deletion"`, `"pending_expiration"`, `"expired"`, `"active"`, `"initializing_timed_out"`, `"validation_timed_out"`, `"issuance_timed_out"`, `"deployment_timed_out"`, `"deletion_timed_out"`, `"pending_cleanup"`, `"staging_deployment"`, `"staging_active"`, `"deactivating"`, `"inactive"`, `"backup_issued"`, `"holding_deployment"` · example: `"initializing"`
  - `type` (`certificate-packs-order-advanced-certificate-manager-certificate-pack.response.200.result.type`; string, required) — Type of certificate pack.
    - one of `"mh_custom"`, `"managed_hostname"`, `"sni_custom"`, `"universal"`, `"advanced"`, `"total_tls"`, `"keyless"`, `"legacy_custom"` · example: `"universal"`
  - `certificate_authority` (`certificate-packs-order-advanced-certificate-manager-certificate-pack.response.200.result.certificate_authority`; string, optional) — Certificate Authority selected for the order. For information on any certificate authority specific details or restrictions [see this page for more details](https://developers.cloudflare.com/ssl/reference/certificate-authorities).
    - one of `"google"`, `"lets_encrypt"`, `"ssl_com"` · example: `"lets_encrypt"`
  - `validation_method` (`certificate-packs-order-advanced-certificate-manager-certificate-pack.response.200.result.validation_method`; string, optional) — Validation Method selected for the order.
    - one of `"txt"`, `"http"`, `"email"` · example: `"txt"`
  - `validity_days` (`certificate-packs-order-advanced-certificate-manager-certificate-pack.response.200.result.validity_days`; integer, optional) — Validity Days selected for the order.
    - one of `14`, `30`, `90`, `365`

### 4XX

Order Advanced Certificate Manager Certificate Pack response failure.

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

- `errors` (`certificate-packs-order-advanced-certificate-manager-certificate-pack.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`certificate-packs-order-advanced-certificate-manager-certificate-pack.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`certificate-packs-order-advanced-certificate-manager-certificate-pack.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`certificate-packs-order-advanced-certificate-manager-certificate-pack.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/ssl/certificate-packs/methods/create/index.md
