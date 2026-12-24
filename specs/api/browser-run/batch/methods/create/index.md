---
title: "Run a batch job over a list of URLs."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Run a batch job over a list of URLs.

Path: API Reference › Browser Run › Batch

`POST /accounts/{account_id}/browser-run/batch`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/browser-run/batch`

Starts an asynchronous batch job that renders each supplied URL and returns the requested formats.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`brapi-post_Batch.path.account_id`; string, required) — Account ID.

## Request body

_Required._

- `formats` (`brapi-post_Batch.formats`; array of string, required) — Formats to return for every URL.
  - one of `"html"`, `"markdown"`, `"json"`, `"links"`, `"screenshot"`, `"pdf"`, `"scrape"`, `"accessibilityTree"`
- `urls` (`brapi-post_Batch.urls`; array of object, required) — List of URLs to process.
  - `url` (`brapi-post_Batch.urls.url`; string, required) — HTTP or HTTPS URL to process.
    - minLength: `1`
  - `id` (`brapi-post_Batch.urls.id`; string, optional) — Optional caller-defined unique identifier for this entry.
    - maxLength: `256` · minLength: `1`
  - `maxAge` (`brapi-post_Batch.urls.maxAge`; integer, optional) — Overrides the job's maxAge for this URL, in seconds (0 to 604800).
    - maximum: `604800` · minimum: `0`
  - `options` (`brapi-post_Batch.urls.options`; object, optional) — Optional per-URL overrides for job options. Set a field to null to clear an inherited job option.
    - `actionTimeout` (`brapi-post_Batch.urls.options.actionTimeout`; number, optional, nullable) — The maximum duration allowed for the browser action to complete after the page has loaded (such as taking screenshots, extracting content, or generating PDFs). If this time limit is exceeded, the action stops and returns a timeout error.
      - maximum: `120000`
    - `addScriptTag` (`brapi-post_Batch.urls.options.addScriptTag`; array of object, optional, nullable) — Adds a script element into the page with the desired URL or content.
      - `content` (`brapi-post_Batch.urls.options.addScriptTag.content`; string, optional)
      - `id` (`brapi-post_Batch.urls.options.addScriptTag.id`; string, optional)
      - `type` (`brapi-post_Batch.urls.options.addScriptTag.type`; string, optional)
      - `url` (`brapi-post_Batch.urls.options.addScriptTag.url`; string, optional)
        - format: `uri`
    - `addStyleTag` (`brapi-post_Batch.urls.options.addStyleTag`; array of object, optional, nullable) — Adds a `<link rel="stylesheet">` tag into the page with the desired URL or a `<style type="text/css">` tag with the content.
      - `content` (`brapi-post_Batch.urls.options.addStyleTag.content`; string, optional)
      - `url` (`brapi-post_Batch.urls.options.addStyleTag.url`; string, optional)
        - format: `uri`
    - `allowRequestPattern` (`brapi-post_Batch.urls.options.allowRequestPattern`; array of string, optional, nullable) — Only allow requests that match the provided regex patterns, eg. '/^.*\.(css)'. Reject rules are applied first.
    - `allowResourceTypes` (`brapi-post_Batch.urls.options.allowResourceTypes`; array\<any of\>, optional, nullable) — Only allow requests that match the provided resource types, eg. 'image' or 'script'. Reject rules are applied first.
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
    - `authenticate` (`brapi-post_Batch.urls.options.authenticate`; object, optional, nullable) — Provide credentials for HTTP authentication.
      - `password` (`brapi-post_Batch.urls.options.authenticate.password`; string, required)
        - minLength: `1`
      - `username` (`brapi-post_Batch.urls.options.authenticate.username`; string, required)
        - minLength: `1`
    - `bestAttempt` (`brapi-post_Batch.urls.options.bestAttempt`; boolean, optional, nullable) — Attempt to proceed when 'awaited' events fail or timeout.
    - `cookies` (`brapi-post_Batch.urls.options.cookies`; array of object, optional, nullable) — Check [options](https://pptr.dev/api/puppeteer.page.setcookie).
      - `name` (`brapi-post_Batch.urls.options.cookies.name`; string, required) — Cookie name.
      - `value` (`brapi-post_Batch.urls.options.cookies.value`; string, required)
      - `domain` (`brapi-post_Batch.urls.options.cookies.domain`; string, optional)
      - `expires` (`brapi-post_Batch.urls.options.cookies.expires`; number, optional)
      - `httpOnly` (`brapi-post_Batch.urls.options.cookies.httpOnly`; boolean, optional)
      - `partitionKey` (`brapi-post_Batch.urls.options.cookies.partitionKey`; string, optional)
      - `path` (`brapi-post_Batch.urls.options.cookies.path`; string, optional)
      - `priority` (`brapi-post_Batch.urls.options.cookies.priority`; any of, optional)
        - any of the following:
          - `string`: one of `"Low"`
          - `string`: one of `"Medium"`
          - `string`: one of `"High"`
      - `sameParty` (`brapi-post_Batch.urls.options.cookies.sameParty`; boolean, optional)
      - `sameSite` (`brapi-post_Batch.urls.options.cookies.sameSite`; any of, optional)
        - any of the following:
          - `string`: one of `"Strict"`
          - `string`: one of `"Lax"`
          - `string`: one of `"None"`
      - `secure` (`brapi-post_Batch.urls.options.cookies.secure`; boolean, optional)
      - `sourcePort` (`brapi-post_Batch.urls.options.cookies.sourcePort`; number, optional)
      - `sourceScheme` (`brapi-post_Batch.urls.options.cookies.sourceScheme`; any of, optional)
        - any of the following:
          - `string`: one of `"Unset"`
          - `string`: one of `"NonSecure"`
          - `string`: one of `"Secure"`
      - `url` (`brapi-post_Batch.urls.options.cookies.url`; string, optional)
    - `elements` (`brapi-post_Batch.urls.options.elements`; array of object, optional, nullable) — CSS selectors to extract when `formats` includes `scrape`.
      - `selector` (`brapi-post_Batch.urls.options.elements.selector`; string, required)
        - maxLength: `500` · minLength: `1`
    - `emulateMediaType` (`brapi-post_Batch.urls.options.emulateMediaType`; string, optional, nullable)
    - `gotoOptions` (`brapi-post_Batch.urls.options.gotoOptions`; object, optional, nullable) — Check [options](https://pptr.dev/api/puppeteer.gotooptions).
      - default: `{}`
      - `referer` (`brapi-post_Batch.urls.options.gotoOptions.referer`; string, optional)
      - `referrerPolicy` (`brapi-post_Batch.urls.options.gotoOptions.referrerPolicy`; string, optional)
      - `timeout` (`brapi-post_Batch.urls.options.gotoOptions.timeout`; number, optional)
        - maximum: `60000` · default: `30000`
      - `waitUntil` (`brapi-post_Batch.urls.options.gotoOptions.waitUntil`; any of, optional)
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
    - `interestingOnly` (`brapi-post_Batch.urls.options.interestingOnly`; boolean, optional, nullable)
    - `jsonOptions` (`brapi-post_Batch.urls.options.jsonOptions`; object, optional, nullable) — Options for JSON extraction.
      - `custom_ai` (`brapi-post_Batch.urls.options.jsonOptions.custom_ai`; array of object, optional) — Optional list of custom AI models to use for the request. The models will be tried in the order provided, and in case a model returns an error, the next one will be used as fallback.
        - `model` (`brapi-post_Batch.urls.options.jsonOptions.custom_ai.model`; string, required) — AI model to use for the request. Must be formed as `<provider>/<model_name>`, e.g. `workers-ai/@cf/meta/llama-3.3-70b-instruct-fp8-fast`.
        - `authorization` (`brapi-post_Batch.urls.options.jsonOptions.custom_ai.authorization`; string, optional) — Authorization token for the AI model: `Bearer <token>`. Not needed for workers-ai models.
      - `prompt` (`brapi-post_Batch.urls.options.jsonOptions.prompt`; string, optional)
      - `response_format` (`brapi-post_Batch.urls.options.jsonOptions.response_format`; object, optional)
        - `type` (`brapi-post_Batch.urls.options.jsonOptions.response_format.type`; string, required)
        - `json_schema` (`brapi-post_Batch.urls.options.jsonOptions.response_format.json_schema`; object, optional, nullable) — Schema for the response format. More information here: https://developers.cloudflare.com/workers-ai/json-mode/
    - `pdfOptions` (`brapi-post_Batch.urls.options.pdfOptions`; object, optional, nullable)
      - `displayHeaderFooter` (`brapi-post_Batch.urls.options.pdfOptions.displayHeaderFooter`; boolean, optional) — Whether to show the header and footer.
        - default: `false`
      - `footerTemplate` (`brapi-post_Batch.urls.options.pdfOptions.footerTemplate`; string, optional) — HTML template for the print footer.
      - `format` (`brapi-post_Batch.urls.options.pdfOptions.format`; string, optional) — Paper format. Takes priority over width and height if set.
        - one of `"letter"`, `"legal"`, `"tabloid"`, `"ledger"`, `"a0"`, `"a1"`, `"a2"`, `"a3"`, `"a4"`, `"a5"`, `"a6"` · default: `"letter"`
      - `headerTemplate` (`brapi-post_Batch.urls.options.pdfOptions.headerTemplate`; string, optional) — HTML template for the print header.
      - `height` (`brapi-post_Batch.urls.options.pdfOptions.height`; any of, optional) — Sets the height of paper. Can be a number or string with unit.
        - any of the following: `string`, `number`
      - `landscape` (`brapi-post_Batch.urls.options.pdfOptions.landscape`; boolean, optional) — Whether to print in landscape orientation.
        - default: `false`
      - `margin` (`brapi-post_Batch.urls.options.pdfOptions.margin`; object, optional) — Set the PDF margins. Useful when setting header and footer.
        - `bottom` (`brapi-post_Batch.urls.options.pdfOptions.margin.bottom`; any of, optional)
          - any of the following: `string`, `number`
        - `left` (`brapi-post_Batch.urls.options.pdfOptions.margin.left`; any of, optional)
          - any of the following: `string`, `number`
        - `right` (`brapi-post_Batch.urls.options.pdfOptions.margin.right`; any of, optional)
          - any of the following: `string`, `number`
        - `top` (`brapi-post_Batch.urls.options.pdfOptions.margin.top`; any of, optional)
          - any of the following: `string`, `number`
      - `omitBackground` (`brapi-post_Batch.urls.options.pdfOptions.omitBackground`; boolean, optional) — Hides default white background and allows generating pdfs with transparency.
        - default: `false`
      - `outline` (`brapi-post_Batch.urls.options.pdfOptions.outline`; boolean, optional) — Generate document outline.
        - default: `false`
      - `pageRanges` (`brapi-post_Batch.urls.options.pdfOptions.pageRanges`; string, optional) — Paper ranges to print, e.g. '1-5, 8, 11-13'.
      - `preferCSSPageSize` (`brapi-post_Batch.urls.options.pdfOptions.preferCSSPageSize`; boolean, optional) — Give CSS @page size priority over other size declarations.
        - default: `false`
      - `printBackground` (`brapi-post_Batch.urls.options.pdfOptions.printBackground`; boolean, optional) — Set to true to print background graphics.
        - default: `false`
      - `scale` (`brapi-post_Batch.urls.options.pdfOptions.scale`; number, optional) — Scales the rendering of the web page. Amount must be between 0.1 and 2.
        - maximum: `2` · minimum: `0.1` · default: `1`
      - `tagged` (`brapi-post_Batch.urls.options.pdfOptions.tagged`; boolean, optional) — Generate tagged (accessible) PDF.
        - default: `true`
      - `timeout` (`brapi-post_Batch.urls.options.pdfOptions.timeout`; number, optional) — Timeout in milliseconds.
        - default: `30000`
      - `width` (`brapi-post_Batch.urls.options.pdfOptions.width`; any of, optional) — Sets the width of paper. Can be a number or string with unit.
        - any of the following: `string`, `number`
    - `rejectRequestPattern` (`brapi-post_Batch.urls.options.rejectRequestPattern`; array of string, optional, nullable) — Block undesired requests that match the provided regex patterns, eg. '/^.*\.(css)'.
    - `rejectResourceTypes` (`brapi-post_Batch.urls.options.rejectResourceTypes`; array\<any of\>, optional, nullable) — Block undesired requests that match the provided resource types, eg. 'image' or 'script'.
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
    - `root` (`brapi-post_Batch.urls.options.root`; string, optional, nullable)
    - `screenshotOptions` (`brapi-post_Batch.urls.options.screenshotOptions`; object, optional, nullable)
      - `captureBeyondViewport` (`brapi-post_Batch.urls.options.screenshotOptions.captureBeyondViewport`; boolean, optional)
      - `clip` (`brapi-post_Batch.urls.options.screenshotOptions.clip`; object, optional)
        - `height` (`brapi-post_Batch.urls.options.screenshotOptions.clip.height`; number, required)
        - `width` (`brapi-post_Batch.urls.options.screenshotOptions.clip.width`; number, required)
        - `x` (`brapi-post_Batch.urls.options.screenshotOptions.clip.x`; number, required)
        - `y` (`brapi-post_Batch.urls.options.screenshotOptions.clip.y`; number, required)
        - `scale` (`brapi-post_Batch.urls.options.screenshotOptions.clip.scale`; number, optional)
      - `fromSurface` (`brapi-post_Batch.urls.options.screenshotOptions.fromSurface`; boolean, optional)
      - `fullPage` (`brapi-post_Batch.urls.options.screenshotOptions.fullPage`; boolean, optional)
      - `omitBackground` (`brapi-post_Batch.urls.options.screenshotOptions.omitBackground`; boolean, optional)
      - `optimizeForSpeed` (`brapi-post_Batch.urls.options.screenshotOptions.optimizeForSpeed`; boolean, optional)
      - `quality` (`brapi-post_Batch.urls.options.screenshotOptions.quality`; number, optional)
      - `type` (`brapi-post_Batch.urls.options.screenshotOptions.type`; any of, optional)
        - default: `"png"`
        - any of the following:
          - `string`: one of `"png"`
          - `string`: one of `"jpeg"`
          - `string`: one of `"webp"`
    - `scrollPage` (`brapi-post_Batch.urls.options.scrollPage`; boolean, optional, nullable)
    - `selector` (`brapi-post_Batch.urls.options.selector`; string, optional, nullable)
    - `setExtraHTTPHeaders` (`brapi-post_Batch.urls.options.setExtraHTTPHeaders`; map of string, optional, nullable)
    - `setJavaScriptEnabled` (`brapi-post_Batch.urls.options.setJavaScriptEnabled`; boolean, optional, nullable)
    - `viewport` (`brapi-post_Batch.urls.options.viewport`; object, optional, nullable) — Check [options](https://pptr.dev/api/puppeteer.page.setviewport).
      - default: `{"height":1080,"width":1920}`
      - `height` (`brapi-post_Batch.urls.options.viewport.height`; number, required)
      - `width` (`brapi-post_Batch.urls.options.viewport.width`; number, required)
      - `deviceScaleFactor` (`brapi-post_Batch.urls.options.viewport.deviceScaleFactor`; number, optional)
      - `hasTouch` (`brapi-post_Batch.urls.options.viewport.hasTouch`; boolean, optional)
      - `isLandscape` (`brapi-post_Batch.urls.options.viewport.isLandscape`; boolean, optional)
      - `isMobile` (`brapi-post_Batch.urls.options.viewport.isMobile`; boolean, optional)
    - `waitForSelector` (`brapi-post_Batch.urls.options.waitForSelector`; object, optional, nullable) — Wait for the selector to appear in page. Check [options](https://pptr.dev/api/puppeteer.page.waitforselector).
      - `selector` (`brapi-post_Batch.urls.options.waitForSelector.selector`; string, required)
      - `hidden` (`brapi-post_Batch.urls.options.waitForSelector.hidden`; boolean, optional)
        - one of `true`
      - `timeout` (`brapi-post_Batch.urls.options.waitForSelector.timeout`; number, optional)
        - maximum: `120000`
      - `visible` (`brapi-post_Batch.urls.options.waitForSelector.visible`; boolean, optional)
        - one of `true`
    - `waitForTimeout` (`brapi-post_Batch.urls.options.waitForTimeout`; number, optional, nullable) — Waits for a specified timeout before continuing. Must be less than `actionTimeout`, which is 60000 ms when unset.
      - maximum: `120000`
- `browser` (`brapi-post_Batch.browser`; string, optional) — Rendering backend for this batch job. Set to `kitesurf` to use Kitesurf (beta).
  - one of `"kitesurf"`
- `contentUse` (`brapi-post_Batch.contentUse`; any of, optional) — Intended content use level to respect the `use` Content-Signal directive in robots.txt. Levels (least to most permissive): 'reference', 'full'. A URL is disallowed when the publisher's declared `use` level is lower than this intent. Learn more: https://contentsignals.org/. Default: 'full'.
  - default: `"full"`
  - any of the following:
    - `string`: one of `"reference"`
    - `string`: one of `"full"`
- `crawlPurposes` (`brapi-post_Batch.crawlPurposes`; array\<any of\>, optional) — List of crawl purposes to respect Content-Signal directives in robots.txt. Allowed values: 'search', 'ai-input', 'ai-train'. Learn more: https://contentsignals.org/. Default: ['search', 'ai-input', 'ai-train'].
  - default: `["search","ai-input","ai-train"]`
  - any of the following:
    - `string`: one of `"search"`
    - `string`: one of `"ai-input"`
    - `string`: one of `"ai-train"`
- `maxAge` (`brapi-post_Batch.maxAge`; integer, optional) — Oldest cached result to accept, in seconds (0 to 604800). Default is 3600.
  - maximum: `604800` · minimum: `0` · default: `3600`
- `options` (`brapi-post_Batch.options`; object, optional) — Format and page options shared by all URLs.
  - `actionTimeout` (`brapi-post_Batch.options.actionTimeout`; number, optional) — The maximum duration allowed for the browser action to complete after the page has loaded (such as taking screenshots, extracting content, or generating PDFs). If this time limit is exceeded, the action stops and returns a timeout error.
    - maximum: `120000`
  - `addScriptTag` (`brapi-post_Batch.options.addScriptTag`; array of object, optional) — Adds a script element into the page with the desired URL or content.
    - `content` (`brapi-post_Batch.options.addScriptTag.content`; string, optional)
    - `id` (`brapi-post_Batch.options.addScriptTag.id`; string, optional)
    - `type` (`brapi-post_Batch.options.addScriptTag.type`; string, optional)
    - `url` (`brapi-post_Batch.options.addScriptTag.url`; string, optional)
      - format: `uri`
  - `addStyleTag` (`brapi-post_Batch.options.addStyleTag`; array of object, optional) — Adds a `<link rel="stylesheet">` tag into the page with the desired URL or a `<style type="text/css">` tag with the content.
    - `content` (`brapi-post_Batch.options.addStyleTag.content`; string, optional)
    - `url` (`brapi-post_Batch.options.addStyleTag.url`; string, optional)
      - format: `uri`
  - `allowRequestPattern` (`brapi-post_Batch.options.allowRequestPattern`; array of string, optional) — Only allow requests that match the provided regex patterns, eg. '/^.*\.(css)'. Reject rules are applied first.
  - `allowResourceTypes` (`brapi-post_Batch.options.allowResourceTypes`; array\<any of\>, optional) — Only allow requests that match the provided resource types, eg. 'image' or 'script'. Reject rules are applied first.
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
  - `authenticate` (`brapi-post_Batch.options.authenticate`; object, optional) — Provide credentials for HTTP authentication.
    - `password` (`brapi-post_Batch.options.authenticate.password`; string, required)
      - minLength: `1`
    - `username` (`brapi-post_Batch.options.authenticate.username`; string, required)
      - minLength: `1`
  - `bestAttempt` (`brapi-post_Batch.options.bestAttempt`; boolean, optional) — Attempt to proceed when 'awaited' events fail or timeout.
  - `cookies` (`brapi-post_Batch.options.cookies`; array of object, optional) — Check [options](https://pptr.dev/api/puppeteer.page.setcookie).
    - `name` (`brapi-post_Batch.options.cookies.name`; string, required) — Cookie name.
    - `value` (`brapi-post_Batch.options.cookies.value`; string, required)
    - `domain` (`brapi-post_Batch.options.cookies.domain`; string, optional)
    - `expires` (`brapi-post_Batch.options.cookies.expires`; number, optional)
    - `httpOnly` (`brapi-post_Batch.options.cookies.httpOnly`; boolean, optional)
    - `partitionKey` (`brapi-post_Batch.options.cookies.partitionKey`; string, optional)
    - `path` (`brapi-post_Batch.options.cookies.path`; string, optional)
    - `priority` (`brapi-post_Batch.options.cookies.priority`; any of, optional)
      - any of the following:
        - `string`: one of `"Low"`
        - `string`: one of `"Medium"`
        - `string`: one of `"High"`
    - `sameParty` (`brapi-post_Batch.options.cookies.sameParty`; boolean, optional)
    - `sameSite` (`brapi-post_Batch.options.cookies.sameSite`; any of, optional)
      - any of the following:
        - `string`: one of `"Strict"`
        - `string`: one of `"Lax"`
        - `string`: one of `"None"`
    - `secure` (`brapi-post_Batch.options.cookies.secure`; boolean, optional)
    - `sourcePort` (`brapi-post_Batch.options.cookies.sourcePort`; number, optional)
    - `sourceScheme` (`brapi-post_Batch.options.cookies.sourceScheme`; any of, optional)
      - any of the following:
        - `string`: one of `"Unset"`
        - `string`: one of `"NonSecure"`
        - `string`: one of `"Secure"`
    - `url` (`brapi-post_Batch.options.cookies.url`; string, optional)
  - `elements` (`brapi-post_Batch.options.elements`; array of object, optional) — CSS selectors to extract when `formats` includes `scrape`.
    - `selector` (`brapi-post_Batch.options.elements.selector`; string, required)
      - maxLength: `500` · minLength: `1`
  - `emulateMediaType` (`brapi-post_Batch.options.emulateMediaType`; string, optional)
  - `gotoOptions` (`brapi-post_Batch.options.gotoOptions`; object, optional) — Check [options](https://pptr.dev/api/puppeteer.gotooptions).
    - default: `{}`
    - `referer` (`brapi-post_Batch.options.gotoOptions.referer`; string, optional)
    - `referrerPolicy` (`brapi-post_Batch.options.gotoOptions.referrerPolicy`; string, optional)
    - `timeout` (`brapi-post_Batch.options.gotoOptions.timeout`; number, optional)
      - maximum: `60000` · default: `30000`
    - `waitUntil` (`brapi-post_Batch.options.gotoOptions.waitUntil`; any of, optional)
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
  - `interestingOnly` (`brapi-post_Batch.options.interestingOnly`; boolean, optional)
  - `jsonOptions` (`brapi-post_Batch.options.jsonOptions`; object, optional) — Options for JSON extraction.
    - `custom_ai` (`brapi-post_Batch.options.jsonOptions.custom_ai`; array of object, optional) — Optional list of custom AI models to use for the request. The models will be tried in the order provided, and in case a model returns an error, the next one will be used as fallback.
      - `model` (`brapi-post_Batch.options.jsonOptions.custom_ai.model`; string, required) — AI model to use for the request. Must be formed as `<provider>/<model_name>`, e.g. `workers-ai/@cf/meta/llama-3.3-70b-instruct-fp8-fast`.
      - `authorization` (`brapi-post_Batch.options.jsonOptions.custom_ai.authorization`; string, optional) — Authorization token for the AI model: `Bearer <token>`. Not needed for workers-ai models.
    - `prompt` (`brapi-post_Batch.options.jsonOptions.prompt`; string, optional)
    - `response_format` (`brapi-post_Batch.options.jsonOptions.response_format`; object, optional)
      - `type` (`brapi-post_Batch.options.jsonOptions.response_format.type`; string, required)
      - `json_schema` (`brapi-post_Batch.options.jsonOptions.response_format.json_schema`; object, optional, nullable) — Schema for the response format. More information here: https://developers.cloudflare.com/workers-ai/json-mode/
  - `pdfOptions` (`brapi-post_Batch.options.pdfOptions`; object, optional)
    - `displayHeaderFooter` (`brapi-post_Batch.options.pdfOptions.displayHeaderFooter`; boolean, optional) — Whether to show the header and footer.
      - default: `false`
    - `footerTemplate` (`brapi-post_Batch.options.pdfOptions.footerTemplate`; string, optional) — HTML template for the print footer.
    - `format` (`brapi-post_Batch.options.pdfOptions.format`; string, optional) — Paper format. Takes priority over width and height if set.
      - one of `"letter"`, `"legal"`, `"tabloid"`, `"ledger"`, `"a0"`, `"a1"`, `"a2"`, `"a3"`, `"a4"`, `"a5"`, `"a6"` · default: `"letter"`
    - `headerTemplate` (`brapi-post_Batch.options.pdfOptions.headerTemplate`; string, optional) — HTML template for the print header.
    - `height` (`brapi-post_Batch.options.pdfOptions.height`; any of, optional) — Sets the height of paper. Can be a number or string with unit.
      - any of the following: `string`, `number`
    - `landscape` (`brapi-post_Batch.options.pdfOptions.landscape`; boolean, optional) — Whether to print in landscape orientation.
      - default: `false`
    - `margin` (`brapi-post_Batch.options.pdfOptions.margin`; object, optional) — Set the PDF margins. Useful when setting header and footer.
      - `bottom` (`brapi-post_Batch.options.pdfOptions.margin.bottom`; any of, optional)
        - any of the following: `string`, `number`
      - `left` (`brapi-post_Batch.options.pdfOptions.margin.left`; any of, optional)
        - any of the following: `string`, `number`
      - `right` (`brapi-post_Batch.options.pdfOptions.margin.right`; any of, optional)
        - any of the following: `string`, `number`
      - `top` (`brapi-post_Batch.options.pdfOptions.margin.top`; any of, optional)
        - any of the following: `string`, `number`
    - `omitBackground` (`brapi-post_Batch.options.pdfOptions.omitBackground`; boolean, optional) — Hides default white background and allows generating pdfs with transparency.
      - default: `false`
    - `outline` (`brapi-post_Batch.options.pdfOptions.outline`; boolean, optional) — Generate document outline.
      - default: `false`
    - `pageRanges` (`brapi-post_Batch.options.pdfOptions.pageRanges`; string, optional) — Paper ranges to print, e.g. '1-5, 8, 11-13'.
    - `preferCSSPageSize` (`brapi-post_Batch.options.pdfOptions.preferCSSPageSize`; boolean, optional) — Give CSS @page size priority over other size declarations.
      - default: `false`
    - `printBackground` (`brapi-post_Batch.options.pdfOptions.printBackground`; boolean, optional) — Set to true to print background graphics.
      - default: `false`
    - `scale` (`brapi-post_Batch.options.pdfOptions.scale`; number, optional) — Scales the rendering of the web page. Amount must be between 0.1 and 2.
      - maximum: `2` · minimum: `0.1` · default: `1`
    - `tagged` (`brapi-post_Batch.options.pdfOptions.tagged`; boolean, optional) — Generate tagged (accessible) PDF.
      - default: `true`
    - `timeout` (`brapi-post_Batch.options.pdfOptions.timeout`; number, optional) — Timeout in milliseconds.
      - default: `30000`
    - `width` (`brapi-post_Batch.options.pdfOptions.width`; any of, optional) — Sets the width of paper. Can be a number or string with unit.
      - any of the following: `string`, `number`
  - `rejectRequestPattern` (`brapi-post_Batch.options.rejectRequestPattern`; array of string, optional) — Block undesired requests that match the provided regex patterns, eg. '/^.*\.(css)'.
  - `rejectResourceTypes` (`brapi-post_Batch.options.rejectResourceTypes`; array\<any of\>, optional) — Block undesired requests that match the provided resource types, eg. 'image' or 'script'.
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
  - `root` (`brapi-post_Batch.options.root`; string, optional)
  - `screenshotOptions` (`brapi-post_Batch.options.screenshotOptions`; object, optional)
    - `captureBeyondViewport` (`brapi-post_Batch.options.screenshotOptions.captureBeyondViewport`; boolean, optional)
    - `clip` (`brapi-post_Batch.options.screenshotOptions.clip`; object, optional)
      - `height` (`brapi-post_Batch.options.screenshotOptions.clip.height`; number, required)
      - `width` (`brapi-post_Batch.options.screenshotOptions.clip.width`; number, required)
      - `x` (`brapi-post_Batch.options.screenshotOptions.clip.x`; number, required)
      - `y` (`brapi-post_Batch.options.screenshotOptions.clip.y`; number, required)
      - `scale` (`brapi-post_Batch.options.screenshotOptions.clip.scale`; number, optional)
    - `fromSurface` (`brapi-post_Batch.options.screenshotOptions.fromSurface`; boolean, optional)
    - `fullPage` (`brapi-post_Batch.options.screenshotOptions.fullPage`; boolean, optional)
    - `omitBackground` (`brapi-post_Batch.options.screenshotOptions.omitBackground`; boolean, optional)
    - `optimizeForSpeed` (`brapi-post_Batch.options.screenshotOptions.optimizeForSpeed`; boolean, optional)
    - `quality` (`brapi-post_Batch.options.screenshotOptions.quality`; number, optional)
    - `type` (`brapi-post_Batch.options.screenshotOptions.type`; any of, optional)
      - default: `"png"`
      - any of the following:
        - `string`: one of `"png"`
        - `string`: one of `"jpeg"`
        - `string`: one of `"webp"`
  - `scrollPage` (`brapi-post_Batch.options.scrollPage`; boolean, optional)
  - `selector` (`brapi-post_Batch.options.selector`; string, optional)
  - `setExtraHTTPHeaders` (`brapi-post_Batch.options.setExtraHTTPHeaders`; map of string, optional)
  - `setJavaScriptEnabled` (`brapi-post_Batch.options.setJavaScriptEnabled`; boolean, optional)
  - `viewport` (`brapi-post_Batch.options.viewport`; object, optional) — Check [options](https://pptr.dev/api/puppeteer.page.setviewport).
    - default: `{"height":1080,"width":1920}`
    - `height` (`brapi-post_Batch.options.viewport.height`; number, required)
    - `width` (`brapi-post_Batch.options.viewport.width`; number, required)
    - `deviceScaleFactor` (`brapi-post_Batch.options.viewport.deviceScaleFactor`; number, optional)
    - `hasTouch` (`brapi-post_Batch.options.viewport.hasTouch`; boolean, optional)
    - `isLandscape` (`brapi-post_Batch.options.viewport.isLandscape`; boolean, optional)
    - `isMobile` (`brapi-post_Batch.options.viewport.isMobile`; boolean, optional)
  - `waitForSelector` (`brapi-post_Batch.options.waitForSelector`; object, optional) — Wait for the selector to appear in page. Check [options](https://pptr.dev/api/puppeteer.page.waitforselector).
    - `selector` (`brapi-post_Batch.options.waitForSelector.selector`; string, required)
    - `hidden` (`brapi-post_Batch.options.waitForSelector.hidden`; boolean, optional)
      - one of `true`
    - `timeout` (`brapi-post_Batch.options.waitForSelector.timeout`; number, optional)
      - maximum: `120000`
    - `visible` (`brapi-post_Batch.options.waitForSelector.visible`; boolean, optional)
      - one of `true`
  - `waitForTimeout` (`brapi-post_Batch.options.waitForTimeout`; number, optional) — Waits for a specified timeout before continuing. Must be less than `actionTimeout`, which is 60000 ms when unset.
    - maximum: `120000`

## Example request

```json
{
  "browser": "kitesurf",
  "contentUse": "full",
  "crawlPurposes": [
    "search",
    "ai-input",
    "ai-train"
  ],
  "formats": [
    "html"
  ],
  "maxAge": 3600,
  "options": {
    "actionTimeout": 120000,
    "addScriptTag": [
      {
        "content": "string",
        "id": "string",
        "type": "string",
        "url": "http://example.com"
      }
    ],
    "addStyleTag": [
      {
        "content": "string",
        "url": "http://example.com"
      }
    ],
    "allowRequestPattern": [
      "string"
    ],
    "allowResourceTypes": [
      "document"
    ],
    "authenticate": {
      "password": "string",
      "username": "string"
    },
    "bestAttempt": true,
    "cookies": [
      {
        "domain": "string",
        "expires": 0,
        "httpOnly": true,
        "name": "string",
        "partitionKey": "string",
        "path": "string",
        "priority": "Low",
        "sameParty": true,
        "sameSite": "Strict",
        "secure": true,
        "sourcePort": 0,
        "sourceScheme": "Unset",
        "url": "string",
        "value": "string"
      }
    ],
    "elements": [
      {
        "selector": "string"
      }
    ],
    "emulateMediaType": "string",
    "gotoOptions": {},
    "interestingOnly": true,
    "jsonOptions": {
      "custom_ai": [
        {
          "authorization": "string",
          "model": "string"
        }
      ],
      "prompt": "string",
      "response_format": {
        "json_schema": {},
        "type": "string"
      }
    },
    "pdfOptions": {
      "displayHeaderFooter": false,
      "footerTemplate": "string",
      "format": "letter",
      "headerTemplate": "string",
      "height": "string",
      "landscape": false,
      "margin": {
        "bottom": "string",
        "left": "string",
        "right": "string",
        "top": "string"
      },
      "omitBackground": false,
      "outline": false,
      "pageRanges": "string",
      "preferCSSPageSize": false,
      "printBackground": false,
      "scale": 1,
      "tagged": true,
      "timeout": 30000,
      "width": "string"
    },
    "rejectRequestPattern": [
      "string"
    ],
    "rejectResourceTypes": [
      "document"
    ],
    "root": "string",
    "screenshotOptions": {
      "captureBeyondViewport": true,
      "clip": {
        "height": 0,
        "scale": 0,
        "width": 0,
        "x": 0,
        "y": 0
      },
      "fromSurface": true,
      "fullPage": true,
      "omitBackground": true,
      "optimizeForSpeed": true,
      "quality": 0,
      "type": "png"
    },
    "scrollPage": true,
    "selector": "string",
    "setExtraHTTPHeaders": {
      "property1": "string",
      "property2": "string"
    },
    "setJavaScriptEnabled": true,
    "viewport": {
      "height": 1080,
      "width": 1920
    },
    "waitForSelector": {
      "hidden": true,
      "selector": "string",
      "timeout": 120000,
      "visible": true
    },
    "waitForTimeout": 120000
  },
  "urls": [
    {
      "id": "string",
      "maxAge": 604800,
      "options": {
        "actionTimeout": 120000,
        "addScriptTag": [
          {
            "content": "string",
            "id": "string",
            "type": "string",
            "url": "http://example.com"
          }
        ],
        "addStyleTag": [
          {
            "content": "string",
            "url": "http://example.com"
          }
        ],
        "allowRequestPattern": [
          "string"
        ],
        "allowResourceTypes": [
          "document"
        ],
        "authenticate": {
          "password": "string",
          "username": "string"
        },
        "bestAttempt": true,
        "cookies": [
          {
            "domain": "string",
            "expires": 0,
            "httpOnly": true,
            "name": "string",
            "partitionKey": "string",
            "path": "string",
            "priority": "Low",
            "sameParty": true,
            "sameSite": "Strict",
            "secure": true,
            "sourcePort": 0,
            "sourceScheme": "Unset",
            "url": "string",
            "value": "string"
          }
        ],
        "elements": [
          {
            "selector": "string"
          }
        ],
        "emulateMediaType": "string",
        "gotoOptions": {},
        "interestingOnly": true,
        "jsonOptions": {
          "custom_ai": [
            {
              "authorization": "string",
              "model": "string"
            }
          ],
          "prompt": "string",
          "response_format": {
            "json_schema": {},
            "type": "string"
          }
        },
        "pdfOptions": {
          "displayHeaderFooter": false,
          "footerTemplate": "string",
          "format": "letter",
          "headerTemplate": "string",
          "height": "string",
          "landscape": false,
          "margin": {
            "bottom": "string",
            "left": "string",
            "right": "string",
            "top": "string"
          },
          "omitBackground": false,
          "outline": false,
          "pageRanges": "string",
          "preferCSSPageSize": false,
          "printBackground": false,
          "scale": 1,
          "tagged": true,
          "timeout": 30000,
          "width": "string"
        },
        "rejectRequestPattern": [
          "string"
        ],
        "rejectResourceTypes": [
          "document"
        ],
        "root": "string",
        "screenshotOptions": {
          "captureBeyondViewport": true,
          "clip": {
            "height": 0,
            "scale": 0,
            "width": 0,
            "x": 0,
            "y": 0
          },
          "fromSurface": true,
          "fullPage": true,
          "omitBackground": true,
          "optimizeForSpeed": true,
          "quality": 0,
          "type": "png"
        },
        "scrollPage": true,
        "selector": "string",
        "setExtraHTTPHeaders": {
          "property1": "string",
          "property2": "string"
        },
        "setJavaScriptEnabled": true,
        "viewport": {
          "height": 1080,
          "width": 1920
        },
        "waitForSelector": {
          "hidden": true,
          "selector": "string",
          "timeout": 120000,
          "visible": true
        },
        "waitForTimeout": 120000
      },
      "url": "string"
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf browser-run batch create \
    --formats <formats> \
    --urls <urls>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/browser-run/batch \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"formats":["html"],"urls":[{"url":"<url>"}]}'
```

## Responses

### 200

Returns the ID for the started batch job.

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

- `result` (`brapi-post_Batch.response.200.result`; string, required) — Batch job ID.
- `success` (`brapi-post_Batch.response.200.success`; boolean, required) — Response status.
- `errors` (`brapi-post_Batch.response.200.errors`; array of object, optional)
  - `code` (`brapi-post_Batch.response.200.errors.code`; number, required) — Error code.
  - `message` (`brapi-post_Batch.response.200.errors.message`; string, required) — Error message.

### 400

The request contains validation errors or malformed JSON.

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

- `success` (`brapi-post_Batch.response.400.success`; boolean, required) — Response status.
- `errors` (`brapi-post_Batch.response.400.errors`; array of object, optional)
  - `code` (`brapi-post_Batch.response.400.errors.code`; number, required) — Error code.
  - `message` (`brapi-post_Batch.response.400.errors.message`; string, required) — Error message.

### 413

The request body exceeds the 10 MiB limit.

#### Example

```json
{
  "errors": [
    {
      "code": 1006,
      "message": "Request body exceeds 10 MiB limit"
    }
  ],
  "success": false
}
```

- `success` (`brapi-post_Batch.response.413.success`; boolean, required) — Response status.
- `errors` (`brapi-post_Batch.response.413.errors`; array of object, optional)
  - `code` (`brapi-post_Batch.response.413.errors.code`; number, required) — Error code.
  - `message` (`brapi-post_Batch.response.413.errors.message`; string, required) — Error message.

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

- `Retry-After` (`brapi-post_Batch.response.429.header.Retry-After`; number, required) — Number of seconds to wait before retrying the request.
  - example: `60`

Body:

- `success` (`brapi-post_Batch.response.429.success`; boolean, required) — Response status.
- `errors` (`brapi-post_Batch.response.429.errors`; array of object, optional)
  - `code` (`brapi-post_Batch.response.429.errors.code`; number, required) — Error code.
  - `message` (`brapi-post_Batch.response.429.errors.message`; string, required) — Error message.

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

- `success` (`brapi-post_Batch.response.500.success`; boolean, required) — Response status.
- `errors` (`brapi-post_Batch.response.500.errors`; array of object, optional)
  - `code` (`brapi-post_Batch.response.500.errors.code`; number, required) — Error code.
  - `message` (`brapi-post_Batch.response.500.errors.message`; string, required) — Error message.


Source: https://docs.cf-api-docs.workers.dev/api/browser-run/batch/methods/create/index.md
