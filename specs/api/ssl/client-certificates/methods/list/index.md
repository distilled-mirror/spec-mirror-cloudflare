---
title: "List Client Certificates"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Client Certificates

Path: API Reference › SSL › Client Certificates

`GET /zones/{zone_id}/client_certificates`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/client_certificates`

List all of your Zone's API Shield mTLS Client Certificates by Status and/or using Pagination.

Accepted token permissions (at least one required): `SSL and Certificates Write`, `SSL and Certificates Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`client-certificate-for-a-zone-list-client-certificates.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `status` (`client-certificate-for-a-zone-list-client-certificates.query.status`; string, optional) — Client Certitifcate Status to filter results by.
  - one of `"all"`, `"active"`, `"pending_reactivation"`, `"pending_revocation"`, `"revoked"` · example: `"all"`
- `page` (`client-certificate-for-a-zone-list-client-certificates.query.page`; number, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `per_page` (`client-certificate-for-a-zone-list-client-certificates.query.per_page`; number, optional) — Number of records per page.
  - maximum: `50` · minimum: `5` · default: `20`
- `limit` (`client-certificate-for-a-zone-list-client-certificates.query.limit`; integer, optional) — Limit to the number of records returned.
  - example: `10`
- `offset` (`client-certificate-for-a-zone-list-client-certificates.query.offset`; integer, optional) — Offset the results.
  - example: `10`

## Code samples

### cf CLI

```cf
cf ssl client-certificates list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/client_certificates \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const clientCertificate of client.clientCertificates.list({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(clientCertificate.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.client_certificates.list(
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
  "github.com/cloudflare/cloudflare-go/client_certificates"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.ClientCertificates.List(context.TODO(), client_certificates.ClientCertificateListParams{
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
data "cloudflare_client_certificate" "example_client_certificate" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  client_certificate_id = "0d89c70d-ad9f-4843-b99f-6cc0252067e9"
}

data "cloudflare_client_certificates" "example_client_certificates" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  limit = 10
  offset = 10
  status = "all"
}
```

## Responses

### 200

List Client Certificates Response.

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
      "certificate": "-----BEGIN CERTIFICATE-----\nMIIDmDCCAoC...dhDDE\n-----END CERTIFICATE-----",
      "certificate_authority": {
        "id": "568b6b74-7b0c-4755-8840-4e3b8c24adeb",
        "name": "Cloudflare Managed CA for account"
      },
      "common_name": "Cloudflare",
      "country": "US",
      "csr": "-----BEGIN CERTIFICATE REQUEST-----\nMIICY....\n-----END CERTIFICATE REQUEST-----",
      "expires_on": "2033-02-20T23:18:00Z",
      "fingerprint_sha256": "256c24690243359fb8cf139a125bd05ebf1d968b71e4caf330718e9f5c8a89ea",
      "id": "0d89c70d-ad9f-4843-b99f-6cc0252067e9",
      "issued_on": "2023-02-23T23:18:00Z",
      "location": "Somewhere",
      "organization": "Organization",
      "organizational_unit": "Organizational Unit",
      "serial_number": "3bb94ff144ac567b9f75ad664b6c55f8d5e48182",
      "signature": "SHA256WithRSA",
      "ski": "8e375af1389a069a0f921f8cc8e1eb12d784b949",
      "state": "CA",
      "status": "active",
      "validity_days": 3650
    }
  ]
}
```

- `errors` (`client-certificate-for-a-zone-list-client-certificates.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`client-certificate-for-a-zone-list-client-certificates.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`client-certificate-for-a-zone-list-client-certificates.response.200.errors.message`; string, required)
  - `documentation_url` (`client-certificate-for-a-zone-list-client-certificates.response.200.errors.documentation_url`; string, optional)
  - `source` (`client-certificate-for-a-zone-list-client-certificates.response.200.errors.source`; object, optional)
    - `pointer` (`client-certificate-for-a-zone-list-client-certificates.response.200.errors.source.pointer`; string, optional)
- `messages` (`client-certificate-for-a-zone-list-client-certificates.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`client-certificate-for-a-zone-list-client-certificates.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`client-certificate-for-a-zone-list-client-certificates.response.200.messages.message`; string, required)
  - `documentation_url` (`client-certificate-for-a-zone-list-client-certificates.response.200.messages.documentation_url`; string, optional)
  - `source` (`client-certificate-for-a-zone-list-client-certificates.response.200.messages.source`; object, optional)
    - `pointer` (`client-certificate-for-a-zone-list-client-certificates.response.200.messages.source.pointer`; string, optional)
- `success` (`client-certificate-for-a-zone-list-client-certificates.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`client-certificate-for-a-zone-list-client-certificates.response.200.result_info`; object, optional)
  - `count` (`client-certificate-for-a-zone-list-client-certificates.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`client-certificate-for-a-zone-list-client-certificates.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`client-certificate-for-a-zone-list-client-certificates.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`client-certificate-for-a-zone-list-client-certificates.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`client-certificate-for-a-zone-list-client-certificates.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`client-certificate-for-a-zone-list-client-certificates.response.200.result`; array of object, optional)
  - `certificate` (`client-certificate-for-a-zone-list-client-certificates.response.200.result.certificate`; string, optional) — The Client Certificate PEM.
    - example: `"-----BEGIN CERTIFICATE-----\nMIIDmDCCAoC...dhDDE\n-----END CERTIFICATE-----"`
  - `certificate_authority` (`client-certificate-for-a-zone-list-client-certificates.response.200.result.certificate_authority`; object, optional) — Certificate Authority used to issue the Client Certificate.
    - `id` (`client-certificate-for-a-zone-list-client-certificates.response.200.result.certificate_authority.id`; string, optional)
      - example: `"568b6b74-7b0c-4755-8840-4e3b8c24adeb"`
    - `name` (`client-certificate-for-a-zone-list-client-certificates.response.200.result.certificate_authority.name`; string, optional)
      - example: `"Cloudflare Managed CA for account"`
  - `common_name` (`client-certificate-for-a-zone-list-client-certificates.response.200.result.common_name`; string, optional) — Common Name of the Client Certificate.
    - example: `"Cloudflare"`
  - `country` (`client-certificate-for-a-zone-list-client-certificates.response.200.result.country`; string, optional) — Country, provided by the CSR.
    - example: `"US"`
  - `csr` (`client-certificate-for-a-zone-list-client-certificates.response.200.result.csr`; string, optional) — The Certificate Signing Request (CSR). Must be newline-encoded.
    - example: `"-----BEGIN CERTIFICATE REQUEST-----\nMIICY....\n-----END CERTIFICATE REQUEST-----"`
  - `expires_on` (`client-certificate-for-a-zone-list-client-certificates.response.200.result.expires_on`; string, optional) — Date that the Client Certificate expires.
    - example: `"2033-02-20T23:18:00Z"`
  - `fingerprint_sha256` (`client-certificate-for-a-zone-list-client-certificates.response.200.result.fingerprint_sha256`; string, optional) — Unique identifier of the Client Certificate.
    - example: `"256c24690243359fb8cf139a125bd05ebf1d968b71e4caf330718e9f5c8a89ea"`
  - `id` (`client-certificate-for-a-zone-list-client-certificates.response.200.result.id`; string, optional) — Client Certificate Tag
    - maxLength: `36` · minLength: `36` · example: `"0d89c70d-ad9f-4843-b99f-6cc0252067e9"`
  - `issued_on` (`client-certificate-for-a-zone-list-client-certificates.response.200.result.issued_on`; string, optional) — Date that the Client Certificate was issued by the Certificate Authority.
    - example: `"2023-02-23T23:18:00Z"`
  - `location` (`client-certificate-for-a-zone-list-client-certificates.response.200.result.location`; string, optional) — Location, provided by the CSR.
    - example: `"Somewhere"`
  - `organization` (`client-certificate-for-a-zone-list-client-certificates.response.200.result.organization`; string, optional) — Organization, provided by the CSR.
    - example: `"Organization"`
  - `organizational_unit` (`client-certificate-for-a-zone-list-client-certificates.response.200.result.organizational_unit`; string, optional) — Organizational Unit, provided by the CSR.
    - example: `"Organizational Unit"`
  - `serial_number` (`client-certificate-for-a-zone-list-client-certificates.response.200.result.serial_number`; string, optional) — The serial number on the created Client Certificate.
    - example: `"3bb94ff144ac567b9f75ad664b6c55f8d5e48182"`
  - `signature` (`client-certificate-for-a-zone-list-client-certificates.response.200.result.signature`; string, optional) — The type of hash used for the Client Certificate..
    - example: `"SHA256WithRSA"`
  - `ski` (`client-certificate-for-a-zone-list-client-certificates.response.200.result.ski`; string, optional) — Subject Key Identifier.
    - example: `"8e375af1389a069a0f921f8cc8e1eb12d784b949"`
  - `state` (`client-certificate-for-a-zone-list-client-certificates.response.200.result.state`; string, optional) — State, provided by the CSR.
    - example: `"CA"`
  - `status` (`client-certificate-for-a-zone-list-client-certificates.response.200.result.status`; string, optional) — Client Certificates may be active or revoked, and the pending_reactivation or pending_revocation represent in-progress asynchronous transitions.
    - one of `"active"`, `"pending_reactivation"`, `"pending_revocation"`, `"revoked"` · example: `"active"`
  - `validity_days` (`client-certificate-for-a-zone-list-client-certificates.response.200.result.validity_days`; integer, optional) — The number of days the Client Certificate will be valid after the issued_on date.
    - example: `3650`

### 4XX

List Client Certificates Response Failure.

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

- `errors` (`client-certificate-for-a-zone-list-client-certificates.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`client-certificate-for-a-zone-list-client-certificates.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`client-certificate-for-a-zone-list-client-certificates.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`client-certificate-for-a-zone-list-client-certificates.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/ssl/client-certificates/methods/list/index.md
