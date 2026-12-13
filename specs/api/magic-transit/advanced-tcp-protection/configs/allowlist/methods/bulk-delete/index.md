---
title: "Delete all allowlist prefixes."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete all allowlist prefixes.

Path: API Reference › Magic Transit › Advanced TCP Protection › Configs › Allowlist

`DELETE /accounts/{account_id}/magic/advanced_tcp_protection/configs/allowlist`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/advanced_tcp_protection/configs/allowlist`

Delete all allowlist prefixes for an account.

Accepted token permissions (at least one required): `DDoS Protection Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`deleteAllowlistPrefixesForAccount.path.account_id`; string, required) — The ID of the account.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf magic-transit advanced-tcp-protection configs allowlist bulk-delete
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/advanced_tcp_protection/configs/allowlist \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.DDoSProtection.advancedTCPProtection.allowlist.bulkDelete({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(response.errors);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.ddos_protection.advanced_tcp_protection.allowlist.bulk_delete(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(response.errors)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/ddos_protection"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.DDoSProtection.AdvancedTCPProtection.Allowlist.BulkDelete(context.TODO(), ddos_protection.AdvancedTCPProtectionAllowlistBulkDeleteParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Errors)
}

```

## Responses

### 200

Delete all allowlist prefixes response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true
}
```

- `errors` (`deleteAllowlistPrefixesForAccount.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`deleteAllowlistPrefixesForAccount.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`deleteAllowlistPrefixesForAccount.response.200.errors.message`; string, required)
  - `documentation_url` (`deleteAllowlistPrefixesForAccount.response.200.errors.documentation_url`; string, optional)
  - `source` (`deleteAllowlistPrefixesForAccount.response.200.errors.source`; object, optional)
    - `pointer` (`deleteAllowlistPrefixesForAccount.response.200.errors.source.pointer`; string, optional)
- `messages` (`deleteAllowlistPrefixesForAccount.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`deleteAllowlistPrefixesForAccount.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`deleteAllowlistPrefixesForAccount.response.200.messages.message`; string, required)
  - `documentation_url` (`deleteAllowlistPrefixesForAccount.response.200.messages.documentation_url`; string, optional)
  - `source` (`deleteAllowlistPrefixesForAccount.response.200.messages.source`; object, optional)
    - `pointer` (`deleteAllowlistPrefixesForAccount.response.200.messages.source.pointer`; string, optional)
- `success` (`deleteAllowlistPrefixesForAccount.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Delete all allowlist prefixes failure.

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

- `errors` (`deleteAllowlistPrefixesForAccount.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`deleteAllowlistPrefixesForAccount.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`deleteAllowlistPrefixesForAccount.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`deleteAllowlistPrefixesForAccount.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/advanced-tcp-protection/configs/allowlist/methods/bulk-delete/index.md
