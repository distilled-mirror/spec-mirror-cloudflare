---
title: "Open a new browser tab."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Open a new browser tab.

Path: API Reference › Browser Run › Devtools › Browser › Targets

`PUT /accounts/{account_id}/browser-rendering/devtools/browser/{session_id}/json/new`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/browser-rendering/devtools/browser/{session_id}/json/new`

Opens a new tab in the browser. Optionally specify a URL to navigate to.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`brapi-put_DevtoolsJsonNew.path.account_id`; string, required) — Account ID.
- `session_id` (`brapi-put_DevtoolsJsonNew.path.session_id`; string, required) — Browser session ID.
  - format: `uuid`

## Query parameters

- `url` (`brapi-put_DevtoolsJsonNew.query.url`; string, optional)
  - format: `uri`
- `liveViewUrlExpiresInMs` (`brapi-put_DevtoolsJsonNew.query.liveViewUrlExpiresInMs`; number, optional) — How long the live view URL remains valid, in milliseconds (max 60 minutes)
  - maximum: `3600000` · minimum: `60000` · default: `300000`

## Code samples

### cf CLI

```cf
cf browser-run devtools browser targets create <session-id>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/browser-rendering/devtools/browser/$SESSION_ID/json/new \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const target = await client.browserRendering.devtools.browser.targets.create(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: 'account_id' },
);

console.log(target.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
target = client.browser_rendering.devtools.browser.targets.create(
    session_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
)
print(target.id)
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
  target, err := client.BrowserRendering.Devtools.Browser.Targets.New(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    browser_rendering.DevtoolBrowserTargetNewParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", target.ID)
}

```

## Responses

### 200

Information about the newly created tab.

#### Example

```json
{
  "description": "string",
  "devtoolsFrontendUrl": "string",
  "id": "string",
  "title": "string",
  "type": "string",
  "url": "string",
  "webSocketDebuggerUrl": "string"
}
```

- `id` (`brapi-put_DevtoolsJsonNew.response.200.id`; string, required) — Target ID.
- `type` (`brapi-put_DevtoolsJsonNew.response.200.type`; string, required) — Target type (page, background_page, worker, etc.).
- `url` (`brapi-put_DevtoolsJsonNew.response.200.url`; string, required) — URL of the target.
- `description` (`brapi-put_DevtoolsJsonNew.response.200.description`; string, optional) — Target description.
- `devtoolsFrontendUrl` (`brapi-put_DevtoolsJsonNew.response.200.devtoolsFrontendUrl`; string, optional) — DevTools frontend URL.
- `title` (`brapi-put_DevtoolsJsonNew.response.200.title`; string, optional) — Title of the target.
- `webSocketDebuggerUrl` (`brapi-put_DevtoolsJsonNew.response.200.webSocketDebuggerUrl`; string, optional) — WebSocket URL for debugging this target.

### 400

Bad request.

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

- `success` (`brapi-put_DevtoolsJsonNew.response.400.success`; boolean, required) — Response status.
- `errors` (`brapi-put_DevtoolsJsonNew.response.400.errors`; array of object, optional)
  - `code` (`brapi-put_DevtoolsJsonNew.response.400.errors.code`; number, required) — Error code.
  - `message` (`brapi-put_DevtoolsJsonNew.response.400.errors.message`; string, required) — Error message.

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

- `success` (`brapi-put_DevtoolsJsonNew.response.500.success`; boolean, required) — Response status.
- `errors` (`brapi-put_DevtoolsJsonNew.response.500.errors`; array of object, optional)
  - `code` (`brapi-put_DevtoolsJsonNew.response.500.errors.code`; number, required) — Error code.
  - `message` (`brapi-put_DevtoolsJsonNew.response.500.errors.message`; string, required) — Error message.


Source: https://docs.cf-api-docs.workers.dev/api/browser-run/devtools/browser/targets/methods/create/index.md
