---
title: "Clear active region"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Clear active region

Path: API Reference › Zero Trust › Region

`DELETE /accounts/{account_id}/zerotrust/region`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/zerotrust/region`

Clears the account's active region. This operation is idempotent. Clearing an account without an active region returns success with a `null` `region_key`.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`zero-trust-accounts-delete-region.path.account_id`; string, required) — Cloudflare account ID
  - maxLength: `32` · example: `"699d98642c564d2e855e9661899b7252"`

## Code samples

### cf CLI

```cf
cf zero-trust region delete
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/zerotrust/region \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const activeAccountRegion = await client.zeroTrust.regions.delete({
  account_id: '699d98642c564d2e855e9661899b7252',
});

console.log(activeAccountRegion.region_key);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
active_account_region = client.zero_trust.regions.delete(
    account_id="699d98642c564d2e855e9661899b7252",
)
print(active_account_region.region_key)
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
  activeAccountRegion, err := client.ZeroTrust.Regions.Delete(context.TODO(), zero_trust.RegionDeleteParams{
    AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", activeAccountRegion.RegionKey)
}

```

## Responses

### 200

Clear active region response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "region_key": "eu"
  },
  "success": true
}
```

- `errors` (`zero-trust-accounts-delete-region.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-accounts-delete-region.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-accounts-delete-region.response.200.errors.message`; string, required)
  - `context` (`zero-trust-accounts-delete-region.response.200.errors.context`; object, optional) — Optional error-specific context.
- `messages` (`zero-trust-accounts-delete-region.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-accounts-delete-region.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-accounts-delete-region.response.200.messages.message`; string, required)
  - `context` (`zero-trust-accounts-delete-region.response.200.messages.context`; object, optional) — Optional error-specific context.
- `result` (`zero-trust-accounts-delete-region.response.200.result`; object, required)
  - `region_key` (`zero-trust-accounts-delete-region.response.200.result.region_key`; string, required, nullable) — The key of the account's active Data Localization Suite region, or `null` if the account has not selected a region.
    - minLength: `1` · pattern: `\S` · example: `"eu"`
- `success` (`zero-trust-accounts-delete-region.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Clear active region response failure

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

- `errors` (`zero-trust-accounts-delete-region.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-accounts-delete-region.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zero-trust-accounts-delete-region.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-accounts-delete-region.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/region/methods/delete/index.md
