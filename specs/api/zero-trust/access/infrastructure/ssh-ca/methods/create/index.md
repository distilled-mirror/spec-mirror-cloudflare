---
title: "Add a new SSH Certificate Authority (CA)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Add a new SSH Certificate Authority (CA)

Path: API Reference › Zero Trust › Access › Infrastructure › SSH CA

`POST /accounts/{account_id}/access/gateway_ca`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/gateway_ca`

Adds a new SSH Certificate Authority (CA). An account has at most one. Returns 409 with error code 12114 if the account already has one.

Accepted token permissions (at least one required): `Access: SSH Auditing Write`, `Zero Trust Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`access-gateway-ca-add-an-SSH-ca.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf zero-trust access infrastructure ssh-ca create
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/gateway_ca \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const gatewayCA = await client.zeroTrust.access.gatewayCA.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(gatewayCA.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
gateway_ca = client.zero_trust.access.gateway_ca.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(gateway_ca.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  gatewayCA, err := client.ZeroTrust.Access.GatewayCA.New(context.TODO(), zero_trust.AccessGatewayCANewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", gatewayCA.ID)
}

```

## Responses

### 201

Add a new SSH Certificate Authority (CA) response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "string",
    "public_key": "string"
  }
}
```

- `errors` (`access-gateway-ca-add-an-SSH-ca.response.201.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-gateway-ca-add-an-SSH-ca.response.201.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-gateway-ca-add-an-SSH-ca.response.201.errors.message`; string, required)
  - `documentation_url` (`access-gateway-ca-add-an-SSH-ca.response.201.errors.documentation_url`; string, optional)
  - `source` (`access-gateway-ca-add-an-SSH-ca.response.201.errors.source`; object, optional)
    - `pointer` (`access-gateway-ca-add-an-SSH-ca.response.201.errors.source.pointer`; string, optional)
- `messages` (`access-gateway-ca-add-an-SSH-ca.response.201.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-gateway-ca-add-an-SSH-ca.response.201.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-gateway-ca-add-an-SSH-ca.response.201.messages.message`; string, required)
  - `documentation_url` (`access-gateway-ca-add-an-SSH-ca.response.201.messages.documentation_url`; string, optional)
  - `source` (`access-gateway-ca-add-an-SSH-ca.response.201.messages.source`; object, optional)
    - `pointer` (`access-gateway-ca-add-an-SSH-ca.response.201.messages.source.pointer`; string, optional)
- `success` (`access-gateway-ca-add-an-SSH-ca.response.201.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`access-gateway-ca-add-an-SSH-ca.response.201.result`; object, optional)
  - `id` (`access-gateway-ca-add-an-SSH-ca.response.201.result.id`; string, optional) — The key ID of this certificate.
  - `public_key` (`access-gateway-ca-add-an-SSH-ca.response.201.result.public_key`; string, optional) — The public key of this certificate.

### 4XX

Add a new SSH Certificate Authority (CA) response failure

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
  "success": false
}
```

- `errors` (`access-gateway-ca-add-an-SSH-ca.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-gateway-ca-add-an-SSH-ca.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-gateway-ca-add-an-SSH-ca.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-gateway-ca-add-an-SSH-ca.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/infrastructure/ssh-ca/methods/create/index.md
