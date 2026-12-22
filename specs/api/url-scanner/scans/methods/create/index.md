---
title: "Create URL Scan"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create URL Scan

Path: API Reference › URL Scanner › Scans

`POST /accounts/{account_id}/urlscanner/v2/scan`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/urlscanner/v2/scan`

Submit a URL to scan. Check limits at https://developers.cloudflare.com/security-center/investigate/scan-limits/.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`, `URL Scanner Write`, `URL Scanner Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`urlscanner-create-scan-v2.path.account_id`; string, required) — Account ID.

## Request body

- `url` (`urlscanner-create-scan-v2.url`; string, required)
  - example: `"https://www.example.com"`
- `agentReadiness` (`urlscanner-create-scan-v2.agentReadiness`; boolean, optional) — Enable agent readiness checks.
- `country` (`urlscanner-create-scan-v2.country`; string, optional) — Country to geo egress from
  - one of `"AE"`, `"AL"`, `"AM"`, `"AO"`, `"AR"`, `"AT"`, `"AU"`, `"AZ"`, `"BB"`, `"BD"`, `"BE"`, `"BF"`, `"BG"`, `"BH"`, `"BN"`, `"BO"`, `"BR"`, `"BT"`, `"BW"`, `"BY"`, `"CA"`, `"CH"`, `"CI"`, `"CL"`, `"CM"`, `"CO"`, `"CR"`, `"CY"`, `"CZ"`, `"DE"`, `"DJ"`, `"DK"`, `"DO"`, `"DZ"`, `"EC"`, `"EE"`, `"EG"`, `"ES"`, `"ET"`, `"FI"`, `"FJ"`, `"FR"`, `"GB"`, `"GE"`, `"GH"`, `"GR"`, `"GT"`, `"GY"`, `"HK"`, `"HN"`, `"HR"`, `"HU"`, `"ID"`, `"IE"`, `"IL"`, `"IN"`, `"IQ"`, `"IS"`, `"IT"`, `"JM"`, `"JO"`, `"JP"`, `"KE"`, `"KG"`, `"KH"`, `"KR"`, `"KW"`, `"KZ"`, `"LA"`, `"LB"`, `"LK"`, `"LT"`, `"LU"`, `"LV"`, `"MD"`, `"MG"`, `"MK"`, `"MN"`, `"MO"`, `"MT"`, `"MU"`, `"MV"`, `"MX"`, `"MY"`, `"MZ"`, `"NA"`, `"NC"`, `"NG"`, `"NL"`, `"NO"`, `"NP"`, `"NZ"`, `"OM"`, `"PA"`, `"PE"`, `"PF"`, `"PH"`, `"PK"`, `"PL"`, `"PR"`, `"PS"`, `"PT"`, `"PY"`, `"QA"`, `"RE"`, `"RO"`, `"RS"`, `"RU"`, `"RW"`, `"SA"`, `"SE"`, `"SG"`, `"SI"`, `"SK"`, `"SN"`, `"SR"`, `"TH"`, `"TN"`, `"TR"`, `"TT"`, `"TW"`, `"TZ"`, `"UA"`, `"UG"`, `"US"`, `"VN"`, `"ZA"`, `"ZM"`, `"ZW"`
- `customHeaders` (`urlscanner-create-scan-v2.customHeaders`; map of string, optional) — Set custom headers.
- `customagent` (`urlscanner-create-scan-v2.customagent`; string, optional)
  - maxLength: `4096`
- `referer` (`urlscanner-create-scan-v2.referer`; string, optional)
  - maxLength: `4096`
- `screenshotsResolutions` (`urlscanner-create-scan-v2.screenshotsResolutions`; array of string, optional) — Take multiple screenshots targeting different device types.
  - one of `"desktop"`, `"mobile"`, `"tablet"` · default: `["desktop"]`
- `visibility` (`urlscanner-create-scan-v2.visibility`; string, optional) — The option `Public` means it will be included in listings like recent scans and search results. `Unlisted` means it will not be included in the aforementioned listings, users will need to have the scan's ID to access it. A a scan will be automatically marked as unlisted if it fails, if it contains potential PII or other sensitive material.
  - one of `"Public"`, `"Unlisted"` · default: `"Public"`

## Example request

```json
{
  "agentReadiness": true,
  "country": "AE",
  "customHeaders": {
    "property1": "string",
    "property2": "string"
  },
  "customagent": "string",
  "referer": "string",
  "screenshotsResolutions": [
    "desktop"
  ],
  "url": "https://www.example.com",
  "visibility": "Public"
}
```

## Code samples

### cf CLI

```cf
cf url-scanner scans create \
    --url <url>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/urlscanner/v2/scan \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"url":"https://www.example.com"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const scan = await client.urlScanner.scans.create({
  account_id: 'account_id',
  url: 'https://www.example.com',
});

console.log(scan.uuid);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
scan = client.url_scanner.scans.create(
    account_id="account_id",
    url="https://www.example.com",
)
print(scan.uuid)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/url_scanner"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  scan, err := client.URLScanner.Scans.New(context.TODO(), url_scanner.ScanNewParams{
    AccountID: cloudflare.F("account_id"),
    URL: cloudflare.F("https://www.example.com"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", scan.UUID)
}

```

## Responses

### 200

Scan request accepted successfully.

#### Example

```json
{
  "api": "string",
  "message": "Submission successful",
  "options": {
    "useragent": "string"
  },
  "result": "string",
  "url": "string",
  "uuid": "095be615-a8ad-4c33-8e9c-c7612fbf6c9f",
  "visibility": "public"
}
```

- `api` (`urlscanner-create-scan-v2.response.200.api`; string, required) — URL to api report.
- `message` (`urlscanner-create-scan-v2.response.200.message`; string, required)
  - example: `"Submission successful"`
- `result` (`urlscanner-create-scan-v2.response.200.result`; string, required) — Public URL to report.
- `url` (`urlscanner-create-scan-v2.response.200.url`; string, required) — Canonical form of submitted URL. Use this if you want to later search by URL.
- `uuid` (`urlscanner-create-scan-v2.response.200.uuid`; string, required) — Scan ID.
  - format: `uuid`
- `visibility` (`urlscanner-create-scan-v2.response.200.visibility`; string, required) — Submitted visibility status.
  - one of `"public"`, `"unlisted"` · example: `"public"`
- `options` (`urlscanner-create-scan-v2.response.200.options`; object, optional)
  - `useragent` (`urlscanner-create-scan-v2.response.200.options.useragent`; string, optional)

### 400

Invalid input.

#### Example

```json
{
  "errors": [
    {
      "detail": "string",
      "status": 400,
      "title": "Invalid url"
    }
  ],
  "message": "string",
  "status": 400
}
```

- `errors` (`urlscanner-create-scan-v2.response.400.errors`; array of object, required)
  - `detail` (`urlscanner-create-scan-v2.response.400.errors.detail`; string, required)
  - `status` (`urlscanner-create-scan-v2.response.400.errors.status`; integer, required) — Status code.
    - example: `400`
  - `title` (`urlscanner-create-scan-v2.response.400.errors.title`; string, required)
    - example: `"Invalid url"`
- `message` (`urlscanner-create-scan-v2.response.400.message`; string, required)
- `status` (`urlscanner-create-scan-v2.response.400.status`; integer, required) — Status code.
  - example: `400`

### 409

Scan request denied: hostname was recently scanned.

#### Example

```json
{
  "description": "Scan request denied: hostname was recently scanned",
  "errors": [
    {
      "detail": "DNS Error - Could not resolve domain.",
      "status": 400,
      "title": "DNS Error - Could not resolve domain."
    }
  ],
  "message": "Scan prevented ...",
  "status": 409
}
```

- `errors` (`urlscanner-create-scan-v2.response.409.errors`; array of object, required)
  - `detail` (`urlscanner-create-scan-v2.response.409.errors.detail`; string, required)
    - example: `"DNS Error - Could not resolve domain."`
  - `status` (`urlscanner-create-scan-v2.response.409.errors.status`; number, required)
    - example: `400`
  - `title` (`urlscanner-create-scan-v2.response.409.errors.title`; string, required)
    - example: `"DNS Error - Could not resolve domain."`
- `message` (`urlscanner-create-scan-v2.response.409.message`; string, required)
  - example: `"Scan prevented ..."`
- `status` (`urlscanner-create-scan-v2.response.409.status`; number, required)
  - example: `409`
- `description` (`urlscanner-create-scan-v2.response.409.description`; string, optional)
  - example: `"Scan request denied: hostname was recently scanned"`

### 429

Scan request denied: rate limited.

#### Example

```json
{
  "description": "string",
  "errors": [
    {
      "detail": "DNS Error - Could not resolve domain.",
      "status": 400,
      "title": "DNS Error - Could not resolve domain."
    }
  ],
  "message": "string",
  "status": 429
}
```

Headers:

- `Retry-After` (`urlscanner-create-scan-v2.response.429.header.Retry-After`; integer, optional) — Seconds until the account can scan again: until the next token refills when rate limited, or until the next calendar month (UTC) when the monthly scan quota is exhausted.
  - minimum: `1` · example: `10`

Body:

- `errors` (`urlscanner-create-scan-v2.response.429.errors`; array of object, required)
  - `detail` (`urlscanner-create-scan-v2.response.429.errors.detail`; string, required)
    - example: `"DNS Error - Could not resolve domain."`
  - `status` (`urlscanner-create-scan-v2.response.429.errors.status`; number, required)
    - example: `400`
  - `title` (`urlscanner-create-scan-v2.response.429.errors.title`; string, required)
    - example: `"DNS Error - Could not resolve domain."`
- `message` (`urlscanner-create-scan-v2.response.429.message`; string, required)
- `status` (`urlscanner-create-scan-v2.response.429.status`; number, required)
  - example: `429`
- `description` (`urlscanner-create-scan-v2.response.429.description`; string, optional)


Source: https://docs.cf-api-docs.workers.dev/api/url-scanner/scans/methods/create/index.md
