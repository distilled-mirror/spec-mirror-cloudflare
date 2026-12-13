---
title: "Get URL scan's DOM"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get URL scan's DOM

Path: API Reference › URL Scanner › Scans

`GET /accounts/{account_id}/urlscanner/v2/dom/{scan_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/urlscanner/v2/dom/{scan_id}`

Returns a plain text response, with the scan's DOM content as rendered by Chrome.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`, `URL Scanner Write`, `URL Scanner Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `scan_id` (`urlscanner-get-scan-dom-v2.path.scan_id`; string, required) — Scan UUID.
  - format: `uuid`
- `account_id` (`urlscanner-get-scan-dom-v2.path.account_id`; string, required) — Account ID.

## Code samples

### cf CLI

```cf
cf url-scanner scans dom <scan-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/urlscanner/v2/dom/$SCAN_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.urlScanner.scans.dom('182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e', {
  account_id: 'account_id',
});

console.log(response);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.url_scanner.scans.dom(
    scan_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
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
  response, err := client.URLScanner.Scans.DOM(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    url_scanner.ScanDOMParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response)
}

```

## Responses

### 200

Returns a plain text response, with the scan's DOM content as rendered by Chrome.

#### Example

```text
string
```

#### Body (text/plain)

Type: `string`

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

- `errors` (`urlscanner-get-scan-dom-v2.response.400.errors`; array of object, required)
  - `detail` (`urlscanner-get-scan-dom-v2.response.400.errors.detail`; string, required)
  - `status` (`urlscanner-get-scan-dom-v2.response.400.errors.status`; integer, required) — Status code.
    - example: `400`
  - `title` (`urlscanner-get-scan-dom-v2.response.400.errors.title`; string, required)
    - example: `"Invalid url"`
- `message` (`urlscanner-get-scan-dom-v2.response.400.message`; string, required)
- `status` (`urlscanner-get-scan-dom-v2.response.400.status`; integer, required) — Status code.
  - example: `400`

### 404

Scan not found or in progress.

#### Example

```json
{
  "errors": [
    {
      "detail": "Queued",
      "status": 404,
      "title": "Scan is not finished yet."
    }
  ],
  "message": "Scan is not finished yet.",
  "status": 404,
  "task": {
    "status": "Queued",
    "time": "string",
    "url": "string",
    "uuid": "string",
    "visibility": "public"
  }
}
```

- `errors` (`urlscanner-get-scan-dom-v2.response.404.errors`; array of object, required)
  - `detail` (`urlscanner-get-scan-dom-v2.response.404.errors.detail`; string, required)
    - example: `"Queued"`
  - `status` (`urlscanner-get-scan-dom-v2.response.404.errors.status`; integer, required) — Status code.
    - example: `404`
  - `title` (`urlscanner-get-scan-dom-v2.response.404.errors.title`; string, required)
    - example: `"Scan is not finished yet."`
- `message` (`urlscanner-get-scan-dom-v2.response.404.message`; string, required) — Scan not found or in progress.
  - example: `"Scan is not finished yet."`
- `status` (`urlscanner-get-scan-dom-v2.response.404.status`; integer, required) — Status code.
  - example: `404`
- `task` (`urlscanner-get-scan-dom-v2.response.404.task`; object, required)
  - `status` (`urlscanner-get-scan-dom-v2.response.404.task.status`; string, required)
    - example: `"Queued"`
  - `time` (`urlscanner-get-scan-dom-v2.response.404.task.time`; string, required)
  - `url` (`urlscanner-get-scan-dom-v2.response.404.task.url`; string, required)
  - `uuid` (`urlscanner-get-scan-dom-v2.response.404.task.uuid`; string, required)
  - `visibility` (`urlscanner-get-scan-dom-v2.response.404.task.visibility`; string, required)
    - example: `"public"`


Source: https://docs.cf-api-docs.workers.dev/api/url-scanner/scans/methods/dom/index.md
