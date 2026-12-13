---
title: "Create Zero Trust account"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create Zero Trust account

Path: API Reference › Zero Trust › Gateway

`POST /accounts/{account_id}/gateway`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/gateway`

Create a Zero Trust account for an existing Cloudflare account.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`zero-trust-accounts-create-zero-trust-account.path.account_id`; string, required) — Specify the Cloudflare account identifier.
  - example: `"699d98642c564d2e855e9661899b7252"`

## Code samples

### cf CLI

```cf
cf zero-trust gateway create
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const gateway = await client.zeroTrust.gateway.create({
  account_id: '699d98642c564d2e855e9661899b7252',
});

console.log(gateway.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
gateway = client.zero_trust.gateway.create(
    account_id="699d98642c564d2e855e9661899b7252",
)
print(gateway.id)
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
  gateway, err := client.ZeroTrust.Gateway.New(context.TODO(), zero_trust.GatewayNewParams{
    AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", gateway.ID)
}

```

## Responses

### 200

Create Zero Trust account response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "gateway_tag": "f174e90afafe4643bbbc4a0ed4fc8415",
    "id": "699d98642c564d2e855e9661899b7252",
    "provider_name": "Cloudflare"
  }
}
```

- `errors` (`zero-trust-accounts-create-zero-trust-account.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-accounts-create-zero-trust-account.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-accounts-create-zero-trust-account.response.200.errors.message`; string, required)
- `messages` (`zero-trust-accounts-create-zero-trust-account.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-accounts-create-zero-trust-account.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-accounts-create-zero-trust-account.response.200.messages.message`; string, required)
- `success` (`zero-trust-accounts-create-zero-trust-account.response.200.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`zero-trust-accounts-create-zero-trust-account.response.200.result`; object, optional)
  - `gateway_tag` (`zero-trust-accounts-create-zero-trust-account.response.200.result.gateway_tag`; string, optional) — Specify the gateway internal ID.
    - maxLength: `32` · example: `"f174e90afafe4643bbbc4a0ed4fc8415"`
  - `id` (`zero-trust-accounts-create-zero-trust-account.response.200.result.id`; string, optional) — Specify the Cloudflare account ID.
    - maxLength: `32` · example: `"699d98642c564d2e855e9661899b7252"`
  - `provider_name` (`zero-trust-accounts-create-zero-trust-account.response.200.result.provider_name`; string, optional) — Specify the provider name (usually Cloudflare).
    - example: `"Cloudflare"`

### 4XX

Create Zero Trust account response failure.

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

- `errors` (`zero-trust-accounts-create-zero-trust-account.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-accounts-create-zero-trust-account.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-accounts-create-zero-trust-account.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-accounts-create-zero-trust-account.response.4XX.messages.message`; string, required)
- `result` (`zero-trust-accounts-create-zero-trust-account.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-accounts-create-zero-trust-account.response.4XX.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/gateway/methods/create/index.md
