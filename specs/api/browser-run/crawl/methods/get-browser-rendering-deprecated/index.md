---
title: "Get crawl result."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get crawl result.

> **Deprecated.**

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

- `account_id` (`brapi-get_CrawlResult-browser-rendering-deprecated.path.account_id`; string, required) — Account ID.
- `job_id` (`brapi-get_CrawlResult-browser-rendering-deprecated.path.job_id`; string, required) — Crawl job ID.
  - minLength: `1`

## Query parameters

- `cacheTTL` (`brapi-get_CrawlResult-browser-rendering-deprecated.query.cacheTTL`; number, optional) — Cache TTL default is 5s. Set to 0 to disable.
  - maximum: `86400` · minimum: `0` · default: `5`
- `status` (`brapi-get_CrawlResult-browser-rendering-deprecated.query.status`; string, optional) — Filter by URL status.
  - one of `"queued"`, `"errored"`, `"completed"`, `"disallowed"`, `"skipped"`, `"cancelled"`
- `cursor` (`brapi-get_CrawlResult-browser-rendering-deprecated.query.cursor`; number, optional) — Cursor for pagination.
  - default: `0`
- `limit` (`brapi-get_CrawlResult-browser-rendering-deprecated.query.limit`; number, optional) — Limit for pagination.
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
        "accessibilityTree": {
          "autocomplete": "string",
          "checked": true,
          "children": [
            {
              "autocomplete": "string",
              "checked": true,
              "children": [],
              "description": "string",
              "disabled": true,
              "expanded": true,
              "focused": true,
              "haspopup": "string",
              "invalid": "string",
              "keyshortcuts": "string",
              "level": 0,
              "modal": true,
              "multiline": true,
              "multiselectable": true,
              "name": "string",
              "orientation": "string",
              "pressed": true,
              "readonly": true,
              "required": true,
              "role": "string",
              "roledescription": "string",
              "selected": true,
              "value": "string",
              "valuemax": 0,
              "valuemin": 0,
              "valuetext": "string"
            }
          ],
          "description": "string",
          "disabled": true,
          "expanded": true,
          "focused": true,
          "haspopup": "string",
          "invalid": "string",
          "keyshortcuts": "string",
          "level": 0,
          "modal": true,
          "multiline": true,
          "multiselectable": true,
          "name": "string",
          "orientation": "string",
          "pressed": true,
          "readonly": true,
          "required": true,
          "role": "string",
          "roledescription": "string",
          "selected": true,
          "value": "string",
          "valuemax": 0,
          "valuemin": 0,
          "valuetext": "string"
        },
        "html": "string",
        "id": 0,
        "json": {
          "property1": "string",
          "property2": "string"
        },
        "links": [
          "string"
        ],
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
        "pdf": {
          "contentType": "string",
          "size": 0
        },
        "scrape": [
          {
            "results": [
              {
                "attributes": []
              }
            ],
            "selector": "string"
          }
        ],
        "screenshot": {
          "contentType": "string",
          "size": 0
        },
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

- `result` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result`; object, required)
  - `browserSecondsUsed` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.browserSecondsUsed`; number, required) — Total seconds spent in browser so far.
  - `finished` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.finished`; number, required) — Total number of URLs that have been crawled so far.
  - `id` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.id`; string, required) — Crawl job ID.
  - `records` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records`; array of object, required) — List of crawl job records.
    - `id` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.id`; integer, required) — Record ID within the crawl job.
    - `status` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.status`; string, required) — Current status of the crawled URL.
      - one of `"queued"`, `"errored"`, `"completed"`, `"disallowed"`, `"skipped"`, `"cancelled"`
    - `url` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.url`; string, required) — Crawled URL.
    - `accessibilityTree` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree`; object, optional, nullable) — Accessibility tree node
      - `role` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.role`; string, required)
      - `autocomplete` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.autocomplete`; string, optional)
      - `checked` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.checked`; one of, optional)
        - one of the following:
          - `boolean`
          - `string`: one of `"mixed"`
      - `children` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children`; array of object, optional)
        - `role` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.role`; string, required)
        - `autocomplete` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.autocomplete`; string, optional)
        - `checked` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.checked`; one of, optional)
          - one of the following:
            - `boolean`
            - `string`: one of `"mixed"`
        - `children` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.children`; array of brapi\_SerializedAXNode, optional)
        - `description` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.description`; string, optional)
        - `disabled` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.disabled`; boolean, optional)
        - `expanded` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.expanded`; boolean, optional)
        - `focused` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.focused`; boolean, optional)
        - `haspopup` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.haspopup`; string, optional)
        - `invalid` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.invalid`; string, optional)
        - `keyshortcuts` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.keyshortcuts`; string, optional)
        - `level` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.level`; number, optional)
        - `modal` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.modal`; boolean, optional)
        - `multiline` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.multiline`; boolean, optional)
        - `multiselectable` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.multiselectable`; boolean, optional)
        - `name` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.name`; string, optional)
        - `orientation` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.orientation`; string, optional)
        - `pressed` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.pressed`; one of, optional)
          - one of the following:
            - `boolean`
            - `string`: one of `"mixed"`
        - `readonly` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.readonly`; boolean, optional)
        - `required` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.required`; boolean, optional)
        - `roledescription` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.roledescription`; string, optional)
        - `selected` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.selected`; boolean, optional)
        - `value` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.value`; one of, optional)
          - one of the following: `string`, `number`
        - `valuemax` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.valuemax`; number, optional)
        - `valuemin` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.valuemin`; number, optional)
        - `valuetext` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.valuetext`; string, optional)
      - `description` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.description`; string, optional)
      - `disabled` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.disabled`; boolean, optional)
      - `expanded` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.expanded`; boolean, optional)
      - `focused` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.focused`; boolean, optional)
      - `haspopup` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.haspopup`; string, optional)
      - `invalid` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.invalid`; string, optional)
      - `keyshortcuts` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.keyshortcuts`; string, optional)
      - `level` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.level`; number, optional)
      - `modal` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.modal`; boolean, optional)
      - `multiline` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.multiline`; boolean, optional)
      - `multiselectable` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.multiselectable`; boolean, optional)
      - `name` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.name`; string, optional)
      - `orientation` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.orientation`; string, optional)
      - `pressed` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.pressed`; one of, optional)
        - one of the following:
          - `boolean`
          - `string`: one of `"mixed"`
      - `readonly` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.readonly`; boolean, optional)
      - `required` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.required`; boolean, optional)
      - `roledescription` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.roledescription`; string, optional)
      - `selected` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.selected`; boolean, optional)
      - `value` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.value`; one of, optional)
        - one of the following: `string`, `number`
      - `valuemax` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.valuemax`; number, optional)
      - `valuemin` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.valuemin`; number, optional)
      - `valuetext` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.valuetext`; string, optional)
    - `html` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.html`; string, optional, nullable) — HTML content of the crawled URL. Null if unreadable or too large to inline.
    - `json` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.json`; any of, optional) — JSON of the content of the crawled URL, or the raw text if it is not an object or array. Null if unreadable or too large to inline.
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
    - `links` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.links`; array of string, optional, nullable) — Links found on the page that the crawler can follow. Null if unreadable or too large to inline.
    - `markdown` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.markdown`; string, optional, nullable) — Markdown of the content of the crawled URL. Null if unreadable or too large to inline.
    - `metadata` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.metadata`; object, optional) — Absent for urls that never reached a fetch.
      - `status` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.metadata.status`; number, required) — HTTP status code of the crawled page.
      - `url` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.metadata.url`; string, required) — Final URL of the crawled page.
      - `lastModified` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.metadata.lastModified`; string, optional) — Value of the Last-Modified response header, when provided by the origin.
      - `og:description` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.metadata.og:description`; string, optional) — Open Graph description of the crawled page.
      - `og:image` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.metadata.og:image`; string, optional) — Open Graph image of the crawled page.
      - `og:site_name` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.metadata.og:site_name`; string, optional) — Open Graph site name of the crawled page.
      - `og:title` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.metadata.og:title`; string, optional) — Open Graph title of the crawled page.
      - `og:type` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.metadata.og:type`; string, optional) — Open Graph type of the crawled page.
      - `title` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.metadata.title`; string, optional) — Title of the crawled page.
    - `outcome` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.outcome`; string, optional) — Result of processing the URL. Absent for older records.
      - one of `"success"`, `"robots_disallowed"`, `"crawl_purpose_disallowed"`, `"content_use_disallowed"`, `"connection_error"`, `"timeout"`, `"browser_unavailable"`, `"format_generation_error"`, `"unsupported_content_type"`, `"unclassified_error"`, `"page_error"`, `"too_large"`
    - `pdf` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.pdf`; object, optional, nullable) — PDF asset metadata; fetch the binary from GET /crawl/{job_id}/records/{record_id}/pdf. Null if unreadable.
      - `contentType` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.pdf.contentType`; string, required) — MIME type of the stored asset.
      - `size` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.pdf.size`; integer, required) — Size of the stored asset in bytes.
        - minimum: `0`
    - `scrape` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.scrape`; array of object, optional, nullable) — Elements matched by the requested selectors.
      - `results` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.scrape.results`; array of object, required)
        - `attributes` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.scrape.results.attributes`; array of object, required)
          - `name` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.scrape.results.attributes.name`; string, required)
          - `value` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.scrape.results.attributes.value`; string, required)
        - `html` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.scrape.results.html`; string, required)
        - `left` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.scrape.results.left`; number, required)
        - `top` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.scrape.results.top`; number, required)
        - `height` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.scrape.results.height`; number, optional)
        - `text` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.scrape.results.text`; string, optional)
        - `width` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.scrape.results.width`; number, optional)
      - `selector` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.scrape.selector`; string, required)
    - `screenshot` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.screenshot`; object, optional, nullable) — Screenshot asset metadata; fetch the binary from GET /crawl/{job_id}/records/{record_id}/screenshot. Null if unreadable.
      - `contentType` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.screenshot.contentType`; string, required) — MIME type of the stored asset.
      - `size` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.records.screenshot.size`; integer, required) — Size of the stored asset in bytes.
        - minimum: `0`
  - `robots` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.robots`; array of object, required) — Robots.txt state for the first 50 origins encountered by the crawl.
    - `origin` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.robots.origin`; string, required) — Origin whose robots.txt was checked.
    - `state` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.robots.state`; string, required) — Whether usable robots.txt rules were available.
      - one of `"available"`, `"absent"`, `"fetch_failed"`
    - `status` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.robots.status`; number, optional) — HTTP status that established the current robots.txt state. Absent when no HTTP response was received.
  - `skipped` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.skipped`; number, required) — Total number of URLs that were skipped due to include/exclude/subdomain filters. Skipped URLs are included in records but are not counted toward total/finished.
  - `status` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.status`; string, required) — Current crawl job status.
  - `total` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.total`; number, required) — Total current number of URLs in the crawl job.
  - `cursor` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.result.cursor`; string, optional) — Cursor for pagination.
- `success` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.success`; boolean, required) — Response status.
- `errors` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.errors`; array of object, optional)
  - `code` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.errors.code`; number, required) — Error code.
  - `message` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.200.errors.message`; string, required) — Error message.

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

- `success` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.400.success`; boolean, required) — Response status.
- `errors` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.400.errors`; array of object, optional)
  - `code` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.400.errors.code`; number, required) — Error code.
  - `message` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.400.errors.message`; string, required) — Error message.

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

- `success` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.404.success`; boolean, required) — Response status.
- `errors` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.404.errors`; array of object, optional)
  - `code` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.404.errors.code`; number, required) — Error code.
  - `message` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.404.errors.message`; string, required) — Error message.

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

- `success` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.500.success`; boolean, required) — Response status.
- `errors` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.500.errors`; array of object, optional)
  - `code` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.500.errors.code`; number, required) — Error code.
  - `message` (`brapi-get_CrawlResult-browser-rendering-deprecated.response.500.errors.message`; string, required) — Error message.


Source: https://docs.cf-api-docs.workers.dev/api/browser-run/crawl/methods/get-browser-rendering-deprecated/index.md
