---
title: "Get a target by ID."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a target by ID.

Path: API Reference › Browser Run › Devtools › Browser › Targets

`GET /accounts/{account_id}/browser-rendering/devtools/browser/{session_id}/json/list/{target_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/browser-rendering/devtools/browser/{session_id}/json/list/{target_id}`

Returns the debuggable target with the given ID.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `Browser Run Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`brapi-get_DevtoolsJsonTarget.path.account_id`; string, required) — Account ID.
- `session_id` (`brapi-get_DevtoolsJsonTarget.path.session_id`; string, required) — Browser session ID.
  - format: `uuid`
- `target_id` (`brapi-get_DevtoolsJsonTarget.path.target_id`; string, required) — Target ID.
  - pattern: `^[a-zA-Z0-9]+$`

## Code samples

### cf CLI

```cf
cf browser-run devtools browser targets get <target-id> \
    --session-id <session-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/browser-rendering/devtools/browser/$SESSION_ID/json/list/$TARGET_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const target = await client.browserRendering.devtools.browser.targets.get('target_id', {
  account_id: 'account_id',
  session_id: '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
});

console.log(target.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
target = client.browser_rendering.devtools.browser.targets.get(
    target_id="target_id",
    account_id="account_id",
    session_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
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
  target, err := client.BrowserRendering.Devtools.Browser.Targets.Get(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    "target_id",
    browser_rendering.DevtoolBrowserTargetGetParams{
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

The target with the given ID.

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

- `id` (`brapi-get_DevtoolsJsonTarget.response.200.id`; string, required) — Target ID.
- `type` (`brapi-get_DevtoolsJsonTarget.response.200.type`; string, required) — Target type (page, background_page, worker, etc.).
- `url` (`brapi-get_DevtoolsJsonTarget.response.200.url`; string, required) — URL of the target.
- `description` (`brapi-get_DevtoolsJsonTarget.response.200.description`; string, optional) — Target description.
- `devtoolsFrontendUrl` (`brapi-get_DevtoolsJsonTarget.response.200.devtoolsFrontendUrl`; string, optional) — DevTools frontend URL.
- `title` (`brapi-get_DevtoolsJsonTarget.response.200.title`; string, optional) — Title of the target.
- `webSocketDebuggerUrl` (`brapi-get_DevtoolsJsonTarget.response.200.webSocketDebuggerUrl`; string, optional) — WebSocket URL for debugging this target.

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

- `success` (`brapi-get_DevtoolsJsonTarget.response.400.success`; boolean, required) — Response status.
- `errors` (`brapi-get_DevtoolsJsonTarget.response.400.errors`; array of object, optional)
  - `code` (`brapi-get_DevtoolsJsonTarget.response.400.errors.code`; number, required) — Error code.
  - `message` (`brapi-get_DevtoolsJsonTarget.response.400.errors.message`; string, required) — Error message.

### 404

Target not found.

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

- `success` (`brapi-get_DevtoolsJsonTarget.response.404.success`; boolean, required) — Response status.
- `errors` (`brapi-get_DevtoolsJsonTarget.response.404.errors`; array of object, optional)
  - `code` (`brapi-get_DevtoolsJsonTarget.response.404.errors.code`; number, required) — Error code.
  - `message` (`brapi-get_DevtoolsJsonTarget.response.404.errors.message`; string, required) — Error message.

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

- `success` (`brapi-get_DevtoolsJsonTarget.response.500.success`; boolean, required) — Response status.
- `errors` (`brapi-get_DevtoolsJsonTarget.response.500.errors`; array of object, optional)
  - `code` (`brapi-get_DevtoolsJsonTarget.response.500.errors.code`; number, required) — Error code.
  - `message` (`brapi-get_DevtoolsJsonTarget.response.500.errors.message`; string, required) — Error message.


Source: https://docs.cf-api-docs.workers.dev/api/browser-run/devtools/browser/targets/methods/get/index.md
