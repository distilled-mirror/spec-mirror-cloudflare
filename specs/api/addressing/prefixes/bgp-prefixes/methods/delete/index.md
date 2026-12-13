---
title: "Delete BGP Prefix"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete BGP Prefix

Path: API Reference › Addressing › Prefixes › BGP Prefixes

`DELETE /accounts/{account_id}/addressing/prefixes/{prefix_id}/bgp/prefixes/{bgp_prefix_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/addressing/prefixes/{prefix_id}/bgp/prefixes/{bgp_prefix_id}`

Delete a BGP Prefix associated with the specified IP Prefix. A BGP Prefix must be withdrawn before it can be deleted.

Accepted token permissions (at least one required): `IP Prefixes: Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`ip-address-management-prefixes-delete-bgp-prefix.path.account_id`; string, required) — Identifier of a Cloudflare account.
  - maxLength: `32` · example: `"258def64c72dae45f3e4c8516e2111f2"`
- `prefix_id` (`ip-address-management-prefixes-delete-bgp-prefix.path.prefix_id`; string, required) — Identifier of an IP Prefix.
  - maxLength: `32` · example: `"2af39739cc4e3b5910c918468bb89828"`
- `bgp_prefix_id` (`ip-address-management-prefixes-delete-bgp-prefix.path.bgp_prefix_id`; string, required) — Identifier of BGP Prefix.
  - maxLength: `32` · example: `"7009ba364c7a5760798ceb430e603b74"`

## Code samples

### cf CLI

```cf
cf addressing prefixes bgp-prefixes delete <bgp-prefix-id> \
    --prefix-id <prefix-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/addressing/prefixes/$PREFIX_ID/bgp/prefixes/$BGP_PREFIX_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const bgpPrefix = await client.addressing.prefixes.bgpPrefixes.delete(
  '7009ba364c7a5760798ceb430e603b74',
  { account_id: '258def64c72dae45f3e4c8516e2111f2', prefix_id: '2af39739cc4e3b5910c918468bb89828' },
);

console.log(bgpPrefix.errors);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
bgp_prefix = client.addressing.prefixes.bgp_prefixes.delete(
    bgp_prefix_id="7009ba364c7a5760798ceb430e603b74",
    account_id="258def64c72dae45f3e4c8516e2111f2",
    prefix_id="2af39739cc4e3b5910c918468bb89828",
)
print(bgp_prefix.errors)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/addressing"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  bgpPrefix, err := client.Addressing.Prefixes.BGPPrefixes.Delete(
    context.TODO(),
    "2af39739cc4e3b5910c918468bb89828",
    "7009ba364c7a5760798ceb430e603b74",
    addressing.PrefixBGPPrefixDeleteParams{
      AccountID: cloudflare.F("258def64c72dae45f3e4c8516e2111f2"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", bgpPrefix.Errors)
}

```

## Responses

### 200

Delete BGP Prefix response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true
}
```

- `errors` (`ip-address-management-prefixes-delete-bgp-prefix.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`ip-address-management-prefixes-delete-bgp-prefix.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`ip-address-management-prefixes-delete-bgp-prefix.response.200.errors.message`; string, required)
  - `documentation_url` (`ip-address-management-prefixes-delete-bgp-prefix.response.200.errors.documentation_url`; string, optional)
  - `source` (`ip-address-management-prefixes-delete-bgp-prefix.response.200.errors.source`; object, optional)
    - `pointer` (`ip-address-management-prefixes-delete-bgp-prefix.response.200.errors.source.pointer`; string, optional)
- `messages` (`ip-address-management-prefixes-delete-bgp-prefix.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`ip-address-management-prefixes-delete-bgp-prefix.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ip-address-management-prefixes-delete-bgp-prefix.response.200.messages.message`; string, required)
  - `documentation_url` (`ip-address-management-prefixes-delete-bgp-prefix.response.200.messages.documentation_url`; string, optional)
  - `source` (`ip-address-management-prefixes-delete-bgp-prefix.response.200.messages.source`; object, optional)
    - `pointer` (`ip-address-management-prefixes-delete-bgp-prefix.response.200.messages.source.pointer`; string, optional)
- `success` (`ip-address-management-prefixes-delete-bgp-prefix.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Delete BGP Prefix response failure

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

- `errors` (`ip-address-management-prefixes-delete-bgp-prefix.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`ip-address-management-prefixes-delete-bgp-prefix.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`ip-address-management-prefixes-delete-bgp-prefix.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`ip-address-management-prefixes-delete-bgp-prefix.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/addressing/prefixes/bgp-prefixes/methods/delete/index.md
