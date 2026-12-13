---
title: "Update an app"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update an app

Path: API Reference › Realtime › Kit › Apps

`PATCH /accounts/{account_id}/realtime/kit/apps/{app_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/realtime/kit/apps/{app_id}`

Update the name of an app in your account.

Accepted token permissions (at least one required): `Realtime Admin`, `Realtime`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`update_app.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `app_id` (`update_app.path.app_id`; string, required)
  - format: `uuid`

## Request body

_Required._

- `name` (`update_app.name`; string, required) — The app name. Leading and trailing whitespace is removed, and the name must contain at least one non-whitespace character.
  - maxLength: `150` · pattern: `\S`

## Example request

```json
{
  "name": "string"
}
```

## Code samples

### cf CLI

```cf
cf realtime kit apps edit <app-id> \
    --name <name>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/realtime/kit/apps/$APP_ID \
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

const response = await client.realtimeKit.apps.updateAppByID(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353', name: 'name' },
);

console.log(response.data);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.realtime_kit.apps.update_app_by_id(
    app_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    name="name",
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
  response, err := client.RealtimeKit.Apps.UpdateAppByID(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    realtime_kit.AppUpdateAppByIDParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Name: cloudflare.F("name"),
    },
  )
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
    "created_at": "2019-08-24T14:15:22Z",
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "name": "string"
  },
  "success": true
}
```

- `data` (`update_app.response.200.data`; object, required)
  - `created_at` (`update_app.response.200.data.created_at`; string, optional)
    - format: `date-time`
  - `id` (`update_app.response.200.data.id`; string, optional)
    - format: `uuid`
  - `name` (`update_app.response.200.data.name`; string, optional, nullable)
- `success` (`update_app.response.200.success`; boolean, required)
  - one of `true`

### 400

Invalid request

#### Example

```json
{
  "error": {
    "code": 404,
    "message": "Error: resource not found"
  },
  "success": false
}
```

- `error` (`update_app.response.400.error`; object, required) — Object containing details of the error that occurred
  - `code` (`update_app.response.400.error.code`; number, required) — Error code
    - example: `404`
  - `message` (`update_app.response.400.error.message`; string, required) — Error message
    - example: `"Error: resource not found"`
- `success` (`update_app.response.400.success`; boolean, required) — Whether the operation succeeded or not
  - example: `false`

### 401

Unauthorized

#### Example

```json
{
  "error": {
    "code": 404,
    "message": "Error: resource not found"
  },
  "success": false
}
```

- `error` (`update_app.response.401.error`; object, required) — Object containing details of the error that occurred
  - `code` (`update_app.response.401.error.code`; number, required) — Error code
    - example: `404`
  - `message` (`update_app.response.401.error.message`; string, required) — Error message
    - example: `"Error: resource not found"`
- `success` (`update_app.response.401.success`; boolean, required) — Whether the operation succeeded or not
  - example: `false`

### 404

App not found

#### Example

```json
{
  "error": {
    "code": 404,
    "message": "Error: resource not found"
  },
  "success": false
}
```

- `error` (`update_app.response.404.error`; object, required) — Object containing details of the error that occurred
  - `code` (`update_app.response.404.error.code`; number, required) — Error code
    - example: `404`
  - `message` (`update_app.response.404.error.message`; string, required) — Error message
    - example: `"Error: resource not found"`
- `success` (`update_app.response.404.success`; boolean, required) — Whether the operation succeeded or not
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/realtime/kit/apps/methods/edit/index.md
