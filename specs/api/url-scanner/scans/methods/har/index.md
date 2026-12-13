---
title: "Get URL scan's HAR"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get URL scan's HAR

Path: API Reference › URL Scanner › Scans

`GET /accounts/{account_id}/urlscanner/v2/har/{scan_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/urlscanner/v2/har/{scan_id}`

Get a URL scan's HAR file. See HAR spec at http://www.softwareishard.com/blog/har-12-spec/.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`, `URL Scanner Write`, `URL Scanner Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `scan_id` (`urlscanner-get-scan-har-v2.path.scan_id`; string, required) — Scan UUID.
  - format: `uuid`
- `account_id` (`urlscanner-get-scan-har-v2.path.account_id`; string, required) — Account ID.

## Code samples

### cf CLI

```cf
cf url-scanner scans har <scan-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/urlscanner/v2/har/$SCAN_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.urlScanner.scans.har('182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e', {
  account_id: 'account_id',
});

console.log(response.log);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.url_scanner.scans.har(
    scan_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
)
print(response.log)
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
  response, err := client.URLScanner.Scans.HAR(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    url_scanner.ScanHARParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Log)
}

```

## Responses

### 200

Returns the scan's har.

#### Example

```json
{
  "log": {
    "creator": {
      "comment": "https://github.com/sitespeedio/chrome-har",
      "name": "chrome-har",
      "version": "0.13.1"
    },
    "entries": [
      {
        "_initialPriority": "VeryHigh",
        "_initiator_type": "other",
        "_priority": "VeryHigh",
        "_requestId": "DDC779F0CB3746BAF283EC1A51B0F2F8",
        "_requestTime": 114135.331081,
        "_resourceType": "document",
        "cache": {},
        "connection": "33",
        "pageref": "page_1",
        "request": {
          "bodySize": 0,
          "headers": [
            {
              "name": "Upgrade-Insecure-Requests",
              "value": "1"
            }
          ],
          "headersSize": 197,
          "httpVersion": "http/1.1",
          "method": "GET",
          "url": "http://example.com/"
        },
        "response": {
          "_transferSize": 1071,
          "bodySize": 648,
          "content": {
            "compression": 608,
            "mimeType": "text/html",
            "size": 1256
          },
          "headers": [
            {
              "name": "Content-Encoding",
              "value": "gzip"
            }
          ],
          "headersSize": 423,
          "httpVersion": "http/1.1",
          "redirectURL": "string",
          "status": 200,
          "statusText": "OK"
        },
        "serverIPAddress": "2606:2800:220:1:248:1893:25c8:1946",
        "startedDateTime": "2023-05-03T17:05:13.196Z",
        "time": 268.64
      }
    ],
    "pages": [
      {
        "id": "page_1",
        "pageTimings": {
          "onContentLoad": 305.408,
          "onLoad": 305.169
        },
        "startedDateTime": "2023-05-03T17:05:13.195Z",
        "title": "http://example.com/"
      }
    ],
    "version": "1.2"
  }
}
```

- `log` (`urlscanner-get-scan-har-v2.response.200.log`; object, required)
  - `creator` (`urlscanner-get-scan-har-v2.response.200.log.creator`; object, required)
    - `comment` (`urlscanner-get-scan-har-v2.response.200.log.creator.comment`; string, required)
      - example: `"https://github.com/sitespeedio/chrome-har"`
    - `name` (`urlscanner-get-scan-har-v2.response.200.log.creator.name`; string, required)
      - example: `"chrome-har"`
    - `version` (`urlscanner-get-scan-har-v2.response.200.log.creator.version`; string, required)
      - example: `"0.13.1"`
  - `entries` (`urlscanner-get-scan-har-v2.response.200.log.entries`; array of object, required)
    - `_initialPriority` (`urlscanner-get-scan-har-v2.response.200.log.entries._initialPriority`; string, required)
      - example: `"VeryHigh"`
    - `_initiator_type` (`urlscanner-get-scan-har-v2.response.200.log.entries._initiator_type`; string, required)
      - example: `"other"`
    - `_priority` (`urlscanner-get-scan-har-v2.response.200.log.entries._priority`; string, required)
      - example: `"VeryHigh"`
    - `_requestId` (`urlscanner-get-scan-har-v2.response.200.log.entries._requestId`; string, required)
      - example: `"DDC779F0CB3746BAF283EC1A51B0F2F8"`
    - `_requestTime` (`urlscanner-get-scan-har-v2.response.200.log.entries._requestTime`; number, required)
      - example: `114135.331081`
    - `_resourceType` (`urlscanner-get-scan-har-v2.response.200.log.entries._resourceType`; string, required)
      - example: `"document"`
    - `cache` (`urlscanner-get-scan-har-v2.response.200.log.entries.cache`; object, required)
    - `connection` (`urlscanner-get-scan-har-v2.response.200.log.entries.connection`; string, required)
      - example: `"33"`
    - `pageref` (`urlscanner-get-scan-har-v2.response.200.log.entries.pageref`; string, required)
      - example: `"page_1"`
    - `request` (`urlscanner-get-scan-har-v2.response.200.log.entries.request`; object, required)
      - `bodySize` (`urlscanner-get-scan-har-v2.response.200.log.entries.request.bodySize`; number, required)
      - `headers` (`urlscanner-get-scan-har-v2.response.200.log.entries.request.headers`; array of object, required)
        - `name` (`urlscanner-get-scan-har-v2.response.200.log.entries.request.headers.name`; string, required)
          - example: `"Upgrade-Insecure-Requests"`
        - `value` (`urlscanner-get-scan-har-v2.response.200.log.entries.request.headers.value`; string, required)
          - example: `"1"`
      - `headersSize` (`urlscanner-get-scan-har-v2.response.200.log.entries.request.headersSize`; number, required)
        - example: `197`
      - `httpVersion` (`urlscanner-get-scan-har-v2.response.200.log.entries.request.httpVersion`; string, required)
        - example: `"http/1.1"`
      - `method` (`urlscanner-get-scan-har-v2.response.200.log.entries.request.method`; string, required)
        - example: `"GET"`
      - `url` (`urlscanner-get-scan-har-v2.response.200.log.entries.request.url`; string, required)
        - example: `"http://example.com/"`
    - `response` (`urlscanner-get-scan-har-v2.response.200.log.entries.response`; object, required)
      - `_transferSize` (`urlscanner-get-scan-har-v2.response.200.log.entries.response._transferSize`; number, required)
        - example: `1071`
      - `bodySize` (`urlscanner-get-scan-har-v2.response.200.log.entries.response.bodySize`; number, required)
        - example: `648`
      - `content` (`urlscanner-get-scan-har-v2.response.200.log.entries.response.content`; object, required)
        - `mimeType` (`urlscanner-get-scan-har-v2.response.200.log.entries.response.content.mimeType`; string, required)
          - example: `"text/html"`
        - `size` (`urlscanner-get-scan-har-v2.response.200.log.entries.response.content.size`; number, required)
          - example: `1256`
        - `compression` (`urlscanner-get-scan-har-v2.response.200.log.entries.response.content.compression`; integer, optional)
          - example: `608`
      - `headers` (`urlscanner-get-scan-har-v2.response.200.log.entries.response.headers`; array of object, required)
        - `name` (`urlscanner-get-scan-har-v2.response.200.log.entries.response.headers.name`; string, required)
          - example: `"Content-Encoding"`
        - `value` (`urlscanner-get-scan-har-v2.response.200.log.entries.response.headers.value`; string, required)
          - example: `"gzip"`
      - `headersSize` (`urlscanner-get-scan-har-v2.response.200.log.entries.response.headersSize`; number, required)
        - example: `423`
      - `httpVersion` (`urlscanner-get-scan-har-v2.response.200.log.entries.response.httpVersion`; string, required)
        - example: `"http/1.1"`
      - `redirectURL` (`urlscanner-get-scan-har-v2.response.200.log.entries.response.redirectURL`; string, required)
      - `status` (`urlscanner-get-scan-har-v2.response.200.log.entries.response.status`; number, required)
        - example: `200`
      - `statusText` (`urlscanner-get-scan-har-v2.response.200.log.entries.response.statusText`; string, required)
        - example: `"OK"`
    - `serverIPAddress` (`urlscanner-get-scan-har-v2.response.200.log.entries.serverIPAddress`; string, required)
      - example: `"2606:2800:220:1:248:1893:25c8:1946"`
    - `startedDateTime` (`urlscanner-get-scan-har-v2.response.200.log.entries.startedDateTime`; string, required)
      - example: `"2023-05-03T17:05:13.196Z"`
    - `time` (`urlscanner-get-scan-har-v2.response.200.log.entries.time`; number, required)
      - example: `268.64`
  - `pages` (`urlscanner-get-scan-har-v2.response.200.log.pages`; array of object, required)
    - `id` (`urlscanner-get-scan-har-v2.response.200.log.pages.id`; string, required)
      - example: `"page_1"`
    - `pageTimings` (`urlscanner-get-scan-har-v2.response.200.log.pages.pageTimings`; object, required)
      - `onContentLoad` (`urlscanner-get-scan-har-v2.response.200.log.pages.pageTimings.onContentLoad`; number, required)
        - example: `305.408`
      - `onLoad` (`urlscanner-get-scan-har-v2.response.200.log.pages.pageTimings.onLoad`; number, required)
        - example: `305.169`
    - `startedDateTime` (`urlscanner-get-scan-har-v2.response.200.log.pages.startedDateTime`; string, required)
      - example: `"2023-05-03T17:05:13.195Z"`
    - `title` (`urlscanner-get-scan-har-v2.response.200.log.pages.title`; string, required)
      - example: `"http://example.com/"`
  - `version` (`urlscanner-get-scan-har-v2.response.200.log.version`; string, required)
    - example: `"1.2"`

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

- `errors` (`urlscanner-get-scan-har-v2.response.400.errors`; array of object, required)
  - `detail` (`urlscanner-get-scan-har-v2.response.400.errors.detail`; string, required)
  - `status` (`urlscanner-get-scan-har-v2.response.400.errors.status`; integer, required) — Status code.
    - example: `400`
  - `title` (`urlscanner-get-scan-har-v2.response.400.errors.title`; string, required)
    - example: `"Invalid url"`
- `message` (`urlscanner-get-scan-har-v2.response.400.message`; string, required)
- `status` (`urlscanner-get-scan-har-v2.response.400.status`; integer, required) — Status code.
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

- `errors` (`urlscanner-get-scan-har-v2.response.404.errors`; array of object, required)
  - `detail` (`urlscanner-get-scan-har-v2.response.404.errors.detail`; string, required)
    - example: `"Queued"`
  - `status` (`urlscanner-get-scan-har-v2.response.404.errors.status`; integer, required) — Status code.
    - example: `404`
  - `title` (`urlscanner-get-scan-har-v2.response.404.errors.title`; string, required)
    - example: `"Scan is not finished yet."`
- `message` (`urlscanner-get-scan-har-v2.response.404.message`; string, required) — Scan not found or in progress.
  - example: `"Scan is not finished yet."`
- `status` (`urlscanner-get-scan-har-v2.response.404.status`; integer, required) — Status code.
  - example: `404`
- `task` (`urlscanner-get-scan-har-v2.response.404.task`; object, required)
  - `status` (`urlscanner-get-scan-har-v2.response.404.task.status`; string, required)
    - example: `"Queued"`
  - `time` (`urlscanner-get-scan-har-v2.response.404.task.time`; string, required)
  - `url` (`urlscanner-get-scan-har-v2.response.404.task.url`; string, required)
  - `uuid` (`urlscanner-get-scan-har-v2.response.404.task.uuid`; string, required)
  - `visibility` (`urlscanner-get-scan-har-v2.response.404.task.visibility`; string, required)
    - example: `"public"`


Source: https://docs.cf-api-docs.workers.dev/api/url-scanner/scans/methods/har/index.md
