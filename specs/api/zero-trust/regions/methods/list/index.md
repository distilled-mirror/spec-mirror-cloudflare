---
title: "List available regions"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List available regions

Path: API Reference › Zero Trust › Regions

`GET /accounts/{account_id}/zerotrust/regions`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/zerotrust/regions`

Lists the regions that the account can select for Cloudflare One. Returns an empty list if no regions are available to the account.

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`zero-trust-accounts-list-regions.path.account_id`; string, required) — Cloudflare account ID
  - maxLength: `32` · example: `"699d98642c564d2e855e9661899b7252"`

## Code samples

### cf CLI

```cf
cf zero-trust regions list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/zerotrust/regions \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const accountRegion of client.zeroTrust.regions.list({
  account_id: '699d98642c564d2e855e9661899b7252',
})) {
  console.log(accountRegion.region_key);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.regions.list(
    account_id="699d98642c564d2e855e9661899b7252",
)
page = page.result[0]
print(page.region_key)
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
  page, err := client.ZeroTrust.Regions.List(context.TODO(), zero_trust.RegionListParams{
    AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

List available regions response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "region_key": "eu"
    }
  ],
  "success": true
}
```

- `errors` (`zero-trust-accounts-list-regions.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-accounts-list-regions.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-accounts-list-regions.response.200.errors.message`; string, required)
  - `context` (`zero-trust-accounts-list-regions.response.200.errors.context`; object, optional) — Optional error-specific context.
- `messages` (`zero-trust-accounts-list-regions.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-accounts-list-regions.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-accounts-list-regions.response.200.messages.message`; string, required)
  - `context` (`zero-trust-accounts-list-regions.response.200.messages.context`; object, optional) — Optional error-specific context.
- `result` (`zero-trust-accounts-list-regions.response.200.result`; array of object, required)
  - `region_key` (`zero-trust-accounts-list-regions.response.200.result.region_key`; string, required) — The key of a Data Localization Suite region.
    - minLength: `1` · pattern: `\S` · example: `"eu"`
- `success` (`zero-trust-accounts-list-regions.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

List available regions response failure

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

- `errors` (`zero-trust-accounts-list-regions.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-accounts-list-regions.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zero-trust-accounts-list-regions.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-accounts-list-regions.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/regions/methods/list/index.md
