---
title: "Get the Hostname Status for Client Authentication"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get the Hostname Status for Client Authentication

Path: API Reference › SSL › Origin TLS Client Auth › Hostnames

`GET /zones/{zone_id}/origin_tls_client_auth/hostnames/{hostname}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/origin_tls_client_auth/hostnames/{hostname}`

Retrieves the client certificate authentication status for a specific hostname, showing whether authenticated origin pulls are enabled.

Accepted token permissions (at least one required): `SSL and Certificates Write`, `SSL and Certificates Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `hostname` (`per-hostname-authenticated-origin-pull-get-the-hostname-status-for-client-authentication.path.hostname`; string, required) — The hostname on the origin for which the client certificate uploaded will be used.
  - maxLength: `255` · example: `"app.example.com"`
- `zone_id` (`per-hostname-authenticated-origin-pull-get-the-hostname-status-for-client-authentication.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf ssl origin-tls-client-auth hostnames get <hostname>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/origin_tls_client_auth/hostnames/$HOSTNAME \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const authenticatedOriginPull = await client.originTLSClientAuth.hostnames.get('app.example.com', {
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(authenticatedOriginPull.cert_id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
authenticated_origin_pull = client.origin_tls_client_auth.hostnames.get(
    hostname="app.example.com",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(authenticated_origin_pull.cert_id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/origin_tls_client_auth"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  authenticatedOriginPull, err := client.OriginTLSClientAuth.Hostnames.Get(
    context.TODO(),
    "app.example.com",
    origin_tls_client_auth.HostnameGetParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", authenticatedOriginPull.CERTID)
}

```

### Terraform

```terraform
resource "cloudflare_authenticated_origin_pulls" "example_authenticated_origin_pulls" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  config = [{
    cert_id = "2458ce5a-0c35-4c7f-82c7-8e9487d3ff60"
    enabled = true
    hostname = "app.example.com"
  }]
}

# Import an existing cloudflare_authenticated_origin_pulls:
# terraform import cloudflare_authenticated_origin_pulls.example '<zone_id>/<hostname>'

data "cloudflare_authenticated_origin_pulls" "example_authenticated_origin_pulls" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  hostname = "app.example.com"
}
```

## Responses

### 200

Get the Hostname Status for Client Authentication response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "cert_id": "2458ce5a-0c35-4c7f-82c7-8e9487d3ff60",
    "cert_status": "active",
    "cert_updated_at": "2100-01-01T05:20:00Z",
    "cert_uploaded_on": "2019-10-28T18:11:23.37411Z",
    "certificate": "-----BEGIN CERTIFICATE-----\nMIIDtTCCAp2gAwIBAgIJAMHAwfXZ5/PWMA0GCSqGSIb3DQEBCwUAMEUxCzAJBgNV\nBAYTAkFVMRMwEQYDVQQIEwpTb21lLVN0YXRlMSEwHwYDVQQKExhJbnRlcm5ldCBX\naWRnaXRzIFB0eSBMdGQwHhcNMTYwODI0MTY0MzAxWhcNMTYxMTIyMTY0MzAxWjBF\nMQswCQYDVQQGEwJBVTETMBEGA1UECBMKU29tZS1TdGF0ZTEhMB8GA1UEChMYSW50\nZXJuZXQgV2lkZ2l0cyBQdHkgTHRkMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIB\nCgKCAQEAwQHoetcl9+5ikGzV6cMzWtWPJHqXT3wpbEkRU9Yz7lgvddmGdtcGbg/1\nCGZu0jJGkMoppoUo4c3dts3iwqRYmBikUP77wwY2QGmDZw2FvkJCJlKnabIRuGvB\nKwzESIXgKk2016aTP6/dAjEHyo6SeoK8lkIySUvK0fyOVlsiEsCmOpidtnKX/a+5\n0GjB79CJH4ER2lLVZnhePFR/zUOyPxZQQ4naHf7yu/b5jhO0f8fwt+pyFxIXjbEI\ndZliWRkRMtzrHOJIhrmJ2A1J7iOrirbbwillwjjNVUWPf3IJ3M12S9pEewooaeO2\nizNTERcG9HzAacbVRn2Y2SWIyT/18QIDAQABo4GnMIGkMB0GA1UdDgQWBBT/LbE4\n9rWf288N6sJA5BRb6FJIGDB1BgNVHSMEbjBsgBT/LbE49rWf288N6sJA5BRb6FJI\nGKFJpEcwRTELMAkGA1UEBhMCQVUxEzARBgNVBAgTClNvbWUtU3RhdGUxITAfBgNV\nBAoTGEludGVybmV0IFdpZGdpdHMgUHR5IEx0ZIIJAMHAwfXZ5/PWMAwGA1UdEwQF\nMAMBAf8wDQYJKoZIhvcNAQELBQADggEBAHHFwl0tH0quUYZYO0dZYt4R7SJ0pCm2\n2satiyzHl4OnXcHDpekAo7/a09c6Lz6AU83cKy/+x3/djYHXWba7HpEu0dR3ugQP\nMlr4zrhd9xKZ0KZKiYmtJH+ak4OM4L3FbT0owUZPyjLSlhMtJVcoRp5CJsjAMBUG\nSvD8RX+T01wzox/Qb+lnnNnOlaWpqu8eoOenybxKp1a9ULzIVvN/LAcc+14vioFq\n2swRWtmocBAs8QR9n4uvbpiYvS8eYueDCWMM4fvFfBhaDZ3N9IbtySh3SpFdQDhw\nYbjM2rxXiyLGxB4Bol7QTv4zHif7Zt89FReT/NBy4rzaskDJY5L6xmY=\n-----END CERTIFICATE-----\n",
    "created_at": "2100-01-01T05:20:00Z",
    "enabled": true,
    "expires_on": "2100-01-01T05:20:00Z",
    "hostname": "app.example.com",
    "issuer": "GlobalSign",
    "serial_number": "6743787633689793699141714808227354901",
    "signature": "SHA256WithRSA",
    "status": "active",
    "updated_at": "2100-01-01T05:20:00Z"
  }
}
```

- `errors` (`per-hostname-authenticated-origin-pull-get-the-hostname-status-for-client-authentication.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`per-hostname-authenticated-origin-pull-get-the-hostname-status-for-client-authentication.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`per-hostname-authenticated-origin-pull-get-the-hostname-status-for-client-authentication.response.200.errors.message`; string, required)
  - `documentation_url` (`per-hostname-authenticated-origin-pull-get-the-hostname-status-for-client-authentication.response.200.errors.documentation_url`; string, optional)
  - `source` (`per-hostname-authenticated-origin-pull-get-the-hostname-status-for-client-authentication.response.200.errors.source`; object, optional)
    - `pointer` (`per-hostname-authenticated-origin-pull-get-the-hostname-status-for-client-authentication.response.200.errors.source.pointer`; string, optional)
- `messages` (`per-hostname-authenticated-origin-pull-get-the-hostname-status-for-client-authentication.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`per-hostname-authenticated-origin-pull-get-the-hostname-status-for-client-authentication.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`per-hostname-authenticated-origin-pull-get-the-hostname-status-for-client-authentication.response.200.messages.message`; string, required)
  - `documentation_url` (`per-hostname-authenticated-origin-pull-get-the-hostname-status-for-client-authentication.response.200.messages.documentation_url`; string, optional)
  - `source` (`per-hostname-authenticated-origin-pull-get-the-hostname-status-for-client-authentication.response.200.messages.source`; object, optional)
    - `pointer` (`per-hostname-authenticated-origin-pull-get-the-hostname-status-for-client-authentication.response.200.messages.source.pointer`; string, optional)
- `success` (`per-hostname-authenticated-origin-pull-get-the-hostname-status-for-client-authentication.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`per-hostname-authenticated-origin-pull-get-the-hostname-status-for-client-authentication.response.200.result`; object, optional)
  - `cert_id` (`per-hostname-authenticated-origin-pull-get-the-hostname-status-for-client-authentication.response.200.result.cert_id`; string, optional) — Certificate identifier tag.
    - maxLength: `36` · example: `"2458ce5a-0c35-4c7f-82c7-8e9487d3ff60"`
  - `cert_status` (`per-hostname-authenticated-origin-pull-get-the-hostname-status-for-client-authentication.response.200.result.cert_status`; string, optional) — Status of the certificate or the association.
    - one of `"initializing"`, `"pending_deployment"`, `"pending_deletion"`, `"active"`, `"deleted"`, `"deployment_timed_out"`, `"deletion_timed_out"` · example: `"active"`
  - `cert_updated_at` (`per-hostname-authenticated-origin-pull-get-the-hostname-status-for-client-authentication.response.200.result.cert_updated_at`; string, optional) — The time when the certificate was updated.
    - format: `date-time` · example: `"2100-01-01T05:20:00Z"`
  - `cert_uploaded_on` (`per-hostname-authenticated-origin-pull-get-the-hostname-status-for-client-authentication.response.200.result.cert_uploaded_on`; string, optional) — The time when the certificate was uploaded.
    - format: `date-time` · example: `"2019-10-28T18:11:23.37411Z"`
  - `certificate` (`per-hostname-authenticated-origin-pull-get-the-hostname-status-for-client-authentication.response.200.result.certificate`; string, optional) — The hostname certificate.
    - example: `"-----BEGIN CERTIFICATE-----\nMIIDtTCCAp2gAwIBAgIJAMHAwfXZ5/PWMA0GCSqGSIb3DQEBCwUAMEUxCzAJBgNV\nBAYTAkFVMRMwEQYDVQQIEwpTb21lLVN0YXRlMSEwHwYDVQQKExhJbnRlcm5ldCBX\naWRnaXRzIFB0eSBMdGQwHhcNMTYwODI0MTY0MzAxWhcNMTYxMTIyMTY0MzAxWjBF\nMQswCQYDVQQGEwJBVTETMBEGA1UECBMKU29tZS1TdGF0ZTEhMB8GA1UEChMYSW50\nZXJuZXQgV2lkZ2l0cyBQdHkgTHRkMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIB\nCgKCAQEAwQHoetcl9+5ikGzV6cMzWtWPJHqXT3wpbEkRU9Yz7lgvddmGdtcGbg/1\nCGZu0jJGkMoppoUo4c3dts3iwqRYmBikUP77wwY2QGmDZw2FvkJCJlKnabIRuGvB\nKwzESIXgKk2016aTP6/dAjEHyo6SeoK8lkIySUvK0fyOVlsiEsCmOpidtnKX/a+5\n0GjB79CJH4ER2lLVZnhePFR/zUOyPxZQQ4naHf7yu/b5jhO0f8fwt+pyFxIXjbEI\ndZliWRkRMtzrHOJIhrmJ2A1J7iOrirbbwillwjjNVUWPf3IJ3M12S9pEewooaeO2\nizNTERcG9HzAacbVRn2Y2SWIyT/18QIDAQABo4GnMIGkMB0GA1UdDgQWBBT/LbE4\n9rWf288N6sJA5BRb6FJIGDB1BgNVHSMEbjBsgBT/LbE49rWf288N6sJA5BRb6FJI\nGKFJpEcwRTELMAkGA1UEBhMCQVUxEzARBgNVBAgTClNvbWUtU3RhdGUxITAfBgNV\nBAoTGEludGVybmV0IFdpZGdpdHMgUHR5IEx0ZIIJAMHAwfXZ5/PWMAwGA1UdEwQF\nMAMBAf8wDQYJKoZIhvcNAQELBQADggEBAHHFwl0tH0quUYZYO0dZYt4R7SJ0pCm2\n2satiyzHl4OnXcHDpekAo7/a09c6Lz6AU83cKy/+x3/djYHXWba7HpEu0dR3ugQP\nMlr4zrhd9xKZ0KZKiYmtJH+ak4OM4L3FbT0owUZPyjLSlhMtJVcoRp5CJsjAMBUG\nSvD8RX+T01wzox/Qb+lnnNnOlaWpqu8eoOenybxKp1a9ULzIVvN/LAcc+14vioFq\n2swRWtmocBAs8QR9n4uvbpiYvS8eYueDCWMM4fvFfBhaDZ3N9IbtySh3SpFdQDhw\nYbjM2rxXiyLGxB4Bol7QTv4zHif7Zt89FReT/NBy4rzaskDJY5L6xmY=\n-----END CERTIFICATE-----\n"`
  - `created_at` (`per-hostname-authenticated-origin-pull-get-the-hostname-status-for-client-authentication.response.200.result.created_at`; string, optional) — The time when the certificate was created.
    - format: `date-time` · example: `"2100-01-01T05:20:00Z"`
  - `enabled` (`per-hostname-authenticated-origin-pull-get-the-hostname-status-for-client-authentication.response.200.result.enabled`; boolean, optional, nullable) — Indicates whether hostname-level authenticated origin pulls is enabled. A null value voids the association.
    - example: `true`
  - `expires_on` (`per-hostname-authenticated-origin-pull-get-the-hostname-status-for-client-authentication.response.200.result.expires_on`; string, optional) — The date when the certificate expires.
    - format: `date-time` · example: `"2100-01-01T05:20:00Z"`
  - `hostname` (`per-hostname-authenticated-origin-pull-get-the-hostname-status-for-client-authentication.response.200.result.hostname`; string, optional) — The hostname on the origin for which the client certificate uploaded will be used.
    - maxLength: `255` · example: `"app.example.com"`
  - `issuer` (`per-hostname-authenticated-origin-pull-get-the-hostname-status-for-client-authentication.response.200.result.issuer`; string, optional) — The certificate authority that issued the certificate.
    - example: `"GlobalSign"`
  - `serial_number` (`per-hostname-authenticated-origin-pull-get-the-hostname-status-for-client-authentication.response.200.result.serial_number`; string, optional) — The serial number on the uploaded certificate.
    - example: `"6743787633689793699141714808227354901"`
  - `signature` (`per-hostname-authenticated-origin-pull-get-the-hostname-status-for-client-authentication.response.200.result.signature`; string, optional) — The type of hash used for the certificate.
    - example: `"SHA256WithRSA"`
  - `status` (`per-hostname-authenticated-origin-pull-get-the-hostname-status-for-client-authentication.response.200.result.status`; string, optional) — Status of the certificate or the association.
    - one of `"initializing"`, `"pending_deployment"`, `"pending_deletion"`, `"active"`, `"deleted"`, `"deployment_timed_out"`, `"deletion_timed_out"` · example: `"active"`
  - `updated_at` (`per-hostname-authenticated-origin-pull-get-the-hostname-status-for-client-authentication.response.200.result.updated_at`; string, optional) — The time when the certificate was updated.
    - format: `date-time` · example: `"2100-01-01T05:20:00Z"`

### 4XX

Get the Hostname Status for Client Authentication response failure.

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
  "success": false,
  "result": null
}
```

- `errors` (`per-hostname-authenticated-origin-pull-get-the-hostname-status-for-client-authentication.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`per-hostname-authenticated-origin-pull-get-the-hostname-status-for-client-authentication.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`per-hostname-authenticated-origin-pull-get-the-hostname-status-for-client-authentication.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`per-hostname-authenticated-origin-pull-get-the-hostname-status-for-client-authentication.response.4XX.result`; object, required, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/ssl/origin-tls-client-auth/hostnames/methods/get/index.md
