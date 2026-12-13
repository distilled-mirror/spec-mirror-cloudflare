---
title: "Delete Custom Hostname (and any issued SSL certificates)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Custom Hostname (and any issued SSL certificates)

Path: API Reference › Custom Hostnames

`DELETE /zones/{zone_id}/custom_hostnames/{custom_hostname_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/custom_hostnames/{custom_hostname_id}`

Permanently deletes a custom hostname and revokes any SSL certificates that were issued for it. This action cannot be undone.

Accepted token permissions (at least one required): `SSL and Certificates Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `custom_hostname_id` (`custom-hostname-for-a-zone-delete-custom-hostname-(-and-any-issued-ssl-certificates).path.custom_hostname_id`; string, required) — Custom hostname identifier tag.
  - maxLength: `36` · minLength: `36` · example: `"0d89c70d-ad9f-4843-b99f-6cc0252067e9"`
- `zone_id` (`custom-hostname-for-a-zone-delete-custom-hostname-(-and-any-issued-ssl-certificates).path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf custom-hostnames delete <custom-hostname-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/zones/$ZONE_ID/custom_hostnames/$CUSTOM_HOSTNAME_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const customHostname = await client.customHostnames.delete('0d89c70d-ad9f-4843-b99f-6cc0252067e9', {
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(customHostname.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
custom_hostname = client.custom_hostnames.delete(
    custom_hostname_id="0d89c70d-ad9f-4843-b99f-6cc0252067e9",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(custom_hostname.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/custom_hostnames"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  customHostname, err := client.CustomHostnames.Delete(
    context.TODO(),
    "0d89c70d-ad9f-4843-b99f-6cc0252067e9",
    custom_hostnames.CustomHostnameDeleteParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", customHostname.ID)
}

```

### Terraform

```terraform
resource "cloudflare_custom_hostname" "example_custom_hostname" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  hostname = "app.example.com"
  custom_metadata = {
    foo = "string"
  }
  custom_origin_server = "origin2.example.com"
  custom_origin_sni = "sni.example.com"
  ssl = {
    bundle_method = "ubiquitous"
    certificate_authority = "google"
    cloudflare_branding = false
    custom_cert_bundle = [{
      custom_certificate = <<EOT
      -----BEGIN CERTIFICATE-----
      MIIDdjCCAl6gAwIBAgIJAPnMg0Fs+/B0MA0GCSqGSIb3DQEBCwUAMFsx...
      -----END CERTIFICATE-----

      EOT
      custom_key = <<EOT
      -----BEGIN PRIVATE KEY-----
      MIIEvQIBADANBgkqhkiG9w0BAQEFAASCBKcwggSjAgEAAoIBAQC/SCB5...
      -----END PRIVATE KEY-----

      EOT
    }]
    custom_certificate = <<EOT
    -----BEGIN CERTIFICATE-----
    MIIFJDCCBAygAwIBAgIQD0ifmj/Yi5NP/2gdUySbfzANBgkqhkiG9w0BAQsFADBN
    MQswCQYDVQQGEwJVUzEVMBMGA1UEChMMRGlnaUNlcnQgSW5jMScwJQYDVQQDEx5E...SzSHfXp5lnu/3V08I72q1QNzOCgY1XeL4GKVcj4or6cT6tX6oJH7ePPmfrBfqI/O
    OeH8gMJ+FuwtXYEPa4hBf38M5eU5xWG7
    -----END CERTIFICATE-----

    EOT
    custom_csr_id = "7b163417-1d2b-4c84-a38a-2fb7a0cd7752"
    custom_key = <<EOT
    -----BEGIN RSA PRIVATE KEY-----
    MIIEowIBAAKCAQEAwQHoetcl9+5ikGzV6cMzWtWPJHqXT3wpbEkRU9Yz7lgvddmG
    dtcGbg/1CGZu0jJGkMoppoUo4c3dts3iwqRYmBikUP77wwY2QGmDZw2FvkJCJlKn
    abIRuGvBKwzESIXgKk2016aTP6/dAjEHyo6SeoK8lkIySUvK0fyOVlsiEsCmOpid
    tnKX/a+50GjB79CJH4ER2lLVZnhePFR/zUOyPxZQQ4naHf7yu/b5jhO0f8fwt+py
    FxIXjbEIdZliWRkRMtzrHOJIhrmJ2A1J7iOrirbbwillwjjNVUWPf3IJ3M12S9pE
    ewooaeO2izNTERcG9HzAacbVRn2Y2SWIyT/18QIDAQABAoIBACbhTYXBZYKmYPCb
    HBR1IBlCQA2nLGf0qRuJNJZg5iEzXows/6tc8YymZkQE7nolapWsQ+upk2y5Xdp/
    axiuprIs9JzkYK8Ox0r+dlwCG1kSW+UAbX0bQ/qUqlsTvU6muVuMP8vZYHxJ3wmb
    +ufRBKztPTQ/rYWaYQcgC0RWI20HTFBMxlTAyNxYNWzX7RKFkGVVyB9RsAtmcc8g
    +j4OdosbfNoJPS0HeIfNpAznDfHKdxDk2Yc1tV6RHBrC1ynyLE9+TaflIAdo2MVv
    KLMLq51GqYKtgJFIlBRPQqKoyXdz3fGvXrTkf/WY9QNq0J1Vk5ERePZ54mN8iZB7
    9lwy/AkCgYEA6FXzosxswaJ2wQLeoYc7ceaweX/SwTvxHgXzRyJIIT0eJWgx13Wo
    /WA3Iziimsjf6qE+SI/8laxPp2A86VMaIt3Z3mJN/CqSVGw8LK2AQst+OwdPyDMu
    iacE8lj/IFGC8mwNUAb9CzGU3JpU4PxxGFjS/eMtGeRXCWkK4NE+G08CgYEA1Kp9
    N2JrVlqUz+gAX+LPmE9OEMAS9WQSQsfCHGogIFDGGcNf7+uwBM7GAaSJIP01zcoe
    VAgWdzXCv3FLhsaZoJ6RyLOLay5phbu1iaTr4UNYm5WtYTzMzqh8l1+MFFDl9xDB
    vULuCIIrglM5MeS/qnSg1uMoH2oVPj9TVst/ir8CgYEAxrI7Ws9Zc4Bt70N1As+U
    lySjaEVZCMkqvHJ6TCuVZFfQoE0r0whdLdRLU2PsLFP+q7qaeZQqgBaNSKeVcDYR
    9B+nY/jOmQoPewPVsp/vQTCnE/R81spu0mp0YI6cIheT1Z9zAy322svcc43JaWB7
    mEbeqyLOP4Z4qSOcmghZBSECgYACvR9Xs0DGn+wCsW4vze/2ei77MD4OQvepPIFX
    dFZtlBy5ADcgE9z0cuVB6CiL8DbdK5kwY9pGNr8HUCI03iHkW6Zs+0L0YmihfEVe
    PG19PSzK9CaDdhD9KFZSbLyVFmWfxOt50H7YRTTiPMgjyFpfi5j2q348yVT0tEQS
    fhRqaQKBgAcWPokmJ7EbYQGeMbS7HC8eWO/RyamlnSffdCdSc7ue3zdVJxpAkQ8W
    qu80pEIF6raIQfAf8MXiiZ7auFOSnHQTXUbhCpvDLKi0Mwq3G8Pl07l+2s6dQG6T
    lv6XTQaMyf6n1yjzL+fzDrH3qXMxHMO/b13EePXpDMpY7HQpoLDi
    -----END RSA PRIVATE KEY-----

    EOT
    method = "http"
    settings = {
      ciphers = ["ECDHE-RSA-AES128-GCM-SHA256", "AES128-SHA"]
      early_hints = "on"
      http2 = "on"
      min_tls_version = "1.2"
      tls_1_3 = "on"
    }
    type = "dv"
    wildcard = false
  }
}

# Import an existing cloudflare_custom_hostname:
# terraform import cloudflare_custom_hostname.example '<zone_id>/<custom_hostname_id>'
```

## Responses

### 200

Delete Custom Hostname (and any issued SSL certificates) response.

#### Example

```json
{
  "id": "0d89c70d-ad9f-4843-b99f-6cc0252067e9"
}
```

- `id` (`custom-hostname-for-a-zone-delete-custom-hostname-(-and-any-issued-ssl-certificates).response.200.id`; string, optional) — Custom hostname identifier tag.
  - maxLength: `36` · minLength: `36` · example: `"0d89c70d-ad9f-4843-b99f-6cc0252067e9"`

### 4XX

Delete Custom Hostname (and any issued SSL certificates) response failure.

#### Example

```json
{
  "id": "0d89c70d-ad9f-4843-b99f-6cc0252067e9",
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

- `errors` (`custom-hostname-for-a-zone-delete-custom-hostname-(-and-any-issued-ssl-certificates).response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`custom-hostname-for-a-zone-delete-custom-hostname-(-and-any-issued-ssl-certificates).response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`custom-hostname-for-a-zone-delete-custom-hostname-(-and-any-issued-ssl-certificates).response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`custom-hostname-for-a-zone-delete-custom-hostname-(-and-any-issued-ssl-certificates).response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `id` (`custom-hostname-for-a-zone-delete-custom-hostname-(-and-any-issued-ssl-certificates).response.4XX.id`; string, optional) — Custom hostname identifier tag.
  - maxLength: `36` · minLength: `36` · example: `"0d89c70d-ad9f-4843-b99f-6cc0252067e9"`


Source: https://docs.cf-api-docs.workers.dev/api/custom-hostnames/methods/delete/index.md
