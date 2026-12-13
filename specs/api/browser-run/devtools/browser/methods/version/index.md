---
title: "Get browser version metadata."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get browser version metadata.

Path: API Reference › Browser Run › Devtools › Browser

`GET /accounts/{account_id}/browser-rendering/devtools/browser/{session_id}/json/version`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/browser-rendering/devtools/browser/{session_id}/json/version`

Get browser version metadata.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `Browser Run Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`brapi-get_DevtoolsJsonVersion.path.account_id`; string, required) — Account ID.
- `session_id` (`brapi-get_DevtoolsJsonVersion.path.session_id`; string, required) — Browser session ID.
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf browser-run devtools browser version <session-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/browser-rendering/devtools/browser/$SESSION_ID/json/version \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.browserRendering.devtools.browser.version(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: 'account_id' },
);

console.log(response.Browser);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.browser_rendering.devtools.browser.version(
    session_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
)
print(response.browser)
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
  response, err := client.BrowserRendering.Devtools.Browser.Version(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    browser_rendering.DevtoolBrowserVersionParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Browser)
}

```

## Responses

### 200

Browser version information.

#### Example

```json
{
  "Browser": "string",
  "Protocol-Version": "string",
  "User-Agent": "string",
  "V8-Version": "string",
  "WebKit-Version": "string",
  "webSocketDebuggerUrl": "string"
}
```

- `Browser` (`brapi-get_DevtoolsJsonVersion.response.200.Browser`; string, required) — Browser name and version.
- `Protocol-Version` (`brapi-get_DevtoolsJsonVersion.response.200.Protocol-Version`; string, required) — Chrome DevTools Protocol version.
- `User-Agent` (`brapi-get_DevtoolsJsonVersion.response.200.User-Agent`; string, required) — User agent string.
- `V8-Version` (`brapi-get_DevtoolsJsonVersion.response.200.V8-Version`; string, required) — V8 JavaScript engine version.
- `WebKit-Version` (`brapi-get_DevtoolsJsonVersion.response.200.WebKit-Version`; string, required) — WebKit version.
- `webSocketDebuggerUrl` (`brapi-get_DevtoolsJsonVersion.response.200.webSocketDebuggerUrl`; string, required) — WebSocket URL for debugging the browser.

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

- `success` (`brapi-get_DevtoolsJsonVersion.response.400.success`; boolean, required) — Response status.
- `errors` (`brapi-get_DevtoolsJsonVersion.response.400.errors`; array of object, optional)
  - `code` (`brapi-get_DevtoolsJsonVersion.response.400.errors.code`; number, required) — Error code.
  - `message` (`brapi-get_DevtoolsJsonVersion.response.400.errors.message`; string, required) — Error message.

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

- `success` (`brapi-get_DevtoolsJsonVersion.response.500.success`; boolean, required) — Response status.
- `errors` (`brapi-get_DevtoolsJsonVersion.response.500.errors`; array of object, optional)
  - `code` (`brapi-get_DevtoolsJsonVersion.response.500.errors.code`; number, required) — Error code.
  - `message` (`brapi-get_DevtoolsJsonVersion.response.500.errors.message`; string, required) — Error message.


Source: https://docs.cf-api-docs.workers.dev/api/browser-run/devtools/browser/methods/version/index.md
