---
title: "Create App"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create App

Path: API Reference › Realtime › Kit › Apps

`POST /accounts/{account_id}/realtime/kit/apps`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/realtime/kit/apps`

Create new app for your account

Accepted token permissions (at least one required): `Realtime Admin`, `Realtime`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`create_app.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `name` (`create_app.name`; string, required)
  - minLength: `1`

## Example request

```json
{
  "name": "string"
}
```

## Code samples

### cf CLI

```cf
cf realtime kit apps create \
    --name <name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/realtime/kit/apps \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"<name>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.realtimeKit.apps.post({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  name: 'x',
});

console.log(response.data);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.realtime_kit.apps.post(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    name="x",
)
print(response.data)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/realtime_kit"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.RealtimeKit.Apps.Post(context.TODO(), realtime_kit.AppPostParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Name: cloudflare.F("x"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Data)
}

```

## Responses

### 200

OK

#### Example

```json
{
  "data": {
    "app": {
      "created_at": "2025-01-01T08:16:40.644Z",
      "id": "14a396e7-ca44-4937-bf1f-050a69118543",
      "name": "my-new-app"
    }
  },
  "success": true
}
```

- `data` (`create_app.response.200.data`; object, optional)
  - `app` (`create_app.response.200.data.app`; object, optional)
    - `created_at` (`create_app.response.200.data.app.created_at`; string, optional)
      - format: `date-time`
    - `id` (`create_app.response.200.data.app.id`; string, optional)
      - format: `uuid`
    - `name` (`create_app.response.200.data.app.name`; string, optional)
- `success` (`create_app.response.200.success`; boolean, optional)

### 4XX

Failure response

#### Example

```json
{
  "error": {
    "code": 0,
    "details": [
      {
        "code": "string",
        "field": "string",
        "location": "path",
        "message": "string"
      }
    ],
    "message": "string",
    "reason": "participant_token_expired"
  },
  "success": false
}
```

- `error` (`create_app.response.4XX.error`; object, required)
  - `code` (`create_app.response.4XX.error.code`; number, required) — HTTP status code of the error.
  - `message` (`create_app.response.4XX.error.message`; string, required) — Error message describing what went wrong.
  - `details` (`create_app.response.4XX.error.details`; one of, optional) — Additional context about the error, when available. Validation errors return a list of issues; other errors may return an object with error-specific fields.
    - one of the following:
      - `array<unknown>` — Request validation issues.
        - `code` (`create_app.response.4XX.error.details.1.code`; string, required) — Machine-readable validation error code.
        - `field` (`create_app.response.4XX.error.details.1.field`; string, required) — Name of the field that failed validation.
        - `location` (`create_app.response.4XX.error.details.1.location`; string, required) — Part of the request that failed validation.
          - one of `"path"`, `"query"`, `"body"`
        - `message` (`create_app.response.4XX.error.details.1.message`; string, required) — Human-readable description of the validation failure.
      - `object` — Error-specific context.
  - `reason` (`create_app.response.4XX.error.reason`; string, optional) — Stable machine-readable reason for the error, when available.
    - example: `"participant_token_expired"`
- `success` (`create_app.response.4XX.success`; boolean, required) — Success status of the request.
  - default: `false`


Source: https://docs.cf-api-docs.workers.dev/api/realtime/kit/apps/methods/create/index.md
