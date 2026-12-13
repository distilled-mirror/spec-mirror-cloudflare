---
title: "List apps"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List apps

Path: API Reference › Flagship › Apps

`GET /accounts/{account_id}/flagship/apps`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/flagship/apps`

Lists all Flagship apps in the account. Returns identity and audit fields only; flag definitions are not included.

Accepted token permissions (at least one required): `Flagship Read`, `Flagship Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`flagship_list_apps.path.account_id`; string, required) — Cloudflare account ID that owns the Flagship app.

## Code samples

### cf CLI

```cf
cf flagship apps list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/flagship/apps \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const appListResponse of client.flagship.apps.list({ account_id: 'account_id' })) {
  console.log(appListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.flagship.apps.list(
    account_id="account_id",
)
page = page.result[0]
print(page.id)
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
  page, err := client.Flagship.Apps.List(context.TODO(), flagship.AppListParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_flagship_apps" "example_flagship_apps" {
  account_id = "account_id"
}
```

## Responses

### 200

List of apps.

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
  "result": [
    {
      "created_at": "string",
      "id": "string",
      "name": "string",
      "updated_at": "string",
      "updated_by": "string"
    }
  ],
  "success": true
}
```

- `errors` (`flagship_list_apps.response.200.errors`; array of object, required)
  - `message` (`flagship_list_apps.response.200.errors.message`; string, required)
- `messages` (`flagship_list_apps.response.200.messages`; array of object, required)
  - `message` (`flagship_list_apps.response.200.messages.message`; string, required)
- `result` (`flagship_list_apps.response.200.result`; array of object, required)
  - `created_at` (`flagship_list_apps.response.200.result.created_at`; string, required)
  - `id` (`flagship_list_apps.response.200.result.id`; string, required)
  - `name` (`flagship_list_apps.response.200.result.name`; string, required)
  - `updated_at` (`flagship_list_apps.response.200.result.updated_at`; string, required)
  - `updated_by` (`flagship_list_apps.response.200.result.updated_by`; string, required) — Email of the actor who last modified the app, or `unknown` when unavailable.
- `success` (`flagship_list_apps.response.200.success`; boolean, required)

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

- `errors` (`flagship_list_apps.response.400.errors`; array of object, required)
  - `message` (`flagship_list_apps.response.400.errors.message`; string, required)
- `messages` (`flagship_list_apps.response.400.messages`; array of object, required)
  - `message` (`flagship_list_apps.response.400.messages.message`; string, required)
- `result` (`flagship_list_apps.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_list_apps.response.400.success`; boolean, required)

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

- `errors` (`flagship_list_apps.response.401.errors`; array of object, required)
  - `message` (`flagship_list_apps.response.401.errors.message`; string, required)
- `messages` (`flagship_list_apps.response.401.messages`; array of object, required)
  - `message` (`flagship_list_apps.response.401.messages.message`; string, required)
- `result` (`flagship_list_apps.response.401.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_list_apps.response.401.success`; boolean, required)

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

- `errors` (`flagship_list_apps.response.403.errors`; array of object, required)
  - `message` (`flagship_list_apps.response.403.errors.message`; string, required)
- `messages` (`flagship_list_apps.response.403.messages`; array of object, required)
  - `message` (`flagship_list_apps.response.403.messages.message`; string, required)
- `result` (`flagship_list_apps.response.403.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_list_apps.response.403.success`; boolean, required)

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

- `errors` (`flagship_list_apps.response.404.errors`; array of object, required)
  - `message` (`flagship_list_apps.response.404.errors.message`; string, required)
- `messages` (`flagship_list_apps.response.404.messages`; array of object, required)
  - `message` (`flagship_list_apps.response.404.messages.message`; string, required)
- `result` (`flagship_list_apps.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_list_apps.response.404.success`; boolean, required)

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

- `errors` (`flagship_list_apps.response.429.errors`; array of object, required)
  - `message` (`flagship_list_apps.response.429.errors.message`; string, required)
- `messages` (`flagship_list_apps.response.429.messages`; array of object, required)
  - `message` (`flagship_list_apps.response.429.messages.message`; string, required)
- `result` (`flagship_list_apps.response.429.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_list_apps.response.429.success`; boolean, required)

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

- `errors` (`flagship_list_apps.response.500.errors`; array of object, required)
  - `message` (`flagship_list_apps.response.500.errors.message`; string, required)
- `messages` (`flagship_list_apps.response.500.messages`; array of object, required)
  - `message` (`flagship_list_apps.response.500.messages.message`; string, required)
- `result` (`flagship_list_apps.response.500.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_list_apps.response.500.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/flagship/apps/methods/list/index.md
