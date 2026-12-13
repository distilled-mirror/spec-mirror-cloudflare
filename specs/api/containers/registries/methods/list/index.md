---
title: "Get the list of configured registries in the account"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get the list of configured registries in the account

Path: API Reference › Containers › Registries

`GET /accounts/{account_id}/containers/registries`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/containers/registries`

Get the list of configured registries in the account.

Accepted token permissions (at least one required): `Workers Containers Write`, `Workers Containers Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`listImageRegistries.path.account_id`; string, required) — Account identifier.
  - example: `"account-123"`

## Code samples

### cf CLI

```cf
cf containers registries list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/containers/registries \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const registryListResponse of client.containers.registries.list({
  account_id: 'account-123',
})) {
  console.log(registryListResponse.created_at);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.containers.registries.list(
    account_id="account-123",
)
page = page.result[0]
print(page.created_at)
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
  page, err := client.Containers.Registries.List(context.TODO(), containers.RegistryListParams{
    AccountID: cloudflare.F("account-123"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

The list of registries that are added in the account.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "created_at": "2021-04-01T12:32:41.488Z",
      "domain": "docker.io",
      "kind": "ECR",
      "public_key": "string"
    }
  ]
}
```

- `errors` (`listImageRegistries.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`listImageRegistries.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`listImageRegistries.response.200.errors.message`; string, required)
  - `documentation_url` (`listImageRegistries.response.200.errors.documentation_url`; string, optional)
  - `source` (`listImageRegistries.response.200.errors.source`; object, optional)
    - `pointer` (`listImageRegistries.response.200.errors.source.pointer`; string, optional)
- `messages` (`listImageRegistries.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`listImageRegistries.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`listImageRegistries.response.200.messages.message`; string, required)
  - `documentation_url` (`listImageRegistries.response.200.messages.documentation_url`; string, optional)
  - `source` (`listImageRegistries.response.200.messages.source`; object, optional)
    - `pointer` (`listImageRegistries.response.200.messages.source.pointer`; string, optional)
- `success` (`listImageRegistries.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`listImageRegistries.response.200.result`; array of object, required)
  - `created_at` (`listImageRegistries.response.200.result.created_at`; string, required) — UTC timestamp string in ISO 8601 format.
    - example: `"2021-04-01T12:32:41.488Z"`
  - `domain` (`listImageRegistries.response.200.result.domain`; string, required) — A string representation of a domain name. See RFC-1034 (https://www.ietf.org/rfc/rfc1034.txt). Consider that the limit of a domain name is min 3 and max 253 ASCII characters.
    - example: `"docker.io"`
  - `kind` (`listImageRegistries.response.200.result.kind`; one of, optional) — The type of registry that is being configured.
    - one of the following: `cc_ExternalRegistryKind`, `cc_DefaultImageRegistryKind`
  - `public_key` (`listImageRegistries.response.200.result.public_key`; string, optional) — Public component of the registry credentials. For managed registries this is a base64-encoded public key; for external registries the format depends on the registry provider.

### 401

Unauthorized.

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

- `errors` (`listImageRegistries.response.401.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`listImageRegistries.response.401.messages`; array of object, required)
  - example: `[]`
- `result` (`listImageRegistries.response.401.result`; object, required, nullable)
  - one of `null`
- `success` (`listImageRegistries.response.401.success`; boolean, required) — Whether the API call was successful.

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

- `errors` (`listImageRegistries.response.500.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`listImageRegistries.response.500.messages`; array of object, required)
  - example: `[]`
- `result` (`listImageRegistries.response.500.result`; object, required, nullable)
  - one of `null`
- `success` (`listImageRegistries.response.500.success`; boolean, required) — Whether the API call was successful.


Source: https://docs.cf-api-docs.workers.dev/api/containers/registries/methods/list/index.md
