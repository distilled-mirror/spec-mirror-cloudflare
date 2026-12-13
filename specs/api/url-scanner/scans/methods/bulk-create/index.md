---
title: "Bulk create URL Scans"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Bulk create URL Scans

Path: API Reference › URL Scanner › Scans

`POST /accounts/{account_id}/urlscanner/v2/bulk`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/urlscanner/v2/bulk`

Submit URLs to scan. Check limits at https://developers.cloudflare.com/security-center/investigate/scan-limits/ and take into account scans submitted in bulk have lower priority and may take longer to finish.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`, `URL Scanner Write`, `URL Scanner Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`urlscanner-create-scan-bulk-v2.path.account_id`; string, required) — Account ID.

## Request body

- `url` (`urlscanner-create-scan-bulk-v2.url`; string, required)
  - example: `"https://www.example.com"`
- `agentReadiness` (`urlscanner-create-scan-bulk-v2.agentReadiness`; boolean, optional) — Enable agent readiness checks.
- `customHeaders` (`urlscanner-create-scan-bulk-v2.customHeaders`; map of string, optional) — Set custom headers.
- `customagent` (`urlscanner-create-scan-bulk-v2.customagent`; string, optional)
  - maxLength: `4096`
- `referer` (`urlscanner-create-scan-bulk-v2.referer`; string, optional)
  - maxLength: `4096`
- `screenshotsResolutions` (`urlscanner-create-scan-bulk-v2.screenshotsResolutions`; array of string, optional) — Take multiple screenshots targeting different device types.
  - one of `"desktop"`, `"mobile"`, `"tablet"` · default: `["desktop"]`
- `visibility` (`urlscanner-create-scan-bulk-v2.visibility`; string, optional) — The option `Public` means it will be included in listings like recent scans and search results. `Unlisted` means it will not be included in the aforementioned listings, users will need to have the scan's ID to access it. A a scan will be automatically marked as unlisted if it fails, if it contains potential PII or other sensitive material.
  - one of `"Public"`, `"Unlisted"` · default: `"Public"`

## Example request

```json
[
  {
    "agentReadiness": true,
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
]
```

## Code samples

### cf CLI

```cf
cf url-scanner scans bulk-create
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/urlscanner/v2/bulk \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '[{"url":"https://www.example.com"}]'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.urlScanner.scans.bulkCreate({ account_id: 'account_id' });

console.log(response);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.url_scanner.scans.bulk_create(
    account_id="account_id",
)
print(response)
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
  response, err := client.URLScanner.Scans.BulkNew(context.TODO(), url_scanner.ScanBulkNewParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response)
}

```

## Responses

### 200

Scan bulk request accepted successfully.

#### Example

```json
[
  {
    "api": "string",
    "options": {
      "useragent": "string"
    },
    "result": "string",
    "url": "string",
    "uuid": "095be615-a8ad-4c33-8e9c-c7612fbf6c9f",
    "visibility": "public"
  }
]
```

- `api` (`urlscanner-create-scan-bulk-v2.response.200.api`; string, required) — URL to api report.
- `result` (`urlscanner-create-scan-bulk-v2.response.200.result`; string, required) — URL to report.
- `url` (`urlscanner-create-scan-bulk-v2.response.200.url`; string, required) — Submitted URL
- `uuid` (`urlscanner-create-scan-bulk-v2.response.200.uuid`; string, required) — Scan ID.
  - format: `uuid`
- `visibility` (`urlscanner-create-scan-bulk-v2.response.200.visibility`; string, required) — Submitted visibility status.
  - one of `"public"`, `"unlisted"` · example: `"public"`
- `options` (`urlscanner-create-scan-bulk-v2.response.200.options`; object, optional)
  - `useragent` (`urlscanner-create-scan-bulk-v2.response.200.options.useragent`; string, optional)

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

- `errors` (`urlscanner-create-scan-bulk-v2.response.400.errors`; array of object, required)
  - `detail` (`urlscanner-create-scan-bulk-v2.response.400.errors.detail`; string, required)
  - `status` (`urlscanner-create-scan-bulk-v2.response.400.errors.status`; integer, required) — Status code.
    - example: `400`
  - `title` (`urlscanner-create-scan-bulk-v2.response.400.errors.title`; string, required)
    - example: `"Invalid url"`
- `message` (`urlscanner-create-scan-bulk-v2.response.400.message`; string, required)
- `status` (`urlscanner-create-scan-bulk-v2.response.400.status`; integer, required) — Status code.
  - example: `400`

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

- `errors` (`urlscanner-create-scan-bulk-v2.response.429.errors`; array of object, required)
  - `detail` (`urlscanner-create-scan-bulk-v2.response.429.errors.detail`; string, required)
    - example: `"DNS Error - Could not resolve domain."`
  - `status` (`urlscanner-create-scan-bulk-v2.response.429.errors.status`; number, required)
    - example: `400`
  - `title` (`urlscanner-create-scan-bulk-v2.response.429.errors.title`; string, required)
    - example: `"DNS Error - Could not resolve domain."`
- `message` (`urlscanner-create-scan-bulk-v2.response.429.message`; string, required)
- `status` (`urlscanner-create-scan-bulk-v2.response.429.status`; number, required)
  - example: `429`
- `description` (`urlscanner-create-scan-bulk-v2.response.429.description`; string, optional)


Source: https://docs.cf-api-docs.workers.dev/api/url-scanner/scans/methods/bulk-create/index.md
