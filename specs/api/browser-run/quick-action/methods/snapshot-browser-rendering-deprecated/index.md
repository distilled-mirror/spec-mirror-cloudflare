---
title: "Capture multiple page formats."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Capture multiple page formats.

> **Deprecated.**

Path: API Reference › Browser Run › Quick Action

`POST /accounts/{account_id}/browser-rendering/snapshot`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/browser-rendering/snapshot`

Capture at least two formats from one prepared page: HTML, screenshot, Markdown, accessibility tree, PDF, links, scrape, or JSON. Defaults to HTML and screenshot. Format-specific options use the same fields as standalone actions. Scrape requires elements. JSON snapshots share one actionTimeout budget across navigation, captures, retries, and AI (default 60 seconds, maximum 120 seconds). Other snapshots retain existing timeout behavior. Formats use a fixed capture order, not array order; a live page may change between captures. Any format failure fails the request.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `Browser Run Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`brapi-post_Snapshot-browser-rendering-deprecated.path.account_id`; string, required) — Account ID.

## Query parameters

- `cacheTTL` (`brapi-post_Snapshot-browser-rendering-deprecated.query.cacheTTL`; number, optional) — Cache TTL default is 5s. Set to 0 to disable.
  - maximum: `86400` · minimum: `0` · default: `5`
- `browser` (`brapi-post_Snapshot-browser-rendering-deprecated.query.browser`; string, optional) — Rendering backend. Set to `kitesurf` to use Kitesurf (beta).
  - one of `"kitesurf"`

## Request body

_Required._

- `actionTimeout` (`brapi-post_Snapshot-browser-rendering-deprecated.actionTimeout`; number, optional) — The maximum duration allowed for the browser action to complete after the page has loaded (such as taking screenshots, extracting content, or generating PDFs). If this time limit is exceeded, the action stops and returns a timeout error.
  - maximum: `120000`
- `addScriptTag` (`brapi-post_Snapshot-browser-rendering-deprecated.addScriptTag`; array of object, optional) — Adds a script element into the page with the desired URL or content.
  - `content` (`brapi-post_Snapshot-browser-rendering-deprecated.addScriptTag.content`; string, optional)
  - `id` (`brapi-post_Snapshot-browser-rendering-deprecated.addScriptTag.id`; string, optional)
  - `type` (`brapi-post_Snapshot-browser-rendering-deprecated.addScriptTag.type`; string, optional)
  - `url` (`brapi-post_Snapshot-browser-rendering-deprecated.addScriptTag.url`; string, optional)
    - format: `uri`
- `addStyleTag` (`brapi-post_Snapshot-browser-rendering-deprecated.addStyleTag`; array of object, optional) — Adds a `<link rel="stylesheet">` tag into the page with the desired URL or a `<style type="text/css">` tag with the content.
  - `content` (`brapi-post_Snapshot-browser-rendering-deprecated.addStyleTag.content`; string, optional)
  - `url` (`brapi-post_Snapshot-browser-rendering-deprecated.addStyleTag.url`; string, optional)
    - format: `uri`
- `allowRequestPattern` (`brapi-post_Snapshot-browser-rendering-deprecated.allowRequestPattern`; array of string, optional) — Only allow requests that match the provided regex patterns, eg. '/^.*\.(css)'. Reject rules are applied first.
- `allowResourceTypes` (`brapi-post_Snapshot-browser-rendering-deprecated.allowResourceTypes`; array\<any of\>, optional) — Only allow requests that match the provided resource types, eg. 'image' or 'script'. Reject rules are applied first.
  - any of the following:
    - `string`: one of `"document"`
    - `string`: one of `"stylesheet"`
    - `string`: one of `"image"`
    - `string`: one of `"media"`
    - `string`: one of `"font"`
    - `string`: one of `"script"`
    - `string`: one of `"texttrack"`
    - `string`: one of `"xhr"`
    - `string`: one of `"fetch"`
    - `string`: one of `"prefetch"`
    - `string`: one of `"eventsource"`
    - `string`: one of `"websocket"`
    - `string`: one of `"manifest"`
    - `string`: one of `"signedexchange"`
    - `string`: one of `"ping"`
    - `string`: one of `"cspviolationreport"`
    - `string`: one of `"preflight"`
    - `string`: one of `"other"`
- `authenticate` (`brapi-post_Snapshot-browser-rendering-deprecated.authenticate`; object, optional) — Provide credentials for HTTP authentication.
  - `password` (`brapi-post_Snapshot-browser-rendering-deprecated.authenticate.password`; string, required)
    - minLength: `1`
  - `username` (`brapi-post_Snapshot-browser-rendering-deprecated.authenticate.username`; string, required)
    - minLength: `1`
- `bestAttempt` (`brapi-post_Snapshot-browser-rendering-deprecated.bestAttempt`; boolean, optional) — Attempt to proceed when 'awaited' events fail or timeout.
- `cookies` (`brapi-post_Snapshot-browser-rendering-deprecated.cookies`; array of object, optional) — Check [options](https://pptr.dev/api/puppeteer.page.setcookie).
  - `name` (`brapi-post_Snapshot-browser-rendering-deprecated.cookies.name`; string, required) — Cookie name.
  - `value` (`brapi-post_Snapshot-browser-rendering-deprecated.cookies.value`; string, required)
  - `domain` (`brapi-post_Snapshot-browser-rendering-deprecated.cookies.domain`; string, optional)
  - `expires` (`brapi-post_Snapshot-browser-rendering-deprecated.cookies.expires`; number, optional)
  - `httpOnly` (`brapi-post_Snapshot-browser-rendering-deprecated.cookies.httpOnly`; boolean, optional)
  - `partitionKey` (`brapi-post_Snapshot-browser-rendering-deprecated.cookies.partitionKey`; string, optional)
  - `path` (`brapi-post_Snapshot-browser-rendering-deprecated.cookies.path`; string, optional)
  - `priority` (`brapi-post_Snapshot-browser-rendering-deprecated.cookies.priority`; any of, optional)
    - any of the following:
      - `string`: one of `"Low"`
      - `string`: one of `"Medium"`
      - `string`: one of `"High"`
  - `sameParty` (`brapi-post_Snapshot-browser-rendering-deprecated.cookies.sameParty`; boolean, optional)
  - `sameSite` (`brapi-post_Snapshot-browser-rendering-deprecated.cookies.sameSite`; any of, optional)
    - any of the following:
      - `string`: one of `"Strict"`
      - `string`: one of `"Lax"`
      - `string`: one of `"None"`
  - `secure` (`brapi-post_Snapshot-browser-rendering-deprecated.cookies.secure`; boolean, optional)
  - `sourcePort` (`brapi-post_Snapshot-browser-rendering-deprecated.cookies.sourcePort`; number, optional)
  - `sourceScheme` (`brapi-post_Snapshot-browser-rendering-deprecated.cookies.sourceScheme`; any of, optional)
    - any of the following:
      - `string`: one of `"Unset"`
      - `string`: one of `"NonSecure"`
      - `string`: one of `"Secure"`
  - `url` (`brapi-post_Snapshot-browser-rendering-deprecated.cookies.url`; string, optional)
- `custom_ai` (`brapi-post_Snapshot-browser-rendering-deprecated.custom_ai`; array of object, optional) — Optional list of custom AI models to use for the request. The models will be tried in the order provided, and in case a model returns an error, the next one will be used as fallback.
  - `model` (`brapi-post_Snapshot-browser-rendering-deprecated.custom_ai.model`; string, required) — AI model to use for the request. Must be formed as `<provider>/<model_name>`, e.g. `workers-ai/@cf/meta/llama-3.3-70b-instruct-fp8-fast`.
  - `authorization` (`brapi-post_Snapshot-browser-rendering-deprecated.custom_ai.authorization`; string, optional) — Authorization token for the AI model: `Bearer <token>`. Not needed for workers-ai models.
- `elements` (`brapi-post_Snapshot-browser-rendering-deprecated.elements`; array of object, optional)
  - `selector` (`brapi-post_Snapshot-browser-rendering-deprecated.elements.selector`; string, required)
- `emulateMediaType` (`brapi-post_Snapshot-browser-rendering-deprecated.emulateMediaType`; string, optional)
- `excludeExternalLinks` (`brapi-post_Snapshot-browser-rendering-deprecated.excludeExternalLinks`; boolean, optional)
  - default: `false`
- `formats` (`brapi-post_Snapshot-browser-rendering-deprecated.formats`; array of string, optional)
  - one of `"content"`, `"screenshot"`, `"markdown"`, `"accessibilityTree"`, `"pdf"`, `"links"`, `"scrape"`, `"json"` · default: `["content","screenshot"]`
- `gotoOptions` (`brapi-post_Snapshot-browser-rendering-deprecated.gotoOptions`; object, optional) — Check [options](https://pptr.dev/api/puppeteer.gotooptions).
  - default: `{}`
  - `referer` (`brapi-post_Snapshot-browser-rendering-deprecated.gotoOptions.referer`; string, optional)
  - `referrerPolicy` (`brapi-post_Snapshot-browser-rendering-deprecated.gotoOptions.referrerPolicy`; string, optional)
  - `timeout` (`brapi-post_Snapshot-browser-rendering-deprecated.gotoOptions.timeout`; number, optional)
    - maximum: `60000` · default: `30000`
  - `waitUntil` (`brapi-post_Snapshot-browser-rendering-deprecated.gotoOptions.waitUntil`; any of, optional)
    - default: `"domcontentloaded"`
    - any of the following:
      - `string`: one of `"load"`
      - `string`: one of `"domcontentloaded"`
      - `string`: one of `"networkidle0"`
      - `string`: one of `"networkidle2"`
      - `array<any of>`
        - any of the following:
          - `string`: one of `"load"`
          - `string`: one of `"domcontentloaded"`
          - `string`: one of `"networkidle0"`
          - `string`: one of `"networkidle2"`
- `html` (`brapi-post_Snapshot-browser-rendering-deprecated.html`; string, optional) — Set the content of the page, eg: `<h1>Hello World!!</h1>`. Either `html` or `url` must be set. The whole request body must not exceed 32 MiB.
  - minLength: `1` · example: `"<h1>Hello World!</h1>"`
- `interestingOnly` (`brapi-post_Snapshot-browser-rendering-deprecated.interestingOnly`; boolean, optional)
- `pdfOptions` (`brapi-post_Snapshot-browser-rendering-deprecated.pdfOptions`; object, optional) — Check [options](https://pptr.dev/api/puppeteer.pdfoptions).
  - default: `{}`
  - `displayHeaderFooter` (`brapi-post_Snapshot-browser-rendering-deprecated.pdfOptions.displayHeaderFooter`; boolean, optional) — Whether to show the header and footer.
    - default: `false`
  - `footerTemplate` (`brapi-post_Snapshot-browser-rendering-deprecated.pdfOptions.footerTemplate`; string, optional) — HTML template for the print footer.
  - `format` (`brapi-post_Snapshot-browser-rendering-deprecated.pdfOptions.format`; string, optional) — Paper format. Takes priority over width and height if set.
    - one of `"letter"`, `"legal"`, `"tabloid"`, `"ledger"`, `"a0"`, `"a1"`, `"a2"`, `"a3"`, `"a4"`, `"a5"`, `"a6"` · default: `"letter"`
  - `headerTemplate` (`brapi-post_Snapshot-browser-rendering-deprecated.pdfOptions.headerTemplate`; string, optional) — HTML template for the print header.
  - `height` (`brapi-post_Snapshot-browser-rendering-deprecated.pdfOptions.height`; any of, optional) — Sets the height of paper. Can be a number or string with unit.
    - any of the following: `string`, `number`
  - `landscape` (`brapi-post_Snapshot-browser-rendering-deprecated.pdfOptions.landscape`; boolean, optional) — Whether to print in landscape orientation.
    - default: `false`
  - `margin` (`brapi-post_Snapshot-browser-rendering-deprecated.pdfOptions.margin`; object, optional) — Set the PDF margins. Useful when setting header and footer.
    - `bottom` (`brapi-post_Snapshot-browser-rendering-deprecated.pdfOptions.margin.bottom`; any of, optional)
      - any of the following: `string`, `number`
    - `left` (`brapi-post_Snapshot-browser-rendering-deprecated.pdfOptions.margin.left`; any of, optional)
      - any of the following: `string`, `number`
    - `right` (`brapi-post_Snapshot-browser-rendering-deprecated.pdfOptions.margin.right`; any of, optional)
      - any of the following: `string`, `number`
    - `top` (`brapi-post_Snapshot-browser-rendering-deprecated.pdfOptions.margin.top`; any of, optional)
      - any of the following: `string`, `number`
  - `omitBackground` (`brapi-post_Snapshot-browser-rendering-deprecated.pdfOptions.omitBackground`; boolean, optional) — Hides default white background and allows generating pdfs with transparency.
    - default: `false`
  - `outline` (`brapi-post_Snapshot-browser-rendering-deprecated.pdfOptions.outline`; boolean, optional) — Generate document outline.
    - default: `false`
  - `pageRanges` (`brapi-post_Snapshot-browser-rendering-deprecated.pdfOptions.pageRanges`; string, optional) — Paper ranges to print, e.g. '1-5, 8, 11-13'.
  - `preferCSSPageSize` (`brapi-post_Snapshot-browser-rendering-deprecated.pdfOptions.preferCSSPageSize`; boolean, optional) — Give CSS @page size priority over other size declarations.
    - default: `false`
  - `printBackground` (`brapi-post_Snapshot-browser-rendering-deprecated.pdfOptions.printBackground`; boolean, optional) — Set to true to print background graphics.
    - default: `false`
  - `scale` (`brapi-post_Snapshot-browser-rendering-deprecated.pdfOptions.scale`; number, optional) — Scales the rendering of the web page. Amount must be between 0.1 and 2.
    - maximum: `2` · minimum: `0.1` · default: `1`
  - `tagged` (`brapi-post_Snapshot-browser-rendering-deprecated.pdfOptions.tagged`; boolean, optional) — Generate tagged (accessible) PDF.
    - default: `true`
  - `timeout` (`brapi-post_Snapshot-browser-rendering-deprecated.pdfOptions.timeout`; number, optional) — Timeout in milliseconds.
    - default: `30000`
  - `width` (`brapi-post_Snapshot-browser-rendering-deprecated.pdfOptions.width`; any of, optional) — Sets the width of paper. Can be a number or string with unit.
    - any of the following: `string`, `number`
- `prompt` (`brapi-post_Snapshot-browser-rendering-deprecated.prompt`; string, optional)
- `rejectRequestPattern` (`brapi-post_Snapshot-browser-rendering-deprecated.rejectRequestPattern`; array of string, optional) — Block undesired requests that match the provided regex patterns, eg. '/^.*\.(css)'.
- `rejectResourceTypes` (`brapi-post_Snapshot-browser-rendering-deprecated.rejectResourceTypes`; array\<any of\>, optional) — Block undesired requests that match the provided resource types, eg. 'image' or 'script'.
  - any of the following:
    - `string`: one of `"document"`
    - `string`: one of `"stylesheet"`
    - `string`: one of `"image"`
    - `string`: one of `"media"`
    - `string`: one of `"font"`
    - `string`: one of `"script"`
    - `string`: one of `"texttrack"`
    - `string`: one of `"xhr"`
    - `string`: one of `"fetch"`
    - `string`: one of `"prefetch"`
    - `string`: one of `"eventsource"`
    - `string`: one of `"websocket"`
    - `string`: one of `"manifest"`
    - `string`: one of `"signedexchange"`
    - `string`: one of `"ping"`
    - `string`: one of `"cspviolationreport"`
    - `string`: one of `"preflight"`
    - `string`: one of `"other"`
- `response_format` (`brapi-post_Snapshot-browser-rendering-deprecated.response_format`; object, optional)
  - `type` (`brapi-post_Snapshot-browser-rendering-deprecated.response_format.type`; string, required)
  - `json_schema` (`brapi-post_Snapshot-browser-rendering-deprecated.response_format.json_schema`; object, optional, nullable) — Schema for the response format. More information here: https://developers.cloudflare.com/workers-ai/json-mode/
- `root` (`brapi-post_Snapshot-browser-rendering-deprecated.root`; string, optional)
- `screenshotOptions` (`brapi-post_Snapshot-browser-rendering-deprecated.screenshotOptions`; object, optional)
  - default: `{}`
  - `captureBeyondViewport` (`brapi-post_Snapshot-browser-rendering-deprecated.screenshotOptions.captureBeyondViewport`; boolean, optional)
  - `clip` (`brapi-post_Snapshot-browser-rendering-deprecated.screenshotOptions.clip`; object, optional)
    - `height` (`brapi-post_Snapshot-browser-rendering-deprecated.screenshotOptions.clip.height`; number, required)
    - `width` (`brapi-post_Snapshot-browser-rendering-deprecated.screenshotOptions.clip.width`; number, required)
    - `x` (`brapi-post_Snapshot-browser-rendering-deprecated.screenshotOptions.clip.x`; number, required)
    - `y` (`brapi-post_Snapshot-browser-rendering-deprecated.screenshotOptions.clip.y`; number, required)
    - `scale` (`brapi-post_Snapshot-browser-rendering-deprecated.screenshotOptions.clip.scale`; number, optional)
  - `fromSurface` (`brapi-post_Snapshot-browser-rendering-deprecated.screenshotOptions.fromSurface`; boolean, optional)
  - `fullPage` (`brapi-post_Snapshot-browser-rendering-deprecated.screenshotOptions.fullPage`; boolean, optional)
  - `omitBackground` (`brapi-post_Snapshot-browser-rendering-deprecated.screenshotOptions.omitBackground`; boolean, optional)
  - `optimizeForSpeed` (`brapi-post_Snapshot-browser-rendering-deprecated.screenshotOptions.optimizeForSpeed`; boolean, optional)
  - `quality` (`brapi-post_Snapshot-browser-rendering-deprecated.screenshotOptions.quality`; number, optional)
  - `type` (`brapi-post_Snapshot-browser-rendering-deprecated.screenshotOptions.type`; any of, optional)
    - default: `"png"`
    - any of the following:
      - `string`: one of `"png"`
      - `string`: one of `"jpeg"`
      - `string`: one of `"webp"`
- `scrollPage` (`brapi-post_Snapshot-browser-rendering-deprecated.scrollPage`; boolean, optional)
- `selector` (`brapi-post_Snapshot-browser-rendering-deprecated.selector`; string, optional)
- `setExtraHTTPHeaders` (`brapi-post_Snapshot-browser-rendering-deprecated.setExtraHTTPHeaders`; map of string, optional)
- `setJavaScriptEnabled` (`brapi-post_Snapshot-browser-rendering-deprecated.setJavaScriptEnabled`; boolean, optional)
- `url` (`brapi-post_Snapshot-browser-rendering-deprecated.url`; string, optional) — URL to navigate to, eg. `https://example.com`.
  - format: `uri` · example: `"https://example.com/"`
- `userAgent` (`brapi-post_Snapshot-browser-rendering-deprecated.userAgent`; string, optional)
  - default: `"Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/152.0.0.0 Safari/537.36"`
- `viewport` (`brapi-post_Snapshot-browser-rendering-deprecated.viewport`; object, optional) — Check [options](https://pptr.dev/api/puppeteer.page.setviewport).
  - default: `{"height":1080,"width":1920}`
  - `height` (`brapi-post_Snapshot-browser-rendering-deprecated.viewport.height`; number, required)
  - `width` (`brapi-post_Snapshot-browser-rendering-deprecated.viewport.width`; number, required)
  - `deviceScaleFactor` (`brapi-post_Snapshot-browser-rendering-deprecated.viewport.deviceScaleFactor`; number, optional)
  - `hasTouch` (`brapi-post_Snapshot-browser-rendering-deprecated.viewport.hasTouch`; boolean, optional)
  - `isLandscape` (`brapi-post_Snapshot-browser-rendering-deprecated.viewport.isLandscape`; boolean, optional)
  - `isMobile` (`brapi-post_Snapshot-browser-rendering-deprecated.viewport.isMobile`; boolean, optional)
- `visibleLinksOnly` (`brapi-post_Snapshot-browser-rendering-deprecated.visibleLinksOnly`; boolean, optional)
  - default: `false`
- `waitForSelector` (`brapi-post_Snapshot-browser-rendering-deprecated.waitForSelector`; object, optional) — Wait for the selector to appear in page. Check [options](https://pptr.dev/api/puppeteer.page.waitforselector).
  - `selector` (`brapi-post_Snapshot-browser-rendering-deprecated.waitForSelector.selector`; string, required)
  - `hidden` (`brapi-post_Snapshot-browser-rendering-deprecated.waitForSelector.hidden`; boolean, optional)
    - one of `true`
  - `timeout` (`brapi-post_Snapshot-browser-rendering-deprecated.waitForSelector.timeout`; number, optional)
    - maximum: `120000`
  - `visible` (`brapi-post_Snapshot-browser-rendering-deprecated.waitForSelector.visible`; boolean, optional)
    - one of `true`
- `waitForTimeout` (`brapi-post_Snapshot-browser-rendering-deprecated.waitForTimeout`; number, optional) — Waits for a specified timeout before continuing. Must be less than `actionTimeout`, which is 60000 ms when unset.
  - maximum: `120000`

And one of the following:

- `object`
  - `url` (`brapi-post_Snapshot-browser-rendering-deprecated.1.url`; string, required)
  - `html` (`brapi-post_Snapshot-browser-rendering-deprecated.1.html`; string, optional)
- `object`
  - `html` (`brapi-post_Snapshot-browser-rendering-deprecated.2.html`; string, required)
  - `url` (`brapi-post_Snapshot-browser-rendering-deprecated.2.url`; string, optional)

## Example requests

### example1

```json
{
  "formats": [
    "content",
    "screenshot"
  ],
  "url": "https://www.example.com/"
}
```

## Code samples

### cf CLI

```cf
cf browser-run quick-action snapshot
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/browser-rendering/snapshot \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"formats":["content","screenshot"],"url":"https://www.example.com/"}'
```

## Responses

### 200

Returns the requested formats information.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "meta": {
    "finalUrl": "string",
    "headers": {
      "property1": "string",
      "property2": "string"
    },
    "redirectChain": [
      {
        "headers": {
          "property1": "string",
          "property2": "string"
        },
        "status": 0,
        "url": "string"
      }
    ],
    "status": 0,
    "title": "string"
  },
  "result": {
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
    "content": "string",
    "json": {},
    "links": [
      "string"
    ],
    "markdown": "string",
    "pdf": "string",
    "scrape": [
      {
        "results": [
          {
            "attributes": [
              {}
            ],
            "height": 0,
            "html": "string",
            "left": 0,
            "text": "string",
            "top": 0,
            "width": 0
          }
        ],
        "selector": "string"
      }
    ],
    "screenshot": "string"
  },
  "success": true
}
```

- `meta` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.meta`; object, required)
  - `finalUrl` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.meta.finalUrl`; string, optional) — URL that served the response, after any redirects the browser followed.
  - `headers` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.meta.headers`; map of string, optional) — Origin response headers, lowercased. Repeated headers are joined with a newline. Credential and transport-only headers that do not survive rendering are omitted.
  - `redirectChain` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.meta.redirectChain`; array of object, optional) — HTTP redirects followed to reach `finalUrl`, oldest first. Omitted for direct navigation and for client-side redirects such as meta refresh. An empty array means redirects occurred but their intermediate responses could not be read.
    - `headers` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.meta.redirectChain.headers`; map of string, required) — Redirect response headers, including `location`.
    - `status` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.meta.redirectChain.status`; number, required) — HTTP status of the redirect.
    - `url` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.meta.redirectChain.url`; string, required) — URL that returned the redirect.
  - `status` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.meta.status`; number, optional) — HTTP status returned by the origin.
  - `title` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.meta.title`; string, optional) — Page title.
- `success` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.success`; boolean, required) — Response status.
- `errors` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.errors`; array of object, optional)
  - `code` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.errors.code`; number, required) — Error code.
  - `message` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.errors.message`; string, required) — Error message.
- `result` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result`; object, optional)
  - `accessibilityTree` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree`; object, optional) — Accessibility tree node
    - `role` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.role`; string, required)
    - `autocomplete` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.autocomplete`; string, optional)
    - `checked` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.checked`; one of, optional)
      - one of the following:
        - `boolean`
        - `string`: one of `"mixed"`
    - `children` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.children`; array of object, optional)
      - `role` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.children.role`; string, required)
      - `autocomplete` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.children.autocomplete`; string, optional)
      - `checked` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.children.checked`; one of, optional)
        - one of the following:
          - `boolean`
          - `string`: one of `"mixed"`
      - `children` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.children.children`; array of brapi\_SerializedAXNode, optional)
      - `description` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.children.description`; string, optional)
      - `disabled` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.children.disabled`; boolean, optional)
      - `expanded` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.children.expanded`; boolean, optional)
      - `focused` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.children.focused`; boolean, optional)
      - `haspopup` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.children.haspopup`; string, optional)
      - `invalid` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.children.invalid`; string, optional)
      - `keyshortcuts` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.children.keyshortcuts`; string, optional)
      - `level` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.children.level`; number, optional)
      - `modal` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.children.modal`; boolean, optional)
      - `multiline` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.children.multiline`; boolean, optional)
      - `multiselectable` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.children.multiselectable`; boolean, optional)
      - `name` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.children.name`; string, optional)
      - `orientation` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.children.orientation`; string, optional)
      - `pressed` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.children.pressed`; one of, optional)
        - one of the following:
          - `boolean`
          - `string`: one of `"mixed"`
      - `readonly` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.children.readonly`; boolean, optional)
      - `required` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.children.required`; boolean, optional)
      - `roledescription` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.children.roledescription`; string, optional)
      - `selected` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.children.selected`; boolean, optional)
      - `value` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.children.value`; one of, optional)
        - one of the following: `string`, `number`
      - `valuemax` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.children.valuemax`; number, optional)
      - `valuemin` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.children.valuemin`; number, optional)
      - `valuetext` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.children.valuetext`; string, optional)
    - `description` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.description`; string, optional)
    - `disabled` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.disabled`; boolean, optional)
    - `expanded` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.expanded`; boolean, optional)
    - `focused` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.focused`; boolean, optional)
    - `haspopup` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.haspopup`; string, optional)
    - `invalid` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.invalid`; string, optional)
    - `keyshortcuts` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.keyshortcuts`; string, optional)
    - `level` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.level`; number, optional)
    - `modal` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.modal`; boolean, optional)
    - `multiline` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.multiline`; boolean, optional)
    - `multiselectable` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.multiselectable`; boolean, optional)
    - `name` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.name`; string, optional)
    - `orientation` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.orientation`; string, optional)
    - `pressed` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.pressed`; one of, optional)
      - one of the following:
        - `boolean`
        - `string`: one of `"mixed"`
    - `readonly` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.readonly`; boolean, optional)
    - `required` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.required`; boolean, optional)
    - `roledescription` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.roledescription`; string, optional)
    - `selected` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.selected`; boolean, optional)
    - `value` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.value`; one of, optional)
      - one of the following: `string`, `number`
    - `valuemax` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.valuemax`; number, optional)
    - `valuemin` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.valuemin`; number, optional)
    - `valuetext` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.accessibilityTree.valuetext`; string, optional)
  - `content` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.content`; string, optional) — HTML content.
  - `json` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.json`; any of, optional) — Data extracted from the page HTML by the requested prompt.
    - any of the following: `object`, `array<object>`
  - `links` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.links`; array of string, optional) — Links found on the page.
  - `markdown` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.markdown`; string, optional) — Markdown content. Prefixed with YAML frontmatter (e.g. `title`) when the page provides that metadata.
  - `pdf` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.pdf`; string, optional) — Base64 encoded PDF.
  - `scrape` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.scrape`; array of object, optional) — Elements matched by the requested selectors.
    - `results` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.scrape.results`; array of object, required)
      - `attributes` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.scrape.results.attributes`; array of object, required)
        - `name` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.scrape.results.attributes.name`; string, required)
        - `value` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.scrape.results.attributes.value`; string, required)
      - `html` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.scrape.results.html`; string, required)
      - `left` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.scrape.results.left`; number, required)
      - `top` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.scrape.results.top`; number, required)
      - `height` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.scrape.results.height`; number, optional)
      - `text` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.scrape.results.text`; string, optional)
      - `width` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.scrape.results.width`; number, optional)
    - `selector` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.scrape.selector`; string, required)
  - `screenshot` (`brapi-post_Snapshot-browser-rendering-deprecated.response.200.result.screenshot`; string, optional) — Base64 encoded image.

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

- `success` (`brapi-post_Snapshot-browser-rendering-deprecated.response.400.success`; boolean, required) — Response status.
- `errors` (`brapi-post_Snapshot-browser-rendering-deprecated.response.400.errors`; array of object, optional)
  - `code` (`brapi-post_Snapshot-browser-rendering-deprecated.response.400.errors.code`; number, required) — Error code.
  - `message` (`brapi-post_Snapshot-browser-rendering-deprecated.response.400.errors.message`; string, required) — Error message.

### 413

The request body exceeds the 32 MiB limit.

#### Example

```json
{
  "errors": [
    {
      "code": 2000,
      "message": "Request body of 41943040 bytes exceeds the 33554432-byte limit"
    }
  ],
  "success": false
}
```

- `success` (`brapi-post_Snapshot-browser-rendering-deprecated.response.413.success`; boolean, required) — Response status.
- `errors` (`brapi-post_Snapshot-browser-rendering-deprecated.response.413.errors`; array of object, optional)
  - `code` (`brapi-post_Snapshot-browser-rendering-deprecated.response.413.errors.code`; number, required) — Error code.
  - `message` (`brapi-post_Snapshot-browser-rendering-deprecated.response.413.errors.message`; string, required) — Error message.

### 422

Request failed due to site-related issues such as timeouts, SSL errors, or inaccessible content.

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

- `success` (`brapi-post_Snapshot-browser-rendering-deprecated.response.422.success`; boolean, required) — Response status.
- `errors` (`brapi-post_Snapshot-browser-rendering-deprecated.response.422.errors`; array of object, optional)
  - `code` (`brapi-post_Snapshot-browser-rendering-deprecated.response.422.errors.code`; number, required) — Error code.
  - `message` (`brapi-post_Snapshot-browser-rendering-deprecated.response.422.errors.message`; string, required) — Error message.

### 429

Request failed due to rate limiting. The Retry-After header indicates when the client should retry the request.

#### Example

```json
{
  "errors": [
    {
      "code": 2001,
      "message": "Rate limit exceeded"
    }
  ],
  "success": false
}
```

Headers:

- `Retry-After` (`brapi-post_Snapshot-browser-rendering-deprecated.response.429.header.Retry-After`; number, required) — Number of seconds to wait before retrying the request.
  - example: `60`

Body:

- `success` (`brapi-post_Snapshot-browser-rendering-deprecated.response.429.success`; boolean, required) — Response status.
- `errors` (`brapi-post_Snapshot-browser-rendering-deprecated.response.429.errors`; array of object, optional)
  - `code` (`brapi-post_Snapshot-browser-rendering-deprecated.response.429.errors.code`; number, required) — Error code.
  - `message` (`brapi-post_Snapshot-browser-rendering-deprecated.response.429.errors.message`; string, required) — Error message.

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

- `success` (`brapi-post_Snapshot-browser-rendering-deprecated.response.500.success`; boolean, required) — Response status.
- `errors` (`brapi-post_Snapshot-browser-rendering-deprecated.response.500.errors`; array of object, optional)
  - `code` (`brapi-post_Snapshot-browser-rendering-deprecated.response.500.errors.code`; number, required) — Error code.
  - `message` (`brapi-post_Snapshot-browser-rendering-deprecated.response.500.errors.message`; string, required) — Error message.


Source: https://docs.cf-api-docs.workers.dev/api/browser-run/quick-action/methods/snapshot-browser-rendering-deprecated/index.md
