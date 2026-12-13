---
title: "Select region"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Select region

Path: API Reference › Zero Trust › Region

`PUT /accounts/{account_id}/zerotrust/region`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/zerotrust/region`

Selects the region that the account uses for Cloudflare One. The region must be one of the account's available regions. Selecting the active region again has no effect.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`zero-trust-accounts-update-region.path.account_id`; string, required) — Cloudflare account ID
  - maxLength: `32` · example: `"699d98642c564d2e855e9661899b7252"`

## Request body

_Required._

- `region_key` (`zero-trust-accounts-update-region.region_key`; string, required) — The key of a Data Localization Suite region.
  - minLength: `1` · pattern: `\S` · example: `"eu"`

## Example request

```json
{
  "region_key": "eu"
}
```

## Code samples

### cf CLI

```cf
cf zero-trust region update \
    --region-key <region-key>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/zerotrust/region \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"region_key":"eu"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const activeAccountRegion = await client.zeroTrust.regions.update({
  account_id: '699d98642c564d2e855e9661899b7252',
  region_key: 'eu',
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
active_account_region = client.zero_trust.regions.update(
    account_id="699d98642c564d2e855e9661899b7252",
    region_key="eu",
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
  activeAccountRegion, err := client.ZeroTrust.Regions.Update(context.TODO(), zero_trust.RegionUpdateParams{
    AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
    RegionKey: cloudflare.F("eu"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", activeAccountRegion.RegionKey)
}

```

## Responses

### 200

Select region response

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

- `errors` (`zero-trust-accounts-update-region.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-accounts-update-region.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-accounts-update-region.response.200.errors.message`; string, required)
  - `context` (`zero-trust-accounts-update-region.response.200.errors.context`; object, optional) — Optional error-specific context.
- `messages` (`zero-trust-accounts-update-region.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-accounts-update-region.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-accounts-update-region.response.200.messages.message`; string, required)
  - `context` (`zero-trust-accounts-update-region.response.200.messages.context`; object, optional) — Optional error-specific context.
- `result` (`zero-trust-accounts-update-region.response.200.result`; object, required)
  - `region_key` (`zero-trust-accounts-update-region.response.200.result.region_key`; string, required, nullable) — The key of the account's active Data Localization Suite region, or `null` if the account has not selected a region.
    - minLength: `1` · pattern: `\S` · example: `"eu"`
- `success` (`zero-trust-accounts-update-region.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Select region response failure.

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

- `errors` (`zero-trust-accounts-update-region.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-accounts-update-region.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zero-trust-accounts-update-region.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-accounts-update-region.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/region/methods/update/index.md
