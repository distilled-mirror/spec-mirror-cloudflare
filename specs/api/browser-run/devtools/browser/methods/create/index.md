---
title: "Get a browser session ID."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a browser session ID.

Path: API Reference › Browser Run › Devtools › Browser

`POST /accounts/{account_id}/browser-run/devtools/browser`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/browser-run/devtools/browser`

Acquires a browser and returns its session ID and websocket URL. Optionally accepts a JSON body with session guardrails to restrict outbound HTTP/S traffic.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`brapi-post_DevtoolsAcquire.path.account_id`; string, required) — Account ID.

## Query parameters

- `keep_alive` (`brapi-post_DevtoolsAcquire.query.keep_alive`; number, optional) — Keep-alive time in milliseconds.
  - maximum: `1200000` · minimum: `10000` · default: `60000`
- `lab` (`brapi-post_DevtoolsAcquire.query.lab`; boolean, optional) — Use experimental browser.
  - default: `false`
- `targets` (`brapi-post_DevtoolsAcquire.query.targets`; boolean, optional) — Include browser targets in response.
  - default: `false`
- `liveViewUrlExpiresInMs` (`brapi-post_DevtoolsAcquire.query.liveViewUrlExpiresInMs`; number, optional) — How long the live view URL remains valid, in milliseconds (max 60 minutes). Only used when targets is true.
  - maximum: `3600000` · minimum: `60000` · default: `300000`
- `recording` (`brapi-post_DevtoolsAcquire.query.recording`; boolean, optional)
  - default: `false`

## Request body

- `guardrails` (`brapi-post_DevtoolsAcquire.guardrails`; object, optional)
  - `allowedDomainSets` (`brapi-post_DevtoolsAcquire.guardrails.allowedDomainSets`; array of string, optional) — Max 4 entries: curated preset names (common-cdns) and/or https URLs of newline-separated hostname lists.
  - `allowedDomains` (`brapi-post_DevtoolsAcquire.guardrails.allowedDomains`; array of string, optional) — Hostname patterns, max 50. Supports exact hosts (example.com) or a single * wildcard anywhere. Prefer *.example.com (subdomain wildcard) over *example.com (prefix wildcard) to avoid matching overbroad lookalikes like evilexample.com.
  - `deniedDomainSets` (`brapi-post_DevtoolsAcquire.guardrails.deniedDomainSets`; array of string, optional) — Max 4 entries, same format as allowedDomainSets. Every hostname they list is blocked, as if it were in deniedDomains.
  - `deniedDomains` (`brapi-post_DevtoolsAcquire.guardrails.deniedDomains`; array of string, optional) — Hostname patterns to block, max 50, same syntax as allowedDomains. Takes precedence over allowedDomains and allowedDomainSets. On its own, every other hostname stays allowed, and WebRTC UDP traffic is not blocked: only allowedDomains turns off non-proxied UDP. An entry may not also appear in allowedDomains.

## Example request

```json
{
  "guardrails": {
    "allowedDomainSets": [
      "string"
    ],
    "allowedDomains": [
      "string"
    ],
    "deniedDomainSets": [
      "string"
    ],
    "deniedDomains": [
      "string"
    ]
  }
}
```

## Code samples

### cf CLI

```cf
cf browser-run devtools browser create
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/browser-run/devtools/browser \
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

const browser = await client.browserRendering.devtools.browser.create({ account_id: 'account_id' });

console.log(browser.sessionId);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
browser = client.browser_rendering.devtools.browser.create(
    account_id="account_id",
)
print(browser.session_id)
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
  browser, err := client.BrowserRendering.Devtools.Browser.New(context.TODO(), browser_rendering.DevtoolBrowserNewParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", browser.SessionID)
}

```

## Responses

### 200

Returns a session ID ready to be connected to.

#### Example

```json
{
  "sessionId": "string",
  "webSocketDebuggerUrl": "string"
}
```

- `sessionId` (`brapi-post_DevtoolsAcquire.response.200.sessionId`; string, required) — Browser session ID.
- `webSocketDebuggerUrl` (`brapi-post_DevtoolsAcquire.response.200.webSocketDebuggerUrl`; string, optional) — WebSocket URL for the session.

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

- `success` (`brapi-post_DevtoolsAcquire.response.413.success`; boolean, required) — Response status.
- `errors` (`brapi-post_DevtoolsAcquire.response.413.errors`; array of object, optional)
  - `code` (`brapi-post_DevtoolsAcquire.response.413.errors.code`; number, required) — Error code.
  - `message` (`brapi-post_DevtoolsAcquire.response.413.errors.message`; string, required) — Error message.

### 429

Request failed due to rate limiting. The Retry-After header indicates when the client should retry the request.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "status": true
}
```

Headers:

- `Retry-After` (`brapi-post_DevtoolsAcquire.response.429.header.Retry-After`; number, required) — Number of seconds to wait before retrying the request.
  - example: `60`

Body:

- `status` (`brapi-post_DevtoolsAcquire.response.429.status`; boolean, required) — Response status.
- `errors` (`brapi-post_DevtoolsAcquire.response.429.errors`; array of object, optional)
  - `code` (`brapi-post_DevtoolsAcquire.response.429.errors.code`; number, required) — Error code.
  - `message` (`brapi-post_DevtoolsAcquire.response.429.errors.message`; string, required) — Error message.


Source: https://docs.cf-api-docs.workers.dev/api/browser-run/devtools/browser/methods/create/index.md
