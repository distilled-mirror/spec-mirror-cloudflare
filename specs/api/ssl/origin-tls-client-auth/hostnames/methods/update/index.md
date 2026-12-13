---
title: "Enable or Disable a Hostname for Client Authentication"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Enable or Disable a Hostname for Client Authentication

Path: API Reference › SSL › Origin TLS Client Auth › Hostnames

`PUT /zones/{zone_id}/origin_tls_client_auth/hostnames`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/origin_tls_client_auth/hostnames`

Associate a hostname to a certificate and enable, disable or invalidate the association. If disabled, client certificate will not be sent to the hostname even if activated at the zone level. 100 maximum associations on a single certificate are allowed. Note: Use a null value for parameter *enabled* to invalidate the association.

Accepted token permissions (at least one required): `SSL and Certificates Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `config` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.config`; array of object, required)

## Example request

```json
{
  "config": [
    {
      "cert_id": "2458ce5a-0c35-4c7f-82c7-8e9487d3ff60",
      "enabled": true,
      "hostname": "app.example.com"
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf ssl origin-tls-client-auth hostnames update \
    --hostname-config <hostname-config>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/zones/$ZONE_ID/origin_tls_client_auth/hostnames \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"config":{}}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const hostnameUpdateResponse of client.originTLSClientAuth.hostnames.update({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  config: [{}],
})) {
  console.log(hostnameUpdateResponse);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.origin_tls_client_auth.hostnames.update(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    config=[{}],
)
page = page.result[0]
print(page)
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
  page, err := client.OriginTLSClientAuth.Hostnames.Update(context.TODO(), origin_tls_client_auth.HostnameUpdateParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Config: cloudflare.F([]origin_tls_client_auth.HostnameUpdateParamsConfig{origin_tls_client_auth.HostnameUpdateParamsConfig{

    }}),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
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
```

## Responses

### 200

Enable or Disable a Hostname for Client Authentication response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000,
    "total_pages": 100
  },
  "result": [
    {
      "cert_id": "2458ce5a-0c35-4c7f-82c7-8e9487d3ff60",
      "certificate": "-----BEGIN CERTIFICATE-----\nMIIDtTCCAp2gAwIBAgIJAMHAwfXZ5/PWMA0GCSqGSIb3DQEBCwUAMEUxCzAJBgNV\nBAYTAkFVMRMwEQYDVQQIEwpTb21lLVN0YXRlMSEwHwYDVQQKExhJbnRlcm5ldCBX\naWRnaXRzIFB0eSBMdGQwHhcNMTYwODI0MTY0MzAxWhcNMTYxMTIyMTY0MzAxWjBF\nMQswCQYDVQQGEwJBVTETMBEGA1UECBMKU29tZS1TdGF0ZTEhMB8GA1UEChMYSW50\nZXJuZXQgV2lkZ2l0cyBQdHkgTHRkMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIB\nCgKCAQEAwQHoetcl9+5ikGzV6cMzWtWPJHqXT3wpbEkRU9Yz7lgvddmGdtcGbg/1\nCGZu0jJGkMoppoUo4c3dts3iwqRYmBikUP77wwY2QGmDZw2FvkJCJlKnabIRuGvB\nKwzESIXgKk2016aTP6/dAjEHyo6SeoK8lkIySUvK0fyOVlsiEsCmOpidtnKX/a+5\n0GjB79CJH4ER2lLVZnhePFR/zUOyPxZQQ4naHf7yu/b5jhO0f8fwt+pyFxIXjbEI\ndZliWRkRMtzrHOJIhrmJ2A1J7iOrirbbwillwjjNVUWPf3IJ3M12S9pEewooaeO2\nizNTERcG9HzAacbVRn2Y2SWIyT/18QIDAQABo4GnMIGkMB0GA1UdDgQWBBT/LbE4\n9rWf288N6sJA5BRb6FJIGDB1BgNVHSMEbjBsgBT/LbE49rWf288N6sJA5BRb6FJI\nGKFJpEcwRTELMAkGA1UEBhMCQVUxEzARBgNVBAgTClNvbWUtU3RhdGUxITAfBgNV\nBAoTGEludGVybmV0IFdpZGdpdHMgUHR5IEx0ZIIJAMHAwfXZ5/PWMAwGA1UdEwQF\nMAMBAf8wDQYJKoZIhvcNAQELBQADggEBAHHFwl0tH0quUYZYO0dZYt4R7SJ0pCm2\n2satiyzHl4OnXcHDpekAo7/a09c6Lz6AU83cKy/+x3/djYHXWba7HpEu0dR3ugQP\nMlr4zrhd9xKZ0KZKiYmtJH+ak4OM4L3FbT0owUZPyjLSlhMtJVcoRp5CJsjAMBUG\nSvD8RX+T01wzox/Qb+lnnNnOlaWpqu8eoOenybxKp1a9ULzIVvN/LAcc+14vioFq\n2swRWtmocBAs8QR9n4uvbpiYvS8eYueDCWMM4fvFfBhaDZ3N9IbtySh3SpFdQDhw\nYbjM2rxXiyLGxB4Bol7QTv4zHif7Zt89FReT/NBy4rzaskDJY5L6xmY=\n-----END CERTIFICATE-----\n",
      "enabled": true,
      "hostname": "app.example.com",
      "id": "2458ce5a-0c35-4c7f-82c7-8e9487d3ff60",
      "private_key": "-----BEGIN RSA PRIVATE KEY-----\nMIIEowIBAAKCAQEAwQHoetcl9+5ikGzV6cMzWtWPJHqXT3wpbEkRU9Yz7lgvddmG\ndtcGbg/1CGZu0jJGkMoppoUo4c3dts3iwqRYmBikUP77wwY2QGmDZw2FvkJCJlKn\nabIRuGvBKwzESIXgKk2016aTP6/dAjEHyo6SeoK8lkIySUvK0fyOVlsiEsCmOpid\ntnKX/a+50GjB79CJH4ER2lLVZnhePFR/zUOyPxZQQ4naHf7yu/b5jhO0f8fwt+py\nFxIXjbEIdZliWRkRMtzrHOJIhrmJ2A1J7iOrirbbwillwjjNVUWPf3IJ3M12S9pE\newooaeO2izNTERcG9HzAacbVRn2Y2SWIyT/18QIDAQABAoIBACbhTYXBZYKmYPCb\nHBR1IBlCQA2nLGf0qRuJNJZg5iEzXows/6tc8YymZkQE7nolapWsQ+upk2y5Xdp/\naxiuprIs9JzkYK8Ox0r+dlwCG1kSW+UAbX0bQ/qUqlsTvU6muVuMP8vZYHxJ3wmb\n+ufRBKztPTQ/rYWaYQcgC0RWI20HTFBMxlTAyNxYNWzX7RKFkGVVyB9RsAtmcc8g\n+j4OdosbfNoJPS0HeIfNpAznDfHKdxDk2Yc1tV6RHBrC1ynyLE9+TaflIAdo2MVv\nKLMLq51GqYKtgJFIlBRPQqKoyXdz3fGvXrTkf/WY9QNq0J1Vk5ERePZ54mN8iZB7\n9lwy/AkCgYEA6FXzosxswaJ2wQLeoYc7ceaweX/SwTvxHgXzRyJIIT0eJWgx13Wo\n/WA3Iziimsjf6qE+SI/8laxPp2A86VMaIt3Z3mJN/CqSVGw8LK2AQst+OwdPyDMu\niacE8lj/IFGC8mwNUAb9CzGU3JpU4PxxGFjS/eMtGeRXCWkK4NE+G08CgYEA1Kp9\nN2JrVlqUz+gAX+LPmE9OEMAS9WQSQsfCHGogIFDGGcNf7+uwBM7GAaSJIP01zcoe\nVAgWdzXCv3FLhsaZoJ6RyLOLay5phbu1iaTr4UNYm5WtYTzMzqh8l1+MFFDl9xDB\nvULuCIIrglM5MeS/qnSg1uMoH2oVPj9TVst/ir8CgYEAxrI7Ws9Zc4Bt70N1As+U\nlySjaEVZCMkqvHJ6TCuVZFfQoE0r0whdLdRLU2PsLFP+q7qaeZQqgBaNSKeVcDYR\n9B+nY/jOmQoPewPVsp/vQTCnE/R81spu0mp0YI6cIheT1Z9zAy322svcc43JaWB7\nmEbeqyLOP4Z4qSOcmghZBSECgYACvR9Xs0DGn+wCsW4vze/2ei77MD4OQvepPIFX\ndFZtlBy5ADcgE9z0cuVB6CiL8DbdK5kwY9pGNr8HUCI03iHkW6Zs+0L0YmihfEVe\nPG19PSzK9CaDdhD9KFZSbLyVFmWfxOt50H7YRTTiPMgjyFpfi5j2q348yVT0tEQS\nfhRqaQKBgAcWPokmJ7EbYQGeMbS7HC8eWO/RyamlnSffdCdSc7ue3zdVJxpAkQ8W\nqu80pEIF6raIQfAf8MXiiZ7auFOSnHQTXUbhCpvDLKi0Mwq3G8Pl07l+2s6dQG6T\nlv6XTQaMyf6n1yjzL+fzDrH3qXMxHMO/b13EePXpDMpY7HQpoLDi\n-----END RSA PRIVATE KEY-----\n",
      "cert_status": "active",
      "cert_updated_at": "2100-01-01T05:20:00Z",
      "cert_uploaded_on": "2019-10-28T18:11:23.37411Z",
      "created_at": "2100-01-01T05:20:00Z",
      "expires_on": "2100-01-01T05:20:00Z",
      "issuer": "GlobalSign",
      "serial_number": "6743787633689793699141714808227354901",
      "signature": "SHA256WithRSA",
      "status": "active",
      "updated_at": "2100-01-01T05:20:00Z"
    }
  ]
}
```

- `errors` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.response.200.errors.message`; string, required)
  - `documentation_url` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.response.200.errors.documentation_url`; string, optional)
  - `source` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.response.200.errors.source`; object, optional)
    - `pointer` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.response.200.errors.source.pointer`; string, optional)
- `messages` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.response.200.messages.message`; string, required)
  - `documentation_url` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.response.200.messages.documentation_url`; string, optional)
  - `source` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.response.200.messages.source`; object, optional)
    - `pointer` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.response.200.messages.source.pointer`; string, optional)
- `success` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.response.200.result_info`; object, optional)
  - `count` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.response.200.result`; array of object, optional)
  - `cert_id` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.response.200.result.cert_id`; string, optional) — Certificate identifier tag.
    - maxLength: `36` · example: `"2458ce5a-0c35-4c7f-82c7-8e9487d3ff60"`
  - `cert_status` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.response.200.result.cert_status`; string, optional) — Status of the certificate or the association.
    - one of `"initializing"`, `"pending_deployment"`, `"pending_deletion"`, `"active"`, `"deleted"`, `"deployment_timed_out"`, `"deletion_timed_out"` · example: `"active"`
  - `cert_updated_at` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.response.200.result.cert_updated_at`; string, optional) — The time when the certificate was updated.
    - format: `date-time` · example: `"2100-01-01T05:20:00Z"`
  - `cert_uploaded_on` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.response.200.result.cert_uploaded_on`; string, optional) — The time when the certificate was uploaded.
    - format: `date-time` · example: `"2019-10-28T18:11:23.37411Z"`
  - `certificate` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.response.200.result.certificate`; string, optional) — The hostname certificate.
    - example: `"-----BEGIN CERTIFICATE-----\nMIIDtTCCAp2gAwIBAgIJAMHAwfXZ5/PWMA0GCSqGSIb3DQEBCwUAMEUxCzAJBgNV\nBAYTAkFVMRMwEQYDVQQIEwpTb21lLVN0YXRlMSEwHwYDVQQKExhJbnRlcm5ldCBX\naWRnaXRzIFB0eSBMdGQwHhcNMTYwODI0MTY0MzAxWhcNMTYxMTIyMTY0MzAxWjBF\nMQswCQYDVQQGEwJBVTETMBEGA1UECBMKU29tZS1TdGF0ZTEhMB8GA1UEChMYSW50\nZXJuZXQgV2lkZ2l0cyBQdHkgTHRkMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIB\nCgKCAQEAwQHoetcl9+5ikGzV6cMzWtWPJHqXT3wpbEkRU9Yz7lgvddmGdtcGbg/1\nCGZu0jJGkMoppoUo4c3dts3iwqRYmBikUP77wwY2QGmDZw2FvkJCJlKnabIRuGvB\nKwzESIXgKk2016aTP6/dAjEHyo6SeoK8lkIySUvK0fyOVlsiEsCmOpidtnKX/a+5\n0GjB79CJH4ER2lLVZnhePFR/zUOyPxZQQ4naHf7yu/b5jhO0f8fwt+pyFxIXjbEI\ndZliWRkRMtzrHOJIhrmJ2A1J7iOrirbbwillwjjNVUWPf3IJ3M12S9pEewooaeO2\nizNTERcG9HzAacbVRn2Y2SWIyT/18QIDAQABo4GnMIGkMB0GA1UdDgQWBBT/LbE4\n9rWf288N6sJA5BRb6FJIGDB1BgNVHSMEbjBsgBT/LbE49rWf288N6sJA5BRb6FJI\nGKFJpEcwRTELMAkGA1UEBhMCQVUxEzARBgNVBAgTClNvbWUtU3RhdGUxITAfBgNV\nBAoTGEludGVybmV0IFdpZGdpdHMgUHR5IEx0ZIIJAMHAwfXZ5/PWMAwGA1UdEwQF\nMAMBAf8wDQYJKoZIhvcNAQELBQADggEBAHHFwl0tH0quUYZYO0dZYt4R7SJ0pCm2\n2satiyzHl4OnXcHDpekAo7/a09c6Lz6AU83cKy/+x3/djYHXWba7HpEu0dR3ugQP\nMlr4zrhd9xKZ0KZKiYmtJH+ak4OM4L3FbT0owUZPyjLSlhMtJVcoRp5CJsjAMBUG\nSvD8RX+T01wzox/Qb+lnnNnOlaWpqu8eoOenybxKp1a9ULzIVvN/LAcc+14vioFq\n2swRWtmocBAs8QR9n4uvbpiYvS8eYueDCWMM4fvFfBhaDZ3N9IbtySh3SpFdQDhw\nYbjM2rxXiyLGxB4Bol7QTv4zHif7Zt89FReT/NBy4rzaskDJY5L6xmY=\n-----END CERTIFICATE-----\n"`
  - `created_at` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.response.200.result.created_at`; string, optional) — The time when the certificate was created.
    - format: `date-time` · example: `"2100-01-01T05:20:00Z"`
  - `enabled` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.response.200.result.enabled`; boolean, optional, nullable) — Indicates whether hostname-level authenticated origin pulls is enabled. A null value voids the association.
    - example: `true`
  - `expires_on` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.response.200.result.expires_on`; string, optional) — The date when the certificate expires.
    - format: `date-time` · example: `"2100-01-01T05:20:00Z"`
  - `hostname` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.response.200.result.hostname`; string, optional) — The hostname on the origin for which the client certificate uploaded will be used.
    - maxLength: `255` · example: `"app.example.com"`
  - `issuer` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.response.200.result.issuer`; string, optional) — The certificate authority that issued the certificate.
    - example: `"GlobalSign"`
  - `serial_number` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.response.200.result.serial_number`; string, optional) — The serial number on the uploaded certificate.
    - example: `"6743787633689793699141714808227354901"`
  - `signature` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.response.200.result.signature`; string, optional) — The type of hash used for the certificate.
    - example: `"SHA256WithRSA"`
  - `status` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.response.200.result.status`; string, optional) — Status of the certificate or the association.
    - one of `"initializing"`, `"pending_deployment"`, `"pending_deletion"`, `"active"`, `"deleted"`, `"deployment_timed_out"`, `"deletion_timed_out"` · example: `"active"`
  - `updated_at` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.response.200.result.updated_at`; string, optional) — The time when the certificate was updated.
    - format: `date-time` · example: `"2100-01-01T05:20:00Z"`
  - `id` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.response.200.result.id`; string, optional) — Certificate identifier tag.
    - maxLength: `36` · example: `"2458ce5a-0c35-4c7f-82c7-8e9487d3ff60"`
  - `private_key` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.response.200.result.private_key`; string, optional) — The hostname certificate's private key.
    - example: `"-----BEGIN RSA PRIVATE KEY-----\nMIIEowIBAAKCAQEAwQHoetcl9+5ikGzV6cMzWtWPJHqXT3wpbEkRU9Yz7lgvddmG\ndtcGbg/1CGZu0jJGkMoppoUo4c3dts3iwqRYmBikUP77wwY2QGmDZw2FvkJCJlKn\nabIRuGvBKwzESIXgKk2016aTP6/dAjEHyo6SeoK8lkIySUvK0fyOVlsiEsCmOpid\ntnKX/a+50GjB79CJH4ER2lLVZnhePFR/zUOyPxZQQ4naHf7yu/b5jhO0f8fwt+py\nFxIXjbEIdZliWRkRMtzrHOJIhrmJ2A1J7iOrirbbwillwjjNVUWPf3IJ3M12S9pE\newooaeO2izNTERcG9HzAacbVRn2Y2SWIyT/18QIDAQABAoIBACbhTYXBZYKmYPCb\nHBR1IBlCQA2nLGf0qRuJNJZg5iEzXows/6tc8YymZkQE7nolapWsQ+upk2y5Xdp/\naxiuprIs9JzkYK8Ox0r+dlwCG1kSW+UAbX0bQ/qUqlsTvU6muVuMP8vZYHxJ3wmb\n+ufRBKztPTQ/rYWaYQcgC0RWI20HTFBMxlTAyNxYNWzX7RKFkGVVyB9RsAtmcc8g\n+j4OdosbfNoJPS0HeIfNpAznDfHKdxDk2Yc1tV6RHBrC1ynyLE9+TaflIAdo2MVv\nKLMLq51GqYKtgJFIlBRPQqKoyXdz3fGvXrTkf/WY9QNq0J1Vk5ERePZ54mN8iZB7\n9lwy/AkCgYEA6FXzosxswaJ2wQLeoYc7ceaweX/SwTvxHgXzRyJIIT0eJWgx13Wo\n/WA3Iziimsjf6qE+SI/8laxPp2A86VMaIt3Z3mJN/CqSVGw8LK2AQst+OwdPyDMu\niacE8lj/IFGC8mwNUAb9CzGU3JpU4PxxGFjS/eMtGeRXCWkK4NE+G08CgYEA1Kp9\nN2JrVlqUz+gAX+LPmE9OEMAS9WQSQsfCHGogIFDGGcNf7+uwBM7GAaSJIP01zcoe\nVAgWdzXCv3FLhsaZoJ6RyLOLay5phbu1iaTr4UNYm5WtYTzMzqh8l1+MFFDl9xDB\nvULuCIIrglM5MeS/qnSg1uMoH2oVPj9TVst/ir8CgYEAxrI7Ws9Zc4Bt70N1As+U\nlySjaEVZCMkqvHJ6TCuVZFfQoE0r0whdLdRLU2PsLFP+q7qaeZQqgBaNSKeVcDYR\n9B+nY/jOmQoPewPVsp/vQTCnE/R81spu0mp0YI6cIheT1Z9zAy322svcc43JaWB7\nmEbeqyLOP4Z4qSOcmghZBSECgYACvR9Xs0DGn+wCsW4vze/2ei77MD4OQvepPIFX\ndFZtlBy5ADcgE9z0cuVB6CiL8DbdK5kwY9pGNr8HUCI03iHkW6Zs+0L0YmihfEVe\nPG19PSzK9CaDdhD9KFZSbLyVFmWfxOt50H7YRTTiPMgjyFpfi5j2q348yVT0tEQS\nfhRqaQKBgAcWPokmJ7EbYQGeMbS7HC8eWO/RyamlnSffdCdSc7ue3zdVJxpAkQ8W\nqu80pEIF6raIQfAf8MXiiZ7auFOSnHQTXUbhCpvDLKi0Mwq3G8Pl07l+2s6dQG6T\nlv6XTQaMyf6n1yjzL+fzDrH3qXMxHMO/b13EePXpDMpY7HQpoLDi\n-----END RSA PRIVATE KEY-----\n"`

### 4XX

Enable or Disable a Hostname for Client Authentication response failure.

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
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000,
    "total_pages": 100
  },
  "result": null
}
```

- `errors` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.response.4XX.result`; object, required, nullable)
  - one of `null`
- `result_info` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.response.4XX.result_info`; object, optional)
  - `count` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.response.4XX.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.response.4XX.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.response.4XX.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.response.4XX.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`per-hostname-authenticated-origin-pull-enable-or-disable-a-hostname-for-client-authentication.response.4XX.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`


Source: https://docs.cf-api-docs.workers.dev/api/ssl/origin-tls-client-auth/hostnames/methods/update/index.md
