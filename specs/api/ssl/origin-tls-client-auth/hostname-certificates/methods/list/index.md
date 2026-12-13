---
title: "List Certificates"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Certificates

Path: API Reference › SSL › Origin TLS Client Auth › Hostname Certificates

`GET /zones/{zone_id}/origin_tls_client_auth/hostnames/certificates`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/origin_tls_client_auth/hostnames/certificates`

Lists all client certificates configured for per-hostname authenticated origin pulls on the zone.

Accepted token permissions (at least one required): `SSL and Certificates Write`, `SSL and Certificates Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`per-hostname-authenticated-origin-pull-list-certificates.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `page` (`per-hostname-authenticated-origin-pull-list-certificates.query.page`; integer, optional) — Page number, starting at 1. Defaults to 1. Ignored when offset is provided.
  - minimum: `1`
- `per_page` (`per-hostname-authenticated-origin-pull-list-certificates.query.per_page`; integer, optional) — Number of results per page. Defaults to 50 when neither per_page nor limit is provided. Ignored when limit is provided. Values above 1000 are capped at 1000.
  - maximum: `1000` · minimum: `0`
- `limit` (`per-hostname-authenticated-origin-pull-list-certificates.query.limit`; integer, optional) — Alias for per_page. Defaults to 50 when neither per_page nor limit is provided. Takes precedence over per_page. Values above 1000 are capped at 1000.
  - maximum: `1000` · minimum: `0`
- `offset` (`per-hostname-authenticated-origin-pull-list-certificates.query.offset`; integer, optional) — Number of results to skip. Defaults to 0. Takes precedence over page, including when offset is 0.
  - minimum: `0`

## Code samples

### cf CLI

```cf
cf ssl origin-tls-client-auth hostname-certificates list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/origin_tls_client_auth/hostnames/certificates \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const hostnameCertificateListResponse of client.originTLSClientAuth.hostnameCertificates.list(
  { zone_id: '023e105f4ecef8ad9ca31a8372d0c353' },
)) {
  console.log(hostnameCertificateListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.origin_tls_client_auth.hostname_certificates.list(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.id)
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
  page, err := client.OriginTLSClientAuth.HostnameCertificates.List(context.TODO(), origin_tls_client_auth.HostnameCertificateListParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_authenticated_origin_pulls_hostname_certificates" "example_authenticated_origin_pulls_hostname_certificates" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

List Certificates response.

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
      "certificate": "-----BEGIN CERTIFICATE-----\nMIIDtTCCAp2gAwIBAgIJAMHAwfXZ5/PWMA0GCSqGSIb3DQEBCwUAMEUxCzAJBgNV\nBAYTAkFVMRMwEQYDVQQIEwpTb21lLVN0YXRlMSEwHwYDVQQKExhJbnRlcm5ldCBX\naWRnaXRzIFB0eSBMdGQwHhcNMTYwODI0MTY0MzAxWhcNMTYxMTIyMTY0MzAxWjBF\nMQswCQYDVQQGEwJBVTETMBEGA1UECBMKU29tZS1TdGF0ZTEhMB8GA1UEChMYSW50\nZXJuZXQgV2lkZ2l0cyBQdHkgTHRkMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIB\nCgKCAQEAwQHoetcl9+5ikGzV6cMzWtWPJHqXT3wpbEkRU9Yz7lgvddmGdtcGbg/1\nCGZu0jJGkMoppoUo4c3dts3iwqRYmBikUP77wwY2QGmDZw2FvkJCJlKnabIRuGvB\nKwzESIXgKk2016aTP6/dAjEHyo6SeoK8lkIySUvK0fyOVlsiEsCmOpidtnKX/a+5\n0GjB79CJH4ER2lLVZnhePFR/zUOyPxZQQ4naHf7yu/b5jhO0f8fwt+pyFxIXjbEI\ndZliWRkRMtzrHOJIhrmJ2A1J7iOrirbbwillwjjNVUWPf3IJ3M12S9pEewooaeO2\nizNTERcG9HzAacbVRn2Y2SWIyT/18QIDAQABo4GnMIGkMB0GA1UdDgQWBBT/LbE4\n9rWf288N6sJA5BRb6FJIGDB1BgNVHSMEbjBsgBT/LbE49rWf288N6sJA5BRb6FJI\nGKFJpEcwRTELMAkGA1UEBhMCQVUxEzARBgNVBAgTClNvbWUtU3RhdGUxITAfBgNV\nBAoTGEludGVybmV0IFdpZGdpdHMgUHR5IEx0ZIIJAMHAwfXZ5/PWMAwGA1UdEwQF\nMAMBAf8wDQYJKoZIhvcNAQELBQADggEBAHHFwl0tH0quUYZYO0dZYt4R7SJ0pCm2\n2satiyzHl4OnXcHDpekAo7/a09c6Lz6AU83cKy/+x3/djYHXWba7HpEu0dR3ugQP\nMlr4zrhd9xKZ0KZKiYmtJH+ak4OM4L3FbT0owUZPyjLSlhMtJVcoRp5CJsjAMBUG\nSvD8RX+T01wzox/Qb+lnnNnOlaWpqu8eoOenybxKp1a9ULzIVvN/LAcc+14vioFq\n2swRWtmocBAs8QR9n4uvbpiYvS8eYueDCWMM4fvFfBhaDZ3N9IbtySh3SpFdQDhw\nYbjM2rxXiyLGxB4Bol7QTv4zHif7Zt89FReT/NBy4rzaskDJY5L6xmY=\n-----END CERTIFICATE-----\n",
      "expires_on": "2100-01-01T05:20:00Z",
      "id": "2458ce5a-0c35-4c7f-82c7-8e9487d3ff60",
      "issuer": "GlobalSign",
      "serial_number": "6743787633689793699141714808227354901",
      "signature": "SHA256WithRSA",
      "status": "active",
      "uploaded_on": "2019-10-28T18:11:23.37411Z"
    }
  ]
}
```

- `errors` (`per-hostname-authenticated-origin-pull-list-certificates.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`per-hostname-authenticated-origin-pull-list-certificates.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`per-hostname-authenticated-origin-pull-list-certificates.response.200.errors.message`; string, required)
  - `documentation_url` (`per-hostname-authenticated-origin-pull-list-certificates.response.200.errors.documentation_url`; string, optional)
  - `source` (`per-hostname-authenticated-origin-pull-list-certificates.response.200.errors.source`; object, optional)
    - `pointer` (`per-hostname-authenticated-origin-pull-list-certificates.response.200.errors.source.pointer`; string, optional)
- `messages` (`per-hostname-authenticated-origin-pull-list-certificates.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`per-hostname-authenticated-origin-pull-list-certificates.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`per-hostname-authenticated-origin-pull-list-certificates.response.200.messages.message`; string, required)
  - `documentation_url` (`per-hostname-authenticated-origin-pull-list-certificates.response.200.messages.documentation_url`; string, optional)
  - `source` (`per-hostname-authenticated-origin-pull-list-certificates.response.200.messages.source`; object, optional)
    - `pointer` (`per-hostname-authenticated-origin-pull-list-certificates.response.200.messages.source.pointer`; string, optional)
- `success` (`per-hostname-authenticated-origin-pull-list-certificates.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`per-hostname-authenticated-origin-pull-list-certificates.response.200.result_info`; object, optional)
  - `count` (`per-hostname-authenticated-origin-pull-list-certificates.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`per-hostname-authenticated-origin-pull-list-certificates.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`per-hostname-authenticated-origin-pull-list-certificates.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`per-hostname-authenticated-origin-pull-list-certificates.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`per-hostname-authenticated-origin-pull-list-certificates.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`per-hostname-authenticated-origin-pull-list-certificates.response.200.result`; array of object, optional)
  - `certificate` (`per-hostname-authenticated-origin-pull-list-certificates.response.200.result.certificate`; string, optional) — The hostname certificate.
    - example: `"-----BEGIN CERTIFICATE-----\nMIIDtTCCAp2gAwIBAgIJAMHAwfXZ5/PWMA0GCSqGSIb3DQEBCwUAMEUxCzAJBgNV\nBAYTAkFVMRMwEQYDVQQIEwpTb21lLVN0YXRlMSEwHwYDVQQKExhJbnRlcm5ldCBX\naWRnaXRzIFB0eSBMdGQwHhcNMTYwODI0MTY0MzAxWhcNMTYxMTIyMTY0MzAxWjBF\nMQswCQYDVQQGEwJBVTETMBEGA1UECBMKU29tZS1TdGF0ZTEhMB8GA1UEChMYSW50\nZXJuZXQgV2lkZ2l0cyBQdHkgTHRkMIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIB\nCgKCAQEAwQHoetcl9+5ikGzV6cMzWtWPJHqXT3wpbEkRU9Yz7lgvddmGdtcGbg/1\nCGZu0jJGkMoppoUo4c3dts3iwqRYmBikUP77wwY2QGmDZw2FvkJCJlKnabIRuGvB\nKwzESIXgKk2016aTP6/dAjEHyo6SeoK8lkIySUvK0fyOVlsiEsCmOpidtnKX/a+5\n0GjB79CJH4ER2lLVZnhePFR/zUOyPxZQQ4naHf7yu/b5jhO0f8fwt+pyFxIXjbEI\ndZliWRkRMtzrHOJIhrmJ2A1J7iOrirbbwillwjjNVUWPf3IJ3M12S9pEewooaeO2\nizNTERcG9HzAacbVRn2Y2SWIyT/18QIDAQABo4GnMIGkMB0GA1UdDgQWBBT/LbE4\n9rWf288N6sJA5BRb6FJIGDB1BgNVHSMEbjBsgBT/LbE49rWf288N6sJA5BRb6FJI\nGKFJpEcwRTELMAkGA1UEBhMCQVUxEzARBgNVBAgTClNvbWUtU3RhdGUxITAfBgNV\nBAoTGEludGVybmV0IFdpZGdpdHMgUHR5IEx0ZIIJAMHAwfXZ5/PWMAwGA1UdEwQF\nMAMBAf8wDQYJKoZIhvcNAQELBQADggEBAHHFwl0tH0quUYZYO0dZYt4R7SJ0pCm2\n2satiyzHl4OnXcHDpekAo7/a09c6Lz6AU83cKy/+x3/djYHXWba7HpEu0dR3ugQP\nMlr4zrhd9xKZ0KZKiYmtJH+ak4OM4L3FbT0owUZPyjLSlhMtJVcoRp5CJsjAMBUG\nSvD8RX+T01wzox/Qb+lnnNnOlaWpqu8eoOenybxKp1a9ULzIVvN/LAcc+14vioFq\n2swRWtmocBAs8QR9n4uvbpiYvS8eYueDCWMM4fvFfBhaDZ3N9IbtySh3SpFdQDhw\nYbjM2rxXiyLGxB4Bol7QTv4zHif7Zt89FReT/NBy4rzaskDJY5L6xmY=\n-----END CERTIFICATE-----\n"`
  - `expires_on` (`per-hostname-authenticated-origin-pull-list-certificates.response.200.result.expires_on`; string, optional) — The date when the certificate expires.
    - format: `date-time` · example: `"2100-01-01T05:20:00Z"`
  - `id` (`per-hostname-authenticated-origin-pull-list-certificates.response.200.result.id`; string, optional) — Certificate identifier tag.
    - maxLength: `36` · example: `"2458ce5a-0c35-4c7f-82c7-8e9487d3ff60"`
  - `issuer` (`per-hostname-authenticated-origin-pull-list-certificates.response.200.result.issuer`; string, optional) — The certificate authority that issued the certificate.
    - example: `"GlobalSign"`
  - `serial_number` (`per-hostname-authenticated-origin-pull-list-certificates.response.200.result.serial_number`; string, optional) — The serial number on the uploaded certificate.
    - example: `"6743787633689793699141714808227354901"`
  - `signature` (`per-hostname-authenticated-origin-pull-list-certificates.response.200.result.signature`; string, optional) — The type of hash used for the certificate.
    - example: `"SHA256WithRSA"`
  - `status` (`per-hostname-authenticated-origin-pull-list-certificates.response.200.result.status`; string, optional) — Status of the certificate or the association.
    - one of `"initializing"`, `"pending_deployment"`, `"pending_deletion"`, `"active"`, `"deleted"`, `"deployment_timed_out"`, `"deletion_timed_out"` · example: `"active"`
  - `uploaded_on` (`per-hostname-authenticated-origin-pull-list-certificates.response.200.result.uploaded_on`; string, optional) — The time when the certificate was uploaded.
    - format: `date-time` · example: `"2019-10-28T18:11:23.37411Z"`

### 4XX

List Certificates response failure.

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

- `errors` (`per-hostname-authenticated-origin-pull-list-certificates.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`per-hostname-authenticated-origin-pull-list-certificates.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`per-hostname-authenticated-origin-pull-list-certificates.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`per-hostname-authenticated-origin-pull-list-certificates.response.4XX.result`; object, required, nullable)
  - one of `null`
- `result_info` (`per-hostname-authenticated-origin-pull-list-certificates.response.4XX.result_info`; object, optional)
  - `count` (`per-hostname-authenticated-origin-pull-list-certificates.response.4XX.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`per-hostname-authenticated-origin-pull-list-certificates.response.4XX.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`per-hostname-authenticated-origin-pull-list-certificates.response.4XX.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`per-hostname-authenticated-origin-pull-list-certificates.response.4XX.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`per-hostname-authenticated-origin-pull-list-certificates.response.4XX.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`


Source: https://docs.cf-api-docs.workers.dev/api/ssl/origin-tls-client-auth/hostname-certificates/methods/list/index.md
