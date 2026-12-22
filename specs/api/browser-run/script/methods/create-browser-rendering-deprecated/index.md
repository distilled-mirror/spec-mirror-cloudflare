---
title: "Dynamic Script - execute code and return browser session details."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Dynamic Script - execute code and return browser session details.

> **Deprecated.**

Path: API Reference › Browser Run › Script

`POST /accounts/{account_id}/browser-rendering/script`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/browser-rendering/script`

Acquires a browser session and runs the provided code in it. The session stays open for reuse; close it with `DELETE /devtools/browser/:sessionId` or `browser.close()`, otherwise it ends at the idle timeout.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `Browser Run Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`brapi-post_Script-browser-rendering-deprecated.path.account_id`; string, required) — Account ID.

## Query parameters

- `keep_alive` (`brapi-post_Script-browser-rendering-deprecated.query.keep_alive`; number, optional) — Keep-alive time in milliseconds
  - maximum: `1200000` · minimum: `10000` · default: `60000`
- `lab` (`brapi-post_Script-browser-rendering-deprecated.query.lab`; boolean, optional) — Use experimental browser.
  - default: `false`
- `recording` (`brapi-post_Script-browser-rendering-deprecated.query.recording`; boolean, optional) — Record the browser session. Retrieve it with `GET /recording/:session_id`.
  - default: `false`
- `browser` (`brapi-post_Script-browser-rendering-deprecated.query.browser`; string, optional) — Rendering backend for this script. Set to `kitesurf` to run it on Kitesurf (beta), which supports CDP only and rejects `keep_alive`, `lab` and `recording`.
  - one of `"kitesurf"`

## Request body

_Required._

- `code` (`brapi-post_Script-browser-rendering-deprecated.code`; string, required) — A sync or async function expression, not a function body. Its return value is the result, and a returned promise is awaited first. Puppeteer passes { page, browser, request }, Playwright passes { page, context, browser, request }, and CDP passes { send, on, off, sessionId, targetId, request }. It cannot declare a top-level `console` of its own, because the runner provides one to capture its calls.
- `library` (`brapi-post_Script-browser-rendering-deprecated.library`; string, optional) — Library the script runs with. Defaults to raw CDP when omitted.
  - one of `"playwright"`, `"puppeteer"`
- `timeout` (`brapi-post_Script-browser-rendering-deprecated.timeout`; integer, optional) — Maximum script run time in milliseconds.
  - maximum: `120000` · minimum: `1` · default: `60000`

## Example requests

### CDP (no library)

```json
{
  "code": "async ({ send }) => (await send(\"Runtime.evaluate\", { expression: \"document.title\", returnByValue: true })).result.value"
}
```

### Playwright

```json
{
  "code": "async ({ page }) => await page.title()",
  "library": "playwright"
}
```

### Puppeteer

```json
{
  "code": "async ({ page }) => await page.title()",
  "library": "puppeteer"
}
```

## Code samples

### cf CLI

```cf
cf browser-run script create \
    --code <code>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/browser-rendering/script \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"code":"async ({ send }) => (await send(\"Runtime.evaluate\", { expression: \"document.title\", returnByValue: true })).result.value"}'
```

## Responses

### 200

Returns the script result and the script's console calls as `{ success: true, result, meta }`. Non-JSON output is returned as is. The `cf-browser-session-id` and `cf-browser-target-id` headers identify the session.

Headers:

- `cf-browser-script-library` (`brapi-post_Script-browser-rendering-deprecated.response.200.header.cf-browser-script-library`; string, required) — Library the script ran with: the `@cloudflare/playwright` or `@cloudflare/puppeteer` npm package and its version (`<package>@<version>`), or `cdp` when no `library` was set.
- `cf-browser-session-id` (`brapi-post_Script-browser-rendering-deprecated.response.200.header.cf-browser-session-id`; string, optional) — Browser session the script ran in.
- `cf-browser-target-id` (`brapi-post_Script-browser-rendering-deprecated.response.200.header.cf-browser-target-id`; string, optional) — Page target the script ran in.

#### Body (application/json)

- `result` (`brapi-post_Script-browser-rendering-deprecated.response.200.result`; any of, required) — The script's return value, or null when it returned nothing. Arrays nested inside arrays are also returned, but this schema does not describe them.
  - any of the following:
    - `string`
    - `number`
    - `boolean`
    - `object`
    - `array<any of>`
      - any of the following:
        - `string`
        - `number`
        - `boolean`
        - `object`
- `success` (`brapi-post_Script-browser-rendering-deprecated.response.200.success`; boolean, required)
  - one of `true`
- `meta` (`brapi-post_Script-browser-rendering-deprecated.response.200.meta`; object, optional)
  - `console` (`brapi-post_Script-browser-rendering-deprecated.response.200.meta.console`; array of object, required) — The script's own `console` calls, oldest first. Not the page's console. At most 1000 calls and 256 KiB are kept; when there are more, the newest are kept.
    - `args` (`brapi-post_Script-browser-rendering-deprecated.response.200.meta.console.args`; array\<any of\>, required) — The call's arguments as JSON. Values JSON cannot hold, such as `undefined`, functions and errors, are replaced by a short description string. Long strings, large objects and deep nesting are cut short. Arguments that do not fit in the 64 KiB a call may take are replaced by one `[Console entry truncated]` string, and those past the first 100 by one `... N more arguments` string. Arrays nested inside arrays are also returned, but this schema does not describe them.
      - any of the following:
        - `string`
        - `number`
        - `boolean`
        - `object`
        - `array<any of>`
          - any of the following:
            - `string`
            - `number`
            - `boolean`
            - `object`
    - `level` (`brapi-post_Script-browser-rendering-deprecated.response.200.meta.console.level`; string, required) — Console method the script called.
      - one of `"log"`, `"info"`, `"warn"`, `"error"`, `"debug"`
    - `timestamp` (`brapi-post_Script-browser-rendering-deprecated.response.200.meta.console.timestamp`; number, required) — When the script made the call, in milliseconds since the Unix epoch.
  - `consoleTruncated` (`brapi-post_Script-browser-rendering-deprecated.response.200.meta.consoleTruncated`; boolean, required) — Whether older console calls were dropped to stay within the limits.

##### Example

```json
{
  "meta": {
    "console": [
      {
        "args": [
          "string"
        ],
        "level": "log",
        "timestamp": 0
      }
    ],
    "consoleTruncated": true
  },
  "result": "string",
  "success": true
}
```

#### Body (application/octet-stream)

Type: `string`

##### Example

```text
string
```

### 400

The request contains errors.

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

- `success` (`brapi-post_Script-browser-rendering-deprecated.response.400.success`; boolean, required) — Response status.
- `errors` (`brapi-post_Script-browser-rendering-deprecated.response.400.errors`; array of object, optional)
  - `code` (`brapi-post_Script-browser-rendering-deprecated.response.400.errors.code`; number, required) — Error code.
  - `message` (`brapi-post_Script-browser-rendering-deprecated.response.400.errors.message`; string, required) — Error message.

### 404

The new browser session has no open page to run the script in.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "detail": "string",
      "message": "string"
    }
  ],
  "meta": {
    "console": [
      {
        "args": [
          "string"
        ],
        "level": "log",
        "timestamp": 0
      }
    ],
    "consoleTruncated": true
  },
  "success": true
}
```

- `success` (`brapi-post_Script-browser-rendering-deprecated.response.404.success`; boolean, required) — Response status.
- `errors` (`brapi-post_Script-browser-rendering-deprecated.response.404.errors`; array of object, optional)
  - `code` (`brapi-post_Script-browser-rendering-deprecated.response.404.errors.code`; number, required) — Error code.
  - `message` (`brapi-post_Script-browser-rendering-deprecated.response.404.errors.message`; string, required) — Error message.
  - `detail` (`brapi-post_Script-browser-rendering-deprecated.response.404.errors.detail`; string, optional) — Where the script failed, such as `Script location: line 2, column 4`.
- `meta` (`brapi-post_Script-browser-rendering-deprecated.response.404.meta`; object, optional)
  - `console` (`brapi-post_Script-browser-rendering-deprecated.response.404.meta.console`; array of object, required) — The script's own `console` calls, oldest first. Not the page's console. At most 1000 calls and 256 KiB are kept; when there are more, the newest are kept.
    - `args` (`brapi-post_Script-browser-rendering-deprecated.response.404.meta.console.args`; array\<any of\>, required) — The call's arguments as JSON. Values JSON cannot hold, such as `undefined`, functions and errors, are replaced by a short description string. Long strings, large objects and deep nesting are cut short. Arguments that do not fit in the 64 KiB a call may take are replaced by one `[Console entry truncated]` string, and those past the first 100 by one `... N more arguments` string. Arrays nested inside arrays are also returned, but this schema does not describe them.
      - any of the following:
        - `string`
        - `number`
        - `boolean`
        - `object`
        - `array<any of>`
          - any of the following:
            - `string`
            - `number`
            - `boolean`
            - `object`
    - `level` (`brapi-post_Script-browser-rendering-deprecated.response.404.meta.console.level`; string, required) — Console method the script called.
      - one of `"log"`, `"info"`, `"warn"`, `"error"`, `"debug"`
    - `timestamp` (`brapi-post_Script-browser-rendering-deprecated.response.404.meta.console.timestamp`; number, required) — When the script made the call, in milliseconds since the Unix epoch.
  - `consoleTruncated` (`brapi-post_Script-browser-rendering-deprecated.response.404.meta.consoleTruncated`; boolean, required) — Whether older console calls were dropped to stay within the limits.

### 408

The script exceeded its timeout. The session stays open; its headers identify it for a retry or close.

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

Headers:

- `cf-browser-script-library` (`brapi-post_Script-browser-rendering-deprecated.response.408.header.cf-browser-script-library`; string, required) — Library the script ran with: the `@cloudflare/playwright` or `@cloudflare/puppeteer` npm package and its version (`<package>@<version>`), or `cdp` when no `library` was set.
- `cf-browser-session-id` (`brapi-post_Script-browser-rendering-deprecated.response.408.header.cf-browser-session-id`; string, optional) — Browser session the script ran in.
- `cf-browser-target-id` (`brapi-post_Script-browser-rendering-deprecated.response.408.header.cf-browser-target-id`; string, optional) — Page target the script ran in.

Body:

- `success` (`brapi-post_Script-browser-rendering-deprecated.response.408.success`; boolean, required) — Response status.
- `errors` (`brapi-post_Script-browser-rendering-deprecated.response.408.errors`; array of object, optional)
  - `code` (`brapi-post_Script-browser-rendering-deprecated.response.408.errors.code`; number, required) — Error code.
  - `message` (`brapi-post_Script-browser-rendering-deprecated.response.408.errors.message`; string, required) — Error message.

### 413

The script request body exceeds the 10 MiB limit, or the script's JSON result or error exceeds 32 MiB.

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

Headers:

- `cf-browser-script-library` (`brapi-post_Script-browser-rendering-deprecated.response.413.header.cf-browser-script-library`; string, optional) — Library the script ran with: the `@cloudflare/playwright` or `@cloudflare/puppeteer` npm package and its version (`<package>@<version>`), or `cdp` when no `library` was set.
- `cf-browser-session-id` (`brapi-post_Script-browser-rendering-deprecated.response.413.header.cf-browser-session-id`; string, optional) — Browser session the script ran in.
- `cf-browser-target-id` (`brapi-post_Script-browser-rendering-deprecated.response.413.header.cf-browser-target-id`; string, optional) — Page target the script ran in.

Body:

- `success` (`brapi-post_Script-browser-rendering-deprecated.response.413.success`; boolean, required) — Response status.
- `errors` (`brapi-post_Script-browser-rendering-deprecated.response.413.errors`; array of object, optional)
  - `code` (`brapi-post_Script-browser-rendering-deprecated.response.413.errors.code`; number, required) — Error code.
  - `message` (`brapi-post_Script-browser-rendering-deprecated.response.413.errors.message`; string, required) — Error message.

### 422

The script threw, failed to compile, or returned a `Response` with a JSON content type whose body is not valid JSON. The session stays open; its headers identify it for a retry or close.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "detail": "string",
      "message": "string"
    }
  ],
  "meta": {
    "console": [
      {
        "args": [
          "string"
        ],
        "level": "log",
        "timestamp": 0
      }
    ],
    "consoleTruncated": true
  },
  "success": true
}
```

Headers:

- `cf-browser-script-library` (`brapi-post_Script-browser-rendering-deprecated.response.422.header.cf-browser-script-library`; string, required) — Library the script ran with: the `@cloudflare/playwright` or `@cloudflare/puppeteer` npm package and its version (`<package>@<version>`), or `cdp` when no `library` was set.
- `cf-browser-session-id` (`brapi-post_Script-browser-rendering-deprecated.response.422.header.cf-browser-session-id`; string, optional) — Browser session the script ran in.
- `cf-browser-target-id` (`brapi-post_Script-browser-rendering-deprecated.response.422.header.cf-browser-target-id`; string, optional) — Page target the script ran in.

Body:

- `success` (`brapi-post_Script-browser-rendering-deprecated.response.422.success`; boolean, required) — Response status.
- `errors` (`brapi-post_Script-browser-rendering-deprecated.response.422.errors`; array of object, optional)
  - `code` (`brapi-post_Script-browser-rendering-deprecated.response.422.errors.code`; number, required) — Error code.
  - `message` (`brapi-post_Script-browser-rendering-deprecated.response.422.errors.message`; string, required) — Error message.
  - `detail` (`brapi-post_Script-browser-rendering-deprecated.response.422.errors.detail`; string, optional) — Where the script failed, such as `Script location: line 2, column 4`.
- `meta` (`brapi-post_Script-browser-rendering-deprecated.response.422.meta`; object, optional)
  - `console` (`brapi-post_Script-browser-rendering-deprecated.response.422.meta.console`; array of object, required) — The script's own `console` calls, oldest first. Not the page's console. At most 1000 calls and 256 KiB are kept; when there are more, the newest are kept.
    - `args` (`brapi-post_Script-browser-rendering-deprecated.response.422.meta.console.args`; array\<any of\>, required) — The call's arguments as JSON. Values JSON cannot hold, such as `undefined`, functions and errors, are replaced by a short description string. Long strings, large objects and deep nesting are cut short. Arguments that do not fit in the 64 KiB a call may take are replaced by one `[Console entry truncated]` string, and those past the first 100 by one `... N more arguments` string. Arrays nested inside arrays are also returned, but this schema does not describe them.
      - any of the following:
        - `string`
        - `number`
        - `boolean`
        - `object`
        - `array<any of>`
          - any of the following:
            - `string`
            - `number`
            - `boolean`
            - `object`
    - `level` (`brapi-post_Script-browser-rendering-deprecated.response.422.meta.console.level`; string, required) — Console method the script called.
      - one of `"log"`, `"info"`, `"warn"`, `"error"`, `"debug"`
    - `timestamp` (`brapi-post_Script-browser-rendering-deprecated.response.422.meta.console.timestamp`; number, required) — When the script made the call, in milliseconds since the Unix epoch.
  - `consoleTruncated` (`brapi-post_Script-browser-rendering-deprecated.response.422.meta.consoleTruncated`; boolean, required) — Whether older console calls were dropped to stay within the limits.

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

- `Retry-After` (`brapi-post_Script-browser-rendering-deprecated.response.429.header.Retry-After`; number, required) — Number of seconds to wait before retrying the request.
  - example: `60`

Body:

- `success` (`brapi-post_Script-browser-rendering-deprecated.response.429.success`; boolean, required) — Response status.
- `errors` (`brapi-post_Script-browser-rendering-deprecated.response.429.errors`; array of object, optional)
  - `code` (`brapi-post_Script-browser-rendering-deprecated.response.429.errors.code`; number, required) — Error code.
  - `message` (`brapi-post_Script-browser-rendering-deprecated.response.429.errors.message`; string, required) — Error message.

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

- `success` (`brapi-post_Script-browser-rendering-deprecated.response.500.success`; boolean, required) — Response status.
- `errors` (`brapi-post_Script-browser-rendering-deprecated.response.500.errors`; array of object, optional)
  - `code` (`brapi-post_Script-browser-rendering-deprecated.response.500.errors.code`; number, required) — Error code.
  - `message` (`brapi-post_Script-browser-rendering-deprecated.response.500.errors.message`; string, required) — Error message.

### 502

The kitesurf browser failed to run the script (`browser=kitesurf` only).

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

- `success` (`brapi-post_Script-browser-rendering-deprecated.response.502.success`; boolean, required) — Response status.
- `errors` (`brapi-post_Script-browser-rendering-deprecated.response.502.errors`; array of object, optional)
  - `code` (`brapi-post_Script-browser-rendering-deprecated.response.502.errors.code`; number, required) — Error code.
  - `message` (`brapi-post_Script-browser-rendering-deprecated.response.502.errors.message`; string, required) — Error message.

### 503

No browser is available to run the script.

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

- `success` (`brapi-post_Script-browser-rendering-deprecated.response.503.success`; boolean, required) — Response status.
- `errors` (`brapi-post_Script-browser-rendering-deprecated.response.503.errors`; array of object, optional)
  - `code` (`brapi-post_Script-browser-rendering-deprecated.response.503.errors.code`; number, required) — Error code.
  - `message` (`brapi-post_Script-browser-rendering-deprecated.response.503.errors.message`; string, required) — Error message.


Source: https://docs.cf-api-docs.workers.dev/api/browser-run/script/methods/create-browser-rendering-deprecated/index.md
