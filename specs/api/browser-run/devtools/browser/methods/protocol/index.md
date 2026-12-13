---
title: "Get Chrome DevTools Protocol schema."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Chrome DevTools Protocol schema.

Path: API Reference › Browser Run › Devtools › Browser

`GET /accounts/{account_id}/browser-rendering/devtools/browser/{session_id}/json/protocol`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/browser-rendering/devtools/browser/{session_id}/json/protocol`

Returns the complete Chrome DevTools Protocol schema including all domains, commands, events, and types. This schema describes the entire CDP API surface.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `Browser Run Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`brapi-get_DevtoolsJsonProtocol.path.account_id`; string, required) — Account ID.
- `session_id` (`brapi-get_DevtoolsJsonProtocol.path.session_id`; string, required) — Browser session ID.
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf browser-run devtools browser protocol <session-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/browser-rendering/devtools/browser/$SESSION_ID/json/protocol \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.browserRendering.devtools.browser.protocol(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: 'account_id' },
);

console.log(response.domains);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.browser_rendering.devtools.browser.protocol(
    session_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
)
print(response.domains)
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
  response, err := client.BrowserRendering.Devtools.Browser.Protocol(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    browser_rendering.DevtoolBrowserProtocolParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Domains)
}

```

## Responses

### 200

Chrome DevTools Protocol schema.

#### Example

```json
{
  "domains": [
    {
      "commands": [
        {
          "property1": {},
          "property2": {}
        }
      ],
      "dependencies": [
        "string"
      ],
      "domain": "string",
      "events": [
        {
          "property1": {},
          "property2": {}
        }
      ],
      "experimental": true,
      "types": [
        {
          "property1": {},
          "property2": {}
        }
      ]
    }
  ],
  "version": {
    "major": "string",
    "minor": "string"
  }
}
```

- `domains` (`brapi-get_DevtoolsJsonProtocol.response.200.domains`; array of object, required) — List of protocol domains.
  - `domain` (`brapi-get_DevtoolsJsonProtocol.response.200.domains.domain`; string, required) — Domain name.
  - `commands` (`brapi-get_DevtoolsJsonProtocol.response.200.domains.commands`; array of map\<object\>, optional) — Available commands.
  - `dependencies` (`brapi-get_DevtoolsJsonProtocol.response.200.domains.dependencies`; array of string, optional) — Domain dependencies.
  - `events` (`brapi-get_DevtoolsJsonProtocol.response.200.domains.events`; array of map\<object\>, optional) — Available events.
  - `experimental` (`brapi-get_DevtoolsJsonProtocol.response.200.domains.experimental`; boolean, optional) — Whether this domain is experimental.
  - `types` (`brapi-get_DevtoolsJsonProtocol.response.200.domains.types`; array of map\<object\>, optional) — Type definitions.
- `version` (`brapi-get_DevtoolsJsonProtocol.response.200.version`; object, optional) — Protocol version.
  - `major` (`brapi-get_DevtoolsJsonProtocol.response.200.version.major`; string, required) — Major version.
  - `minor` (`brapi-get_DevtoolsJsonProtocol.response.200.version.minor`; string, required) — Minor version.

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

- `success` (`brapi-get_DevtoolsJsonProtocol.response.400.success`; boolean, required) — Response status.
- `errors` (`brapi-get_DevtoolsJsonProtocol.response.400.errors`; array of object, optional)
  - `code` (`brapi-get_DevtoolsJsonProtocol.response.400.errors.code`; number, required) — Error code.
  - `message` (`brapi-get_DevtoolsJsonProtocol.response.400.errors.message`; string, required) — Error message.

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

- `success` (`brapi-get_DevtoolsJsonProtocol.response.500.success`; boolean, required) — Response status.
- `errors` (`brapi-get_DevtoolsJsonProtocol.response.500.errors`; array of object, optional)
  - `code` (`brapi-get_DevtoolsJsonProtocol.response.500.errors.code`; number, required) — Error code.
  - `message` (`brapi-get_DevtoolsJsonProtocol.response.500.errors.message`; string, required) — Error message.


Source: https://docs.cf-api-docs.workers.dev/api/browser-run/devtools/browser/methods/protocol/index.md
