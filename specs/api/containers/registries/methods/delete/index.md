---
title: "Delete a registry from the account"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a registry from the account

Path: API Reference › Containers › Registries

`DELETE /accounts/{account_id}/containers/registries/{domain}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/containers/registries/{domain}`

Delete a registry from the account, this will prevent Containers from pulling images from the registry.

Accepted token permissions (at least one required): `Workers Containers Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`deleteImageRegistry.path.account_id`; string, required) — Account identifier.
  - example: `"account-123"`
- `domain` (`deleteImageRegistry.path.domain`; string, required) — The domain to delete.

## Code samples

### cf CLI

```cf
cf containers registries delete <domain>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/containers/registries/$DOMAIN \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const registry = await client.containers.registries.delete('domain', { account_id: 'account-123' });

console.log(registry.domain);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
registry = client.containers.registries.delete(
    domain="domain",
    account_id="account-123",
)
print(registry.domain)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/containers"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  registry, err := client.Containers.Registries.Delete(
    context.TODO(),
    "domain",
    containers.RegistryDeleteParams{
      AccountID: cloudflare.F("account-123"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", registry.Domain)
}

```

## Responses

### 200

The image registry is deleted.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "domain": "docker.io"
  }
}
```

- `errors` (`deleteImageRegistry.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`deleteImageRegistry.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`deleteImageRegistry.response.200.errors.message`; string, required)
  - `documentation_url` (`deleteImageRegistry.response.200.errors.documentation_url`; string, optional)
  - `source` (`deleteImageRegistry.response.200.errors.source`; object, optional)
    - `pointer` (`deleteImageRegistry.response.200.errors.source.pointer`; string, optional)
- `messages` (`deleteImageRegistry.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`deleteImageRegistry.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`deleteImageRegistry.response.200.messages.message`; string, required)
  - `documentation_url` (`deleteImageRegistry.response.200.messages.documentation_url`; string, optional)
  - `source` (`deleteImageRegistry.response.200.messages.source`; object, optional)
    - `pointer` (`deleteImageRegistry.response.200.messages.source.pointer`; string, optional)
- `success` (`deleteImageRegistry.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`deleteImageRegistry.response.200.result`; object, required) — Result of deleting an image registry from a Containers account.
  - `domain` (`deleteImageRegistry.response.200.result.domain`; string, required) — A string representation of a domain name. See RFC-1034 (https://www.ietf.org/rfc/rfc1034.txt). Consider that the limit of a domain name is min 3 and max 253 ASCII characters.
    - example: `"docker.io"`

### 403

The image registry cannot be deleted.

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": true
}
```

- `errors` (`deleteImageRegistry.response.403.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`deleteImageRegistry.response.403.messages`; array of object, required)
  - example: `[]`
- `result` (`deleteImageRegistry.response.403.result`; object, required, nullable)
  - one of `null`
- `success` (`deleteImageRegistry.response.403.success`; boolean, required) — Whether the API call was successful.

### 404

The image registry does not exist.

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": true
}
```

- `errors` (`deleteImageRegistry.response.404.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`deleteImageRegistry.response.404.messages`; array of object, required)
  - example: `[]`
- `result` (`deleteImageRegistry.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`deleteImageRegistry.response.404.success`; boolean, required) — Whether the API call was successful.

### 409

The image registry cannot be deleted because it is still referenced by applications on the account.

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": true
}
```

- `errors` (`deleteImageRegistry.response.409.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`deleteImageRegistry.response.409.messages`; array of object, required)
  - example: `[]`
- `result` (`deleteImageRegistry.response.409.result`; object, required, nullable)
  - one of `null`
- `success` (`deleteImageRegistry.response.409.success`; boolean, required) — Whether the API call was successful.

### 500

An internal error has occurred.

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": true
}
```

- `errors` (`deleteImageRegistry.response.500.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`deleteImageRegistry.response.500.messages`; array of object, required)
  - example: `[]`
- `result` (`deleteImageRegistry.response.500.result`; object, required, nullable)
  - one of `null`
- `success` (`deleteImageRegistry.response.500.success`; boolean, required) — Whether the API call was successful.


Source: https://docs.cf-api-docs.workers.dev/api/containers/registries/methods/delete/index.md
