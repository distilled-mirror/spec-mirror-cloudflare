---
title: "Restart Validation or Update Advanced Certificate Manager Certificate Pack"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Restart Validation or Update Advanced Certificate Manager Certificate Pack

Path: API Reference › SSL › Certificate Packs

`PATCH /zones/{zone_id}/ssl/certificate_packs/{certificate_pack_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/ssl/certificate_packs/{certificate_pack_id}`

For a given zone, restart validation or add cloudflare branding for an advanced certificate pack.  The former is only a validation operation for a Certificate Pack in a validation_timed_out status.

Accepted token permissions (at least one required): `SSL and Certificates Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `certificate_pack_id` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.path.certificate_pack_id`; string, required) — The unique identifier for a certificate_pack.
  - example: `"3822ff90-ea29-44df-9e55-21300bb9419b"`
- `zone_id` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `cloudflare_branding` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.cloudflare_branding`; boolean, optional) — Whether or not to add Cloudflare Branding for the order. This will add a subdomain of sni.cloudflaressl.com as the Common Name if set to true.
  - example: `false`

## Example request

```json
{
  "cloudflare_branding": false
}
```

## Code samples

### cf CLI

```cf
cf ssl certificate-packs edit <certificate-pack-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/zones/$ZONE_ID/ssl/certificate_packs/$CERTIFICATE_PACK_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"cloudflare_branding":false}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.ssl.certificatePacks.edit('3822ff90-ea29-44df-9e55-21300bb9419b', {
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(response.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.ssl.certificate_packs.edit(
    certificate_pack_id="3822ff90-ea29-44df-9e55-21300bb9419b",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response.id)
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
  response, err := client.SSL.CertificatePacks.Edit(
    context.TODO(),
    "3822ff90-ea29-44df-9e55-21300bb9419b",
    ssl.CertificatePackEditParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ID)
}

```

## Responses

### 200

Restart Validation for Advanced Certificate Manager Certificate Pack response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "certificate_authority": "lets_encrypt",
    "certificates": [
      {
        "bundle_method": "ubiquitous",
        "expires_on": "2024-01-01T00:00:00Z",
        "geo_restrictions": {
          "label": "us"
        },
        "hosts": [
          "example.com",
          "*.example.com"
        ],
        "id": "7e7b8deba8538af625850b7b2530034c",
        "issuer": "Let's Encrypt",
        "modified_on": "2014-01-01T05:20:00Z",
        "priority": 0,
        "signature": "ECDSAWithSHA256",
        "status": "active",
        "uploaded_on": "2014-01-01T05:20:00Z",
        "zone_id": "023e105f4ecef8ad9ca31a8372d0c353"
      }
    ],
    "cloudflare_branding": false,
    "dcv_delegation_records": [
      {
        "cname": "_acme-challenge.example.com",
        "cname_target": "dcv.cloudflare.com",
        "emails": [
          "administrator@example.com",
          "webmaster@example.com"
        ],
        "http_body": "ca3-574923932a82475cb8592200f1a2a23d",
        "http_url": "http://app.example.com/.well-known/pki-validation/ca3-da12a1c25e7b48cf80408c6c1763b8a2.txt",
        "status": "pending",
        "txt_name": "_acme-challenge.app.example.com",
        "txt_value": "810b7d5f01154524b961ba0cd578acc2"
      }
    ],
    "hosts": [
      "example.com",
      "*.example.com",
      "www.example.com"
    ],
    "id": "3822ff90-ea29-44df-9e55-21300bb9419b",
    "primary_certificate": "7e7b8deba8538af625850b7b2530034c",
    "status": "initializing",
    "type": "universal",
    "validation_errors": [
      {
        "message": "SERVFAIL looking up CAA for app.example.com"
      }
    ],
    "validation_method": "txt",
    "validation_records": [
      {
        "cname": "_acme-challenge.example.com",
        "cname_target": "dcv.cloudflare.com",
        "emails": [
          "administrator@example.com",
          "webmaster@example.com"
        ],
        "http_body": "ca3-574923932a82475cb8592200f1a2a23d",
        "http_url": "http://app.example.com/.well-known/pki-validation/ca3-da12a1c25e7b48cf80408c6c1763b8a2.txt",
        "status": "pending",
        "txt_name": "_acme-challenge.app.example.com",
        "txt_value": "810b7d5f01154524b961ba0cd578acc2"
      }
    ],
    "validity_days": 14
  }
}
```

- `errors` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.errors.message`; string, required)
  - `documentation_url` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.errors.documentation_url`; string, optional)
  - `source` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.errors.source`; object, optional)
    - `pointer` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.errors.source.pointer`; string, optional)
- `messages` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.messages.message`; string, required)
  - `documentation_url` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.messages.documentation_url`; string, optional)
  - `source` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.messages.source`; object, optional)
    - `pointer` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.messages.source.pointer`; string, optional)
- `success` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.result`; object, optional) — A certificate pack with all its properties.
  - `certificates` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.result.certificates`; array of object, required) — Array of certificates in this pack.
    - `hosts` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.result.certificates.hosts`; array of string, required) — Hostnames covered by this certificate.
      - example: `["example.com","*.example.com"]`
    - `id` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.result.certificates.id`; string, required) — Certificate identifier.
      - example: `"7e7b8deba8538af625850b7b2530034c"`
    - `status` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.result.certificates.status`; string, required) — Certificate status.
      - example: `"active"`
    - `bundle_method` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.result.certificates.bundle_method`; string, optional) — Certificate bundle method.
      - example: `"ubiquitous"`
    - `expires_on` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.result.certificates.expires_on`; string, optional) — When the certificate from the authority expires.
      - format: `date-time` · example: `"2024-01-01T00:00:00Z"`
    - `geo_restrictions` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.result.certificates.geo_restrictions`; object, optional) — Specify the region where your private key can be held locally.
      - `label` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.result.certificates.geo_restrictions.label`; string, optional)
        - one of `"us"`, `"eu"`, `"highest_security"` · example: `"us"`
    - `issuer` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.result.certificates.issuer`; string, optional) — The certificate authority that issued the certificate.
      - example: `"Let's Encrypt"`
    - `modified_on` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.result.certificates.modified_on`; string, optional) — When the certificate was last modified.
      - format: `date-time` · example: `"2014-01-01T05:20:00Z"`
    - `priority` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.result.certificates.priority`; number, optional) — The order/priority in which the certificate will be used.
    - `signature` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.result.certificates.signature`; string, optional) — The type of hash used for the certificate.
      - example: `"ECDSAWithSHA256"`
    - `uploaded_on` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.result.certificates.uploaded_on`; string, optional) — When the certificate was uploaded to Cloudflare.
      - format: `date-time` · example: `"2014-01-01T05:20:00Z"`
    - `zone_id` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.result.certificates.zone_id`; string, optional) — Identifier.
      - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `hosts` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.result.hosts`; array of string, required) — Comma separated list of valid host names for the certificate packs. Must contain the zone apex, may not contain more than 50 hosts, and may not be empty.
    - example: `["example.com","*.example.com","www.example.com"]`
  - `id` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.result.id`; string, required) — The unique identifier for a certificate_pack.
    - example: `"3822ff90-ea29-44df-9e55-21300bb9419b"`
  - `status` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.result.status`; string, required) — Status of certificate pack.
    - one of `"initializing"`, `"pending_validation"`, `"deleted"`, `"pending_issuance"`, `"pending_deployment"`, `"pending_deletion"`, `"pending_expiration"`, `"expired"`, `"active"`, `"initializing_timed_out"`, `"validation_timed_out"`, `"issuance_timed_out"`, `"deployment_timed_out"`, `"deletion_timed_out"`, `"pending_cleanup"`, `"staging_deployment"`, `"staging_active"`, `"deactivating"`, `"inactive"`, `"backup_issued"`, `"holding_deployment"` · example: `"initializing"`
  - `type` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.result.type`; string, required) — Type of certificate pack.
    - one of `"mh_custom"`, `"managed_hostname"`, `"sni_custom"`, `"universal"`, `"advanced"`, `"total_tls"`, `"keyless"`, `"legacy_custom"` · example: `"universal"`
  - `certificate_authority` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.result.certificate_authority`; string, optional) — Certificate Authority selected for the order. For information on any certificate authority specific details or restrictions [see this page for more details](https://developers.cloudflare.com/ssl/reference/certificate-authorities).
    - one of `"google"`, `"lets_encrypt"`, `"ssl_com"` · example: `"lets_encrypt"`
  - `cloudflare_branding` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.result.cloudflare_branding`; boolean, optional) — Whether or not to add Cloudflare Branding for the order. This will add a subdomain of sni.cloudflaressl.com as the Common Name if set to true.
    - example: `false`
  - `dcv_delegation_records` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.result.dcv_delegation_records`; array of object, optional) — DCV Delegation records for domain validation.
    - `cname` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.result.dcv_delegation_records.cname`; string, optional) — The CNAME record hostname for DCV delegation.
      - example: `"_acme-challenge.example.com"`
    - `cname_target` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.result.dcv_delegation_records.cname_target`; string, optional) — The CNAME record target value for DCV delegation.
      - example: `"dcv.cloudflare.com"`
    - `emails` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.result.dcv_delegation_records.emails`; array of string, optional) — The set of email addresses that the certificate authority (CA) will use to complete domain validation.
      - example: `["administrator@example.com","webmaster@example.com"]`
    - `http_body` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.result.dcv_delegation_records.http_body`; string, optional) — The content that the certificate authority (CA) will expect to find at the http_url during the domain validation.
      - example: `"ca3-574923932a82475cb8592200f1a2a23d"`
    - `http_url` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.result.dcv_delegation_records.http_url`; string, optional) — The url that will be checked during domain validation.
      - example: `"http://app.example.com/.well-known/pki-validation/ca3-da12a1c25e7b48cf80408c6c1763b8a2.txt"`
    - `status` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.result.dcv_delegation_records.status`; string, optional) — Status of the validation record.
      - example: `"pending"`
    - `txt_name` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.result.dcv_delegation_records.txt_name`; string, optional) — The hostname that the certificate authority (CA) will check for a TXT record during domain validation .
      - example: `"_acme-challenge.app.example.com"`
    - `txt_value` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.result.dcv_delegation_records.txt_value`; string, optional) — The TXT record that the certificate authority (CA) will check during domain validation.
      - example: `"810b7d5f01154524b961ba0cd578acc2"`
  - `primary_certificate` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.result.primary_certificate`; string, optional) — Identifier of the primary certificate in a pack.
    - example: `"7e7b8deba8538af625850b7b2530034c"`
  - `validation_errors` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.result.validation_errors`; array of object, optional) — Domain validation errors that have been received by the certificate authority (CA).
    - `message` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.result.validation_errors.message`; string, optional) — A domain validation error.
      - example: `"SERVFAIL looking up CAA for app.example.com"`
  - `validation_method` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.result.validation_method`; string, optional) — Validation Method selected for the order.
    - one of `"txt"`, `"http"`, `"email"` · example: `"txt"`
  - `validation_records` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.result.validation_records`; array of object, optional) — Certificates' validation records.
    - `cname` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.result.validation_records.cname`; string, optional) — The CNAME record hostname for DCV delegation.
      - example: `"_acme-challenge.example.com"`
    - `cname_target` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.result.validation_records.cname_target`; string, optional) — The CNAME record target value for DCV delegation.
      - example: `"dcv.cloudflare.com"`
    - `emails` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.result.validation_records.emails`; array of string, optional) — The set of email addresses that the certificate authority (CA) will use to complete domain validation.
      - example: `["administrator@example.com","webmaster@example.com"]`
    - `http_body` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.result.validation_records.http_body`; string, optional) — The content that the certificate authority (CA) will expect to find at the http_url during the domain validation.
      - example: `"ca3-574923932a82475cb8592200f1a2a23d"`
    - `http_url` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.result.validation_records.http_url`; string, optional) — The url that will be checked during domain validation.
      - example: `"http://app.example.com/.well-known/pki-validation/ca3-da12a1c25e7b48cf80408c6c1763b8a2.txt"`
    - `status` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.result.validation_records.status`; string, optional) — Status of the validation record.
      - example: `"pending"`
    - `txt_name` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.result.validation_records.txt_name`; string, optional) — The hostname that the certificate authority (CA) will check for a TXT record during domain validation .
      - example: `"_acme-challenge.app.example.com"`
    - `txt_value` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.result.validation_records.txt_value`; string, optional) — The TXT record that the certificate authority (CA) will check during domain validation.
      - example: `"810b7d5f01154524b961ba0cd578acc2"`
  - `validity_days` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.200.result.validity_days`; integer, optional) — Validity Days selected for the order.
    - one of `14`, `30`, `90`, `365`

### 4XX

Restart Validation for Advanced Certificate Manager Certificate Pack response failure.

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

- `errors` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`certificate-packs-restart-validation-for-advanced-certificate-manager-certificate-pack.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/ssl/certificate-packs/methods/edit/index.md
