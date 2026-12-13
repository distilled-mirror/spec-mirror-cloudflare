---
title: "Update app"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update app

Path: API Reference › Flagship › Apps

`PUT /accounts/{account_id}/flagship/apps/{app_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/flagship/apps/{app_id}`

Updates an app. Only `name` is mutable.

Accepted token permissions (at least one required): `Flagship Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`flagship_update_app.path.account_id`; string, required) — Cloudflare account ID that owns the Flagship app.
- `app_id` (`flagship_update_app.path.app_id`; string, required) — Flagship app ID returned when the app was created.

## Request body

_Required._

- `name` (`flagship_update_app.name`; string, optional) — Name of the Flagship app (1–64 letters, numbers, hyphens, or underscores).
  - maxLength: `64` · minLength: `1` · pattern: `^[a-zA-Z0-9_-]+$`

## Example request

```json
{
  "name": "string"
}
```

## Code samples

### cf CLI

```cf
cf flagship apps update <app-id>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/flagship/apps/$APP_ID \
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

const app = await client.flagship.apps.update('app_id', { account_id: 'account_id' });

console.log(app.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
app = client.flagship.apps.update(
    app_id="app_id",
    account_id="account_id",
)
print(app.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/flagship"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  app, err := client.Flagship.Apps.Update(
    context.TODO(),
    "app_id",
    flagship.AppUpdateParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", app.ID)
}

```

### Terraform

```terraform
resource "cloudflare_flagship_app" "example_flagship_app" {
  account_id = "account_id"
  name = "x"
}

# Import an existing cloudflare_flagship_app:
# terraform import cloudflare_flagship_app.example '<account_id>/<app_id>'
```

## Responses

### 200

Updated app.

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "result": {
    "created_at": "string",
    "id": "string",
    "name": "string",
    "updated_at": "string",
    "updated_by": "string"
  },
  "success": true
}
```

- `errors` (`flagship_update_app.response.200.errors`; array of object, required)
  - `message` (`flagship_update_app.response.200.errors.message`; string, required)
- `messages` (`flagship_update_app.response.200.messages`; array of object, required)
  - `message` (`flagship_update_app.response.200.messages.message`; string, required)
- `result` (`flagship_update_app.response.200.result`; object, required)
  - `created_at` (`flagship_update_app.response.200.result.created_at`; string, required)
  - `id` (`flagship_update_app.response.200.result.id`; string, required)
  - `name` (`flagship_update_app.response.200.result.name`; string, required)
  - `updated_at` (`flagship_update_app.response.200.result.updated_at`; string, required)
  - `updated_by` (`flagship_update_app.response.200.result.updated_by`; string, required) — Email of the actor who last modified the app, or `unknown` when unavailable.
- `success` (`flagship_update_app.response.200.success`; boolean, required)

### 400

Bad request.

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "result": null,
  "success": true
}
```

- `errors` (`flagship_update_app.response.400.errors`; array of object, required)
  - `message` (`flagship_update_app.response.400.errors.message`; string, required)
- `messages` (`flagship_update_app.response.400.messages`; array of object, required)
  - `message` (`flagship_update_app.response.400.messages.message`; string, required)
- `result` (`flagship_update_app.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_update_app.response.400.success`; boolean, required)

### 401

Unauthorized.

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "result": null,
  "success": true
}
```

- `errors` (`flagship_update_app.response.401.errors`; array of object, required)
  - `message` (`flagship_update_app.response.401.errors.message`; string, required)
- `messages` (`flagship_update_app.response.401.messages`; array of object, required)
  - `message` (`flagship_update_app.response.401.messages.message`; string, required)
- `result` (`flagship_update_app.response.401.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_update_app.response.401.success`; boolean, required)

### 403

Forbidden.

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "result": null,
  "success": true
}
```

- `errors` (`flagship_update_app.response.403.errors`; array of object, required)
  - `message` (`flagship_update_app.response.403.errors.message`; string, required)
- `messages` (`flagship_update_app.response.403.messages`; array of object, required)
  - `message` (`flagship_update_app.response.403.messages.message`; string, required)
- `result` (`flagship_update_app.response.403.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_update_app.response.403.success`; boolean, required)

### 404

Not found.

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "result": null,
  "success": true
}
```

- `errors` (`flagship_update_app.response.404.errors`; array of object, required)
  - `message` (`flagship_update_app.response.404.errors.message`; string, required)
- `messages` (`flagship_update_app.response.404.messages`; array of object, required)
  - `message` (`flagship_update_app.response.404.messages.message`; string, required)
- `result` (`flagship_update_app.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_update_app.response.404.success`; boolean, required)

### 429

Too many requests.

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "result": null,
  "success": true
}
```

- `errors` (`flagship_update_app.response.429.errors`; array of object, required)
  - `message` (`flagship_update_app.response.429.errors.message`; string, required)
- `messages` (`flagship_update_app.response.429.messages`; array of object, required)
  - `message` (`flagship_update_app.response.429.messages.message`; string, required)
- `result` (`flagship_update_app.response.429.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_update_app.response.429.success`; boolean, required)

### 500

Internal server error.

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "messages": [
    {
      "message": "string"
    }
  ],
  "result": null,
  "success": true
}
```

- `errors` (`flagship_update_app.response.500.errors`; array of object, required)
  - `message` (`flagship_update_app.response.500.errors.message`; string, required)
- `messages` (`flagship_update_app.response.500.messages`; array of object, required)
  - `message` (`flagship_update_app.response.500.messages.message`; string, required)
- `result` (`flagship_update_app.response.500.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_update_app.response.500.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/flagship/apps/methods/update/index.md
