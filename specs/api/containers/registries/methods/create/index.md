---
title: "Configure a private external image registry"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Configure a private external image registry

Path: API Reference › Containers › Registries

`POST /accounts/{account_id}/containers/registries`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/containers/registries`

Registers credentials for a supported private external image registry so
Containers can pull images from it. This endpoint does not create a registry
or upload an image. Public Docker Hub images and images in the Cloudflare
managed registry do not require this configuration.

Refer to [Image management](https://developers.cloudflare.com/containers/platform-details/image-management/)
for supported registries and instructions for storing registry credentials.

Accepted token permissions (at least one required): `Workers Containers Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`createImageRegistry.path.account_id`; string, required) — Account identifier.
  - example: `"account-123"`

## Request body

_Required._

- `auth` (`createImageRegistry.auth`; object, required) — Credentials for authenticating to a private external image registry. Store the private credential in [Secrets Store](https://developers.cloudflare.com/secrets-store/) before calling the API. Refer to [Image management](https://developers.cloudflare.com/containers/platform-details/image-management/) for the credential required by each supported registry provider.
  - `private_credential` (`createImageRegistry.auth.private_credential`; object, required) — A reference to the private registry credential in Secrets Store. The referenced secret must have the `containers` scope. Raw secret values are not accepted.
    - `secret_name` (`createImageRegistry.auth.private_credential.secret_name`; string, required) — Name of the secret within the store.
      - maxLength: `255` · minLength: `1` · pattern: `^[A-z0-9-_]+$` · example: `"API_KEY"`
    - `store_id` (`createImageRegistry.auth.private_credential.store_id`; string, required) — Identifier of the Secrets Store containing the secret.
      - maxLength: `32` · minLength: `32` · pattern: `^[a-f0-9]{32}$` · example: `"14758f1afd44c09b7992073ccf00b43d"`
  - `public_credential` (`createImageRegistry.auth.public_credential`; string, required) — The non-secret part of the registry credential: an AWS access key ID for ECR, a username for Docker Hub, or a service account email for Google Artifact Registry.
    - example: `"example-user"`
- `domain` (`createImageRegistry.domain`; string, required) — Hostname of the private registry, without a scheme or image path. Supported hostnames are `docker.io`, AWS ECR hostnames, and Google Artifact Registry `*-docker.pkg.dev` hostnames.
  - example: `"docker.io"`
- `kind` (`createImageRegistry.kind`; string, required) — Registry provider. This must match `domain`: `DockerHub` for `docker.io`, `ECR` for AWS ECR, or `GAR` for Google Artifact Registry.
  - one of `"ECR"`, `"DockerHub"`, `"GAR"` · example: `"ECR"`
- `is_public` (`createImageRegistry.is_public`; boolean, optional) — Omit this field or set it to `false`. Public Docker Hub images do not require registry configuration and cannot be added with this endpoint.
  - one of `false`

## Example request

```json
{
  "auth": {
    "private_credential": {
      "secret_name": "API_KEY",
      "store_id": "14758f1afd44c09b7992073ccf00b43d"
    },
    "public_credential": "example-user"
  },
  "domain": "docker.io",
  "is_public": false,
  "kind": "ECR"
}
```

## Code samples

### cf CLI

```cf
cf containers registries create \
    --auth-private-credential-secret-name <auth-private-credential-secret-name> \
    --auth-private-credential-store-id <auth-private-credential-store-id> \
    --auth-public-credential <auth-public-credential> \
    --domain <domain> \
    --kind <kind>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/containers/registries \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"auth":{"private_credential":{"secret_name":"API_KEY","store_id":"14758f1afd44c09b7992073ccf00b43d"},"public_credential":"example-user"},"domain":"docker.io","kind":"ECR"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const registry = await client.containers.registries.create({
  account_id: 'account-123',
  auth: {
    private_credential: { secret_name: 'API_KEY', store_id: '14758f1afd44c09b7992073ccf00b43d' },
    public_credential: 'example-user',
  },
  domain: 'docker.io',
  kind: 'ECR',
});

console.log(registry.created_at);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
registry = client.containers.registries.create(
    account_id="account-123",
    auth={
        "private_credential": {
            "secret_name": "API_KEY",
            "store_id": "14758f1afd44c09b7992073ccf00b43d",
        },
        "public_credential": "example-user",
    },
    domain="docker.io",
    kind="ECR",
)
print(registry.created_at)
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
  registry, err := client.Containers.Registries.New(context.TODO(), containers.RegistryNewParams{
    AccountID: cloudflare.F("account-123"),
    Auth: cloudflare.F(containers.RegistryNewParamsAuth{
      PrivateCredential: cloudflare.F(containers.RegistryNewParamsAuthPrivateCredential{
        SecretName: cloudflare.F("API_KEY"),
        StoreID: cloudflare.F("14758f1afd44c09b7992073ccf00b43d"),
      }),
      PublicCredential: cloudflare.F("example-user"),
    }),
    Domain: cloudflare.F("docker.io"),
    Kind: cloudflare.F(containers.RegistryNewParamsKindEcr),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", registry.CreatedAt)
}

```

## Responses

### 201

The external image registry configuration was added to the account.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created_at": "2021-04-01T12:32:41.488Z",
    "domain": "docker.io",
    "kind": "ECR",
    "public_key": "string"
  }
}
```

- `errors` (`createImageRegistry.response.201.errors`; array of object, required)
  - example: `[]`
  - `code` (`createImageRegistry.response.201.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`createImageRegistry.response.201.errors.message`; string, required)
  - `documentation_url` (`createImageRegistry.response.201.errors.documentation_url`; string, optional)
  - `source` (`createImageRegistry.response.201.errors.source`; object, optional)
    - `pointer` (`createImageRegistry.response.201.errors.source.pointer`; string, optional)
- `messages` (`createImageRegistry.response.201.messages`; array of object, required)
  - example: `[]`
  - `code` (`createImageRegistry.response.201.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`createImageRegistry.response.201.messages.message`; string, required)
  - `documentation_url` (`createImageRegistry.response.201.messages.documentation_url`; string, optional)
  - `source` (`createImageRegistry.response.201.messages.source`; object, optional)
    - `pointer` (`createImageRegistry.response.201.messages.source.pointer`; string, optional)
- `success` (`createImageRegistry.response.201.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`createImageRegistry.response.201.result`; object, required) — An image registry added in a customer account.
  - `created_at` (`createImageRegistry.response.201.result.created_at`; string, required) — UTC timestamp string in ISO 8601 format.
    - example: `"2021-04-01T12:32:41.488Z"`
  - `domain` (`createImageRegistry.response.201.result.domain`; string, required) — A string representation of a domain name. See RFC-1034 (https://www.ietf.org/rfc/rfc1034.txt). Consider that the limit of a domain name is min 3 and max 253 ASCII characters.
    - example: `"docker.io"`
  - `kind` (`createImageRegistry.response.201.result.kind`; one of, optional) — The type of registry that is being configured.
    - one of the following: `cc_ExternalRegistryKind`, `cc_DefaultImageRegistryKind`
  - `public_key` (`createImageRegistry.response.201.result.public_key`; string, optional) — Public component of the registry credentials. For managed registries this is a base64-encoded public key; for external registries the format depends on the registry provider.

### 400

Image registry input is malformed, see the error details.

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

- `errors` (`createImageRegistry.response.400.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`createImageRegistry.response.400.messages`; array of object, required)
  - example: `[]`
- `result` (`createImageRegistry.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`createImageRegistry.response.400.success`; boolean, required) — Whether the API call was successful.

### 403

The registry that is being added is not allowed.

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

- `errors` (`createImageRegistry.response.403.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`createImageRegistry.response.403.messages`; array of object, required)
  - example: `[]`
- `result` (`createImageRegistry.response.403.result`; object, required, nullable)
  - one of `null`
- `success` (`createImageRegistry.response.403.success`; boolean, required) — Whether the API call was successful.

### 409

The image registry already exists in the account.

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

- `errors` (`createImageRegistry.response.409.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`createImageRegistry.response.409.messages`; array of object, required)
  - example: `[]`
- `result` (`createImageRegistry.response.409.result`; object, required, nullable)
  - one of `null`
- `success` (`createImageRegistry.response.409.success`; boolean, required) — Whether the API call was successful.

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

- `errors` (`createImageRegistry.response.500.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`createImageRegistry.response.500.messages`; array of object, required)
  - example: `[]`
- `result` (`createImageRegistry.response.500.result`; object, required, nullable)
  - one of `null`
- `success` (`createImageRegistry.response.500.success`; boolean, required) — Whether the API call was successful.


Source: https://docs.cf-api-docs.workers.dev/api/containers/registries/methods/create/index.md
