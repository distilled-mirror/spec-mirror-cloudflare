---
title: "Returns account commands usage, quota, and reset time"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Returns account commands usage, quota, and reset time

Path: API Reference › Zero Trust › DEX › Commands › Quota

`GET /accounts/{account_id}/dex/commands/quota`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dex/commands/quota`

Retrieves the current quota usage and limits for device commands within a specific account, including the time when the quota will reset

Accepted token permissions (at least one required): `Cloudflare DEX Write`, `Cloudflare DEX Read`, `Zero Trust Report`, `Zero Trust Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`get-commands-quota.path.account_id`; string, required) — Unique Cloudflare account ID.
  - maxLength: `32` · example: `"01a7362d577a6c3019a474fd6f485823"`

## Code samples

### cf CLI

```cf
cf zero-trust dex commands quota get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dex/commands/quota \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const quota = await client.zeroTrust.dex.commands.quota.get({
  account_id: '01a7362d577a6c3019a474fd6f485823',
});

console.log(quota.quota);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
quota = client.zero_trust.dex.commands.quota.get(
    account_id="01a7362d577a6c3019a474fd6f485823",
)
print(quota.quota)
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
  quota, err := client.ZeroTrust.DEX.Commands.Quota.Get(context.TODO(), zero_trust.DEXCommandQuotaGetParams{
    AccountID: cloudflare.F("01a7362d577a6c3019a474fd6f485823"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", quota.Quota)
}

```

## Responses

### 200

Get commands quota response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000,
    "total_pages": 100
  },
  "result": {
    "quota": 0,
    "quota_usage": 0,
    "reset_time": "2019-08-24T14:15:22Z"
  }
}
```

- `errors` (`get-commands-quota.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`get-commands-quota.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-commands-quota.response.200.errors.message`; string, required)
  - `documentation_url` (`get-commands-quota.response.200.errors.documentation_url`; string, optional)
  - `source` (`get-commands-quota.response.200.errors.source`; object, optional)
    - `pointer` (`get-commands-quota.response.200.errors.source.pointer`; string, optional)
- `messages` (`get-commands-quota.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`get-commands-quota.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-commands-quota.response.200.messages.message`; string, required)
  - `documentation_url` (`get-commands-quota.response.200.messages.documentation_url`; string, optional)
  - `source` (`get-commands-quota.response.200.messages.source`; object, optional)
    - `pointer` (`get-commands-quota.response.200.messages.source.pointer`; string, optional)
- `success` (`get-commands-quota.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`get-commands-quota.response.200.result_info`; object, optional)
  - `count` (`get-commands-quota.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`get-commands-quota.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`get-commands-quota.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`get-commands-quota.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`get-commands-quota.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`get-commands-quota.response.200.result`; object, optional)
  - `quota` (`get-commands-quota.response.200.result.quota`; number, required) — The total number of commands that can be initiated for an account.
  - `quota_usage` (`get-commands-quota.response.200.result.quota_usage`; number, required) — The number of commands that have been initiated for an account.
  - `reset_time` (`get-commands-quota.response.200.result.reset_time`; string, required) — The time when the quota resets.
    - format: `date-time`

### 4XX

Get commands quota failure response.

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

- `errors` (`get-commands-quota.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`get-commands-quota.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`get-commands-quota.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`get-commands-quota.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dex/commands/quota/methods/get/index.md
