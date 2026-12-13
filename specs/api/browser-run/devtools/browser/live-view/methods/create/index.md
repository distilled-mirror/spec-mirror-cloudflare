---
title: "Mint live view URLs for a browser session"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Mint live view URLs for a browser session

Path: API Reference › Browser Run › Devtools › Browser › Live View

`POST /accounts/{account_id}/browser-rendering/devtools/browser/{session_id}/live_view`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/browser-rendering/devtools/browser/{session_id}/live_view`

Generates time-limited URLs to view a remote browser session. Set `guardrails: { mode: 'readonly' }` to create a view-only link.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`brapi-post_DevtoolsLiveView.path.account_id`; string, required) — Account ID.
- `session_id` (`brapi-post_DevtoolsLiveView.path.session_id`; string, required) — Browser session ID
  - format: `uuid`

## Request body

- `expiresInMs` (`brapi-post_DevtoolsLiveView.expiresInMs`; number, optional) — How long the live view URLs remain valid, in milliseconds. Default: 5 minutes. Max: 60 minutes.
  - maximum: `3600000` · minimum: `60000` · default: `300000`
- `guardrails` (`brapi-post_DevtoolsLiveView.guardrails`; object, optional) — Connection guardrails. Use `{ mode: 'readonly' }` to generate a view-only link.
  - `mode` (`brapi-post_DevtoolsLiveView.guardrails.mode`; string, required)
    - one of `"readonly"`
- `mode` (`brapi-post_DevtoolsLiveView.mode`; string, optional) — UI mode: 'devtools' (Chrome DevTools), 'tab' (single tab view), 'full' (multi-tab browser)
  - one of `"devtools"`, `"tab"`, `"full"` · default: `"devtools"`
- `targetId` (`brapi-post_DevtoolsLiveView.targetId`; string, optional) — Target ID (page) to connect to. If omitted, auto-resolves to the first active page.
  - pattern: `^[a-fA-F0-9]+$`

## Example request

```json
{
  "expiresInMs": 300000,
  "guardrails": {
    "mode": "readonly"
  },
  "mode": "devtools",
  "targetId": "string"
}
```

## Code samples

### cf CLI

```cf
cf browser-run devtools browser live-view create <session-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/browser-rendering/devtools/browser/$SESSION_ID/live_view \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const liveView = await client.browserRendering.devtools.browser.liveView.create(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: 'account_id' },
);

console.log(liveView.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
live_view = client.browser_rendering.devtools.browser.live_view.create(
    session_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
)
print(live_view.id)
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
  liveView, err := client.BrowserRendering.Devtools.Browser.LiveView.New(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    browser_rendering.DevtoolBrowserLiveViewNewParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", liveView.ID)
}

```

## Responses

### 200

Live view URLs generated successfully

#### Example

```json
{
  "devtoolsFrontendUrl": "http://example.com",
  "id": "string",
  "options": {
    "guardrails": {
      "mode": "readonly"
    },
    "mode": "devtools"
  },
  "webSocketDebuggerUrl": "http://example.com"
}
```

- `devtoolsFrontendUrl` (`brapi-post_DevtoolsLiveView.response.200.devtoolsFrontendUrl`; string, required) — URL to open the live view in a browser
  - format: `uri`
- `id` (`brapi-post_DevtoolsLiveView.response.200.id`; string, required) — Target ID
- `options` (`brapi-post_DevtoolsLiveView.response.200.options`; object, required)
  - `mode` (`brapi-post_DevtoolsLiveView.response.200.options.mode`; string, required) — UI mode for the live view
    - one of `"devtools"`, `"tab"`, `"full"`
  - `guardrails` (`brapi-post_DevtoolsLiveView.response.200.options.guardrails`; object, optional) — Connection guardrails applied to this link
    - `mode` (`brapi-post_DevtoolsLiveView.response.200.options.guardrails.mode`; string, required)
      - one of `"readonly"`
- `webSocketDebuggerUrl` (`brapi-post_DevtoolsLiveView.response.200.webSocketDebuggerUrl`; string, required) — WebSocket URL for CDP connection
  - format: `uri`

### 400

Bad request - invalid parameters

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

- `success` (`brapi-post_DevtoolsLiveView.response.400.success`; boolean, required) — Response status.
- `errors` (`brapi-post_DevtoolsLiveView.response.400.errors`; array of object, optional)
  - `code` (`brapi-post_DevtoolsLiveView.response.400.errors.code`; number, required) — Error code.
  - `message` (`brapi-post_DevtoolsLiveView.response.400.errors.message`; string, required) — Error message.

### 404

Browser session or target not found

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

- `success` (`brapi-post_DevtoolsLiveView.response.404.success`; boolean, required) — Response status.
- `errors` (`brapi-post_DevtoolsLiveView.response.404.errors`; array of object, optional)
  - `code` (`brapi-post_DevtoolsLiveView.response.404.errors.code`; number, required) — Error code.
  - `message` (`brapi-post_DevtoolsLiveView.response.404.errors.message`; string, required) — Error message.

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

- `success` (`brapi-post_DevtoolsLiveView.response.413.success`; boolean, required) — Response status.
- `errors` (`brapi-post_DevtoolsLiveView.response.413.errors`; array of object, optional)
  - `code` (`brapi-post_DevtoolsLiveView.response.413.errors.code`; number, required) — Error code.
  - `message` (`brapi-post_DevtoolsLiveView.response.413.errors.message`; string, required) — Error message.

### 500

Internal server error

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

- `success` (`brapi-post_DevtoolsLiveView.response.500.success`; boolean, required) — Response status.
- `errors` (`brapi-post_DevtoolsLiveView.response.500.errors`; array of object, optional)
  - `code` (`brapi-post_DevtoolsLiveView.response.500.errors.code`; number, required) — Error code.
  - `message` (`brapi-post_DevtoolsLiveView.response.500.errors.message`; string, required) — Error message.


Source: https://docs.cf-api-docs.workers.dev/api/browser-run/devtools/browser/live-view/methods/create/index.md
