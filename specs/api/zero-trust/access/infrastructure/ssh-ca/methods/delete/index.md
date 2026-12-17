---
title: "Delete the SSH Certificate Authority (CA)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete the SSH Certificate Authority (CA)

Path: API Reference › Zero Trust › Access › Infrastructure › SSH CA

`DELETE /accounts/{account_id}/access/gateway_ca`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/gateway_ca`

Deletes the account's SSH Certificate Authority (CA). Succeeds, with an empty `id`, if the account has none.

Accepted token permissions (at least one required): `Access: SSH Auditing Write`, `Zero Trust Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`access-gateway-ca-delete-an-SSH-ca.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf zero-trust access infrastructure ssh-ca delete
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/gateway_ca \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const gatewayCA = await client.zeroTrust.access.gatewayCA.delete(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(gatewayCA.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
gateway_ca = client.zero_trust.access.gateway_ca.delete(
    certificate_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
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
  gatewayCA, err := client.ZeroTrust.Access.GatewayCA.Delete(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.AccessGatewayCADeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", gatewayCA.ID)
}

```

## Responses

### 202

Delete the SSH Certificate Authority (CA) response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
  }
}
```

- `errors` (`access-gateway-ca-delete-an-SSH-ca.response.202.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-gateway-ca-delete-an-SSH-ca.response.202.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-gateway-ca-delete-an-SSH-ca.response.202.errors.message`; string, required)
  - `documentation_url` (`access-gateway-ca-delete-an-SSH-ca.response.202.errors.documentation_url`; string, optional)
  - `source` (`access-gateway-ca-delete-an-SSH-ca.response.202.errors.source`; object, optional)
    - `pointer` (`access-gateway-ca-delete-an-SSH-ca.response.202.errors.source.pointer`; string, optional)
- `messages` (`access-gateway-ca-delete-an-SSH-ca.response.202.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-gateway-ca-delete-an-SSH-ca.response.202.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-gateway-ca-delete-an-SSH-ca.response.202.messages.message`; string, required)
  - `documentation_url` (`access-gateway-ca-delete-an-SSH-ca.response.202.messages.documentation_url`; string, optional)
  - `source` (`access-gateway-ca-delete-an-SSH-ca.response.202.messages.source`; object, optional)
    - `pointer` (`access-gateway-ca-delete-an-SSH-ca.response.202.messages.source.pointer`; string, optional)
- `success` (`access-gateway-ca-delete-an-SSH-ca.response.202.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`access-gateway-ca-delete-an-SSH-ca.response.202.result`; object, optional)
  - `id` (`access-gateway-ca-delete-an-SSH-ca.response.202.result.id`; string, optional) — UUID.
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

### 4XX

Delete the SSH Certificate Authority (CA) response failure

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

- `errors` (`access-gateway-ca-delete-an-SSH-ca.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-gateway-ca-delete-an-SSH-ca.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-gateway-ca-delete-an-SSH-ca.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-gateway-ca-delete-an-SSH-ca.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/infrastructure/ssh-ca/methods/delete/index.md
