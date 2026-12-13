---
title: "Activate a browser target."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Activate a browser target.

Path: API Reference › Browser Run › Devtools › Browser › Targets

`GET /accounts/{account_id}/browser-rendering/devtools/browser/{session_id}/json/activate/{target_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/browser-rendering/devtools/browser/{session_id}/json/activate/{target_id}`

Activates (brings to front) a specific browser target by its ID.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `Browser Run Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `session_id` (`brapi-get_DevtoolsJsonActivate.path.session_id`; string, required) — Browser session ID.
  - format: `uuid`
- `account_id` (`brapi-get_DevtoolsJsonActivate.path.account_id`; string, required) — Account ID.
- `target_id` (`brapi-get_DevtoolsJsonActivate.path.target_id`; string, required) — Target ID to activate.
  - pattern: `^[a-zA-Z0-9]+$`

## Code samples

### cf CLI

```cf
cf browser-run devtools browser targets activate <target-id> \
    --session-id <session-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/browser-rendering/devtools/browser/$SESSION_ID/json/activate/$TARGET_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.browserRendering.devtools.browser.targets.activate('target_id', {
  account_id: 'account_id',
  session_id: '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
});

console.log(response.message);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.browser_rendering.devtools.browser.targets.activate(
    target_id="target_id",
    account_id="account_id",
    session_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
)
print(response.message)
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
  response, err := client.BrowserRendering.Devtools.Browser.Targets.Activate(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    "target_id",
    browser_rendering.DevtoolBrowserTargetActivateParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Message)
}

```

## Responses

### 200

Target activated successfully.

#### Example

```json
{
  "message": "string"
}
```

- `message` (`brapi-get_DevtoolsJsonActivate.response.200.message`; string, required) — Target activated.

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

- `success` (`brapi-get_DevtoolsJsonActivate.response.400.success`; boolean, required) — Response status.
- `errors` (`brapi-get_DevtoolsJsonActivate.response.400.errors`; array of object, optional)
  - `code` (`brapi-get_DevtoolsJsonActivate.response.400.errors.code`; number, required) — Error code.
  - `message` (`brapi-get_DevtoolsJsonActivate.response.400.errors.message`; string, required) — Error message.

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

- `success` (`brapi-get_DevtoolsJsonActivate.response.404.success`; boolean, required) — Response status.
- `errors` (`brapi-get_DevtoolsJsonActivate.response.404.errors`; array of object, optional)
  - `code` (`brapi-get_DevtoolsJsonActivate.response.404.errors.code`; number, required) — Error code.
  - `message` (`brapi-get_DevtoolsJsonActivate.response.404.errors.message`; string, required) — Error message.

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

- `success` (`brapi-get_DevtoolsJsonActivate.response.500.success`; boolean, required) — Response status.
- `errors` (`brapi-get_DevtoolsJsonActivate.response.500.errors`; array of object, optional)
  - `code` (`brapi-get_DevtoolsJsonActivate.response.500.errors.code`; number, required) — Error code.
  - `message` (`brapi-get_DevtoolsJsonActivate.response.500.errors.message`; string, required) — Error message.


Source: https://docs.cf-api-docs.workers.dev/api/browser-run/devtools/browser/targets/methods/activate/index.md
