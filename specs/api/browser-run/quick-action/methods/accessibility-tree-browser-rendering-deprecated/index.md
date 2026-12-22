---
title: "Get accessibility tree page"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get accessibility tree page

> **Deprecated.**

Path: API Reference › Browser Run › Quick Action

`POST /accounts/{account_id}/browser-rendering/accessibilityTree`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/browser-rendering/accessibilityTree`

Returns the page's accessibility tree. Use `interestingOnly` to only return semantically meaningful nodes; use `root` to scope the tree to a CSS-selector-anchored subtree. Control page loading with `gotoOptions` and `waitFor*` options.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `Browser Run Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.path.account_id`; string, required) — Account ID.

## Query parameters

- `cacheTTL` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.query.cacheTTL`; number, optional) — Cache TTL default is 5s. Set to 0 to disable.
  - maximum: `86400` · minimum: `0` · default: `5`
- `browser` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.query.browser`; string, optional) — Rendering backend. Set to `kitesurf` to use Kitesurf (beta).
  - one of `"kitesurf"`

## Request body

_Required._

- `actionTimeout` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.actionTimeout`; number, optional) — The maximum duration allowed for the browser action to complete after the page has loaded (such as taking screenshots, extracting content, or generating PDFs). If this time limit is exceeded, the action stops and returns a timeout error.
  - maximum: `120000`
- `addScriptTag` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.addScriptTag`; array of object, optional) — Adds a script element into the page with the desired URL or content.
  - `content` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.addScriptTag.content`; string, optional)
  - `id` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.addScriptTag.id`; string, optional)
  - `type` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.addScriptTag.type`; string, optional)
  - `url` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.addScriptTag.url`; string, optional)
    - format: `uri`
- `addStyleTag` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.addStyleTag`; array of object, optional) — Adds a `<link rel="stylesheet">` tag into the page with the desired URL or a `<style type="text/css">` tag with the content.
  - `content` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.addStyleTag.content`; string, optional)
  - `url` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.addStyleTag.url`; string, optional)
    - format: `uri`
- `allowRequestPattern` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.allowRequestPattern`; array of string, optional) — Only allow requests that match the provided regex patterns, eg. '/^.*\.(css)'. Reject rules are applied first.
- `allowResourceTypes` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.allowResourceTypes`; array\<any of\>, optional) — Only allow requests that match the provided resource types, eg. 'image' or 'script'. Reject rules are applied first.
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
- `authenticate` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.authenticate`; object, optional) — Provide credentials for HTTP authentication.
  - `password` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.authenticate.password`; string, required)
    - minLength: `1`
  - `username` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.authenticate.username`; string, required)
    - minLength: `1`
- `bestAttempt` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.bestAttempt`; boolean, optional) — Attempt to proceed when 'awaited' events fail or timeout.
- `cookies` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.cookies`; array of object, optional) — Check [options](https://pptr.dev/api/puppeteer.page.setcookie).
  - `name` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.cookies.name`; string, required) — Cookie name.
  - `value` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.cookies.value`; string, required)
  - `domain` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.cookies.domain`; string, optional)
  - `expires` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.cookies.expires`; number, optional)
  - `httpOnly` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.cookies.httpOnly`; boolean, optional)
  - `partitionKey` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.cookies.partitionKey`; string, optional)
  - `path` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.cookies.path`; string, optional)
  - `priority` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.cookies.priority`; any of, optional)
    - any of the following:
      - `string`: one of `"Low"`
      - `string`: one of `"Medium"`
      - `string`: one of `"High"`
  - `sameParty` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.cookies.sameParty`; boolean, optional)
  - `sameSite` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.cookies.sameSite`; any of, optional)
    - any of the following:
      - `string`: one of `"Strict"`
      - `string`: one of `"Lax"`
      - `string`: one of `"None"`
  - `secure` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.cookies.secure`; boolean, optional)
  - `sourcePort` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.cookies.sourcePort`; number, optional)
  - `sourceScheme` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.cookies.sourceScheme`; any of, optional)
    - any of the following:
      - `string`: one of `"Unset"`
      - `string`: one of `"NonSecure"`
      - `string`: one of `"Secure"`
  - `url` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.cookies.url`; string, optional)
- `emulateMediaType` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.emulateMediaType`; string, optional)
- `gotoOptions` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.gotoOptions`; object, optional) — Check [options](https://pptr.dev/api/puppeteer.gotooptions).
  - default: `{}`
  - `referer` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.gotoOptions.referer`; string, optional)
  - `referrerPolicy` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.gotoOptions.referrerPolicy`; string, optional)
  - `timeout` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.gotoOptions.timeout`; number, optional)
    - maximum: `60000` · default: `30000`
  - `waitUntil` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.gotoOptions.waitUntil`; any of, optional)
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
- `html` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.html`; string, optional) — Set the content of the page, eg: `<h1>Hello World!!</h1>`. Either `html` or `url` must be set. The whole request body must not exceed 32 MiB.
  - minLength: `1` · example: `"<h1>Hello World!</h1>"`
- `interestingOnly` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.interestingOnly`; boolean, optional)
- `rejectRequestPattern` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.rejectRequestPattern`; array of string, optional) — Block undesired requests that match the provided regex patterns, eg. '/^.*\.(css)'.
- `rejectResourceTypes` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.rejectResourceTypes`; array\<any of\>, optional) — Block undesired requests that match the provided resource types, eg. 'image' or 'script'.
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
- `root` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.root`; string, optional)
- `setExtraHTTPHeaders` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.setExtraHTTPHeaders`; map of string, optional)
- `setJavaScriptEnabled` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.setJavaScriptEnabled`; boolean, optional)
- `url` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.url`; string, optional) — URL to navigate to, eg. `https://example.com`.
  - format: `uri` · example: `"https://example.com/"`
- `userAgent` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.userAgent`; string, optional)
  - default: `"Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/152.0.0.0 Safari/537.36"`
- `viewport` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.viewport`; object, optional) — Check [options](https://pptr.dev/api/puppeteer.page.setviewport).
  - default: `{"height":1080,"width":1920}`
  - `height` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.viewport.height`; number, required)
  - `width` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.viewport.width`; number, required)
  - `deviceScaleFactor` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.viewport.deviceScaleFactor`; number, optional)
  - `hasTouch` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.viewport.hasTouch`; boolean, optional)
  - `isLandscape` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.viewport.isLandscape`; boolean, optional)
  - `isMobile` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.viewport.isMobile`; boolean, optional)
- `waitForSelector` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.waitForSelector`; object, optional) — Wait for the selector to appear in page. Check [options](https://pptr.dev/api/puppeteer.page.waitforselector).
  - `selector` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.waitForSelector.selector`; string, required)
  - `hidden` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.waitForSelector.hidden`; boolean, optional)
    - one of `true`
  - `timeout` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.waitForSelector.timeout`; number, optional)
    - maximum: `120000`
  - `visible` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.waitForSelector.visible`; boolean, optional)
    - one of `true`
- `waitForTimeout` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.waitForTimeout`; number, optional) — Waits for a specified timeout before continuing. Must be less than `actionTimeout`, which is 60000 ms when unset.
  - maximum: `120000`

And one of the following:

- `object`
  - `url` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.1.url`; string, required)
  - `html` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.1.html`; string, optional)
- `object`
  - `html` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.2.html`; string, required)
  - `url` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.2.url`; string, optional)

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
cf browser-run quick-action accessibility-tree
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/browser-rendering/accessibilityTree \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"url":"https://www.example.com/"}'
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
    }
  },
  "success": true
}
```

- `meta` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.meta`; object, required)
  - `finalUrl` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.meta.finalUrl`; string, optional) — URL that served the response, after any redirects the browser followed.
  - `headers` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.meta.headers`; map of string, optional) — Origin response headers, lowercased. Repeated headers are joined with a newline. Credential and transport-only headers that do not survive rendering are omitted.
  - `redirectChain` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.meta.redirectChain`; array of object, optional) — HTTP redirects followed to reach `finalUrl`, oldest first. Omitted for direct navigation and for client-side redirects such as meta refresh. An empty array means redirects occurred but their intermediate responses could not be read.
    - `headers` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.meta.redirectChain.headers`; map of string, required) — Redirect response headers, including `location`.
    - `status` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.meta.redirectChain.status`; number, required) — HTTP status of the redirect.
    - `url` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.meta.redirectChain.url`; string, required) — URL that returned the redirect.
  - `status` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.meta.status`; number, optional) — HTTP status returned by the origin.
  - `title` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.meta.title`; string, optional) — Page title.
- `result` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result`; object, required)
  - `accessibilityTree` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree`; object, required, nullable) — Accessibility tree node
    - `role` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.role`; string, required)
    - `autocomplete` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.autocomplete`; string, optional)
    - `checked` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.checked`; one of, optional)
      - one of the following:
        - `boolean`
        - `string`: one of `"mixed"`
    - `children` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.children`; array of object, optional)
      - `role` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.children.role`; string, required)
      - `autocomplete` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.children.autocomplete`; string, optional)
      - `checked` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.children.checked`; one of, optional)
        - one of the following:
          - `boolean`
          - `string`: one of `"mixed"`
      - `children` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.children.children`; array of brapi\_SerializedAXNode, optional)
      - `description` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.children.description`; string, optional)
      - `disabled` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.children.disabled`; boolean, optional)
      - `expanded` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.children.expanded`; boolean, optional)
      - `focused` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.children.focused`; boolean, optional)
      - `haspopup` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.children.haspopup`; string, optional)
      - `invalid` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.children.invalid`; string, optional)
      - `keyshortcuts` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.children.keyshortcuts`; string, optional)
      - `level` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.children.level`; number, optional)
      - `modal` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.children.modal`; boolean, optional)
      - `multiline` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.children.multiline`; boolean, optional)
      - `multiselectable` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.children.multiselectable`; boolean, optional)
      - `name` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.children.name`; string, optional)
      - `orientation` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.children.orientation`; string, optional)
      - `pressed` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.children.pressed`; one of, optional)
        - one of the following:
          - `boolean`
          - `string`: one of `"mixed"`
      - `readonly` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.children.readonly`; boolean, optional)
      - `required` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.children.required`; boolean, optional)
      - `roledescription` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.children.roledescription`; string, optional)
      - `selected` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.children.selected`; boolean, optional)
      - `value` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.children.value`; one of, optional)
        - one of the following: `string`, `number`
      - `valuemax` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.children.valuemax`; number, optional)
      - `valuemin` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.children.valuemin`; number, optional)
      - `valuetext` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.children.valuetext`; string, optional)
    - `description` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.description`; string, optional)
    - `disabled` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.disabled`; boolean, optional)
    - `expanded` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.expanded`; boolean, optional)
    - `focused` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.focused`; boolean, optional)
    - `haspopup` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.haspopup`; string, optional)
    - `invalid` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.invalid`; string, optional)
    - `keyshortcuts` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.keyshortcuts`; string, optional)
    - `level` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.level`; number, optional)
    - `modal` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.modal`; boolean, optional)
    - `multiline` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.multiline`; boolean, optional)
    - `multiselectable` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.multiselectable`; boolean, optional)
    - `name` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.name`; string, optional)
    - `orientation` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.orientation`; string, optional)
    - `pressed` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.pressed`; one of, optional)
      - one of the following:
        - `boolean`
        - `string`: one of `"mixed"`
    - `readonly` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.readonly`; boolean, optional)
    - `required` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.required`; boolean, optional)
    - `roledescription` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.roledescription`; string, optional)
    - `selected` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.selected`; boolean, optional)
    - `value` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.value`; one of, optional)
      - one of the following: `string`, `number`
    - `valuemax` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.valuemax`; number, optional)
    - `valuemin` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.valuemin`; number, optional)
    - `valuetext` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.result.accessibilityTree.valuetext`; string, optional)
- `success` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.success`; boolean, required) — Response status.
- `errors` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.errors`; array of object, optional)
  - `code` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.errors.code`; number, required) — Error code.
  - `message` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.200.errors.message`; string, required) — Error message.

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

- `success` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.400.success`; boolean, required) — Response status.
- `errors` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.400.errors`; array of object, optional)
  - `code` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.400.errors.code`; number, required) — Error code.
  - `message` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.400.errors.message`; string, required) — Error message.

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

- `success` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.413.success`; boolean, required) — Response status.
- `errors` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.413.errors`; array of object, optional)
  - `code` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.413.errors.code`; number, required) — Error code.
  - `message` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.413.errors.message`; string, required) — Error message.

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

- `success` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.422.success`; boolean, required) — Response status.
- `errors` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.422.errors`; array of object, optional)
  - `code` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.422.errors.code`; number, required) — Error code.
  - `message` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.422.errors.message`; string, required) — Error message.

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

- `Retry-After` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.429.header.Retry-After`; number, required) — Number of seconds to wait before retrying the request.
  - example: `60`

Body:

- `success` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.429.success`; boolean, required) — Response status.
- `errors` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.429.errors`; array of object, optional)
  - `code` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.429.errors.code`; number, required) — Error code.
  - `message` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.429.errors.message`; string, required) — Error message.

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

- `success` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.500.success`; boolean, required) — Response status.
- `errors` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.500.errors`; array of object, optional)
  - `code` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.500.errors.code`; number, required) — Error code.
  - `message` (`brapi-post_AccessibilityTree-browser-rendering-deprecated.response.500.errors.message`; string, required) — Error message.


Source: https://docs.cf-api-docs.workers.dev/api/browser-run/quick-action/methods/accessibility-tree-browser-rendering-deprecated/index.md
