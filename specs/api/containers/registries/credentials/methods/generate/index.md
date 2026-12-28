---
title: "Generate a JWT to interact with the specified image registry."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Generate a JWT to interact with the specified image registry.

Path: API Reference › Containers › Registries › Credentials

`POST /accounts/{account_id}/containers/registries/{domain}/credentials`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/containers/registries/{domain}/credentials`

Generates credentials for accessing a configured container image registry.

Accepted token permissions (at least one required): `Workers Containers Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`generateImageRegistryCredentials.path.account_id`; string, required) — Account identifier.
  - example: `"account-123"`
- `domain` (`generateImageRegistryCredentials.path.domain`; string, required) — The domain to get credentials for.
  - example: `"registry.cloudflare.com"`

## Request body

_Required._

- `expiration_minutes` (`generateImageRegistryCredentials.expiration_minutes`; integer, optional) — The number of minutes Cloudflare managed registry credentials stay valid. Required for managed registries and must remain positive. Cloudflare ignores this value for external registries.
  - minimum: `1`
- `permissions` (`generateImageRegistryCredentials.permissions`; array of string, optional) — The permissions for Cloudflare managed registry credentials. Required for managed registries. Cloudflare ignores this value for external registries.
  - one of `"pull"`, `"push"`, `"list"`
- `service` (`generateImageRegistryCredentials.service`; string, optional) — A name for the workload that uses Cloudflare managed registry credentials, so that its credentials can be revoked together. Must be a single DNS label of at most 63 lowercase letters, digits, and hyphens. The `cf-` prefix is reserved. For external registries, Cloudflare validates the value and then ignores it.
  - maxLength: `63` · pattern: `^[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?$`

## Example request

```json
{
  "expiration_minutes": 1,
  "permissions": [
    "pull"
  ],
  "service": "string"
}
```

## Code samples

### cf CLI

```cf
cf containers registries credentials generate <domain>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/containers/registries/$DOMAIN/credentials \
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

const response = await client.containers.registries.credentials.generate(
  'registry.cloudflare.com',
  { account_id: 'account-123' },
);

console.log(response.account_id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.containers.registries.credentials.generate(
    domain="registry.cloudflare.com",
    account_id="account-123",
)
print(response.account_id)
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
  response, err := client.Containers.Registries.Credentials.Generate(
    context.TODO(),
    "registry.cloudflare.com",
    containers.RegistryCredentialGenerateParams{
      AccountID: cloudflare.F("account-123"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.AccountID)
}

```

## Responses

### 201

Credentials with scoped permissions to access the registry.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "account_id": "string",
    "password": "string",
    "registry_host": "string",
    "username": "string"
  }
}
```

- `errors` (`generateImageRegistryCredentials.response.201.errors`; array of object, required)
  - example: `[]`
  - `code` (`generateImageRegistryCredentials.response.201.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`generateImageRegistryCredentials.response.201.errors.message`; string, required)
  - `documentation_url` (`generateImageRegistryCredentials.response.201.errors.documentation_url`; string, optional)
  - `source` (`generateImageRegistryCredentials.response.201.errors.source`; object, optional)
    - `pointer` (`generateImageRegistryCredentials.response.201.errors.source.pointer`; string, optional)
- `messages` (`generateImageRegistryCredentials.response.201.messages`; array of object, required)
  - example: `[]`
  - `code` (`generateImageRegistryCredentials.response.201.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`generateImageRegistryCredentials.response.201.messages.message`; string, required)
  - `documentation_url` (`generateImageRegistryCredentials.response.201.messages.documentation_url`; string, optional)
  - `source` (`generateImageRegistryCredentials.response.201.messages.source`; object, optional)
    - `pointer` (`generateImageRegistryCredentials.response.201.messages.source.pointer`; string, optional)
- `success` (`generateImageRegistryCredentials.response.201.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`generateImageRegistryCredentials.response.201.result`; object, required) — Credentials returned for an authenticated registry configured on a Containers account.
  - `account_id` (`generateImageRegistryCredentials.response.201.result.account_id`; string, required) — A unique identifier for the user's account.
  - `password` (`generateImageRegistryCredentials.response.201.result.password`; string, required) — The password to use when authenticating to the image registry.
  - `registry_host` (`generateImageRegistryCredentials.response.201.result.registry_host`; string, required) — The domain of the image registry these credentials target.
  - `username` (`generateImageRegistryCredentials.response.201.result.username`; string, required) — The username to use when authenticating to the image registry.

### 400

Bad Request that contains a specific constant code and details object about the error.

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

- `errors` (`generateImageRegistryCredentials.response.400.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`generateImageRegistryCredentials.response.400.messages`; array of object, required)
  - example: `[]`
- `result` (`generateImageRegistryCredentials.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`generateImageRegistryCredentials.response.400.success`; boolean, required) — Whether the API call was successful.

### 403

The requested token permissions are not allowed for this account.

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

- `errors` (`generateImageRegistryCredentials.response.403.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`generateImageRegistryCredentials.response.403.messages`; array of object, required)
  - example: `[]`
- `result` (`generateImageRegistryCredentials.response.403.result`; object, required, nullable)
  - one of `null`
- `success` (`generateImageRegistryCredentials.response.403.success`; boolean, required) — Whether the API call was successful.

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

- `errors` (`generateImageRegistryCredentials.response.404.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`generateImageRegistryCredentials.response.404.messages`; array of object, required)
  - example: `[]`
- `result` (`generateImageRegistryCredentials.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`generateImageRegistryCredentials.response.404.success`; boolean, required) — Whether the API call was successful.

### 409

The registry was configured as public, so credentials can not be generated.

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

- `errors` (`generateImageRegistryCredentials.response.409.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`generateImageRegistryCredentials.response.409.messages`; array of object, required)
  - example: `[]`
- `result` (`generateImageRegistryCredentials.response.409.result`; object, required, nullable)
  - one of `null`
- `success` (`generateImageRegistryCredentials.response.409.success`; boolean, required) — Whether the API call was successful.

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

- `errors` (`generateImageRegistryCredentials.response.500.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`generateImageRegistryCredentials.response.500.messages`; array of object, required)
  - example: `[]`
- `result` (`generateImageRegistryCredentials.response.500.result`; object, required, nullable)
  - one of `null`
- `success` (`generateImageRegistryCredentials.response.500.success`; boolean, required) — Whether the API call was successful.


Source: https://docs.cf-api-docs.workers.dev/api/containers/registries/credentials/methods/generate/index.md
