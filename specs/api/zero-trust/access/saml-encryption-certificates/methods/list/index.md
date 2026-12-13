---
title: "List SAML certificate sets"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List SAML certificate sets

Path: API Reference › Zero Trust › Access › SAML Encryption Certificates

`GET /accounts/{account_id}/access/saml_certificates`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/saml_certificates`

Returns a paginated list of the organization's SAML encryption certificate sets.
Each certificate set includes the current and (if present) previous certificates.

Accepted token permissions (at least one required): `Access: SAML Certificates Write`, `Access: SAML Certificates Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`access-saml-certificates-list-certificate-sets.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `page` (`access-saml-certificates-list-certificate-sets.query.page`; integer, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `per_page` (`access-saml-certificates-list-certificate-sets.query.per_page`; integer, optional) — Maximum number of results per page.
  - maximum: `1000` · minimum: `1` · default: `25`
- `id` (`access-saml-certificates-list-certificate-sets.query.id`; string, optional) — Filter by SAML certificate set UID. Accepts a comma-separated list of UIDs.
  - example: `"a5bb4b3f-c2d1-4e6a-8f9b-1d3e4f5a6b7c,f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Code samples

### cf CLI

```cf
cf zero-trust access saml-encryption-certificates list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/saml_certificates \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const samlCertificateListResponse of client.zeroTrust.access.samlCertificates.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(samlCertificateListResponse.uid);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.access.saml_certificates.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.uid)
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
  page, err := client.ZeroTrust.Access.SAMLCertificates.List(context.TODO(), zero_trust.AccessSAMLCertificateListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

List SAML certificate sets response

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
      "created_at": "2024-03-21T10:30:00Z",
      "current_certificate": {
        "is_current": true,
        "not_after": "2027-03-21T12:00:00Z",
        "public_certificate": "-----BEGIN CERTIFICATE-----\nMIIGAjCCA+qgAwIBAgIJAI7kymlF7CWT...\n...certificate content...\n-----END CERTIFICATE-----\n",
        "uid": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
      },
      "previous_certificate": {},
      "uid": "a5bb4b3f-c2d1-4e6a-8f9b-1d3e4f5a6b7c",
      "updated_at": "2024-03-21T10:30:00Z"
    }
  ]
}
```

- `errors` (`access-saml-certificates-list-certificate-sets.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-saml-certificates-list-certificate-sets.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-saml-certificates-list-certificate-sets.response.200.errors.message`; string, required)
  - `documentation_url` (`access-saml-certificates-list-certificate-sets.response.200.errors.documentation_url`; string, optional)
  - `source` (`access-saml-certificates-list-certificate-sets.response.200.errors.source`; object, optional)
    - `pointer` (`access-saml-certificates-list-certificate-sets.response.200.errors.source.pointer`; string, optional)
- `messages` (`access-saml-certificates-list-certificate-sets.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-saml-certificates-list-certificate-sets.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-saml-certificates-list-certificate-sets.response.200.messages.message`; string, required)
  - `documentation_url` (`access-saml-certificates-list-certificate-sets.response.200.messages.documentation_url`; string, optional)
  - `source` (`access-saml-certificates-list-certificate-sets.response.200.messages.source`; object, optional)
    - `pointer` (`access-saml-certificates-list-certificate-sets.response.200.messages.source.pointer`; string, optional)
- `success` (`access-saml-certificates-list-certificate-sets.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`access-saml-certificates-list-certificate-sets.response.200.result_info`; object, optional)
  - `count` (`access-saml-certificates-list-certificate-sets.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`access-saml-certificates-list-certificate-sets.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`access-saml-certificates-list-certificate-sets.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`access-saml-certificates-list-certificate-sets.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`access-saml-certificates-list-certificate-sets.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`access-saml-certificates-list-certificate-sets.response.200.result`; array of object, optional)
  - `created_at` (`access-saml-certificates-list-certificate-sets.response.200.result.created_at`; string, required) — When the certificate set was created
    - format: `date-time` · example: `"2024-03-21T10:30:00Z"`
  - `uid` (`access-saml-certificates-list-certificate-sets.response.200.result.uid`; string, required) — Unique identifier for the certificate set
    - example: `"a5bb4b3f-c2d1-4e6a-8f9b-1d3e4f5a6b7c"`
  - `updated_at` (`access-saml-certificates-list-certificate-sets.response.200.result.updated_at`; string, required) — When the certificate set was last updated
    - format: `date-time` · example: `"2024-03-21T10:30:00Z"`
  - `current_certificate` (`access-saml-certificates-list-certificate-sets.response.200.result.current_certificate`; object, optional) — The current active certificate
    - `is_current` (`access-saml-certificates-list-certificate-sets.response.200.result.current_certificate.is_current`; boolean, required) — Indicates whether the certificate can be used for IdP configuration.
      - example: `true`
    - `not_after` (`access-saml-certificates-list-certificate-sets.response.200.result.current_certificate.not_after`; string, required) — Certificate expiration date
      - format: `date-time` · example: `"2027-03-21T12:00:00Z"`
    - `public_certificate` (`access-saml-certificates-list-certificate-sets.response.200.result.current_certificate.public_certificate`; string, required) — The public certificate in PEM format
      - example: `"-----BEGIN CERTIFICATE-----\nMIIGAjCCA+qgAwIBAgIJAI7kymlF7CWT...\n...certificate content...\n-----END CERTIFICATE-----\n"`
    - `uid` (`access-saml-certificates-list-certificate-sets.response.200.result.current_certificate.uid`; string, required) — Unique identifier for the certificate
      - example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `previous_certificate` (`access-saml-certificates-list-certificate-sets.response.200.result.previous_certificate`; object, optional, nullable) — The previous certificate (maintained during rotation period). May be null when no rotation has occurred. Mirrors the structure of `saml_certificate`.

### 4XX

List SAML certificate sets response failure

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

- `errors` (`access-saml-certificates-list-certificate-sets.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-saml-certificates-list-certificate-sets.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-saml-certificates-list-certificate-sets.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-saml-certificates-list-certificate-sets.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/saml-encryption-certificates/methods/list/index.md
