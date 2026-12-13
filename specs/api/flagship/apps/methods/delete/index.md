---
title: "Delete app"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete app

Path: API Reference › Flagship › Apps

`DELETE /accounts/{account_id}/flagship/apps/{app_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/flagship/apps/{app_id}`

Deletes an app and all its flags and changelog history. Returns 409 if any Worker still references this app via a Flagship binding.

Accepted token permissions (at least one required): `Flagship Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`flagship_delete_app.path.account_id`; string, required) — Cloudflare account ID that owns the Flagship app.
- `app_id` (`flagship_delete_app.path.app_id`; string, required) — Flagship app ID returned when the app was created.

## Code samples

### cf CLI

```cf
cf flagship apps delete <app-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/flagship/apps/$APP_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const app = await client.flagship.apps.delete('app_id', { account_id: 'account_id' });

console.log(app.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
app = client.flagship.apps.delete(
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
  app, err := client.Flagship.Apps.Delete(
    context.TODO(),
    "app_id",
    flagship.AppDeleteParams{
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

App deleted.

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
    "id": "string"
  },
  "success": true
}
```

- `errors` (`flagship_delete_app.response.200.errors`; array of object, required)
  - `message` (`flagship_delete_app.response.200.errors.message`; string, required)
- `messages` (`flagship_delete_app.response.200.messages`; array of object, required)
  - `message` (`flagship_delete_app.response.200.messages.message`; string, required)
- `result` (`flagship_delete_app.response.200.result`; object, required)
  - `id` (`flagship_delete_app.response.200.result.id`; string, required)
- `success` (`flagship_delete_app.response.200.success`; boolean, required)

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

- `errors` (`flagship_delete_app.response.400.errors`; array of object, required)
  - `message` (`flagship_delete_app.response.400.errors.message`; string, required)
- `messages` (`flagship_delete_app.response.400.messages`; array of object, required)
  - `message` (`flagship_delete_app.response.400.messages.message`; string, required)
- `result` (`flagship_delete_app.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_delete_app.response.400.success`; boolean, required)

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

- `errors` (`flagship_delete_app.response.401.errors`; array of object, required)
  - `message` (`flagship_delete_app.response.401.errors.message`; string, required)
- `messages` (`flagship_delete_app.response.401.messages`; array of object, required)
  - `message` (`flagship_delete_app.response.401.messages.message`; string, required)
- `result` (`flagship_delete_app.response.401.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_delete_app.response.401.success`; boolean, required)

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

- `errors` (`flagship_delete_app.response.403.errors`; array of object, required)
  - `message` (`flagship_delete_app.response.403.errors.message`; string, required)
- `messages` (`flagship_delete_app.response.403.messages`; array of object, required)
  - `message` (`flagship_delete_app.response.403.messages.message`; string, required)
- `result` (`flagship_delete_app.response.403.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_delete_app.response.403.success`; boolean, required)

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

- `errors` (`flagship_delete_app.response.404.errors`; array of object, required)
  - `message` (`flagship_delete_app.response.404.errors.message`; string, required)
- `messages` (`flagship_delete_app.response.404.messages`; array of object, required)
  - `message` (`flagship_delete_app.response.404.messages.message`; string, required)
- `result` (`flagship_delete_app.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_delete_app.response.404.success`; boolean, required)

### 409

Conflict — app is bound to Worker scripts.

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

- `errors` (`flagship_delete_app.response.409.errors`; array of object, required)
  - `message` (`flagship_delete_app.response.409.errors.message`; string, required)
- `messages` (`flagship_delete_app.response.409.messages`; array of object, required)
  - `message` (`flagship_delete_app.response.409.messages.message`; string, required)
- `result` (`flagship_delete_app.response.409.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_delete_app.response.409.success`; boolean, required)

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

- `errors` (`flagship_delete_app.response.429.errors`; array of object, required)
  - `message` (`flagship_delete_app.response.429.errors.message`; string, required)
- `messages` (`flagship_delete_app.response.429.messages`; array of object, required)
  - `message` (`flagship_delete_app.response.429.messages.message`; string, required)
- `result` (`flagship_delete_app.response.429.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_delete_app.response.429.success`; boolean, required)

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

- `errors` (`flagship_delete_app.response.500.errors`; array of object, required)
  - `message` (`flagship_delete_app.response.500.errors.message`; string, required)
- `messages` (`flagship_delete_app.response.500.messages`; array of object, required)
  - `message` (`flagship_delete_app.response.500.messages.message`; string, required)
- `result` (`flagship_delete_app.response.500.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_delete_app.response.500.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/flagship/apps/methods/delete/index.md
