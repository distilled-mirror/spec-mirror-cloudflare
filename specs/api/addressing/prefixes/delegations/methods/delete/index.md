---
title: "Delete Prefix Delegation"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Prefix Delegation

Path: API Reference › Addressing › Prefixes › Delegations

`DELETE /accounts/{account_id}/addressing/prefixes/{prefix_id}/delegations/{delegation_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/addressing/prefixes/{prefix_id}/delegations/{delegation_id}`

Delete an account delegation for a given IP prefix.

Accepted token permissions (at least one required): `IP Prefixes: Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `delegation_id` (`ip-address-management-prefix-delegation-delete-prefix-delegation.path.delegation_id`; string, required) — Identifier of a Delegation.
  - maxLength: `32` · example: `"d933b1530bc56c9953cf8ce166da8004"`
- `prefix_id` (`ip-address-management-prefix-delegation-delete-prefix-delegation.path.prefix_id`; string, required) — Identifier of an IP Prefix.
  - maxLength: `32` · example: `"2af39739cc4e3b5910c918468bb89828"`
- `account_id` (`ip-address-management-prefix-delegation-delete-prefix-delegation.path.account_id`; string, required) — Identifier of a Cloudflare account.
  - maxLength: `32` · example: `"258def64c72dae45f3e4c8516e2111f2"`

## Code samples

### cf CLI

```cf
cf addressing prefixes delegations delete <delegation-id> \
    --prefix-id <prefix-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/addressing/prefixes/$PREFIX_ID/delegations/$DELEGATION_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const delegation = await client.addressing.prefixes.delegations.delete(
  'd933b1530bc56c9953cf8ce166da8004',
  { account_id: '258def64c72dae45f3e4c8516e2111f2', prefix_id: '2af39739cc4e3b5910c918468bb89828' },
);

console.log(delegation.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
delegation = client.addressing.prefixes.delegations.delete(
    delegation_id="d933b1530bc56c9953cf8ce166da8004",
    account_id="258def64c72dae45f3e4c8516e2111f2",
    prefix_id="2af39739cc4e3b5910c918468bb89828",
)
print(delegation.id)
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
  delegation, err := client.Addressing.Prefixes.Delegations.Delete(
    context.TODO(),
    "2af39739cc4e3b5910c918468bb89828",
    "d933b1530bc56c9953cf8ce166da8004",
    addressing.PrefixDelegationDeleteParams{
      AccountID: cloudflare.F("258def64c72dae45f3e4c8516e2111f2"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", delegation.ID)
}

```

## Responses

### 200

Delete Prefix Delegation response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "d933b1530bc56c9953cf8ce166da8004"
  }
}
```

- `errors` (`ip-address-management-prefix-delegation-delete-prefix-delegation.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`ip-address-management-prefix-delegation-delete-prefix-delegation.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`ip-address-management-prefix-delegation-delete-prefix-delegation.response.200.errors.message`; string, required)
  - `documentation_url` (`ip-address-management-prefix-delegation-delete-prefix-delegation.response.200.errors.documentation_url`; string, optional)
  - `source` (`ip-address-management-prefix-delegation-delete-prefix-delegation.response.200.errors.source`; object, optional)
    - `pointer` (`ip-address-management-prefix-delegation-delete-prefix-delegation.response.200.errors.source.pointer`; string, optional)
- `messages` (`ip-address-management-prefix-delegation-delete-prefix-delegation.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`ip-address-management-prefix-delegation-delete-prefix-delegation.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ip-address-management-prefix-delegation-delete-prefix-delegation.response.200.messages.message`; string, required)
  - `documentation_url` (`ip-address-management-prefix-delegation-delete-prefix-delegation.response.200.messages.documentation_url`; string, optional)
  - `source` (`ip-address-management-prefix-delegation-delete-prefix-delegation.response.200.messages.source`; object, optional)
    - `pointer` (`ip-address-management-prefix-delegation-delete-prefix-delegation.response.200.messages.source.pointer`; string, optional)
- `success` (`ip-address-management-prefix-delegation-delete-prefix-delegation.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`ip-address-management-prefix-delegation-delete-prefix-delegation.response.200.result`; object, optional)
  - `id` (`ip-address-management-prefix-delegation-delete-prefix-delegation.response.200.result.id`; string, optional) — Identifier of a Delegation.
    - maxLength: `32` · example: `"d933b1530bc56c9953cf8ce166da8004"`

### 4XX

Delete Prefix Delegation response failure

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

- `errors` (`ip-address-management-prefix-delegation-delete-prefix-delegation.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`ip-address-management-prefix-delegation-delete-prefix-delegation.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`ip-address-management-prefix-delegation-delete-prefix-delegation.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`ip-address-management-prefix-delegation-delete-prefix-delegation.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/addressing/prefixes/delegations/methods/delete/index.md
