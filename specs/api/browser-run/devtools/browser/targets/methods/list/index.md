---
title: "List targets."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List targets.

Path: API Reference › Browser Run › Devtools › Browser › Targets

`GET /accounts/{account_id}/browser-rendering/devtools/browser/{session_id}/json/list`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/browser-rendering/devtools/browser/{session_id}/json/list`

Returns a list of all debuggable targets including tabs, pages, service workers, and other browser contexts.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `Browser Run Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`brapi-get_DevtoolsJsonList.path.account_id`; string, required) — Account ID.
- `session_id` (`brapi-get_DevtoolsJsonList.path.session_id`; string, required) — Browser session ID.
  - format: `uuid`

## Query parameters

- `liveViewUrlExpiresInMs` (`brapi-get_DevtoolsJsonList.query.liveViewUrlExpiresInMs`; number, optional) — How long the live view URLs remain valid, in milliseconds (max 60 minutes)
  - maximum: `3600000` · minimum: `60000` · default: `300000`

## Code samples

### cf CLI

```cf
cf browser-run devtools browser targets list \
    --session-id <session-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/browser-rendering/devtools/browser/$SESSION_ID/json/list \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const targets = await client.browserRendering.devtools.browser.targets.list(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: 'account_id' },
);

console.log(targets);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
targets = client.browser_rendering.devtools.browser.targets.list(
    session_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
)
print(targets)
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
  targets, err := client.BrowserRendering.Devtools.Browser.Targets.List(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    browser_rendering.DevtoolBrowserTargetListParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", targets)
}

```

## Responses

### 200

List of targets.

#### Example

```json
[
  {
    "description": "string",
    "devtoolsFrontendUrl": "string",
    "id": "string",
    "title": "string",
    "type": "string",
    "url": "string",
    "webSocketDebuggerUrl": "string"
  }
]
```

- `id` (`brapi-get_DevtoolsJsonList.response.200.id`; string, required) — Target ID.
- `type` (`brapi-get_DevtoolsJsonList.response.200.type`; string, required) — Target type (page, background_page, worker, etc.).
- `url` (`brapi-get_DevtoolsJsonList.response.200.url`; string, required) — URL of the target.
- `description` (`brapi-get_DevtoolsJsonList.response.200.description`; string, optional) — Target description.
- `devtoolsFrontendUrl` (`brapi-get_DevtoolsJsonList.response.200.devtoolsFrontendUrl`; string, optional) — DevTools frontend URL.
- `title` (`brapi-get_DevtoolsJsonList.response.200.title`; string, optional) — Title of the target.
- `webSocketDebuggerUrl` (`brapi-get_DevtoolsJsonList.response.200.webSocketDebuggerUrl`; string, optional) — WebSocket URL for debugging this target.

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

- `success` (`brapi-get_DevtoolsJsonList.response.400.success`; boolean, required) — Response status.
- `errors` (`brapi-get_DevtoolsJsonList.response.400.errors`; array of object, optional)
  - `code` (`brapi-get_DevtoolsJsonList.response.400.errors.code`; number, required) — Error code.
  - `message` (`brapi-get_DevtoolsJsonList.response.400.errors.message`; string, required) — Error message.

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

- `success` (`brapi-get_DevtoolsJsonList.response.500.success`; boolean, required) — Response status.
- `errors` (`brapi-get_DevtoolsJsonList.response.500.errors`; array of object, optional)
  - `code` (`brapi-get_DevtoolsJsonList.response.500.errors.code`; number, required) — Error code.
  - `message` (`brapi-get_DevtoolsJsonList.response.500.errors.message`; string, required) — Error message.


Source: https://docs.cf-api-docs.workers.dev/api/browser-run/devtools/browser/targets/methods/list/index.md
