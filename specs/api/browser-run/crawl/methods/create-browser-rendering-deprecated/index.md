---
title: "Crawl websites."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Crawl websites.

> **Deprecated.**

Path: API Reference › Browser Run › Crawl

`POST /accounts/{account_id}/browser-rendering/crawl`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/browser-rendering/crawl`

Starts a crawl job for the provided URL and its children. Check available options like `gotoOptions` and `waitFor*` to control page load behaviour.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `Browser Run Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`brapi-post_Crawl-browser-rendering-deprecated.path.account_id`; string, required) — Account ID.

## Query parameters

- `cacheTTL` (`brapi-post_Crawl-browser-rendering-deprecated.query.cacheTTL`; number, optional) — Cache TTL default is 5s. Set to 0 to disable.
  - maximum: `86400` · minimum: `0` · default: `5`

## Request body

_Required._

Every option has:

- `url` (`<option>.url`; string, required) — URL to navigate to, eg. `https://example.com`.
  - format: `uri`
- `contentUse` (`<option>.contentUse`; any of, optional) — Intended content use level to respect the `use` Content-Signal directive in robots.txt. Levels (least to most permissive): 'reference', 'full'. A URL is disallowed when the publisher's declared `use` level is lower than this intent. Learn more: https://contentsignals.org/. Default: 'full'.
  - default: `"full"`
  - any of the following:
    - `string`: one of `"reference"`
    - `string`: one of `"full"`
- `crawlPurposes` (`<option>.crawlPurposes`; array\<any of\>, optional) — List of crawl purposes to respect Content-Signal directives in robots.txt. Allowed values: 'search', 'ai-input', 'ai-train'. Learn more: https://contentsignals.org/. Default: ['search', 'ai-input', 'ai-train'].
  - default: `["search","ai-input","ai-train"]`
  - any of the following:
    - `string`: one of `"search"`
    - `string`: one of `"ai-input"`
    - `string`: one of `"ai-train"`
- `depth` (`<option>.depth`; number, optional) — Maximum number of levels deep the crawler will traverse from the starting URL.
  - maximum: `100000` · minimum: `1` · default: `100000`
- `jsonOptions` (`<option>.jsonOptions`; object, optional) — Options for JSON extraction.
  - `custom_ai` (`<option>.jsonOptions.custom_ai`; array of object, optional) — Optional list of custom AI models to use for the request. The models will be tried in the order provided, and in case a model returns an error, the next one will be used as fallback.
    - `model` (`<option>.jsonOptions.custom_ai.model`; string, required) — AI model to use for the request. Must be formed as `<provider>/<model_name>`, e.g. `workers-ai/@cf/meta/llama-3.3-70b-instruct-fp8-fast`.
    - `authorization` (`<option>.jsonOptions.custom_ai.authorization`; string, optional) — Authorization token for the AI model: `Bearer <token>`. Not needed for workers-ai models.
  - `prompt` (`<option>.jsonOptions.prompt`; string, optional)
  - `response_format` (`<option>.jsonOptions.response_format`; object, optional)
    - `type` (`<option>.jsonOptions.response_format.type`; string, required)
    - `json_schema` (`<option>.jsonOptions.response_format.json_schema`; object, optional, nullable) — Schema for the response format. More information here: https://developers.cloudflare.com/workers-ai/json-mode/
- `limit` (`<option>.limit`; number, optional) — Maximum number of URLs to crawl.
  - maximum: `100000` · minimum: `1` · default: `10`
- `maxAge` (`<option>.maxAge`; number, optional) — Maximum age of a resource that can be returned from cache in seconds. Default is 1 day.
  - maximum: `604800` · minimum: `0` · default: `86400`
- `modifiedSince` (`<option>.modifiedSince`; integer, optional) — Unix timestamp (seconds since epoch) indicating to only crawl pages that were modified since this time. For sitemap URLs with a lastmod field, this is compared directly. For other URLs, the crawler will use If-Modified-Since header when fetching. URLs without modification information (no lastmod in sitemap and no Last-Modified header support) will be crawled. Note: This works in conjunction with maxAge - both filters must pass for a cached resource to be used. Must be within the last year and not in the future.
  - minimum: `0`
- `options` (`<option>.options`; object, optional) — Additional options for the crawler.
  - default: `{"includeExternalLinks":false,"includeSubdomains":false}`
  - `excludePatterns` (`<option>.options.excludePatterns`; array of string, optional) — Exclude links matching the provided wildcard patterns in the crawl job. Example: 'https://example.com/privacy/**'.
    - maxLength: `500` · minLength: `1`
  - `includeExternalLinks` (`<option>.options.includeExternalLinks`; boolean, optional) — Include external links in the crawl job. If set to true, includeSubdomains is ignored.
    - default: `false`
  - `includePatterns` (`<option>.options.includePatterns`; array of string, optional) — Include only links matching the provided wildcard patterns in the crawl job. Include patterns are evaluated before exclude patterns. URLs that match any of the specified include patterns will be included in the crawl job. Example: 'https://example.com/blog/**'.
    - maxLength: `500` · minLength: `1`
  - `includeSubdomains` (`<option>.options.includeSubdomains`; boolean, optional) — Include links to subdomains in the crawl job. This option is ignored if includeExternalLinks is true.
    - default: `false`
- `ownedZoneCrawl` (`<option>.ownedZoneCrawl`; boolean, optional) — Crawl a site on a Cloudflare zone that your account owns faster: the crawler ignores the robots.txt Crawl-delay and fetches several pages of the site at once, adapting to how the origin responds. Requests to that site identify as `CloudflareBrowserRenderingCrawler/1.0 (owned-zone; ...)`. robots.txt Allow/Disallow rules and Content-Signal still apply. The URL's hostname must be on an active zone owned by your account, or the request fails with 400. Links to sites on other zones are crawled normally. Default: false.
- `source` (`<option>.source`; any of, optional) — Source of links to crawl. 'sitemaps' - only crawl URLs from sitemaps, 'links' - only crawl URLs scraped from pages, 'all' - crawl both sitemap and scraped links (default).
  - default: `"all"`
  - any of the following:
    - `string`: one of `"sitemaps"`
    - `string`: one of `"links"`
    - `string`: one of `"all"`

Any of the following, each adding:

- `object` (`brapi-post_Crawl-browser-rendering-deprecated.1`)
  - `actionTimeout` (`brapi-post_Crawl-browser-rendering-deprecated.1.actionTimeout`; number, optional) — The maximum duration allowed for the browser action to complete after the page has loaded (such as taking screenshots, extracting content, or generating PDFs). If this time limit is exceeded, the action stops and returns a timeout error.
    - maximum: `120000`
  - `addScriptTag` (`brapi-post_Crawl-browser-rendering-deprecated.1.addScriptTag`; array of object, optional) — Adds a script element into the page with the desired URL or content.
    - `content` (`brapi-post_Crawl-browser-rendering-deprecated.1.addScriptTag.content`; string, optional)
    - `id` (`brapi-post_Crawl-browser-rendering-deprecated.1.addScriptTag.id`; string, optional)
    - `type` (`brapi-post_Crawl-browser-rendering-deprecated.1.addScriptTag.type`; string, optional)
    - `url` (`brapi-post_Crawl-browser-rendering-deprecated.1.addScriptTag.url`; string, optional)
      - format: `uri`
  - `addStyleTag` (`brapi-post_Crawl-browser-rendering-deprecated.1.addStyleTag`; array of object, optional) — Adds a `<link rel="stylesheet">` tag into the page with the desired URL or a `<style type="text/css">` tag with the content.
    - `content` (`brapi-post_Crawl-browser-rendering-deprecated.1.addStyleTag.content`; string, optional)
    - `url` (`brapi-post_Crawl-browser-rendering-deprecated.1.addStyleTag.url`; string, optional)
      - format: `uri`
  - `allowRequestPattern` (`brapi-post_Crawl-browser-rendering-deprecated.1.allowRequestPattern`; array of string, optional) — Only allow requests that match the provided regex patterns, eg. '/^.*\.(css)'. Reject rules are applied first.
  - `allowResourceTypes` (`brapi-post_Crawl-browser-rendering-deprecated.1.allowResourceTypes`; array\<any of\>, optional) — Only allow requests that match the provided resource types, eg. 'image' or 'script'. Reject rules are applied first.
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
  - `authenticate` (`brapi-post_Crawl-browser-rendering-deprecated.1.authenticate`; object, optional) — Provide credentials for HTTP authentication.
    - `password` (`brapi-post_Crawl-browser-rendering-deprecated.1.authenticate.password`; string, required)
      - minLength: `1`
    - `username` (`brapi-post_Crawl-browser-rendering-deprecated.1.authenticate.username`; string, required)
      - minLength: `1`
  - `bestAttempt` (`brapi-post_Crawl-browser-rendering-deprecated.1.bestAttempt`; boolean, optional) — Attempt to proceed when 'awaited' events fail or timeout.
  - `browser` (`brapi-post_Crawl-browser-rendering-deprecated.1.browser`; string, optional) — Rendering backend for this crawl. Set to `kitesurf` to render pages with Kitesurf (beta). Only valid when `render` is `true`.
    - one of `"kitesurf"`
  - `cookies` (`brapi-post_Crawl-browser-rendering-deprecated.1.cookies`; array of object, optional) — Check [options](https://pptr.dev/api/puppeteer.page.setcookie).
    - `name` (`brapi-post_Crawl-browser-rendering-deprecated.1.cookies.name`; string, required) — Cookie name.
    - `value` (`brapi-post_Crawl-browser-rendering-deprecated.1.cookies.value`; string, required)
    - `domain` (`brapi-post_Crawl-browser-rendering-deprecated.1.cookies.domain`; string, optional)
    - `expires` (`brapi-post_Crawl-browser-rendering-deprecated.1.cookies.expires`; number, optional)
    - `httpOnly` (`brapi-post_Crawl-browser-rendering-deprecated.1.cookies.httpOnly`; boolean, optional)
    - `partitionKey` (`brapi-post_Crawl-browser-rendering-deprecated.1.cookies.partitionKey`; string, optional)
    - `path` (`brapi-post_Crawl-browser-rendering-deprecated.1.cookies.path`; string, optional)
    - `priority` (`brapi-post_Crawl-browser-rendering-deprecated.1.cookies.priority`; any of, optional)
      - any of the following:
        - `string`: one of `"Low"`
        - `string`: one of `"Medium"`
        - `string`: one of `"High"`
    - `sameParty` (`brapi-post_Crawl-browser-rendering-deprecated.1.cookies.sameParty`; boolean, optional)
    - `sameSite` (`brapi-post_Crawl-browser-rendering-deprecated.1.cookies.sameSite`; any of, optional)
      - any of the following:
        - `string`: one of `"Strict"`
        - `string`: one of `"Lax"`
        - `string`: one of `"None"`
    - `secure` (`brapi-post_Crawl-browser-rendering-deprecated.1.cookies.secure`; boolean, optional)
    - `sourcePort` (`brapi-post_Crawl-browser-rendering-deprecated.1.cookies.sourcePort`; number, optional)
    - `sourceScheme` (`brapi-post_Crawl-browser-rendering-deprecated.1.cookies.sourceScheme`; any of, optional)
      - any of the following:
        - `string`: one of `"Unset"`
        - `string`: one of `"NonSecure"`
        - `string`: one of `"Secure"`
    - `url` (`brapi-post_Crawl-browser-rendering-deprecated.1.cookies.url`; string, optional)
  - `elements` (`brapi-post_Crawl-browser-rendering-deprecated.1.elements`; array of object, optional) — CSS selectors to extract when `formats` includes `scrape`.
    - `selector` (`brapi-post_Crawl-browser-rendering-deprecated.1.elements.selector`; string, required)
      - maxLength: `500` · minLength: `1`
  - `emulateMediaType` (`brapi-post_Crawl-browser-rendering-deprecated.1.emulateMediaType`; string, optional)
  - `formats` (`brapi-post_Crawl-browser-rendering-deprecated.1.formats`; array of string, optional) — Formats to return. Default is `html`. `links` returns the links found on the page that the crawler can follow. Browser captures (screenshot, pdf, scrape, accessibilityTree) require `render`.
    - one of `"html"`, `"markdown"`, `"json"`, `"links"`, `"screenshot"`, `"pdf"`, `"scrape"`, `"accessibilityTree"` · default: `["html"]`
  - `gotoOptions` (`brapi-post_Crawl-browser-rendering-deprecated.1.gotoOptions`; object, optional) — Check [options](https://pptr.dev/api/puppeteer.gotooptions).
    - default: `{}`
    - `referer` (`brapi-post_Crawl-browser-rendering-deprecated.1.gotoOptions.referer`; string, optional)
    - `referrerPolicy` (`brapi-post_Crawl-browser-rendering-deprecated.1.gotoOptions.referrerPolicy`; string, optional)
    - `timeout` (`brapi-post_Crawl-browser-rendering-deprecated.1.gotoOptions.timeout`; number, optional)
      - maximum: `60000` · default: `30000`
    - `waitUntil` (`brapi-post_Crawl-browser-rendering-deprecated.1.gotoOptions.waitUntil`; any of, optional)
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
  - `interestingOnly` (`brapi-post_Crawl-browser-rendering-deprecated.1.interestingOnly`; boolean, optional)
  - `pdfOptions` (`brapi-post_Crawl-browser-rendering-deprecated.1.pdfOptions`; object, optional)
    - `displayHeaderFooter` (`brapi-post_Crawl-browser-rendering-deprecated.1.pdfOptions.displayHeaderFooter`; boolean, optional) — Whether to show the header and footer.
      - default: `false`
    - `footerTemplate` (`brapi-post_Crawl-browser-rendering-deprecated.1.pdfOptions.footerTemplate`; string, optional) — HTML template for the print footer.
    - `format` (`brapi-post_Crawl-browser-rendering-deprecated.1.pdfOptions.format`; string, optional) — Paper format. Takes priority over width and height if set.
      - one of `"letter"`, `"legal"`, `"tabloid"`, `"ledger"`, `"a0"`, `"a1"`, `"a2"`, `"a3"`, `"a4"`, `"a5"`, `"a6"` · default: `"letter"`
    - `headerTemplate` (`brapi-post_Crawl-browser-rendering-deprecated.1.pdfOptions.headerTemplate`; string, optional) — HTML template for the print header.
    - `height` (`brapi-post_Crawl-browser-rendering-deprecated.1.pdfOptions.height`; any of, optional) — Sets the height of paper. Can be a number or string with unit.
      - any of the following: `string`, `number`
    - `landscape` (`brapi-post_Crawl-browser-rendering-deprecated.1.pdfOptions.landscape`; boolean, optional) — Whether to print in landscape orientation.
      - default: `false`
    - `margin` (`brapi-post_Crawl-browser-rendering-deprecated.1.pdfOptions.margin`; object, optional) — Set the PDF margins. Useful when setting header and footer.
      - `bottom` (`brapi-post_Crawl-browser-rendering-deprecated.1.pdfOptions.margin.bottom`; any of, optional)
        - any of the following: `string`, `number`
      - `left` (`brapi-post_Crawl-browser-rendering-deprecated.1.pdfOptions.margin.left`; any of, optional)
        - any of the following: `string`, `number`
      - `right` (`brapi-post_Crawl-browser-rendering-deprecated.1.pdfOptions.margin.right`; any of, optional)
        - any of the following: `string`, `number`
      - `top` (`brapi-post_Crawl-browser-rendering-deprecated.1.pdfOptions.margin.top`; any of, optional)
        - any of the following: `string`, `number`
    - `omitBackground` (`brapi-post_Crawl-browser-rendering-deprecated.1.pdfOptions.omitBackground`; boolean, optional) — Hides default white background and allows generating pdfs with transparency.
      - default: `false`
    - `outline` (`brapi-post_Crawl-browser-rendering-deprecated.1.pdfOptions.outline`; boolean, optional) — Generate document outline.
      - default: `false`
    - `pageRanges` (`brapi-post_Crawl-browser-rendering-deprecated.1.pdfOptions.pageRanges`; string, optional) — Paper ranges to print, e.g. '1-5, 8, 11-13'.
    - `preferCSSPageSize` (`brapi-post_Crawl-browser-rendering-deprecated.1.pdfOptions.preferCSSPageSize`; boolean, optional) — Give CSS @page size priority over other size declarations.
      - default: `false`
    - `printBackground` (`brapi-post_Crawl-browser-rendering-deprecated.1.pdfOptions.printBackground`; boolean, optional) — Set to true to print background graphics.
      - default: `false`
    - `scale` (`brapi-post_Crawl-browser-rendering-deprecated.1.pdfOptions.scale`; number, optional) — Scales the rendering of the web page. Amount must be between 0.1 and 2.
      - maximum: `2` · minimum: `0.1` · default: `1`
    - `tagged` (`brapi-post_Crawl-browser-rendering-deprecated.1.pdfOptions.tagged`; boolean, optional) — Generate tagged (accessible) PDF.
      - default: `true`
    - `timeout` (`brapi-post_Crawl-browser-rendering-deprecated.1.pdfOptions.timeout`; number, optional) — Timeout in milliseconds.
      - default: `30000`
    - `width` (`brapi-post_Crawl-browser-rendering-deprecated.1.pdfOptions.width`; any of, optional) — Sets the width of paper. Can be a number or string with unit.
      - any of the following: `string`, `number`
  - `rejectRequestPattern` (`brapi-post_Crawl-browser-rendering-deprecated.1.rejectRequestPattern`; array of string, optional) — Block undesired requests that match the provided regex patterns, eg. '/^.*\.(css)'.
  - `rejectResourceTypes` (`brapi-post_Crawl-browser-rendering-deprecated.1.rejectResourceTypes`; array\<any of\>, optional) — Block undesired requests that match the provided resource types, eg. 'image' or 'script'.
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
  - `render` (`brapi-post_Crawl-browser-rendering-deprecated.1.render`; boolean, optional) — Whether to render the page or fetch static content. True by default.
    - one of `true` · default: `true`
  - `root` (`brapi-post_Crawl-browser-rendering-deprecated.1.root`; string, optional)
  - `screenshotOptions` (`brapi-post_Crawl-browser-rendering-deprecated.1.screenshotOptions`; object, optional)
    - `captureBeyondViewport` (`brapi-post_Crawl-browser-rendering-deprecated.1.screenshotOptions.captureBeyondViewport`; boolean, optional)
    - `clip` (`brapi-post_Crawl-browser-rendering-deprecated.1.screenshotOptions.clip`; object, optional)
      - `height` (`brapi-post_Crawl-browser-rendering-deprecated.1.screenshotOptions.clip.height`; number, required)
      - `width` (`brapi-post_Crawl-browser-rendering-deprecated.1.screenshotOptions.clip.width`; number, required)
      - `x` (`brapi-post_Crawl-browser-rendering-deprecated.1.screenshotOptions.clip.x`; number, required)
      - `y` (`brapi-post_Crawl-browser-rendering-deprecated.1.screenshotOptions.clip.y`; number, required)
      - `scale` (`brapi-post_Crawl-browser-rendering-deprecated.1.screenshotOptions.clip.scale`; number, optional)
    - `fromSurface` (`brapi-post_Crawl-browser-rendering-deprecated.1.screenshotOptions.fromSurface`; boolean, optional)
    - `fullPage` (`brapi-post_Crawl-browser-rendering-deprecated.1.screenshotOptions.fullPage`; boolean, optional)
    - `omitBackground` (`brapi-post_Crawl-browser-rendering-deprecated.1.screenshotOptions.omitBackground`; boolean, optional)
    - `optimizeForSpeed` (`brapi-post_Crawl-browser-rendering-deprecated.1.screenshotOptions.optimizeForSpeed`; boolean, optional)
    - `quality` (`brapi-post_Crawl-browser-rendering-deprecated.1.screenshotOptions.quality`; number, optional)
    - `type` (`brapi-post_Crawl-browser-rendering-deprecated.1.screenshotOptions.type`; any of, optional)
      - default: `"png"`
      - any of the following:
        - `string`: one of `"png"`
        - `string`: one of `"jpeg"`
        - `string`: one of `"webp"`
  - `scrollPage` (`brapi-post_Crawl-browser-rendering-deprecated.1.scrollPage`; boolean, optional)
  - `selector` (`brapi-post_Crawl-browser-rendering-deprecated.1.selector`; string, optional)
  - `setExtraHTTPHeaders` (`brapi-post_Crawl-browser-rendering-deprecated.1.setExtraHTTPHeaders`; map of string, optional)
  - `setJavaScriptEnabled` (`brapi-post_Crawl-browser-rendering-deprecated.1.setJavaScriptEnabled`; boolean, optional)
  - `viewport` (`brapi-post_Crawl-browser-rendering-deprecated.1.viewport`; object, optional) — Check [options](https://pptr.dev/api/puppeteer.page.setviewport).
    - default: `{"height":1080,"width":1920}`
    - `height` (`brapi-post_Crawl-browser-rendering-deprecated.1.viewport.height`; number, required)
    - `width` (`brapi-post_Crawl-browser-rendering-deprecated.1.viewport.width`; number, required)
    - `deviceScaleFactor` (`brapi-post_Crawl-browser-rendering-deprecated.1.viewport.deviceScaleFactor`; number, optional)
    - `hasTouch` (`brapi-post_Crawl-browser-rendering-deprecated.1.viewport.hasTouch`; boolean, optional)
    - `isLandscape` (`brapi-post_Crawl-browser-rendering-deprecated.1.viewport.isLandscape`; boolean, optional)
    - `isMobile` (`brapi-post_Crawl-browser-rendering-deprecated.1.viewport.isMobile`; boolean, optional)
  - `waitForSelector` (`brapi-post_Crawl-browser-rendering-deprecated.1.waitForSelector`; object, optional) — Wait for the selector to appear in page. Check [options](https://pptr.dev/api/puppeteer.page.waitforselector).
    - `selector` (`brapi-post_Crawl-browser-rendering-deprecated.1.waitForSelector.selector`; string, required)
    - `hidden` (`brapi-post_Crawl-browser-rendering-deprecated.1.waitForSelector.hidden`; boolean, optional)
      - one of `true`
    - `timeout` (`brapi-post_Crawl-browser-rendering-deprecated.1.waitForSelector.timeout`; number, optional)
      - maximum: `120000`
    - `visible` (`brapi-post_Crawl-browser-rendering-deprecated.1.waitForSelector.visible`; boolean, optional)
      - one of `true`
  - `waitForTimeout` (`brapi-post_Crawl-browser-rendering-deprecated.1.waitForTimeout`; number, optional) — Waits for a specified timeout before continuing. Must be less than `actionTimeout`, which is 60000 ms when unset.
    - maximum: `120000`
- `object` (`brapi-post_Crawl-browser-rendering-deprecated.2`)
  - `render` (`brapi-post_Crawl-browser-rendering-deprecated.2.render`; boolean, required) — Whether to render the page or fetch static content. True by default.
    - one of `false`
  - `formats` (`brapi-post_Crawl-browser-rendering-deprecated.2.formats`; array of string, optional) — Formats to return. Default is `html`. `links` returns the links found on the page that the crawler can follow.
    - one of `"html"`, `"markdown"`, `"json"`, `"links"` · default: `["html"]`

## Example requests

### example1

```json
{
  "url": "https://www.example.com/"
}
```

## Code samples

### cf CLI

```cf
cf browser-run crawl create
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/browser-rendering/crawl \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"url":"https://www.example.com/"}'
```

## Responses

### 200

Returns the ID for the started crawl job.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": "string",
  "success": true
}
```

- `result` (`brapi-post_Crawl-browser-rendering-deprecated.response.200.result`; string, required) — Crawl job ID.
- `success` (`brapi-post_Crawl-browser-rendering-deprecated.response.200.success`; boolean, required) — Response status.
- `errors` (`brapi-post_Crawl-browser-rendering-deprecated.response.200.errors`; array of object, optional)
  - `code` (`brapi-post_Crawl-browser-rendering-deprecated.response.200.errors.code`; number, required) — Error code.
  - `message` (`brapi-post_Crawl-browser-rendering-deprecated.response.200.errors.message`; string, required) — Error message.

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

- `success` (`brapi-post_Crawl-browser-rendering-deprecated.response.400.success`; boolean, required) — Response status.
- `errors` (`brapi-post_Crawl-browser-rendering-deprecated.response.400.errors`; array of object, optional)
  - `code` (`brapi-post_Crawl-browser-rendering-deprecated.response.400.errors.code`; number, required) — Error code.
  - `message` (`brapi-post_Crawl-browser-rendering-deprecated.response.400.errors.message`; string, required) — Error message.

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

- `success` (`brapi-post_Crawl-browser-rendering-deprecated.response.413.success`; boolean, required) — Response status.
- `errors` (`brapi-post_Crawl-browser-rendering-deprecated.response.413.errors`; array of object, optional)
  - `code` (`brapi-post_Crawl-browser-rendering-deprecated.response.413.errors.code`; number, required) — Error code.
  - `message` (`brapi-post_Crawl-browser-rendering-deprecated.response.413.errors.message`; string, required) — Error message.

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

- `Retry-After` (`brapi-post_Crawl-browser-rendering-deprecated.response.429.header.Retry-After`; number, required) — Number of seconds to wait before retrying the request.
  - example: `60`

Body:

- `success` (`brapi-post_Crawl-browser-rendering-deprecated.response.429.success`; boolean, required) — Response status.
- `errors` (`brapi-post_Crawl-browser-rendering-deprecated.response.429.errors`; array of object, optional)
  - `code` (`brapi-post_Crawl-browser-rendering-deprecated.response.429.errors.code`; number, required) — Error code.
  - `message` (`brapi-post_Crawl-browser-rendering-deprecated.response.429.errors.message`; string, required) — Error message.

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

- `success` (`brapi-post_Crawl-browser-rendering-deprecated.response.500.success`; boolean, required) — Response status.
- `errors` (`brapi-post_Crawl-browser-rendering-deprecated.response.500.errors`; array of object, optional)
  - `code` (`brapi-post_Crawl-browser-rendering-deprecated.response.500.errors.code`; number, required) — Error code.
  - `message` (`brapi-post_Crawl-browser-rendering-deprecated.response.500.errors.message`; string, required) — Error message.


Source: https://docs.cf-api-docs.workers.dev/api/browser-run/crawl/methods/create-browser-rendering-deprecated/index.md
