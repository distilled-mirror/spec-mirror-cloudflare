---
title: "Delete flag"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete flag

Path: API Reference › Flagship › Apps › Flags

`DELETE /accounts/{account_id}/flagship/apps/{app_id}/flags/{flag_key}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/flagship/apps/{app_id}/flags/{flag_key}`

Deletes a flag permanently. After deletion propagates, direct evaluations return not found; typed binding accessors may return the caller-supplied default. Cannot be undone.

Accepted token permissions (at least one required): `Flagship Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`flagship_delete_flag.path.account_id`; string, required) — Cloudflare account ID that owns the Flagship app.
- `app_id` (`flagship_delete_flag.path.app_id`; string, required) — Flagship app ID returned when the app was created.
- `flag_key` (`flagship_delete_flag.path.flag_key`; string, required) — Case-sensitive key identifying the flag within the app.

## Code samples

### cf CLI

```cf
cf flagship apps flags delete <flag-key> \
    --app-id <app-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/flagship/apps/$APP_ID/flags/$FLAG_KEY \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const flag = await client.flagship.apps.flags.delete('flag_key', {
  account_id: 'account_id',
  app_id: 'app_id',
});

console.log(flag.key);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
flag = client.flagship.apps.flags.delete(
    flag_key="flag_key",
    account_id="account_id",
    app_id="app_id",
)
print(flag.key)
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
  flag, err := client.Flagship.Apps.Flags.Delete(
    context.TODO(),
    "app_id",
    "flag_key",
    flagship.AppFlagDeleteParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", flag.Key)
}

```

### Terraform

```terraform
resource "cloudflare_flagship_flag" "example_flagship_flag" {
  account_id = "account_id"
  app_id = "app_id"
  default_variation = "x"
  enabled = true
  key = "x"
  rules = [{
    conditions = [{
      attribute = "x"
      operator = "equals"
      value = "string"
    }]
    priority = 1
    serve_variation = "x"
    rollout = {
      percentage = 0
      attribute = "x"
    }
  }]
  variations = {
    foo = "string"
  }
  description = "description"
  metadata = {
    foo = true
  }
  type = "boolean"
}

# Import an existing cloudflare_flagship_flag:
# terraform import cloudflare_flagship_flag.example '<account_id>/<app_id>/<flag_key>'
```

## Responses

### 200

Flag deleted.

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
    "key": "string"
  },
  "success": true
}
```

- `errors` (`flagship_delete_flag.response.200.errors`; array of object, required)
  - `message` (`flagship_delete_flag.response.200.errors.message`; string, required)
- `messages` (`flagship_delete_flag.response.200.messages`; array of object, required)
  - `message` (`flagship_delete_flag.response.200.messages.message`; string, required)
- `result` (`flagship_delete_flag.response.200.result`; object, required)
  - `key` (`flagship_delete_flag.response.200.result.key`; string, required)
- `success` (`flagship_delete_flag.response.200.success`; boolean, required)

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

- `errors` (`flagship_delete_flag.response.400.errors`; array of object, required)
  - `message` (`flagship_delete_flag.response.400.errors.message`; string, required)
- `messages` (`flagship_delete_flag.response.400.messages`; array of object, required)
  - `message` (`flagship_delete_flag.response.400.messages.message`; string, required)
- `result` (`flagship_delete_flag.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_delete_flag.response.400.success`; boolean, required)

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

- `errors` (`flagship_delete_flag.response.401.errors`; array of object, required)
  - `message` (`flagship_delete_flag.response.401.errors.message`; string, required)
- `messages` (`flagship_delete_flag.response.401.messages`; array of object, required)
  - `message` (`flagship_delete_flag.response.401.messages.message`; string, required)
- `result` (`flagship_delete_flag.response.401.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_delete_flag.response.401.success`; boolean, required)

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

- `errors` (`flagship_delete_flag.response.403.errors`; array of object, required)
  - `message` (`flagship_delete_flag.response.403.errors.message`; string, required)
- `messages` (`flagship_delete_flag.response.403.messages`; array of object, required)
  - `message` (`flagship_delete_flag.response.403.messages.message`; string, required)
- `result` (`flagship_delete_flag.response.403.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_delete_flag.response.403.success`; boolean, required)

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

- `errors` (`flagship_delete_flag.response.404.errors`; array of object, required)
  - `message` (`flagship_delete_flag.response.404.errors.message`; string, required)
- `messages` (`flagship_delete_flag.response.404.messages`; array of object, required)
  - `message` (`flagship_delete_flag.response.404.messages.message`; string, required)
- `result` (`flagship_delete_flag.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_delete_flag.response.404.success`; boolean, required)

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

- `errors` (`flagship_delete_flag.response.429.errors`; array of object, required)
  - `message` (`flagship_delete_flag.response.429.errors.message`; string, required)
- `messages` (`flagship_delete_flag.response.429.messages`; array of object, required)
  - `message` (`flagship_delete_flag.response.429.messages.message`; string, required)
- `result` (`flagship_delete_flag.response.429.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_delete_flag.response.429.success`; boolean, required)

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

- `errors` (`flagship_delete_flag.response.500.errors`; array of object, required)
  - `message` (`flagship_delete_flag.response.500.errors.message`; string, required)
- `messages` (`flagship_delete_flag.response.500.messages`; array of object, required)
  - `message` (`flagship_delete_flag.response.500.messages.message`; string, required)
- `result` (`flagship_delete_flag.response.500.result`; object, required, nullable)
  - one of `null`
- `success` (`flagship_delete_flag.response.500.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/flagship/apps/flags/methods/delete/index.md
