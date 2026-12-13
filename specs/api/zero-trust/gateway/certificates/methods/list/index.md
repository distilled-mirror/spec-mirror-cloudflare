---
title: "List Zero Trust certificates"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Zero Trust certificates

Path: API Reference › Zero Trust › Gateway › Certificates

`GET /accounts/{account_id}/gateway/certificates`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/gateway/certificates`

List all Zero Trust certificates for an account.

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`zero-trust-certificates-list-zero-trust-certificates.path.account_id`; string, required) — Specify the Cloudflare account identifier.
  - example: `"699d98642c564d2e855e9661899b7252"`

## Query parameters

- `key_type` (`zero-trust-certificates-list-zero-trust-certificates.query.key_type`; string, optional) — Return only certificates whose `key_type` matches this value. Certificates without a key type never match.
  - one of `"rsa"`, `"ecdsa"`, `"mldsa"` · example: `"rsa"`
- `key_type_ne` (`zero-trust-certificates-list-zero-trust-certificates.query.key_type_ne`; string, optional) — Return only certificates whose `key_type` does not match this value. Certificates without a key type are included.
  - one of `"rsa"`, `"ecdsa"`, `"mldsa"` · example: `"rsa"`

## Code samples

### cf CLI

```cf
cf zero-trust gateway certificates list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/certificates \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const certificateListResponse of client.zeroTrust.gateway.certificates.list({
  account_id: '699d98642c564d2e855e9661899b7252',
})) {
  console.log(certificateListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.gateway.certificates.list(
    account_id="699d98642c564d2e855e9661899b7252",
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
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.ZeroTrust.Gateway.Certificates.List(context.TODO(), zero_trust.GatewayCertificateListParams{
    AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_zero_trust_gateway_certificates" "example_zero_trust_gateway_certificates" {
  account_id = "699d98642c564d2e855e9661899b7252"
}
```

## Responses

### 200

Lists Zero Trust certificates response.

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
    "total_count": 2000
  },
  "result": [
    {
      "binding_status": "pending_deployment",
      "certificate": "-----BEGIN CERTIFICATE-----\\nMIIDmDCCAoCgAwIBAgIUKTOAZNjcXVZRj4oQt0SHsl1c1vMwDQYJKoZIhvcNAQELBQAwUTELMAkGA1UEBhMCVVMxFjAUBgNVBAgMDVNhbiBGcmFuY2lzY28xEzARBgNVBAcMCkNhbGlmb3JuaWExFTATBgNVBAoMDEV4YW1wbGUgSW5jLjAgFw0yMjExMjIxNjU5NDdaGA8yMTIyMTAyOTE2NTk0N1owUTELMAkGA1UEBhMCVVMxFjAUBgNVBAgMDVNhbiBGcmFuY2lzY28xEzARBgNVBAcMCkNhbGlmb3JuaWExFTATBgNVBAoMDEV4YW1wbGUgSW5jLjCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBAMRcORwgJFTdcG/2GKI+cFYiOBNDKjCZUXEOvXWY42BkH9wxiMT869CO+enA1w5pIrXow6kCM1sQspHHaVmJUlotEMJxyoLFfA/8Kt1EKFyobOjuZs2SwyVyJ2sStvQuUQEosULZCNGZEqoH5g6zhMPxaxm7ZLrrsDZ9maNGVqo7EWLWHrZ57Q/5MtTrbxQL+eXjUmJ9K3kS+3uEwMdqR6Z3BluU1ivanpPc1CN2GNhdO0/hSY4YkGEnuLsqJyDd3cIiB1MxuCBJ4ZaqOd2viV1WcP3oU3dxVPm4MWyfYIldMWB14FahScxLhWdRnM9YZ/i9IFcLypXsuz7DjrJPtPUCAwEAAaNmMGQwHQYDVR0OBBYEFP5JzLUawNF+c3AXsYTEWHh7z2czMB8GA1UdIwQYMBaAFP5JzLUawNF+c3AXsYTEWHh7z2czMA4GA1UdDwEB/wQEAwIBBjASBgNVHRMBAf8ECDAGAQH/AgEBMA0GCSqGSIb3DQEBCwUAA4IBAQBc+Be7NDhpE09y7hLPZGRPl1cSKBw4RI0XIv6rlbSTFs5EebpTGjhx/whNxwEZhB9HZ7111Oa1YlT8xkI9DshB78mjAHCKBAJ76moK8tkG0aqdYpJ4ZcJTVBB7l98Rvgc7zfTii7WemTy72deBbSeiEtXavm4EF0mWjHhQ5Nxpnp00Bqn5g1x8CyTDypgmugnep+xG+iFzNmTdsz7WI9T/7kDMXqB7M/FPWBORyS98OJqNDswCLF8bIZYwUBEe+bRHFomoShMzaC3tvim7WCb16noDkSTMlfKO4pnvKhpcVdSgwcruATV7y+W+Lvmz2OT/Gui4JhqeoTewsxndhDDE\\n-----END CERTIFICATE-----\\n",
      "created_at": "2014-01-01T05:20:00.12345Z",
      "expires_on": "2014-01-01T05:20:00.12345Z",
      "fingerprint": "E9:19:49:AA:DD:D8:1E:C1:20:2A:D8:22:BF:A5:F8:FC:1A:F7:10:9F:C7:5B:69:AB:0:31:91:8B:61:B4:BF:1C",
      "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
      "in_use": true,
      "issuer_org": "Example Inc.",
      "issuer_raw": "O=Example Inc.,L=California,ST=San Francisco,C=US",
      "key_type": "rsa",
      "region": "wnam",
      "type": "gateway_managed",
      "updated_at": "2014-01-01T05:20:00.12345Z",
      "uploaded_on": "2014-01-01T05:20:00.12345Z"
    }
  ]
}
```

- `errors` (`zero-trust-certificates-list-zero-trust-certificates.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-certificates-list-zero-trust-certificates.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-certificates-list-zero-trust-certificates.response.200.errors.message`; string, required)
- `messages` (`zero-trust-certificates-list-zero-trust-certificates.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-certificates-list-zero-trust-certificates.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-certificates-list-zero-trust-certificates.response.200.messages.message`; string, required)
- `success` (`zero-trust-certificates-list-zero-trust-certificates.response.200.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`zero-trust-certificates-list-zero-trust-certificates.response.200.result_info`; object, optional)
  - `count` (`zero-trust-certificates-list-zero-trust-certificates.response.200.result_info.count`; number, optional) — Indicate the total number of results for the requested service.
    - example: `1`
  - `page` (`zero-trust-certificates-list-zero-trust-certificates.response.200.result_info.page`; number, optional) — Indicate the current page within a paginated list of results.
    - example: `1`
  - `per_page` (`zero-trust-certificates-list-zero-trust-certificates.response.200.result_info.per_page`; number, optional) — Indicate the number of results per page.
    - example: `20`
  - `total_count` (`zero-trust-certificates-list-zero-trust-certificates.response.200.result_info.total_count`; number, optional) — Indicate the total results available without any search parameters.
    - example: `2000`
- `result` (`zero-trust-certificates-list-zero-trust-certificates.response.200.result`; array of object, optional)
  - `binding_status` (`zero-trust-certificates-list-zero-trust-certificates.response.200.result.binding_status`; string, optional) — Indicate the read-only deployment status of the certificate on Cloudflare's edge. Gateway TLS interception can use certificates in the 'available' (previously called 'active') state.
    - one of `"pending_deployment"`, `"available"`, `"pending_deletion"`, `"inactive"`
  - `certificate` (`zero-trust-certificates-list-zero-trust-certificates.response.200.result.certificate`; string, optional) — Provide the CA certificate (read-only).
    - example: `"-----BEGIN CERTIFICATE-----\\nMIIDmDCCAoCgAwIBAgIUKTOAZNjcXVZRj4oQt0SHsl1c1vMwDQYJKoZIhvcNAQELBQAwUTELMAkGA1UEBhMCVVMxFjAUBgNVBAgMDVNhbiBGcmFuY2lzY28xEzARBgNVBAcMCkNhbGlmb3JuaWExFTATBgNVBAoMDEV4YW1wbGUgSW5jLjAgFw0yMjExMjIxNjU5NDdaGA8yMTIyMTAyOTE2NTk0N1owUTELMAkGA1UEBhMCVVMxFjAUBgNVBAgMDVNhbiBGcmFuY2lzY28xEzARBgNVBAcMCkNhbGlmb3JuaWExFTATBgNVBAoMDEV4YW1wbGUgSW5jLjCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBAMRcORwgJFTdcG/2GKI+cFYiOBNDKjCZUXEOvXWY42BkH9wxiMT869CO+enA1w5pIrXow6kCM1sQspHHaVmJUlotEMJxyoLFfA/8Kt1EKFyobOjuZs2SwyVyJ2sStvQuUQEosULZCNGZEqoH5g6zhMPxaxm7ZLrrsDZ9maNGVqo7EWLWHrZ57Q/5MtTrbxQL+eXjUmJ9K3kS+3uEwMdqR6Z3BluU1ivanpPc1CN2GNhdO0/hSY4YkGEnuLsqJyDd3cIiB1MxuCBJ4ZaqOd2viV1WcP3oU3dxVPm4MWyfYIldMWB14FahScxLhWdRnM9YZ/i9IFcLypXsuz7DjrJPtPUCAwEAAaNmMGQwHQYDVR0OBBYEFP5JzLUawNF+c3AXsYTEWHh7z2czMB8GA1UdIwQYMBaAFP5JzLUawNF+c3AXsYTEWHh7z2czMA4GA1UdDwEB/wQEAwIBBjASBgNVHRMBAf8ECDAGAQH/AgEBMA0GCSqGSIb3DQEBCwUAA4IBAQBc+Be7NDhpE09y7hLPZGRPl1cSKBw4RI0XIv6rlbSTFs5EebpTGjhx/whNxwEZhB9HZ7111Oa1YlT8xkI9DshB78mjAHCKBAJ76moK8tkG0aqdYpJ4ZcJTVBB7l98Rvgc7zfTii7WemTy72deBbSeiEtXavm4EF0mWjHhQ5Nxpnp00Bqn5g1x8CyTDypgmugnep+xG+iFzNmTdsz7WI9T/7kDMXqB7M/FPWBORyS98OJqNDswCLF8bIZYwUBEe+bRHFomoShMzaC3tvim7WCb16noDkSTMlfKO4pnvKhpcVdSgwcruATV7y+W+Lvmz2OT/Gui4JhqeoTewsxndhDDE\\n-----END CERTIFICATE-----\\n"`
  - `created_at` (`zero-trust-certificates-list-zero-trust-certificates.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `expires_on` (`zero-trust-certificates-list-zero-trust-certificates.response.200.result.expires_on`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `fingerprint` (`zero-trust-certificates-list-zero-trust-certificates.response.200.result.fingerprint`; string, optional) — Provide the SHA256 fingerprint of the certificate (read-only).
    - example: `"E9:19:49:AA:DD:D8:1E:C1:20:2A:D8:22:BF:A5:F8:FC:1A:F7:10:9F:C7:5B:69:AB:0:31:91:8B:61:B4:BF:1C"`
  - `id` (`zero-trust-certificates-list-zero-trust-certificates.response.200.result.id`; string, optional) — Identify the certificate with a UUID.
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `in_use` (`zero-trust-certificates-list-zero-trust-certificates.response.200.result.in_use`; boolean, optional) — Indicate whether Gateway TLS interception uses this certificate (read-only). You cannot set this value directly. To configure interception, use the Gateway configuration setting named `certificate` (read-only).
  - `issuer_org` (`zero-trust-certificates-list-zero-trust-certificates.response.200.result.issuer_org`; string, optional) — Indicate the organization that issued the certificate (read-only).
    - example: `"Example Inc."`
  - `issuer_raw` (`zero-trust-certificates-list-zero-trust-certificates.response.200.result.issuer_raw`; string, optional) — Provide the entire issuer field of the certificate (read-only).
    - example: `"O=Example Inc.,L=California,ST=San Francisco,C=US"`
  - `key_type` (`zero-trust-certificates-list-zero-trust-certificates.response.200.result.key_type`; string, optional) — Indicate the read-only public key algorithm of the certificate authority. Omitted for certificates without recorded key metadata.
    - one of `"rsa"`, `"ecdsa"`, `"mldsa"` · example: `"rsa"`
  - `region` (`zero-trust-certificates-list-zero-trust-certificates.response.200.result.region`; string, optional) — Indicate the read-only Data Localization Suite region the certificate authority's key material is pinned to. This corresponds to one of the regions selected for the account via the account region setting (`GET`/`PUT /accounts/{account_id}/zerotrust/region`). Omitted for certificates that were created without a region.
    - example: `"wnam"`
  - `type` (`zero-trust-certificates-list-zero-trust-certificates.response.200.result.type`; string, optional) — Indicate the read-only certificate type, BYO-PKI (custom) or Gateway-managed.
    - one of `"custom"`, `"gateway_managed"` · example: `"gateway_managed"`
  - `updated_at` (`zero-trust-certificates-list-zero-trust-certificates.response.200.result.updated_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `uploaded_on` (`zero-trust-certificates-list-zero-trust-certificates.response.200.result.uploaded_on`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`

### 4XX

Lists Zero Trust certificates response failure.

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

- `errors` (`zero-trust-certificates-list-zero-trust-certificates.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-certificates-list-zero-trust-certificates.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-certificates-list-zero-trust-certificates.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-certificates-list-zero-trust-certificates.response.4XX.messages.message`; string, required)
- `result` (`zero-trust-certificates-list-zero-trust-certificates.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-certificates-list-zero-trust-certificates.response.4XX.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/gateway/certificates/methods/list/index.md
