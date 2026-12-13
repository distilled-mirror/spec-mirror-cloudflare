---
title: "Get crawl result."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get crawl result.

Path: API Reference › Browser Run › Crawl

`GET /accounts/{account_id}/browser-rendering/crawl/{job_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/browser-rendering/crawl/{job_id}`

Returns the result of a crawl job.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `Browser Run Write`, `Browser Run Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`brapi-get_CrawlResult.path.account_id`; string, required) — Account ID.
- `job_id` (`brapi-get_CrawlResult.path.job_id`; string, required) — Crawl job ID.
  - minLength: `1`

## Query parameters

- `cacheTTL` (`brapi-get_CrawlResult.query.cacheTTL`; number, optional) — Cache TTL default is 5s. Set to 0 to disable.
  - maximum: `86400` · minimum: `0` · default: `5`
- `status` (`brapi-get_CrawlResult.query.status`; string, optional) — Filter by URL status.
  - one of `"queued"`, `"errored"`, `"completed"`, `"disallowed"`, `"skipped"`, `"cancelled"`
- `cursor` (`brapi-get_CrawlResult.query.cursor`; number, optional) — Cursor for pagination.
  - default: `0`
- `limit` (`brapi-get_CrawlResult.query.limit`; number, optional) — Limit for pagination.
  - default: `50`

## Code samples

### cf CLI

```cf
cf browser-run crawl get <job-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/browser-rendering/crawl/$JOB_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const crawl = await client.browserRendering.crawl.get('x', { account_id: 'account_id' });

console.log(crawl.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
crawl = client.browser_rendering.crawl.get(
    job_id="x",
    account_id="account_id",
)
print(crawl.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/browser_rendering"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  crawl, err := client.BrowserRendering.Crawl.Get(
    context.TODO(),
    "x",
    browser_rendering.CrawlGetParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", crawl.ID)
}

```

## Responses

### 200

Returns the result of a crawl job.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {
    "browserSecondsUsed": 0,
    "cursor": "string",
    "finished": 0,
    "id": "string",
    "records": [
      {
        "html": "string",
        "id": 0,
        "json": {
          "property1": "string",
          "property2": "string"
        },
        "markdown": "string",
        "metadata": {
          "lastModified": "string",
          "og:description": "string",
          "og:image": "string",
          "og:site_name": "string",
          "og:title": "string",
          "og:type": "string",
          "status": 0,
          "title": "string",
          "url": "string"
        },
        "outcome": "success",
        "status": "queued",
        "url": "string"
      }
    ],
    "robots": [
      {
        "origin": "string",
        "state": "available",
        "status": 0
      }
    ],
    "skipped": 0,
    "status": "string",
    "total": 0
  },
  "success": true
}
```

- `result` (`brapi-get_CrawlResult.response.200.result`; object, required)
  - `browserSecondsUsed` (`brapi-get_CrawlResult.response.200.result.browserSecondsUsed`; number, required) — Total seconds spent in browser so far.
  - `finished` (`brapi-get_CrawlResult.response.200.result.finished`; number, required) — Total number of URLs that have been crawled so far.
  - `id` (`brapi-get_CrawlResult.response.200.result.id`; string, required) — Crawl job ID.
  - `records` (`brapi-get_CrawlResult.response.200.result.records`; array of object, required) — List of crawl job records.
    - `id` (`brapi-get_CrawlResult.response.200.result.records.id`; integer, required) — Record ID within the crawl job.
    - `status` (`brapi-get_CrawlResult.response.200.result.records.status`; string, required) — Current status of the crawled URL.
      - one of `"queued"`, `"errored"`, `"completed"`, `"disallowed"`, `"skipped"`, `"cancelled"`
    - `url` (`brapi-get_CrawlResult.response.200.result.records.url`; string, required) — Crawled URL.
    - `html` (`brapi-get_CrawlResult.response.200.result.records.html`; string, optional, nullable) — HTML content of the crawled URL. Null if unreadable or too large to inline.
    - `json` (`brapi-get_CrawlResult.response.200.result.records.json`; any of, optional) — JSON of the content of the crawled URL, or the raw text if it is not an object or array. Null if unreadable or too large to inline.
      - any of the following:
        - `map<unknown>`
        - `array<unknown>`
          - any of the following:
            - `string`
            - `number`
            - `boolean`
            - `array<unknown>`
              - any of the following:
                - `string`
                - `number`
                - `boolean`
                - `array<unknown>`
                - `map<unknown>`
            - `map<unknown>`
        - `string`
    - `markdown` (`brapi-get_CrawlResult.response.200.result.records.markdown`; string, optional, nullable) — Markdown of the content of the crawled URL. Null if unreadable or too large to inline.
    - `metadata` (`brapi-get_CrawlResult.response.200.result.records.metadata`; object, optional) — Absent for urls that never reached a fetch.
      - `status` (`brapi-get_CrawlResult.response.200.result.records.metadata.status`; number, required) — HTTP status code of the crawled page.
      - `url` (`brapi-get_CrawlResult.response.200.result.records.metadata.url`; string, required) — Final URL of the crawled page.
      - `lastModified` (`brapi-get_CrawlResult.response.200.result.records.metadata.lastModified`; string, optional) — Value of the Last-Modified response header, when provided by the origin.
      - `og:description` (`brapi-get_CrawlResult.response.200.result.records.metadata.og:description`; string, optional) — Open Graph description of the crawled page.
      - `og:image` (`brapi-get_CrawlResult.response.200.result.records.metadata.og:image`; string, optional) — Open Graph image of the crawled page.
      - `og:site_name` (`brapi-get_CrawlResult.response.200.result.records.metadata.og:site_name`; string, optional) — Open Graph site name of the crawled page.
      - `og:title` (`brapi-get_CrawlResult.response.200.result.records.metadata.og:title`; string, optional) — Open Graph title of the crawled page.
      - `og:type` (`brapi-get_CrawlResult.response.200.result.records.metadata.og:type`; string, optional) — Open Graph type of the crawled page.
      - `title` (`brapi-get_CrawlResult.response.200.result.records.metadata.title`; string, optional) — Title of the crawled page.
    - `outcome` (`brapi-get_CrawlResult.response.200.result.records.outcome`; string, optional) — Result of processing the URL. Absent for older records.
      - one of `"success"`, `"robots_disallowed"`, `"crawl_purpose_disallowed"`, `"content_use_disallowed"`, `"connection_error"`, `"timeout"`, `"browser_unavailable"`, `"format_generation_error"`, `"unsupported_content_type"`, `"unclassified_error"`, `"page_error"`, `"too_large"`
  - `robots` (`brapi-get_CrawlResult.response.200.result.robots`; array of object, required) — Robots.txt state for the first 50 origins encountered by the crawl.
    - `origin` (`brapi-get_CrawlResult.response.200.result.robots.origin`; string, required) — Origin whose robots.txt was checked.
    - `state` (`brapi-get_CrawlResult.response.200.result.robots.state`; string, required) — Whether usable robots.txt rules were available.
      - one of `"available"`, `"absent"`, `"fetch_failed"`
    - `status` (`brapi-get_CrawlResult.response.200.result.robots.status`; number, optional) — HTTP status that established the current robots.txt state. Absent when no HTTP response was received.
  - `skipped` (`brapi-get_CrawlResult.response.200.result.skipped`; number, required) — Total number of URLs that were skipped due to include/exclude/subdomain filters. Skipped URLs are included in records but are not counted toward total/finished.
  - `status` (`brapi-get_CrawlResult.response.200.result.status`; string, required) — Current crawl job status.
  - `total` (`brapi-get_CrawlResult.response.200.result.total`; number, required) — Total current number of URLs in the crawl job.
  - `cursor` (`brapi-get_CrawlResult.response.200.result.cursor`; string, optional) — Cursor for pagination.
- `success` (`brapi-get_CrawlResult.response.200.success`; boolean, required) — Response status.
- `errors` (`brapi-get_CrawlResult.response.200.errors`; array of object, optional)
  - `code` (`brapi-get_CrawlResult.response.200.errors.code`; number, required) — Error code.
  - `message` (`brapi-get_CrawlResult.response.200.errors.message`; string, required) — Error message.

### 400

The request contains errors or didn't properly encode content.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": true
}
```

- `success` (`brapi-get_CrawlResult.response.400.success`; boolean, required) — Response status.
- `errors` (`brapi-get_CrawlResult.response.400.errors`; array of object, optional)
  - `code` (`brapi-get_CrawlResult.response.400.errors.code`; number, required) — Error code.
  - `message` (`brapi-get_CrawlResult.response.400.errors.message`; string, required) — Error message.

### 404

Crawl job not found.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": true
}
```

- `success` (`brapi-get_CrawlResult.response.404.success`; boolean, required) — Response status.
- `errors` (`brapi-get_CrawlResult.response.404.errors`; array of object, optional)
  - `code` (`brapi-get_CrawlResult.response.404.errors.code`; number, required) — Error code.
  - `message` (`brapi-get_CrawlResult.response.404.errors.message`; string, required) — Error message.

### 500

Internal server error.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": true
}
```

- `success` (`brapi-get_CrawlResult.response.500.success`; boolean, required) — Response status.
- `errors` (`brapi-get_CrawlResult.response.500.errors`; array of object, optional)
  - `code` (`brapi-get_CrawlResult.response.500.errors.code`; number, required) — Error code.
  - `message` (`brapi-get_CrawlResult.response.500.errors.message`; string, required) — Error message.


Source: https://docs.cf-api-docs.workers.dev/api/browser-run/crawl/methods/get/index.md
