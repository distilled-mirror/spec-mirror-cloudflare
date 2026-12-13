---
title: "List mTLS certificates"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List mTLS certificates

Path: API Reference › SSL › Mtls Certificates

`GET /accounts/{account_id}/mtls_certificates`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/mtls_certificates`

Lists all mTLS certificates uploaded to your account, such as Bring Your Own CA (BYO-CA) for mTLS. To list certificates issued by the Cloudflare managed CA, use the [List Client Certificates endpoint](https://docs.cf-api-docs.workers.dev/api/resources/client_certificates/methods/list/).

Accepted token permissions (at least one required): `Account: SSL and Certificates Read`, `Account: SSL and Certificates Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`m-tls-certificate-management-list-m-tls-certificates.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `page` (`m-tls-certificate-management-list-m-tls-certificates.query.page`; integer, optional) — Page number, starting at 1. Defaults to 1. Ignored when offset is provided.
  - minimum: `1`
- `per_page` (`m-tls-certificate-management-list-m-tls-certificates.query.per_page`; integer, optional) — Number of results per page. Defaults to 50 when neither per_page nor limit is provided. Ignored when limit is provided. Values above 1000 are capped at 1000.
  - maximum: `1000` · minimum: `0`
- `limit` (`m-tls-certificate-management-list-m-tls-certificates.query.limit`; integer, optional) — Alias for per_page. Defaults to 50 when neither per_page nor limit is provided. Takes precedence over per_page. Values above 1000 are capped at 1000.
  - maximum: `1000` · minimum: `0`
- `offset` (`m-tls-certificate-management-list-m-tls-certificates.query.offset`; integer, optional) — Number of results to skip. Defaults to 0. Takes precedence over page, including when offset is 0.
  - minimum: `0`
- `type` (`m-tls-certificate-management-list-m-tls-certificates.query.type`; array of string, optional) — Filters results by certificate type. Multiple types can be comma-separated.
  - example: `["custom"]`

## Code samples

### cf CLI

```cf
cf ssl mtls-certificates list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/mtls_certificates \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const mtlsCertificate of client.mtlsCertificates.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(mtlsCertificate.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.mtls_certificates.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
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
  "github.com/cloudflare/cloudflare-go/mtls_certificates"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.MTLSCertificates.List(context.TODO(), mtls_certificates.MTLSCertificateListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_mtls_certificates" "example_mtls_certificates" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

List mTLS certificates response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 50,
    "total_count": 1,
    "total_pages": 1
  },
  "result": [
    {
      "ca": true,
      "certificates": "-----BEGIN CERTIFICATE-----\nMIIDmDCCAoCgAwIBAgIUKTOAZNjcXVZRj4oQt0SHsl1c1vMwDQYJKoZIhvcNAQEL\nBQAwUTELMAkGA1UEBhMCVVMxFjAUBgNVBAgMDVNhbiBGcmFuY2lzY28xEzARBgNV\nBAcMCkNhbGlmb3JuaWExFTATBgNVBAoMDEV4YW1wbGUgSW5jLjAgFw0yMjExMjIx\nNjU5NDdaGA8yMTIyMTAyOTE2NTk0N1owUTELMAkGA1UEBhMCVVMxFjAUBgNVBAgM\nDVNhbiBGcmFuY2lzY28xEzARBgNVBAcMCkNhbGlmb3JuaWExFTATBgNVBAoMDEV4\nYW1wbGUgSW5jLjCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBAMRcORwg\nJFTdcG/2GKI+cFYiOBNDKjCZUXEOvXWY42BkH9wxiMT869CO+enA1w5pIrXow6kC\nM1sQspHHaVmJUlotEMJxyoLFfA/8Kt1EKFyobOjuZs2SwyVyJ2sStvQuUQEosULZ\nCNGZEqoH5g6zhMPxaxm7ZLrrsDZ9maNGVqo7EWLWHrZ57Q/5MtTrbxQL+eXjUmJ9\nK3kS+3uEwMdqR6Z3BluU1ivanpPc1CN2GNhdO0/hSY4YkGEnuLsqJyDd3cIiB1Mx\nuCBJ4ZaqOd2viV1WcP3oU3dxVPm4MWyfYIldMWB14FahScxLhWdRnM9YZ/i9IFcL\nypXsuz7DjrJPtPUCAwEAAaNmMGQwHQYDVR0OBBYEFP5JzLUawNF+c3AXsYTEWHh7\nz2czMB8GA1UdIwQYMBaAFP5JzLUawNF+c3AXsYTEWHh7z2czMA4GA1UdDwEB/wQE\nAwIBBjASBgNVHRMBAf8ECDAGAQH/AgEBMA0GCSqGSIb3DQEBCwUAA4IBAQBc+Be7\nNDhpE09y7hLPZGRPl1cSKBw4RI0XIv6rlbSTFs5EebpTGjhx/whNxwEZhB9HZ711\n1Oa1YlT8xkI9DshB78mjAHCKBAJ76moK8tkG0aqdYpJ4ZcJTVBB7l98Rvgc7zfTi\ni7WemTy72deBbSeiEtXavm4EF0mWjHhQ5Nxpnp00Bqn5g1x8CyTDypgmugnep+xG\n+iFzNmTdsz7WI9T/7kDMXqB7M/FPWBORyS98OJqNDswCLF8bIZYwUBEe+bRHFomo\nShMzaC3tvim7WCb16noDkSTMlfKO4pnvKhpcVdSgwcruATV7y+W+Lvmz2OT/Gui4\nJhqeoTewsxndhDDE\n-----END CERTIFICATE-----",
      "expires_on": "2122-10-29T16:59:47Z",
      "id": "2458ce5a-0c35-4c7f-82c7-8e9487d3ff60",
      "issuer": "O=Example Inc.,L=California,ST=San Francisco,C=US",
      "name": "example_ca_cert",
      "serial_number": "235217144297995885180570755458463043449861756659",
      "signature": "SHA256WithRSA",
      "type": "custom",
      "uploaded_on": "2022-11-22T17:32:30.467938Z"
    }
  ]
}
```

- `errors` (`m-tls-certificate-management-list-m-tls-certificates.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`m-tls-certificate-management-list-m-tls-certificates.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`m-tls-certificate-management-list-m-tls-certificates.response.200.errors.message`; string, required)
  - `documentation_url` (`m-tls-certificate-management-list-m-tls-certificates.response.200.errors.documentation_url`; string, optional)
  - `source` (`m-tls-certificate-management-list-m-tls-certificates.response.200.errors.source`; object, optional)
    - `pointer` (`m-tls-certificate-management-list-m-tls-certificates.response.200.errors.source.pointer`; string, optional)
- `messages` (`m-tls-certificate-management-list-m-tls-certificates.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`m-tls-certificate-management-list-m-tls-certificates.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`m-tls-certificate-management-list-m-tls-certificates.response.200.messages.message`; string, required)
  - `documentation_url` (`m-tls-certificate-management-list-m-tls-certificates.response.200.messages.documentation_url`; string, optional)
  - `source` (`m-tls-certificate-management-list-m-tls-certificates.response.200.messages.source`; object, optional)
    - `pointer` (`m-tls-certificate-management-list-m-tls-certificates.response.200.messages.source.pointer`; string, optional)
- `success` (`m-tls-certificate-management-list-m-tls-certificates.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`m-tls-certificate-management-list-m-tls-certificates.response.200.result_info`; object, optional)
  - `count` (`m-tls-certificate-management-list-m-tls-certificates.response.200.result_info.count`; number, optional)
    - example: `1`
  - `page` (`m-tls-certificate-management-list-m-tls-certificates.response.200.result_info.page`; number, optional)
    - example: `1`
  - `per_page` (`m-tls-certificate-management-list-m-tls-certificates.response.200.result_info.per_page`; number, optional)
    - example: `50`
  - `total_count` (`m-tls-certificate-management-list-m-tls-certificates.response.200.result_info.total_count`; number, optional)
    - example: `1`
  - `total_pages` (`m-tls-certificate-management-list-m-tls-certificates.response.200.result_info.total_pages`; number, optional) — Total pages available of results.
    - example: `1`
- `result` (`m-tls-certificate-management-list-m-tls-certificates.response.200.result`; array of object, optional)
  - `ca` (`m-tls-certificate-management-list-m-tls-certificates.response.200.result.ca`; boolean, optional) — Indicates whether the certificate is a CA or leaf certificate.
    - example: `true`
  - `certificates` (`m-tls-certificate-management-list-m-tls-certificates.response.200.result.certificates`; string, optional) — The uploaded root CA certificate. Responses return the certificates as Cloudflare stores them, re-encoded as PEM, not byte for byte as uploaded. Each certificate block ends with a newline, base64 lines are wrapped at 64 characters, text between blocks is dropped, and a chain may be reordered. Compare certificates by their decoded content rather than as strings.
    - example: `"-----BEGIN CERTIFICATE-----\nMIIDmDCCAoCgAwIBAgIUKTOAZNjcXVZRj4oQt0SHsl1c1vMwDQYJKoZIhvcNAQEL\nBQAwUTELMAkGA1UEBhMCVVMxFjAUBgNVBAgMDVNhbiBGcmFuY2lzY28xEzARBgNV\nBAcMCkNhbGlmb3JuaWExFTATBgNVBAoMDEV4YW1wbGUgSW5jLjAgFw0yMjExMjIx\nNjU5NDdaGA8yMTIyMTAyOTE2NTk0N1owUTELMAkGA1UEBhMCVVMxFjAUBgNVBAgM\nDVNhbiBGcmFuY2lzY28xEzARBgNVBAcMCkNhbGlmb3JuaWExFTATBgNVBAoMDEV4\nYW1wbGUgSW5jLjCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBAMRcORwg\nJFTdcG/2GKI+cFYiOBNDKjCZUXEOvXWY42BkH9wxiMT869CO+enA1w5pIrXow6kC\nM1sQspHHaVmJUlotEMJxyoLFfA/8Kt1EKFyobOjuZs2SwyVyJ2sStvQuUQEosULZ\nCNGZEqoH5g6zhMPxaxm7ZLrrsDZ9maNGVqo7EWLWHrZ57Q/5MtTrbxQL+eXjUmJ9\nK3kS+3uEwMdqR6Z3BluU1ivanpPc1CN2GNhdO0/hSY4YkGEnuLsqJyDd3cIiB1Mx\nuCBJ4ZaqOd2viV1WcP3oU3dxVPm4MWyfYIldMWB14FahScxLhWdRnM9YZ/i9IFcL\nypXsuz7DjrJPtPUCAwEAAaNmMGQwHQYDVR0OBBYEFP5JzLUawNF+c3AXsYTEWHh7\nz2czMB8GA1UdIwQYMBaAFP5JzLUawNF+c3AXsYTEWHh7z2czMA4GA1UdDwEB/wQE\nAwIBBjASBgNVHRMBAf8ECDAGAQH/AgEBMA0GCSqGSIb3DQEBCwUAA4IBAQBc+Be7\nNDhpE09y7hLPZGRPl1cSKBw4RI0XIv6rlbSTFs5EebpTGjhx/whNxwEZhB9HZ711\n1Oa1YlT8xkI9DshB78mjAHCKBAJ76moK8tkG0aqdYpJ4ZcJTVBB7l98Rvgc7zfTi\ni7WemTy72deBbSeiEtXavm4EF0mWjHhQ5Nxpnp00Bqn5g1x8CyTDypgmugnep+xG\n+iFzNmTdsz7WI9T/7kDMXqB7M/FPWBORyS98OJqNDswCLF8bIZYwUBEe+bRHFomo\nShMzaC3tvim7WCb16noDkSTMlfKO4pnvKhpcVdSgwcruATV7y+W+Lvmz2OT/Gui4\nJhqeoTewsxndhDDE\n-----END CERTIFICATE-----"`
  - `expires_on` (`m-tls-certificate-management-list-m-tls-certificates.response.200.result.expires_on`; string, optional) — When the certificate expires.
    - format: `date-time` · example: `"2122-10-29T16:59:47Z"`
  - `id` (`m-tls-certificate-management-list-m-tls-certificates.response.200.result.id`; string, optional) — Certificate identifier tag.
    - maxLength: `36` · example: `"2458ce5a-0c35-4c7f-82c7-8e9487d3ff60"`
  - `issuer` (`m-tls-certificate-management-list-m-tls-certificates.response.200.result.issuer`; string, optional) — The certificate authority that issued the certificate.
    - example: `"O=Example Inc.,L=California,ST=San Francisco,C=US"`
  - `name` (`m-tls-certificate-management-list-m-tls-certificates.response.200.result.name`; string, optional) — Optional unique name for the certificate. Only used for human readability.
    - example: `"example_ca_cert"`
  - `serial_number` (`m-tls-certificate-management-list-m-tls-certificates.response.200.result.serial_number`; string, optional) — The certificate serial number.
    - example: `"235217144297995885180570755458463043449861756659"`
  - `signature` (`m-tls-certificate-management-list-m-tls-certificates.response.200.result.signature`; string, optional) — The type of hash used for the certificate.
    - example: `"SHA256WithRSA"`
  - `type` (`m-tls-certificate-management-list-m-tls-certificates.response.200.result.type`; string, optional) — The type of the certificate, indicating how it was created and who manages it.
    - one of `"custom"`, `"gateway_managed"`, `"access_managed"` · example: `"custom"`
  - `uploaded_on` (`m-tls-certificate-management-list-m-tls-certificates.response.200.result.uploaded_on`; string, optional) — This is the time the certificate was uploaded.
    - format: `date-time` · example: `"2022-11-22T17:32:30.467938Z"`

### 4XX

List mTLS certificates response failure.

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
    "per_page": 50,
    "total_count": 1,
    "total_pages": 1
  },
  "result": null
}
```

- `errors` (`m-tls-certificate-management-list-m-tls-certificates.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`m-tls-certificate-management-list-m-tls-certificates.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`m-tls-certificate-management-list-m-tls-certificates.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`m-tls-certificate-management-list-m-tls-certificates.response.4XX.result`; object, required, nullable)
  - one of `null`
- `result_info` (`m-tls-certificate-management-list-m-tls-certificates.response.4XX.result_info`; object, optional)
  - `count` (`m-tls-certificate-management-list-m-tls-certificates.response.4XX.result_info.count`; number, optional)
    - example: `1`
  - `page` (`m-tls-certificate-management-list-m-tls-certificates.response.4XX.result_info.page`; number, optional)
    - example: `1`
  - `per_page` (`m-tls-certificate-management-list-m-tls-certificates.response.4XX.result_info.per_page`; number, optional)
    - example: `50`
  - `total_count` (`m-tls-certificate-management-list-m-tls-certificates.response.4XX.result_info.total_count`; number, optional)
    - example: `1`
  - `total_pages` (`m-tls-certificate-management-list-m-tls-certificates.response.4XX.result_info.total_pages`; number, optional) — Total pages available of results.
    - example: `1`


Source: https://docs.cf-api-docs.workers.dev/api/ssl/mtls-certificates/methods/list/index.md
