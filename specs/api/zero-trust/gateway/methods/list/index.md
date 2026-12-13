---
title: "Get Zero Trust account information"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Zero Trust account information

Path: API Reference › Zero Trust › Gateway

`GET /accounts/{account_id}/gateway`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/gateway`

Retrieve information about the current Zero Trust account.

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`zero-trust-accounts-get-zero-trust-account-information.path.account_id`; string, required) — Specify the Cloudflare account identifier.
  - example: `"699d98642c564d2e855e9661899b7252"`

## Code samples

### cf CLI

```cf
cf zero-trust gateway list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const gateways = await client.zeroTrust.gateway.list({
  account_id: '699d98642c564d2e855e9661899b7252',
});

console.log(gateways.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
gateways = client.zero_trust.gateway.list(
    account_id="699d98642c564d2e855e9661899b7252",
)
print(gateways.id)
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
  gateways, err := client.ZeroTrust.Gateway.List(context.TODO(), zero_trust.GatewayListParams{
    AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", gateways.ID)
}

```

## Responses

### 200

Zero Trust account information response.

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

- `errors` (`zero-trust-accounts-get-zero-trust-account-information.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-accounts-get-zero-trust-account-information.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-accounts-get-zero-trust-account-information.response.200.errors.message`; string, required)
- `messages` (`zero-trust-accounts-get-zero-trust-account-information.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-accounts-get-zero-trust-account-information.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-accounts-get-zero-trust-account-information.response.200.messages.message`; string, required)
- `success` (`zero-trust-accounts-get-zero-trust-account-information.response.200.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`zero-trust-accounts-get-zero-trust-account-information.response.200.result`; object, optional)
  - `gateway_tag` (`zero-trust-accounts-get-zero-trust-account-information.response.200.result.gateway_tag`; string, optional) — Specify the gateway internal ID.
    - maxLength: `32` · example: `"f174e90afafe4643bbbc4a0ed4fc8415"`
  - `id` (`zero-trust-accounts-get-zero-trust-account-information.response.200.result.id`; string, optional) — Specify the Cloudflare account ID.
    - maxLength: `32` · example: `"699d98642c564d2e855e9661899b7252"`
  - `provider_name` (`zero-trust-accounts-get-zero-trust-account-information.response.200.result.provider_name`; string, optional) — Specify the provider name (usually Cloudflare).
    - example: `"Cloudflare"`

### 4XX

Zero Trust account information response failure.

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

- `errors` (`zero-trust-accounts-get-zero-trust-account-information.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-accounts-get-zero-trust-account-information.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-accounts-get-zero-trust-account-information.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-accounts-get-zero-trust-account-information.response.4XX.messages.message`; string, required)
- `result` (`zero-trust-accounts-get-zero-trust-account-information.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-accounts-get-zero-trust-account-information.response.4XX.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/gateway/methods/list/index.md
