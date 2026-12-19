---
title: "List certificate authorities"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List certificate authorities

Path: API Reference › Radar › CT › Authorities

`GET /radar/ct/authorities`

URL: `https://api.cloudflare.com/client/v4/radar/ct/authorities`

Retrieves a list of certificate authorities.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `limit` (`radar-get-certificate-authorities.query.limit`; integer, optional) — Limits the number of objects returned in the response.
  - minimum: `0` · default: `5` · example: `5`
- `offset` (`radar-get-certificate-authorities.query.offset`; integer, optional) — Skips the specified number of objects before fetching the results.
  - minimum: `0` · example: `0`
- `format` (`radar-get-certificate-authorities.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar ct authorities list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/ct/authorities \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const authorities = await client.radar.ct.authorities.list();

console.log(authorities.certificateAuthorities);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
authorities = client.radar.ct.authorities.list()
print(authorities.certificate_authorities)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/radar"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  authorities, err := client.Radar.CT.Authorities.List(context.TODO(), radar.CTAuthorityListParams{

  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", authorities.CertificateAuthorities)
}

```

## Responses

### 200

Successful response.

#### Example

```json
{
  "result": {
    "certificateAuthorities": [
      {
        "certificateRecordType": "ROOT_CERTIFICATE",
        "country": "PT",
        "countryName": "Portugal",
        "name": "MULTICERT Advanced Certification Authority 005",
        "owner": "MULTICERT",
        "parentName": "MULTICERT Root Certification Authority 01",
        "parentSha256Fingerprint": "24EDD4E503A8D3FDB5FFB4AF66C887359901CBE687A5A0760D10A08EED99A7C3",
        "revocationStatus": "NOT_REVOKED",
        "sha256Fingerprint": "24EDD4E503A8D3FDB5FFB4AF66C887359901CBE687A5A0760D10A08EED99A7C3"
      }
    ]
  },
  "success": true
}
```

- `result` (`radar-get-certificate-authorities.response.200.result`; object, required)
  - `certificateAuthorities` (`radar-get-certificate-authorities.response.200.result.certificateAuthorities`; array of object, required)
    - `certificateRecordType` (`radar-get-certificate-authorities.response.200.result.certificateAuthorities.certificateRecordType`; string, required) — Specifies the type of certificate in the trust chain.
      - one of `"ROOT_CERTIFICATE"`, `"INTERMEDIATE_CERTIFICATE"`
    - `country` (`radar-get-certificate-authorities.response.200.result.certificateAuthorities.country`; string, required) — The two-letter ISO country code where the CA organization is based.
      - example: `"PT"`
    - `countryName` (`radar-get-certificate-authorities.response.200.result.certificateAuthorities.countryName`; string, required) — The full country name corresponding to the country code.
      - example: `"Portugal"`
    - `name` (`radar-get-certificate-authorities.response.200.result.certificateAuthorities.name`; string, required) — The full name of the certificate authority (CA).
      - example: `"MULTICERT Advanced Certification Authority 005"`
    - `owner` (`radar-get-certificate-authorities.response.200.result.certificateAuthorities.owner`; string, required) — The organization that owns and operates the CA.
      - example: `"MULTICERT"`
    - `parentName` (`radar-get-certificate-authorities.response.200.result.certificateAuthorities.parentName`; string, required) — The name of the parent/root certificate authority that issued this intermediate certificate.
      - example: `"MULTICERT Root Certification Authority 01"`
    - `parentSha256Fingerprint` (`radar-get-certificate-authorities.response.200.result.certificateAuthorities.parentSha256Fingerprint`; string, required) — The SHA-256 fingerprint of the parent certificate.
      - example: `"24EDD4E503A8D3FDB5FFB4AF66C887359901CBE687A5A0760D10A08EED99A7C3"`
    - `revocationStatus` (`radar-get-certificate-authorities.response.200.result.certificateAuthorities.revocationStatus`; string, required) — The current revocation status of a Certificate Authority (CA) certificate.
      - one of `"NOT_REVOKED"`, `"REVOKED"`, `"PARENT_CERT_REVOKED"`
    - `sha256Fingerprint` (`radar-get-certificate-authorities.response.200.result.certificateAuthorities.sha256Fingerprint`; string, required) — The SHA-256 fingerprint of the intermediate certificate.
      - example: `"24EDD4E503A8D3FDB5FFB4AF66C887359901CBE687A5A0760D10A08EED99A7C3"`
- `success` (`radar-get-certificate-authorities.response.200.success`; boolean, required)
  - example: `true`

### 400

Bad request.

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`radar-get-certificate-authorities.response.400.errors`; array of object, required)
  - `message` (`radar-get-certificate-authorities.response.400.errors.message`; string, required)
- `result` (`radar-get-certificate-authorities.response.400.result`; object, required)
- `success` (`radar-get-certificate-authorities.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/ct/authorities/methods/list/index.md
