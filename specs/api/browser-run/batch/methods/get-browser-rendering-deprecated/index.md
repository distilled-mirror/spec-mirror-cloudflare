---
title: "Get batch job result."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get batch job result.

> **Deprecated.**

Path: API Reference › Browser Run › Batch

`GET /accounts/{account_id}/browser-rendering/batch/{job_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/browser-rendering/batch/{job_id}`

Returns the status and paginated records of a batch job.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `Browser Run Write`, `Browser Run Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`brapi-get_BatchResult-browser-rendering-deprecated.path.account_id`; string, required) — Account ID.
- `job_id` (`brapi-get_BatchResult-browser-rendering-deprecated.path.job_id`; string, required) — Batch job ID.
  - minLength: `1`

## Query parameters

- `status` (`brapi-get_BatchResult-browser-rendering-deprecated.query.status`; string, optional) — Filter records by entry status.
  - one of `"queued"`, `"errored"`, `"completed"`, `"disallowed"`, `"skipped"`, `"cancelled"`
- `cursor` (`brapi-get_BatchResult-browser-rendering-deprecated.query.cursor`; string, optional) — Opaque pagination cursor returned by the previous page.
- `limit` (`brapi-get_BatchResult-browser-rendering-deprecated.query.limit`; integer, optional) — Maximum records per page (1 to 100).
  - maximum: `100` · minimum: `1` · default: `50`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/browser-rendering/batch/$JOB_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Returns the status and paginated records of a batch job.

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
    "deadlineAt": "string",
    "expiresAt": "string",
    "finished": 0,
    "formats": [
      "html"
    ],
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
        "cacheHit": true,
        "html": "string",
        "id": "string",
        "index": 0,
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
        "taskId": "string",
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
    "status": "string",
    "total": 0,
    "uniqueTasks": 0
  },
  "success": true
}
```

- `result` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result`; object, required)
  - `browserSecondsUsed` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.browserSecondsUsed`; number, required) — Total seconds spent in browser so far.
  - `deadlineAt` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.deadlineAt`; string, required) — ISO 8601 timestamp when the job times out.
  - `finished` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.finished`; number, required) — Total finished entries so far.
  - `formats` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.formats`; array of string, required) — Requested formats.
    - one of `"html"`, `"markdown"`, `"json"`, `"links"`, `"screenshot"`, `"pdf"`, `"scrape"`, `"accessibilityTree"`
  - `id` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.id`; string, required) — Batch job ID.
  - `records` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records`; array of object, required) — Paginated batch records.
    - `index` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.index`; integer, required) — Zero-based index in the submitted urls array.
      - minimum: `0`
    - `status` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.status`; string, required) — Current status of the crawled URL.
      - one of `"queued"`, `"errored"`, `"completed"`, `"disallowed"`, `"skipped"`, `"cancelled"`
    - `taskId` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.taskId`; string, required) — Deduplicated task identifier shared by identical entries.
    - `url` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.url`; string, required) — Crawled URL.
    - `accessibilityTree` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree`; object, optional, nullable) — Accessibility tree node
      - `role` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.role`; string, required)
      - `autocomplete` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.autocomplete`; string, optional)
      - `checked` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.checked`; one of, optional)
        - one of the following:
          - `boolean`
          - `string`: one of `"mixed"`
      - `children` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children`; array of object, optional)
        - `role` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.role`; string, required)
        - `autocomplete` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.autocomplete`; string, optional)
        - `checked` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.checked`; one of, optional)
          - one of the following:
            - `boolean`
            - `string`: one of `"mixed"`
        - `children` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.children`; array of brapi\_SerializedAXNode, optional)
        - `description` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.description`; string, optional)
        - `disabled` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.disabled`; boolean, optional)
        - `expanded` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.expanded`; boolean, optional)
        - `focused` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.focused`; boolean, optional)
        - `haspopup` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.haspopup`; string, optional)
        - `invalid` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.invalid`; string, optional)
        - `keyshortcuts` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.keyshortcuts`; string, optional)
        - `level` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.level`; number, optional)
        - `modal` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.modal`; boolean, optional)
        - `multiline` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.multiline`; boolean, optional)
        - `multiselectable` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.multiselectable`; boolean, optional)
        - `name` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.name`; string, optional)
        - `orientation` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.orientation`; string, optional)
        - `pressed` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.pressed`; one of, optional)
          - one of the following:
            - `boolean`
            - `string`: one of `"mixed"`
        - `readonly` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.readonly`; boolean, optional)
        - `required` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.required`; boolean, optional)
        - `roledescription` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.roledescription`; string, optional)
        - `selected` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.selected`; boolean, optional)
        - `value` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.value`; one of, optional)
          - one of the following: `string`, `number`
        - `valuemax` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.valuemax`; number, optional)
        - `valuemin` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.valuemin`; number, optional)
        - `valuetext` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.children.valuetext`; string, optional)
      - `description` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.description`; string, optional)
      - `disabled` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.disabled`; boolean, optional)
      - `expanded` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.expanded`; boolean, optional)
      - `focused` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.focused`; boolean, optional)
      - `haspopup` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.haspopup`; string, optional)
      - `invalid` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.invalid`; string, optional)
      - `keyshortcuts` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.keyshortcuts`; string, optional)
      - `level` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.level`; number, optional)
      - `modal` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.modal`; boolean, optional)
      - `multiline` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.multiline`; boolean, optional)
      - `multiselectable` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.multiselectable`; boolean, optional)
      - `name` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.name`; string, optional)
      - `orientation` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.orientation`; string, optional)
      - `pressed` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.pressed`; one of, optional)
        - one of the following:
          - `boolean`
          - `string`: one of `"mixed"`
      - `readonly` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.readonly`; boolean, optional)
      - `required` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.required`; boolean, optional)
      - `roledescription` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.roledescription`; string, optional)
      - `selected` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.selected`; boolean, optional)
      - `value` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.value`; one of, optional)
        - one of the following: `string`, `number`
      - `valuemax` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.valuemax`; number, optional)
      - `valuemin` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.valuemin`; number, optional)
      - `valuetext` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.accessibilityTree.valuetext`; string, optional)
    - `cacheHit` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.cacheHit`; boolean, optional) — Whether the result was served from cache.
    - `html` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.html`; string, optional, nullable) — HTML content of the crawled URL. Null if unreadable or too large to inline.
    - `id` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.id`; string, optional) — Caller-defined identifier for this entry, if provided.
    - `json` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.json`; any of, optional) — JSON of the content of the crawled URL, or the raw text if it is not an object or array. Null if unreadable or too large to inline.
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
    - `links` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.links`; array of string, optional, nullable) — Links found on the page that the crawler can follow. Null if unreadable or too large to inline.
    - `markdown` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.markdown`; string, optional, nullable) — Markdown of the content of the crawled URL. Null if unreadable or too large to inline.
    - `metadata` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.metadata`; object, optional) — Absent for urls that never reached a fetch.
      - `status` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.metadata.status`; number, required) — HTTP status code of the crawled page.
      - `url` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.metadata.url`; string, required) — Final URL of the crawled page.
      - `lastModified` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.metadata.lastModified`; string, optional) — Value of the Last-Modified response header, when provided by the origin.
      - `og:description` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.metadata.og:description`; string, optional) — Open Graph description of the crawled page.
      - `og:image` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.metadata.og:image`; string, optional) — Open Graph image of the crawled page.
      - `og:site_name` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.metadata.og:site_name`; string, optional) — Open Graph site name of the crawled page.
      - `og:title` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.metadata.og:title`; string, optional) — Open Graph title of the crawled page.
      - `og:type` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.metadata.og:type`; string, optional) — Open Graph type of the crawled page.
      - `title` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.metadata.title`; string, optional) — Title of the crawled page.
    - `outcome` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.outcome`; string, optional) — Result of processing the URL, including batch-only outcomes.
      - one of `"success"`, `"robots_disallowed"`, `"crawl_purpose_disallowed"`, `"content_use_disallowed"`, `"connection_error"`, `"timeout"`, `"browser_unavailable"`, `"format_generation_error"`, `"unsupported_content_type"`, `"unclassified_error"`, `"page_error"`, `"too_large"`, `"policy_unavailable"`
    - `pdf` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.pdf`; object, optional, nullable) — PDF asset metadata; fetch the binary from GET /batch/{job_id}/records/{index}/pdf. Null if unreadable.
      - `contentType` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.pdf.contentType`; string, required) — MIME type of the stored asset.
      - `size` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.pdf.size`; integer, required) — Size of the stored asset in bytes.
        - minimum: `0`
    - `scrape` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.scrape`; array of object, optional, nullable) — Elements matched by the requested selectors.
      - `results` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.scrape.results`; array of object, required)
        - `attributes` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.scrape.results.attributes`; array of object, required)
          - `name` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.scrape.results.attributes.name`; string, required)
          - `value` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.scrape.results.attributes.value`; string, required)
        - `html` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.scrape.results.html`; string, required)
        - `left` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.scrape.results.left`; number, required)
        - `top` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.scrape.results.top`; number, required)
        - `height` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.scrape.results.height`; number, optional)
        - `text` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.scrape.results.text`; string, optional)
        - `width` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.scrape.results.width`; number, optional)
      - `selector` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.scrape.selector`; string, required)
    - `screenshot` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.screenshot`; object, optional, nullable) — Screenshot asset metadata; fetch the binary from GET /batch/{job_id}/records/{index}/screenshot. Null if unreadable.
      - `contentType` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.screenshot.contentType`; string, required) — MIME type of the stored asset.
      - `size` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.records.screenshot.size`; integer, required) — Size of the stored asset in bytes.
        - minimum: `0`
  - `robots` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.robots`; array of object, required)
    - `origin` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.robots.origin`; string, required)
    - `state` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.robots.state`; string, required)
      - one of `"available"`, `"absent"`, `"fetch_failed"`
    - `status` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.robots.status`; number, optional)
  - `status` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.status`; string, required) — Current batch job status.
  - `total` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.total`; number, required) — Total submitted entries in the batch job.
  - `uniqueTasks` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.uniqueTasks`; number, required) — Total deduplicated tasks in the batch job.
  - `cursor` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.cursor`; string, optional) — Cursor for the next page of records.
  - `expiresAt` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.result.expiresAt`; string, optional) — ISO 8601 timestamp when job results expire.
- `success` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.success`; boolean, required) — Response status.
- `errors` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.errors`; array of object, optional)
  - `code` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.errors.code`; number, required) — Error code.
  - `message` (`brapi-get_BatchResult-browser-rendering-deprecated.response.200.errors.message`; string, required) — Error message.

### 400

Invalid query parameters.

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

- `success` (`brapi-get_BatchResult-browser-rendering-deprecated.response.400.success`; boolean, required) — Response status.
- `errors` (`brapi-get_BatchResult-browser-rendering-deprecated.response.400.errors`; array of object, optional)
  - `code` (`brapi-get_BatchResult-browser-rendering-deprecated.response.400.errors.code`; number, required) — Error code.
  - `message` (`brapi-get_BatchResult-browser-rendering-deprecated.response.400.errors.message`; string, required) — Error message.

### 404

Batch job not found.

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

- `success` (`brapi-get_BatchResult-browser-rendering-deprecated.response.404.success`; boolean, required) — Response status.
- `errors` (`brapi-get_BatchResult-browser-rendering-deprecated.response.404.errors`; array of object, optional)
  - `code` (`brapi-get_BatchResult-browser-rendering-deprecated.response.404.errors.code`; number, required) — Error code.
  - `message` (`brapi-get_BatchResult-browser-rendering-deprecated.response.404.errors.message`; string, required) — Error message.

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

- `success` (`brapi-get_BatchResult-browser-rendering-deprecated.response.500.success`; boolean, required) — Response status.
- `errors` (`brapi-get_BatchResult-browser-rendering-deprecated.response.500.errors`; array of object, optional)
  - `code` (`brapi-get_BatchResult-browser-rendering-deprecated.response.500.errors.code`; number, required) — Error code.
  - `message` (`brapi-get_BatchResult-browser-rendering-deprecated.response.500.errors.message`; string, required) — Error message.


Source: https://docs.cf-api-docs.workers.dev/api/browser-run/batch/methods/get-browser-rendering-deprecated/index.md
