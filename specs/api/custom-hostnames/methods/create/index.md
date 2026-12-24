---
title: "Create Custom Hostname"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create Custom Hostname

Path: API Reference › Custom Hostnames

`POST /zones/{zone_id}/custom_hostnames`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/custom_hostnames`

Add a new custom hostname and request that an SSL certificate be issued for it. One of three validation methods—http, txt, email—should be used, with 'http' recommended if the CNAME is already in place (or will be soon). Specifying 'email' will send an email to the WHOIS contacts on file for the base domain plus hostmaster, postmaster, webmaster, admin, administrator. If http is used and the domain is not already pointing to the Managed CNAME host, the PATCH method must be used once it is (to complete validation).  Enable bundling of certificates using the custom_cert_bundle field. The bundling process requires the following condition One certificate in the bundle must use an RSA, and the other must use an ECDSA.

Accepted token permissions (at least one required): `SSL and Certificates Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`custom-hostname-for-a-zone-create-custom-hostname.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `hostname` (`custom-hostname-for-a-zone-create-custom-hostname.hostname`; string, required) — The custom hostname that will point to your hostname via CNAME.
  - maxLength: `255` · example: `"app.example.com"`
- `custom_metadata` (`custom-hostname-for-a-zone-create-custom-hostname.custom_metadata`; map of string, optional) — Unique key/value metadata for this hostname. These are per-hostname (customer) settings.
- `custom_origin_server` (`custom-hostname-for-a-zone-create-custom-hostname.custom_origin_server`; string, optional) — a valid hostname that’s been added to your DNS zone as an A, AAAA, or CNAME record.
  - example: `"origin2.example.com"`
- `custom_origin_sni` (`custom-hostname-for-a-zone-create-custom-hostname.custom_origin_sni`; string, optional) — A hostname that will be sent to your custom origin server as SNI for TLS handshake. This can be a valid subdomain of the zone or custom origin server name or the string ':request_host_header:' which will cause the host header in the request to be used as SNI. Not configurable with default/fallback origin server.
  - example: `"sni.example.com"`
- `ssl` (`custom-hostname-for-a-zone-create-custom-hostname.ssl`; tls-certificates-and-hostnames\_sslpost, optional) — SSL properties used when creating the custom hostname.
  - one of the following:
    - `object`
      - `bundle_method` (`custom-hostname-for-a-zone-create-custom-hostname.ssl.1.bundle_method`; string, optional) — A ubiquitous bundle has the highest probability of being verified everywhere, even by clients using outdated or unusual trust stores. An optimal bundle uses the shortest chain and newest intermediates. And the force bundle verifies the chain, but does not otherwise modify it.
        - one of `"ubiquitous"`, `"optimal"`, `"force"` · default: `"ubiquitous"` · example: `"ubiquitous"`
      - `certificate_authority` (`custom-hostname-for-a-zone-create-custom-hostname.ssl.1.certificate_authority`; string, optional) — The Certificate Authority that will issue the certificate.
        - one of `"digicert"`, `"google"`, `"lets_encrypt"`, `"ssl_com"` · example: `"google"`
      - `cloudflare_branding` (`custom-hostname-for-a-zone-create-custom-hostname.ssl.1.cloudflare_branding`; boolean, optional) — Whether or not to add Cloudflare Branding for the order. This will add a subdomain of sni.cloudflaressl.com as the Common Name if set to true.
        - example: `false`
      - `custom_cert_bundle` (`custom-hostname-for-a-zone-create-custom-hostname.ssl.1.custom_cert_bundle`; array of object, optional) — Array of custom certificate and key pairs (1 or 2 pairs allowed).
        - `custom_certificate` (`custom-hostname-for-a-zone-create-custom-hostname.ssl.1.custom_cert_bundle.custom_certificate`; string, required) — If a custom uploaded certificate is used.
          - example: `"-----BEGIN CERTIFICATE-----\nMIIDdjCCAl6gAwIBAgIJAPnMg0Fs+/B0MA0GCSqGSIb3DQEBCwUAMFsx...\n-----END CERTIFICATE-----\n"`
        - `custom_key` (`custom-hostname-for-a-zone-create-custom-hostname.ssl.1.custom_cert_bundle.custom_key`; string, required) — The key for a custom uploaded certificate.
          - example: `"-----BEGIN PRIVATE KEY-----\nMIIEvQIBADANBgkqhkiG9w0BAQEFAASCBKcwggSjAgEAAoIBAQC/SCB5...\n-----END PRIVATE KEY-----\n"`
      - `custom_certificate` (`custom-hostname-for-a-zone-create-custom-hostname.ssl.1.custom_certificate`; string, optional) — If a custom uploaded certificate is used.
        - example: `"-----BEGIN CERTIFICATE-----\nMIIFJDCCBAygAwIBAgIQD0ifmj/Yi5NP/2gdUySbfzANBgkqhkiG9w0BAQsFADBN\nMQswCQYDVQQGEwJVUzEVMBMGA1UEChMMRGlnaUNlcnQgSW5jMScwJQYDVQQDEx5E...SzSHfXp5lnu/3V08I72q1QNzOCgY1XeL4GKVcj4or6cT6tX6oJH7ePPmfrBfqI/O\nOeH8gMJ+FuwtXYEPa4hBf38M5eU5xWG7\n-----END CERTIFICATE-----\n"`
      - `custom_csr_id` (`custom-hostname-for-a-zone-create-custom-hostname.ssl.1.custom_csr_id`; string, optional) — The identifier for the Custom CSR that was used.
        - example: `"7b163417-1d2b-4c84-a38a-2fb7a0cd7752"`
      - `custom_key` (`custom-hostname-for-a-zone-create-custom-hostname.ssl.1.custom_key`; string, optional) — The key for a custom uploaded certificate.
        - example: `"-----BEGIN RSA PRIVATE KEY-----\nMIIEowIBAAKCAQEAwQHoetcl9+5ikGzV6cMzWtWPJHqXT3wpbEkRU9Yz7lgvddmG\ndtcGbg/1CGZu0jJGkMoppoUo4c3dts3iwqRYmBikUP77wwY2QGmDZw2FvkJCJlKn\nabIRuGvBKwzESIXgKk2016aTP6/dAjEHyo6SeoK8lkIySUvK0fyOVlsiEsCmOpid\ntnKX/a+50GjB79CJH4ER2lLVZnhePFR/zUOyPxZQQ4naHf7yu/b5jhO0f8fwt+py\nFxIXjbEIdZliWRkRMtzrHOJIhrmJ2A1J7iOrirbbwillwjjNVUWPf3IJ3M12S9pE\newooaeO2izNTERcG9HzAacbVRn2Y2SWIyT/18QIDAQABAoIBACbhTYXBZYKmYPCb\nHBR1IBlCQA2nLGf0qRuJNJZg5iEzXows/6tc8YymZkQE7nolapWsQ+upk2y5Xdp/\naxiuprIs9JzkYK8Ox0r+dlwCG1kSW+UAbX0bQ/qUqlsTvU6muVuMP8vZYHxJ3wmb\n+ufRBKztPTQ/rYWaYQcgC0RWI20HTFBMxlTAyNxYNWzX7RKFkGVVyB9RsAtmcc8g\n+j4OdosbfNoJPS0HeIfNpAznDfHKdxDk2Yc1tV6RHBrC1ynyLE9+TaflIAdo2MVv\nKLMLq51GqYKtgJFIlBRPQqKoyXdz3fGvXrTkf/WY9QNq0J1Vk5ERePZ54mN8iZB7\n9lwy/AkCgYEA6FXzosxswaJ2wQLeoYc7ceaweX/SwTvxHgXzRyJIIT0eJWgx13Wo\n/WA3Iziimsjf6qE+SI/8laxPp2A86VMaIt3Z3mJN/CqSVGw8LK2AQst+OwdPyDMu\niacE8lj/IFGC8mwNUAb9CzGU3JpU4PxxGFjS/eMtGeRXCWkK4NE+G08CgYEA1Kp9\nN2JrVlqUz+gAX+LPmE9OEMAS9WQSQsfCHGogIFDGGcNf7+uwBM7GAaSJIP01zcoe\nVAgWdzXCv3FLhsaZoJ6RyLOLay5phbu1iaTr4UNYm5WtYTzMzqh8l1+MFFDl9xDB\nvULuCIIrglM5MeS/qnSg1uMoH2oVPj9TVst/ir8CgYEAxrI7Ws9Zc4Bt70N1As+U\nlySjaEVZCMkqvHJ6TCuVZFfQoE0r0whdLdRLU2PsLFP+q7qaeZQqgBaNSKeVcDYR\n9B+nY/jOmQoPewPVsp/vQTCnE/R81spu0mp0YI6cIheT1Z9zAy322svcc43JaWB7\nmEbeqyLOP4Z4qSOcmghZBSECgYACvR9Xs0DGn+wCsW4vze/2ei77MD4OQvepPIFX\ndFZtlBy5ADcgE9z0cuVB6CiL8DbdK5kwY9pGNr8HUCI03iHkW6Zs+0L0YmihfEVe\nPG19PSzK9CaDdhD9KFZSbLyVFmWfxOt50H7YRTTiPMgjyFpfi5j2q348yVT0tEQS\nfhRqaQKBgAcWPokmJ7EbYQGeMbS7HC8eWO/RyamlnSffdCdSc7ue3zdVJxpAkQ8W\nqu80pEIF6raIQfAf8MXiiZ7auFOSnHQTXUbhCpvDLKi0Mwq3G8Pl07l+2s6dQG6T\nlv6XTQaMyf6n1yjzL+fzDrH3qXMxHMO/b13EePXpDMpY7HQpoLDi\n-----END RSA PRIVATE KEY-----\n"`
      - `method` (`custom-hostname-for-a-zone-create-custom-hostname.ssl.1.method`; string, optional) — Domain control validation (DCV) method used for this hostname.
        - one of `"http"`, `"txt"`, `"email"` · example: `"http"`
      - `settings` (`custom-hostname-for-a-zone-create-custom-hostname.ssl.1.settings`; object, optional) — SSL specific settings.
        - `ciphers` (`custom-hostname-for-a-zone-create-custom-hostname.ssl.1.settings.ciphers`; array of string, optional) — An allowlist of ciphers for TLS termination. These ciphers must be in the BoringSSL format.
          - example: `["ECDHE-RSA-AES128-GCM-SHA256","AES128-SHA"]`
        - `early_hints` (`custom-hostname-for-a-zone-create-custom-hostname.ssl.1.settings.early_hints`; string, optional) — Whether or not Early Hints is enabled.
          - one of `"on"`, `"off"` · example: `"on"`
        - `http2` (`custom-hostname-for-a-zone-create-custom-hostname.ssl.1.settings.http2`; string, optional) — Whether or not HTTP2 is enabled.
          - one of `"on"`, `"off"` · example: `"on"`
        - `min_tls_version` (`custom-hostname-for-a-zone-create-custom-hostname.ssl.1.settings.min_tls_version`; string, optional) — The minimum TLS version supported.
          - one of `"1.0"`, `"1.1"`, `"1.2"`, `"1.3"` · example: `"1.2"`
        - `tls_1_3` (`custom-hostname-for-a-zone-create-custom-hostname.ssl.1.settings.tls_1_3`; string, optional) — Whether or not TLS 1.3 is enabled.
          - one of `"on"`, `"off"` · example: `"on"`
      - `type` (`custom-hostname-for-a-zone-create-custom-hostname.ssl.1.type`; string, optional) — Level of validation to be used for this hostname. Domain validation (dv) must be used.
        - one of `"dv"` · example: `"dv"`
      - `wildcard` (`custom-hostname-for-a-zone-create-custom-hostname.ssl.1.wildcard`; boolean, optional) — Indicates whether the certificate covers a wildcard.
        - example: `false`

## Example request

```json
{
  "custom_metadata": {
    "property1": "string",
    "property2": "string"
  },
  "custom_origin_server": "origin2.example.com",
  "custom_origin_sni": "sni.example.com",
  "hostname": "app.example.com",
  "ssl": {
    "bundle_method": "ubiquitous",
    "certificate_authority": "google",
    "cloudflare_branding": false,
    "custom_cert_bundle": [
      {
        "custom_certificate": "-----BEGIN CERTIFICATE-----\nMIIDdjCCAl6gAwIBAgIJAPnMg0Fs+/B0MA0GCSqGSIb3DQEBCwUAMFsx...\n-----END CERTIFICATE-----\n",
        "custom_key": "-----BEGIN PRIVATE KEY-----\nMIIEvQIBADANBgkqhkiG9w0BAQEFAASCBKcwggSjAgEAAoIBAQC/SCB5...\n-----END PRIVATE KEY-----\n"
      }
    ],
    "custom_certificate": "-----BEGIN CERTIFICATE-----\nMIIFJDCCBAygAwIBAgIQD0ifmj/Yi5NP/2gdUySbfzANBgkqhkiG9w0BAQsFADBN\nMQswCQYDVQQGEwJVUzEVMBMGA1UEChMMRGlnaUNlcnQgSW5jMScwJQYDVQQDEx5E...SzSHfXp5lnu/3V08I72q1QNzOCgY1XeL4GKVcj4or6cT6tX6oJH7ePPmfrBfqI/O\nOeH8gMJ+FuwtXYEPa4hBf38M5eU5xWG7\n-----END CERTIFICATE-----\n",
    "custom_csr_id": "7b163417-1d2b-4c84-a38a-2fb7a0cd7752",
    "custom_key": "-----BEGIN RSA PRIVATE KEY-----\nMIIEowIBAAKCAQEAwQHoetcl9+5ikGzV6cMzWtWPJHqXT3wpbEkRU9Yz7lgvddmG\ndtcGbg/1CGZu0jJGkMoppoUo4c3dts3iwqRYmBikUP77wwY2QGmDZw2FvkJCJlKn\nabIRuGvBKwzESIXgKk2016aTP6/dAjEHyo6SeoK8lkIySUvK0fyOVlsiEsCmOpid\ntnKX/a+50GjB79CJH4ER2lLVZnhePFR/zUOyPxZQQ4naHf7yu/b5jhO0f8fwt+py\nFxIXjbEIdZliWRkRMtzrHOJIhrmJ2A1J7iOrirbbwillwjjNVUWPf3IJ3M12S9pE\newooaeO2izNTERcG9HzAacbVRn2Y2SWIyT/18QIDAQABAoIBACbhTYXBZYKmYPCb\nHBR1IBlCQA2nLGf0qRuJNJZg5iEzXows/6tc8YymZkQE7nolapWsQ+upk2y5Xdp/\naxiuprIs9JzkYK8Ox0r+dlwCG1kSW+UAbX0bQ/qUqlsTvU6muVuMP8vZYHxJ3wmb\n+ufRBKztPTQ/rYWaYQcgC0RWI20HTFBMxlTAyNxYNWzX7RKFkGVVyB9RsAtmcc8g\n+j4OdosbfNoJPS0HeIfNpAznDfHKdxDk2Yc1tV6RHBrC1ynyLE9+TaflIAdo2MVv\nKLMLq51GqYKtgJFIlBRPQqKoyXdz3fGvXrTkf/WY9QNq0J1Vk5ERePZ54mN8iZB7\n9lwy/AkCgYEA6FXzosxswaJ2wQLeoYc7ceaweX/SwTvxHgXzRyJIIT0eJWgx13Wo\n/WA3Iziimsjf6qE+SI/8laxPp2A86VMaIt3Z3mJN/CqSVGw8LK2AQst+OwdPyDMu\niacE8lj/IFGC8mwNUAb9CzGU3JpU4PxxGFjS/eMtGeRXCWkK4NE+G08CgYEA1Kp9\nN2JrVlqUz+gAX+LPmE9OEMAS9WQSQsfCHGogIFDGGcNf7+uwBM7GAaSJIP01zcoe\nVAgWdzXCv3FLhsaZoJ6RyLOLay5phbu1iaTr4UNYm5WtYTzMzqh8l1+MFFDl9xDB\nvULuCIIrglM5MeS/qnSg1uMoH2oVPj9TVst/ir8CgYEAxrI7Ws9Zc4Bt70N1As+U\nlySjaEVZCMkqvHJ6TCuVZFfQoE0r0whdLdRLU2PsLFP+q7qaeZQqgBaNSKeVcDYR\n9B+nY/jOmQoPewPVsp/vQTCnE/R81spu0mp0YI6cIheT1Z9zAy322svcc43JaWB7\nmEbeqyLOP4Z4qSOcmghZBSECgYACvR9Xs0DGn+wCsW4vze/2ei77MD4OQvepPIFX\ndFZtlBy5ADcgE9z0cuVB6CiL8DbdK5kwY9pGNr8HUCI03iHkW6Zs+0L0YmihfEVe\nPG19PSzK9CaDdhD9KFZSbLyVFmWfxOt50H7YRTTiPMgjyFpfi5j2q348yVT0tEQS\nfhRqaQKBgAcWPokmJ7EbYQGeMbS7HC8eWO/RyamlnSffdCdSc7ue3zdVJxpAkQ8W\nqu80pEIF6raIQfAf8MXiiZ7auFOSnHQTXUbhCpvDLKi0Mwq3G8Pl07l+2s6dQG6T\nlv6XTQaMyf6n1yjzL+fzDrH3qXMxHMO/b13EePXpDMpY7HQpoLDi\n-----END RSA PRIVATE KEY-----\n",
    "method": "http",
    "settings": {
      "ciphers": [
        "ECDHE-RSA-AES128-GCM-SHA256",
        "AES128-SHA"
      ],
      "early_hints": "on",
      "http2": "on",
      "min_tls_version": "1.2",
      "tls_1_3": "on"
    },
    "type": "dv",
    "wildcard": false
  }
}
```

## Code samples

### cf CLI

```cf
cf custom-hostnames create \
    --hostname <hostname>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/zones/$ZONE_ID/custom_hostnames \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"hostname":"app.example.com"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const customHostname = await client.customHostnames.create({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  hostname: 'app.example.com',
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
custom_hostname = client.custom_hostnames.create(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    hostname="app.example.com",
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
  customHostname, err := client.CustomHostnames.New(context.TODO(), custom_hostnames.CustomHostnameNewParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Hostname: cloudflare.F("app.example.com"),
  })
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

Create Custom Hostname response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "hostname": "app.example.com",
    "id": "0d89c70d-ad9f-4843-b99f-6cc0252067e9",
    "ssl": {
      "bundle_method": "ubiquitous",
      "certificate_authority": "google",
      "custom_csr_id": "7b163417-1d2b-4c84-a38a-2fb7a0cd7752",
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
      "expires_on": "2021-02-06T18:11:23.531995Z",
      "hosts": [
        "app.example.com",
        "*.app.example.com"
      ],
      "id": "0d89c70d-ad9f-4843-b99f-6cc0252067e9",
      "issuer": "DigiCertInc",
      "method": "txt",
      "serial_number": "6743787633689793699141714808227354901",
      "settings": {
        "ciphers": [
          "ECDHE-RSA-AES128-GCM-SHA256",
          "AES128-SHA"
        ],
        "early_hints": "on",
        "http2": "on",
        "min_tls_version": "1.2",
        "tls_1_3": "on"
      },
      "signature": "SHA256WithRSA",
      "status": "pending_validation",
      "type": "dv",
      "uploaded_on": "2020-02-06T18:11:23.531995Z",
      "validation_errors": [
        {
          "message": "SERVFAIL looking up CAA for app.example.com"
        }
      ],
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
      "wildcard": false
    },
    "created_at": "2020-02-06T18:11:23.531995Z",
    "custom_metadata": {
      "property1": "string",
      "property2": "string"
    },
    "custom_origin_server": "origin2.example.com",
    "custom_origin_sni": "sni.example.com",
    "ownership_verification": {
      "name": "_cf-custom-hostname.app.example.com",
      "type": "txt",
      "value": "5cc07c04-ea62-4a5a-95f0-419334a875a4"
    },
    "ownership_verification_http": {
      "http_body": "5cc07c04-ea62-4a5a-95f0-419334a875a4",
      "http_url": "http://custom.test.com/.well-known/cf-custom-hostname-challenge/0d89c70d-ad9f-4843-b99f-6cc0252067e9"
    },
    "status": "pending",
    "verification_errors": [
      "None of the A or AAAA records are owned by this account and the pre-generated ownership verification token was not found."
    ]
  }
}
```

- `errors` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.errors.message`; string, required)
  - `documentation_url` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.errors.documentation_url`; string, optional)
  - `source` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.errors.source`; object, optional)
    - `pointer` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.errors.source.pointer`; string, optional)
- `messages` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.messages`; array of string, required) — Informational messages returned by the custom hostname API.
  - example: `[]`
- `success` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result`; object, optional)
  - `hostname` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.hostname`; string, required) — The custom hostname that will point to your hostname via CNAME.
    - maxLength: `255` · example: `"app.example.com"`
  - `id` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.id`; string, required) — Custom hostname identifier tag.
    - maxLength: `36` · minLength: `36` · example: `"0d89c70d-ad9f-4843-b99f-6cc0252067e9"`
  - `created_at` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.created_at`; string, optional) — This is the time the hostname was created.
    - format: `date-time` · example: `"2020-02-06T18:11:23.531995Z"`
  - `custom_metadata` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.custom_metadata`; map of string, optional) — Unique key/value metadata for this hostname. These are per-hostname (customer) settings.
  - `custom_origin_server` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.custom_origin_server`; string, optional) — a valid hostname that’s been added to your DNS zone as an A, AAAA, or CNAME record.
    - example: `"origin2.example.com"`
  - `custom_origin_sni` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.custom_origin_sni`; string, optional) — A hostname that will be sent to your custom origin server as SNI for TLS handshake. This can be a valid subdomain of the zone or custom origin server name or the string ':request_host_header:' which will cause the host header in the request to be used as SNI. Not configurable with default/fallback origin server.
    - example: `"sni.example.com"`
  - `ownership_verification` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ownership_verification`; tls-certificates-and-hostnames\_ownership\_verification, optional) — This is a record which can be placed to activate a hostname.
    - one of the following:
      - `object`
        - `name` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ownership_verification.1.name`; string, optional) — DNS Name for record.
          - example: `"_cf-custom-hostname.app.example.com"`
        - `type` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ownership_verification.1.type`; string, optional) — DNS Record type.
          - one of `"txt"` · example: `"txt"`
        - `value` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ownership_verification.1.value`; string, optional) — Content for the record.
          - example: `"5cc07c04-ea62-4a5a-95f0-419334a875a4"`
  - `ownership_verification_http` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ownership_verification_http`; tls-certificates-and-hostnames\_ownership\_verification\_http, optional) — This presents the token to be served by the given http url to activate a hostname.
    - one of the following:
      - `object`
        - `http_body` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ownership_verification_http.1.http_body`; string, optional) — Token to be served.
          - example: `"5cc07c04-ea62-4a5a-95f0-419334a875a4"`
        - `http_url` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ownership_verification_http.1.http_url`; string, optional) — The HTTP URL that will be checked during custom hostname verification and where the customer should host the token.
          - example: `"http://custom.test.com/.well-known/cf-custom-hostname-challenge/0d89c70d-ad9f-4843-b99f-6cc0252067e9"`
  - `ssl` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ssl`; tls-certificates-and-hostnames\_ssl, optional) — SSL properties for the custom hostname.
    - one of the following:
      - `object`
        - `bundle_method` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ssl.1.bundle_method`; string, optional) — A ubiquitous bundle has the highest probability of being verified everywhere, even by clients using outdated or unusual trust stores. An optimal bundle uses the shortest chain and newest intermediates. And the force bundle verifies the chain, but does not otherwise modify it.
          - one of `"ubiquitous"`, `"optimal"`, `"force"` · default: `"ubiquitous"` · example: `"ubiquitous"`
        - `certificate_authority` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ssl.1.certificate_authority`; string, optional) — The Certificate Authority that will issue the certificate.
          - one of `"digicert"`, `"google"`, `"lets_encrypt"`, `"ssl_com"` · example: `"google"`
        - `custom_csr_id` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ssl.1.custom_csr_id`; string, optional) — The identifier for the Custom CSR that was used.
          - example: `"7b163417-1d2b-4c84-a38a-2fb7a0cd7752"`
        - `dcv_delegation_records` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ssl.1.dcv_delegation_records`; array of object, optional) — DCV Delegation records for domain validation.
          - `cname` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ssl.1.dcv_delegation_records.cname`; string, optional) — The CNAME record hostname for DCV delegation.
            - example: `"_acme-challenge.example.com"`
          - `cname_target` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ssl.1.dcv_delegation_records.cname_target`; string, optional) — The CNAME record target value for DCV delegation.
            - example: `"dcv.cloudflare.com"`
          - `emails` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ssl.1.dcv_delegation_records.emails`; array of string, optional) — The set of email addresses that the certificate authority (CA) will use to complete domain validation.
            - example: `["administrator@example.com","webmaster@example.com"]`
          - `http_body` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ssl.1.dcv_delegation_records.http_body`; string, optional) — The content that the certificate authority (CA) will expect to find at the http_url during the domain validation.
            - example: `"ca3-574923932a82475cb8592200f1a2a23d"`
          - `http_url` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ssl.1.dcv_delegation_records.http_url`; string, optional) — The url that will be checked during domain validation.
            - example: `"http://app.example.com/.well-known/pki-validation/ca3-da12a1c25e7b48cf80408c6c1763b8a2.txt"`
          - `status` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ssl.1.dcv_delegation_records.status`; string, optional) — Status of the validation record.
            - example: `"pending"`
          - `txt_name` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ssl.1.dcv_delegation_records.txt_name`; string, optional) — The hostname that the certificate authority (CA) will check for a TXT record during domain validation .
            - example: `"_acme-challenge.app.example.com"`
          - `txt_value` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ssl.1.dcv_delegation_records.txt_value`; string, optional) — The TXT record that the certificate authority (CA) will check during domain validation.
            - example: `"810b7d5f01154524b961ba0cd578acc2"`
        - `expires_on` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ssl.1.expires_on`; string, optional) — The time the custom certificate expires on.
          - format: `date-time` · example: `"2021-02-06T18:11:23.531995Z"`
        - `hosts` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ssl.1.hosts`; array of string, optional) — A list of Hostnames on a custom uploaded certificate.
          - example: `["app.example.com","*.app.example.com"]`
        - `id` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ssl.1.id`; string, optional) — Custom hostname SSL identifier tag.
          - maxLength: `36` · minLength: `36` · example: `"0d89c70d-ad9f-4843-b99f-6cc0252067e9"`
        - `issuer` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ssl.1.issuer`; string, optional) — The issuer on a custom uploaded certificate.
          - example: `"DigiCertInc"`
        - `method` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ssl.1.method`; string, optional) — Domain control validation (DCV) method used for this hostname.
          - one of `"http"`, `"txt"`, `"email"` · example: `"txt"`
        - `serial_number` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ssl.1.serial_number`; string, optional) — The serial number on a custom uploaded certificate.
          - example: `"6743787633689793699141714808227354901"`
        - `settings` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ssl.1.settings`; object, optional) — SSL specific settings.
          - `ciphers` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ssl.1.settings.ciphers`; array of string, optional) — An allowlist of ciphers for TLS termination. These ciphers must be in the BoringSSL format.
            - example: `["ECDHE-RSA-AES128-GCM-SHA256","AES128-SHA"]`
          - `early_hints` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ssl.1.settings.early_hints`; string, optional) — Whether or not Early Hints is enabled.
            - one of `"on"`, `"off"` · example: `"on"`
          - `http2` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ssl.1.settings.http2`; string, optional) — Whether or not HTTP2 is enabled.
            - one of `"on"`, `"off"` · example: `"on"`
          - `min_tls_version` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ssl.1.settings.min_tls_version`; string, optional) — The minimum TLS version supported.
            - one of `"1.0"`, `"1.1"`, `"1.2"`, `"1.3"` · example: `"1.2"`
          - `tls_1_3` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ssl.1.settings.tls_1_3`; string, optional) — Whether or not TLS 1.3 is enabled.
            - one of `"on"`, `"off"` · example: `"on"`
        - `signature` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ssl.1.signature`; string, optional) — The signature on a custom uploaded certificate.
          - example: `"SHA256WithRSA"`
        - `status` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ssl.1.status`; string, optional) — Status of the hostname's SSL certificates.
          - one of `"initializing"`, `"pending_validation"`, `"deleted"`, `"pending_issuance"`, `"pending_deployment"`, `"pending_deletion"`, `"pending_expiration"`, `"expired"`, `"active"`, `"initializing_timed_out"`, `"validation_timed_out"`, `"issuance_timed_out"`, `"deployment_timed_out"`, `"deletion_timed_out"`, `"pending_cleanup"`, `"staging_deployment"`, `"staging_active"`, `"deactivating"`, `"inactive"`, `"backup_issued"`, `"holding_deployment"` · example: `"pending_validation"`
        - `type` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ssl.1.type`; string, optional) — Level of validation to be used for this hostname. Domain validation (dv) must be used.
          - one of `"dv"` · example: `"dv"`
        - `uploaded_on` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ssl.1.uploaded_on`; string, optional) — The time the custom certificate was uploaded.
          - format: `date-time` · example: `"2020-02-06T18:11:23.531995Z"`
        - `validation_errors` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ssl.1.validation_errors`; array of object, optional) — Domain validation errors that have been received by the certificate authority (CA).
          - `message` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ssl.1.validation_errors.message`; string, optional) — A domain validation error.
            - example: `"SERVFAIL looking up CAA for app.example.com"`
        - `validation_records` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ssl.1.validation_records`; array of object, optional)
          - `cname` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ssl.1.validation_records.cname`; string, optional) — The CNAME record hostname for DCV delegation.
            - example: `"_acme-challenge.example.com"`
          - `cname_target` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ssl.1.validation_records.cname_target`; string, optional) — The CNAME record target value for DCV delegation.
            - example: `"dcv.cloudflare.com"`
          - `emails` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ssl.1.validation_records.emails`; array of string, optional) — The set of email addresses that the certificate authority (CA) will use to complete domain validation.
            - example: `["administrator@example.com","webmaster@example.com"]`
          - `http_body` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ssl.1.validation_records.http_body`; string, optional) — The content that the certificate authority (CA) will expect to find at the http_url during the domain validation.
            - example: `"ca3-574923932a82475cb8592200f1a2a23d"`
          - `http_url` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ssl.1.validation_records.http_url`; string, optional) — The url that will be checked during domain validation.
            - example: `"http://app.example.com/.well-known/pki-validation/ca3-da12a1c25e7b48cf80408c6c1763b8a2.txt"`
          - `status` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ssl.1.validation_records.status`; string, optional) — Status of the validation record.
            - example: `"pending"`
          - `txt_name` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ssl.1.validation_records.txt_name`; string, optional) — The hostname that the certificate authority (CA) will check for a TXT record during domain validation .
            - example: `"_acme-challenge.app.example.com"`
          - `txt_value` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ssl.1.validation_records.txt_value`; string, optional) — The TXT record that the certificate authority (CA) will check during domain validation.
            - example: `"810b7d5f01154524b961ba0cd578acc2"`
        - `wildcard` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.ssl.1.wildcard`; boolean, optional) — Indicates whether the certificate covers a wildcard.
          - example: `false`
  - `status` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.status`; string, optional) — Status of the hostname's activation.
    - one of `"active"`, `"pending"`, `"active_redeploying"`, `"moved"`, `"pending_deletion"`, `"deleted"`, `"pending_blocked"`, `"pending_migration"`, `"pending_provisioned"`, `"test_pending"`, `"test_active"`, `"test_active_apex"`, `"test_blocked"`, `"test_failed"`, `"provisioned"`, `"blocked"` · example: `"pending"`
  - `verification_errors` (`custom-hostname-for-a-zone-create-custom-hostname.response.200.result.verification_errors`; array of string, optional) — These are errors that were encountered while trying to activate a hostname.
    - example: `["None of the A or AAAA records are owned by this account and the pre-generated ownership verification token was not found."]`

### 4XX

Create Custom Hostname response failure.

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

- `errors` (`custom-hostname-for-a-zone-create-custom-hostname.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`custom-hostname-for-a-zone-create-custom-hostname.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`custom-hostname-for-a-zone-create-custom-hostname.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`custom-hostname-for-a-zone-create-custom-hostname.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/custom-hostnames/methods/create/index.md
