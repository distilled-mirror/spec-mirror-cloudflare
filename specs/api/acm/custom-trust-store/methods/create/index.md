---
title: "Upload Custom Origin Trust Store"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Upload Custom Origin Trust Store

Path: API Reference › ACM › Custom Trust Store

`POST /zones/{zone_id}/acm/custom_trust_store`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/acm/custom_trust_store`

Upload a root CA certificate to the Custom Origin Trust Store for a Zone. Only root CA certificates are accepted.

Accepted token permissions (at least one required): `SSL and Certificates Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`custom-origin-trust-store-create.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `certificate` (`custom-origin-trust-store-create.certificate`; string, required) — The root CA certificate in PEM format. Only root CA certificates are accepted; intermediate and leaf certificates are not supported.
  - example: `"-----BEGIN CERTIFICATE-----\nMIIDdjCCAl6gAwIBAgIJAPnMg0Fs+/B0MA0GCSqGSIb3DQEBCwUAMFsx...\n-----END CERTIFICATE-----\n"`

## Example request

```json
{
  "certificate": "-----BEGIN CERTIFICATE-----\nMIIDdjCCAl6gAwIBAgIJAPnMg0Fs+/B0MA0GCSqGSIb3DQEBCwUAMFsx...\n-----END CERTIFICATE-----\n"
}
```

## Code samples

### cf CLI

```cf
cf acm custom-trust-store create \
    --certificate <certificate>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/zones/$ZONE_ID/acm/custom_trust_store \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"certificate":"-----BEGIN CERTIFICATE-----\nMIIDdjCCAl6gAwIBAgIJAPnMg0Fs+/B0MA0GCSqGSIb3DQEBCwUAMFsx...\n-----END CERTIFICATE-----\n"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const customTrustStore = await client.acm.customTrustStore.create({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  certificate:
    '-----BEGIN CERTIFICATE-----\nMIIDdjCCAl6gAwIBAgIJAPnMg0Fs+/B0MA0GCSqGSIb3DQEBCwUAMFsx...\n-----END CERTIFICATE-----\n',
});

console.log(customTrustStore.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
custom_trust_store = client.acm.custom_trust_store.create(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    certificate="-----BEGIN CERTIFICATE-----\nMIIDdjCCAl6gAwIBAgIJAPnMg0Fs+/B0MA0GCSqGSIb3DQEBCwUAMFsx...\n-----END CERTIFICATE-----\n",
)
print(custom_trust_store.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/acm"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  customTrustStore, err := client.ACM.CustomTrustStore.New(context.TODO(), acm.CustomTrustStoreNewParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Certificate: cloudflare.F("-----BEGIN CERTIFICATE-----\nMIIDdjCCAl6gAwIBAgIJAPnMg0Fs+/B0MA0GCSqGSIb3DQEBCwUAMFsx...\n-----END CERTIFICATE-----\n"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", customTrustStore.ID)
}

```

### Terraform

```terraform
resource "cloudflare_custom_origin_trust_store" "example_custom_origin_trust_store" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  certificate = <<EOT
  -----BEGIN CERTIFICATE-----
  MIIDdjCCAl6gAwIBAgIJAPnMg0Fs+/B0MA0GCSqGSIb3DQEBCwUAMFsx...
  -----END CERTIFICATE-----

  EOT
}

# Import an existing cloudflare_custom_origin_trust_store:
# terraform import cloudflare_custom_origin_trust_store.example '<zone_id>/<custom_origin_trust_store_id>'
```

## Responses

### 200

Upload Custom Origin Trust Store response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "certificate": "-----BEGIN CERTIFICATE-----\nMIIDdjCCAl6gAwIBAgIJAPnMg0Fs+/B0MA0GCSqGSIb3DQEBCwUAMFsx...\n-----END CERTIFICATE-----\n",
    "expires_on": "2122-10-29T16:59:47Z",
    "id": "2458ce5a-0c35-4c7f-82c7-8e9487d3ff60",
    "issuer": "GlobalSign",
    "signature": "SHA256WithRSA",
    "status": "active",
    "updated_at": "2014-01-01T05:20:00Z",
    "uploaded_on": "2014-01-01T05:20:00Z"
  }
}
```

- `errors` (`custom-origin-trust-store-create.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`custom-origin-trust-store-create.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-origin-trust-store-create.response.200.errors.message`; string, required)
  - `documentation_url` (`custom-origin-trust-store-create.response.200.errors.documentation_url`; string, optional)
  - `source` (`custom-origin-trust-store-create.response.200.errors.source`; object, optional)
    - `pointer` (`custom-origin-trust-store-create.response.200.errors.source.pointer`; string, optional)
- `messages` (`custom-origin-trust-store-create.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`custom-origin-trust-store-create.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-origin-trust-store-create.response.200.messages.message`; string, required)
  - `documentation_url` (`custom-origin-trust-store-create.response.200.messages.documentation_url`; string, optional)
  - `source` (`custom-origin-trust-store-create.response.200.messages.source`; object, optional)
    - `pointer` (`custom-origin-trust-store-create.response.200.messages.source.pointer`; string, optional)
- `success` (`custom-origin-trust-store-create.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`custom-origin-trust-store-create.response.200.result`; object, optional)
  - `certificate` (`custom-origin-trust-store-create.response.200.result.certificate`; string, required) — The root CA certificate in PEM format. Only root CA certificates are accepted; intermediate and leaf certificates are not supported.
    - example: `"-----BEGIN CERTIFICATE-----\nMIIDdjCCAl6gAwIBAgIJAPnMg0Fs+/B0MA0GCSqGSIb3DQEBCwUAMFsx...\n-----END CERTIFICATE-----\n"`
  - `expires_on` (`custom-origin-trust-store-create.response.200.result.expires_on`; string, required) — When the certificate expires.
    - format: `date-time` · example: `"2122-10-29T16:59:47Z"`
  - `id` (`custom-origin-trust-store-create.response.200.result.id`; string, required) — Certificate identifier tag.
    - maxLength: `36` · example: `"2458ce5a-0c35-4c7f-82c7-8e9487d3ff60"`
  - `issuer` (`custom-origin-trust-store-create.response.200.result.issuer`; string, required) — The certificate authority that issued the certificate.
    - example: `"GlobalSign"`
  - `signature` (`custom-origin-trust-store-create.response.200.result.signature`; string, required) — The type of hash used for the certificate.
    - example: `"SHA256WithRSA"`
  - `status` (`custom-origin-trust-store-create.response.200.result.status`; string, required) — Status of the zone's custom SSL.
    - one of `"initializing"`, `"pending_deployment"`, `"active"`, `"pending_deletion"`, `"deleted"`, `"expired"` · example: `"active"`
  - `uploaded_on` (`custom-origin-trust-store-create.response.200.result.uploaded_on`; string, required) — When the certificate was uploaded to Cloudflare.
    - format: `date-time` · example: `"2014-01-01T05:20:00Z"`
  - `updated_at` (`custom-origin-trust-store-create.response.200.result.updated_at`; string, optional) — When the certificate was last modified. Only returned when uploading a certificate.
    - format: `date-time` · example: `"2014-01-01T05:20:00Z"`

### 4XX

Upload Custom Origin Trust Store response failure.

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

- `errors` (`custom-origin-trust-store-create.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`custom-origin-trust-store-create.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`custom-origin-trust-store-create.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`custom-origin-trust-store-create.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/acm/custom-trust-store/methods/create/index.md
