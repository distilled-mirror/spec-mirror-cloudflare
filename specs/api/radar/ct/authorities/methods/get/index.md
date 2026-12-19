---
title: "Get certificate authority details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get certificate authority details

Path: API Reference › Radar › CT › Authorities

`GET /radar/ct/authorities/{ca_slug}`

URL: `https://api.cloudflare.com/client/v4/radar/ct/authorities/{ca_slug}`

Retrieves the requested CA information.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `ca_slug` (`radar-get-certificate-authority-details.path.ca_slug`; string, required) — Certificate authority SHA256 fingerprint.
  - pattern: `^[A-Fa-f0-9]{64}$` · example: `"24EDD4E503A8D3FDB5FFB4AF66C887359901CBE687A5A0760D10A08EED99A7C3"`

## Query parameters

- `format` (`radar-get-certificate-authority-details.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar ct authorities get <ca-slug>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/ct/authorities/$CA_SLUG \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const authority = await client.radar.ct.authorities.get(
  '24EDD4E503A8D3FDB5FFB4AF66C887359901CBE687A5A0760D10A08EED99A7C3',
);

console.log(authority.certificateAuthority);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
authority = client.radar.ct.authorities.get(
    ca_slug="24EDD4E503A8D3FDB5FFB4AF66C887359901CBE687A5A0760D10A08EED99A7C3",
)
print(authority.certificate_authority)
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
  authority, err := client.Radar.CT.Authorities.Get(
    context.TODO(),
    "24EDD4E503A8D3FDB5FFB4AF66C887359901CBE687A5A0760D10A08EED99A7C3",
    radar.CTAuthorityGetParams{

    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", authority.CertificateAuthority)
}

```

## Responses

### 200

Successful response.

#### Example

```json
{
  "result": {
    "certificateAuthority": {
      "appleStatus": "INCLUDED",
      "authorityKeyIdentifier": "1TkcnFtvBKqilUzvIN0pdKTFRXE",
      "certificateRecordType": "ROOT_CERTIFICATE",
      "chromeStatus": "INCLUDED",
      "country": "PT",
      "countryName": "Portugal",
      "microsoftStatus": "INCLUDED",
      "mozillaStatus": "INCLUDED",
      "name": "MULTICERT Advanced Certification Authority 005",
      "owner": "MULTICERT",
      "parentName": "MULTICERT Root Certification Authority 01",
      "parentSha256Fingerprint": "604D32D036895AED3BFEFAEB727C009EC0F2B3CDFA42A1C71730E6A72C3BE9D4",
      "related": [
        {
          "certificateRecordType": "ROOT_CERTIFICATE",
          "name": "MULTICERT Advanced Certification Authority 005",
          "revocationStatus": "NOT_REVOKED",
          "sha256Fingerprint": "24EDD4E503A8D3FDB5FFB4AF66C887359901CBE687A5A0760D10A08EED99A7C3"
        }
      ],
      "revocationStatus": "NOT_REVOKED",
      "sha256Fingerprint": "24EDD4E503A8D3FDB5FFB4AF66C887359901CBE687A5A0760D10A08EED99A7C3",
      "subjectKeyIdentifier": "VbqXmCURhMmiMtD7nFY6iCr4z",
      "validFrom": "2019-12-09",
      "validTo": "2032-06-08"
    }
  },
  "success": true
}
```

- `result` (`radar-get-certificate-authority-details.response.200.result`; object, required)
  - `certificateAuthority` (`radar-get-certificate-authority-details.response.200.result.certificateAuthority`; object, required)
    - `appleStatus` (`radar-get-certificate-authority-details.response.200.result.certificateAuthority.appleStatus`; string, required) — The inclusion status of a Certificate Authority (CA) in the trust store.
      - one of `"INCLUDED"`, `"NOT_YET_INCLUDED"`, `"NOT_INCLUDED"`, `"NOT_BEFORE"`, `"REMOVED"`, `"DISABLED"`, `"BLOCKED"`
    - `authorityKeyIdentifier` (`radar-get-certificate-authority-details.response.200.result.certificateAuthority.authorityKeyIdentifier`; string, required) — The authorityKeyIdentifier value extracted from the certificate PEM.
      - example: `"1TkcnFtvBKqilUzvIN0pdKTFRXE"`
    - `certificateRecordType` (`radar-get-certificate-authority-details.response.200.result.certificateAuthority.certificateRecordType`; string, required) — Specifies the type of certificate in the trust chain.
      - one of `"ROOT_CERTIFICATE"`, `"INTERMEDIATE_CERTIFICATE"`
    - `chromeStatus` (`radar-get-certificate-authority-details.response.200.result.certificateAuthority.chromeStatus`; string, required) — The inclusion status of a Certificate Authority (CA) in the trust store.
      - one of `"INCLUDED"`, `"NOT_YET_INCLUDED"`, `"NOT_INCLUDED"`, `"NOT_BEFORE"`, `"REMOVED"`, `"DISABLED"`, `"BLOCKED"`
    - `country` (`radar-get-certificate-authority-details.response.200.result.certificateAuthority.country`; string, required) — The two-letter ISO country code where the CA organization is based.
      - example: `"PT"`
    - `countryName` (`radar-get-certificate-authority-details.response.200.result.certificateAuthority.countryName`; string, required) — The full country name corresponding to the country code.
      - example: `"Portugal"`
    - `microsoftStatus` (`radar-get-certificate-authority-details.response.200.result.certificateAuthority.microsoftStatus`; string, required) — The inclusion status of a Certificate Authority (CA) in the trust store.
      - one of `"INCLUDED"`, `"NOT_YET_INCLUDED"`, `"NOT_INCLUDED"`, `"NOT_BEFORE"`, `"REMOVED"`, `"DISABLED"`, `"BLOCKED"`
    - `mozillaStatus` (`radar-get-certificate-authority-details.response.200.result.certificateAuthority.mozillaStatus`; string, required) — The inclusion status of a Certificate Authority (CA) in the trust store.
      - one of `"INCLUDED"`, `"NOT_YET_INCLUDED"`, `"NOT_INCLUDED"`, `"NOT_BEFORE"`, `"REMOVED"`, `"DISABLED"`, `"BLOCKED"`
    - `name` (`radar-get-certificate-authority-details.response.200.result.certificateAuthority.name`; string, required) — The full name of the certificate authority (CA).
      - example: `"MULTICERT Advanced Certification Authority 005"`
    - `owner` (`radar-get-certificate-authority-details.response.200.result.certificateAuthority.owner`; string, required) — The organization that owns and operates the CA.
      - example: `"MULTICERT"`
    - `parentName` (`radar-get-certificate-authority-details.response.200.result.certificateAuthority.parentName`; string, required) — The name of the parent/root certificate authority that issued this intermediate certificate.
      - example: `"MULTICERT Root Certification Authority 01"`
    - `parentSha256Fingerprint` (`radar-get-certificate-authority-details.response.200.result.certificateAuthority.parentSha256Fingerprint`; string, required) — The SHA-256 fingerprint of the parent certificate.
      - example: `"604D32D036895AED3BFEFAEB727C009EC0F2B3CDFA42A1C71730E6A72C3BE9D4"`
    - `related` (`radar-get-certificate-authority-details.response.200.result.certificateAuthority.related`; array of object, required) — CAs from the same owner.
      - `certificateRecordType` (`radar-get-certificate-authority-details.response.200.result.certificateAuthority.related.certificateRecordType`; string, required) — Specifies the type of certificate in the trust chain.
        - one of `"ROOT_CERTIFICATE"`, `"INTERMEDIATE_CERTIFICATE"`
      - `name` (`radar-get-certificate-authority-details.response.200.result.certificateAuthority.related.name`; string, required) — The full name of the certificate authority (CA).
        - example: `"MULTICERT Advanced Certification Authority 005"`
      - `revocationStatus` (`radar-get-certificate-authority-details.response.200.result.certificateAuthority.related.revocationStatus`; string, required) — The current revocation status of a Certificate Authority (CA) certificate.
        - one of `"NOT_REVOKED"`, `"REVOKED"`, `"PARENT_CERT_REVOKED"`
      - `sha256Fingerprint` (`radar-get-certificate-authority-details.response.200.result.certificateAuthority.related.sha256Fingerprint`; string, required) — The SHA-256 fingerprint of the intermediate certificate.
        - example: `"24EDD4E503A8D3FDB5FFB4AF66C887359901CBE687A5A0760D10A08EED99A7C3"`
    - `revocationStatus` (`radar-get-certificate-authority-details.response.200.result.certificateAuthority.revocationStatus`; string, required) — The current revocation status of a Certificate Authority (CA) certificate.
      - one of `"NOT_REVOKED"`, `"REVOKED"`, `"PARENT_CERT_REVOKED"`
    - `sha256Fingerprint` (`radar-get-certificate-authority-details.response.200.result.certificateAuthority.sha256Fingerprint`; string, required) — The SHA-256 fingerprint of the intermediate certificate.
      - example: `"24EDD4E503A8D3FDB5FFB4AF66C887359901CBE687A5A0760D10A08EED99A7C3"`
    - `subjectKeyIdentifier` (`radar-get-certificate-authority-details.response.200.result.certificateAuthority.subjectKeyIdentifier`; string, required) — The subjectKeyIdentifier value extracted from the certificate PEM.
      - example: `"VbqXmCURhMmiMtD7nFY6iCr4z"`
    - `validFrom` (`radar-get-certificate-authority-details.response.200.result.certificateAuthority.validFrom`; string, required) — The start date of the certificate’s validity period (ISO format).
      - format: `date` · example: `"2019-12-09"`
    - `validTo` (`radar-get-certificate-authority-details.response.200.result.certificateAuthority.validTo`; string, required) — The end date of the certificate’s validity period (ISO format).
      - format: `date` · example: `"2032-06-08"`
- `success` (`radar-get-certificate-authority-details.response.200.success`; boolean, required)
  - example: `true`

### 404

Not found.

#### Example

```json
{
  "error": "Not Found."
}
```

- `error` (`radar-get-certificate-authority-details.response.404.error`; string, required)
  - example: `"Not Found."`


Source: https://docs.cf-api-docs.workers.dev/api/radar/ct/authorities/methods/get/index.md
