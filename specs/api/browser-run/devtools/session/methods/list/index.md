---
title: "List sessions."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List sessions.

Path: API Reference › Browser Run › Devtools › Session

`GET /accounts/{account_id}/browser-rendering/devtools/session`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/browser-rendering/devtools/session`

List active browser sessions.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `Browser Run Write`, `Browser Run Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`brapi-get_DevtoolsSessionList.path.account_id`; string, required) — Account ID.

## Query parameters

- `limit` (`brapi-get_DevtoolsSessionList.query.limit`; number, optional)
  - maximum: `200` · minimum: `1` · default: `200`
- `offset` (`brapi-get_DevtoolsSessionList.query.offset`; number, optional)
  - minimum: `0` · default: `0`

## Code samples

### cf CLI

```cf
cf browser-run devtools session list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/browser-rendering/devtools/session \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const sessions = await client.browserRendering.devtools.session.list({ account_id: 'account_id' });

console.log(sessions);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
sessions = client.browser_rendering.devtools.session.list(
    account_id="account_id",
)
print(sessions)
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
  sessions, err := client.BrowserRendering.Devtools.Session.List(context.TODO(), browser_rendering.DevtoolSessionListParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", sessions)
}

```

## Responses

### 200

Returns the account's sessions.

#### Example

```json
[
  {
    "closeReason": 0,
    "closeReasonText": "string",
    "connectionEndTime": 0,
    "connectionId": "string",
    "connectionStartTime": 0,
    "devtoolsFrontendUrl": "string",
    "endTime": 0,
    "lastUpdated": 0,
    "sessionId": "f6567dd8-e069-418e-8893-7d22fcf12459",
    "startTime": 0,
    "webSocketDebuggerUrl": "string"
  }
]
```

- `sessionId` (`brapi-get_DevtoolsSessionList.response.200.sessionId`; string, required) — Session ID.
  - format: `uuid`
- `closeReason` (`brapi-get_DevtoolsSessionList.response.200.closeReason`; number, optional) — Reason code for session closure.
- `closeReasonText` (`brapi-get_DevtoolsSessionList.response.200.closeReasonText`; string, optional) — Human-readable close reason.
- `connectionEndTime` (`brapi-get_DevtoolsSessionList.response.200.connectionEndTime`; number, optional) — Connection end time.
- `connectionId` (`brapi-get_DevtoolsSessionList.response.200.connectionId`; string, optional) — Connection ID.
- `connectionStartTime` (`brapi-get_DevtoolsSessionList.response.200.connectionStartTime`; number, optional) — Connection start time.
- `devtoolsFrontendUrl` (`brapi-get_DevtoolsSessionList.response.200.devtoolsFrontendUrl`; string, optional) — DevTools frontend URL.
- `endTime` (`brapi-get_DevtoolsSessionList.response.200.endTime`; number, optional) — Session end time.
- `lastUpdated` (`brapi-get_DevtoolsSessionList.response.200.lastUpdated`; number, optional) — Last updated timestamp.
- `startTime` (`brapi-get_DevtoolsSessionList.response.200.startTime`; number, optional) — Session start time.
- `webSocketDebuggerUrl` (`brapi-get_DevtoolsSessionList.response.200.webSocketDebuggerUrl`; string, optional) — WebSocket URL for debugging this target.

### 400

Bad request.

### 500

Internal server error.


Source: https://docs.cf-api-docs.workers.dev/api/browser-run/devtools/session/methods/list/index.md
