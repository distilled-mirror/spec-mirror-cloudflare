---
title: "Create Prefix Delegation"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create Prefix Delegation

Path: API Reference › Addressing › Prefixes › Delegations

`POST /accounts/{account_id}/addressing/prefixes/{prefix_id}/delegations`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/addressing/prefixes/{prefix_id}/delegations`

Create a new account delegation for a given IP prefix.

Accepted token permissions (at least one required): `IP Prefixes: Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `prefix_id` (`ip-address-management-prefix-delegation-create-prefix-delegation.path.prefix_id`; string, required) — Identifier of an IP Prefix.
  - maxLength: `32` · example: `"2af39739cc4e3b5910c918468bb89828"`
- `account_id` (`ip-address-management-prefix-delegation-create-prefix-delegation.path.account_id`; string, required) — Identifier of a Cloudflare account.
  - maxLength: `32` · example: `"258def64c72dae45f3e4c8516e2111f2"`

## Request body

_Required._

- `cidr` (`ip-address-management-prefix-delegation-create-prefix-delegation.cidr`; string, required) — IP Prefix in Classless Inter-Domain Routing format.
  - example: `"192.0.2.0/24"`
- `delegated_account_id` (`ip-address-management-prefix-delegation-create-prefix-delegation.delegated_account_id`; string, required) — Account identifier for the account to which prefix is being delegated.
  - maxLength: `32` · example: `"b1946ac92492d2347c6235b4d2611184"`

## Example request

```json
{
  "cidr": "192.0.2.0/24",
  "delegated_account_id": "b1946ac92492d2347c6235b4d2611184"
}
```

## Code samples

### cf CLI

```cf
cf addressing prefixes delegations create <prefix-id> \
    --cidr <cidr> \
    --delegated-account-id <delegated-account-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/addressing/prefixes/$PREFIX_ID/delegations \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"cidr":"192.0.2.0/24","delegated_account_id":"b1946ac92492d2347c6235b4d2611184"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const delegations = await client.addressing.prefixes.delegations.create(
  '2af39739cc4e3b5910c918468bb89828',
  {
    account_id: '258def64c72dae45f3e4c8516e2111f2',
    cidr: '192.0.2.0/24',
    delegated_account_id: 'b1946ac92492d2347c6235b4d2611184',
  },
);

console.log(delegations.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
delegations = client.addressing.prefixes.delegations.create(
    prefix_id="2af39739cc4e3b5910c918468bb89828",
    account_id="258def64c72dae45f3e4c8516e2111f2",
    cidr="192.0.2.0/24",
    delegated_account_id="b1946ac92492d2347c6235b4d2611184",
)
print(delegations.id)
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
  delegations, err := client.Addressing.Prefixes.Delegations.New(
    context.TODO(),
    "2af39739cc4e3b5910c918468bb89828",
    addressing.PrefixDelegationNewParams{
      AccountID: cloudflare.F("258def64c72dae45f3e4c8516e2111f2"),
      CIDR: cloudflare.F("192.0.2.0/24"),
      DelegatedAccountID: cloudflare.F("b1946ac92492d2347c6235b4d2611184"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", delegations.ID)
}

```

## Responses

### 201

Create Prefix Delegation response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "cidr": "192.0.2.0/24",
    "created_at": "2014-01-01T05:20:00.12345Z",
    "delegated_account_id": "b1946ac92492d2347c6235b4d2611184",
    "id": "d933b1530bc56c9953cf8ce166da8004",
    "modified_at": "2014-01-01T05:20:00.12345Z",
    "parent_prefix_id": "2af39739cc4e3b5910c918468bb89828"
  }
}
```

- `errors` (`ip-address-management-prefix-delegation-create-prefix-delegation.response.201.errors`; array of object, required)
  - example: `[]`
  - `code` (`ip-address-management-prefix-delegation-create-prefix-delegation.response.201.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`ip-address-management-prefix-delegation-create-prefix-delegation.response.201.errors.message`; string, required)
  - `documentation_url` (`ip-address-management-prefix-delegation-create-prefix-delegation.response.201.errors.documentation_url`; string, optional)
  - `source` (`ip-address-management-prefix-delegation-create-prefix-delegation.response.201.errors.source`; object, optional)
    - `pointer` (`ip-address-management-prefix-delegation-create-prefix-delegation.response.201.errors.source.pointer`; string, optional)
- `messages` (`ip-address-management-prefix-delegation-create-prefix-delegation.response.201.messages`; array of object, required)
  - example: `[]`
  - `code` (`ip-address-management-prefix-delegation-create-prefix-delegation.response.201.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ip-address-management-prefix-delegation-create-prefix-delegation.response.201.messages.message`; string, required)
  - `documentation_url` (`ip-address-management-prefix-delegation-create-prefix-delegation.response.201.messages.documentation_url`; string, optional)
  - `source` (`ip-address-management-prefix-delegation-create-prefix-delegation.response.201.messages.source`; object, optional)
    - `pointer` (`ip-address-management-prefix-delegation-create-prefix-delegation.response.201.messages.source.pointer`; string, optional)
- `success` (`ip-address-management-prefix-delegation-create-prefix-delegation.response.201.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`ip-address-management-prefix-delegation-create-prefix-delegation.response.201.result`; object, optional)
  - `cidr` (`ip-address-management-prefix-delegation-create-prefix-delegation.response.201.result.cidr`; string, optional) — IP Prefix in Classless Inter-Domain Routing format.
    - example: `"192.0.2.0/24"`
  - `created_at` (`ip-address-management-prefix-delegation-create-prefix-delegation.response.201.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `delegated_account_id` (`ip-address-management-prefix-delegation-create-prefix-delegation.response.201.result.delegated_account_id`; string, optional) — Account identifier for the account to which prefix is being delegated.
    - maxLength: `32` · example: `"b1946ac92492d2347c6235b4d2611184"`
  - `id` (`ip-address-management-prefix-delegation-create-prefix-delegation.response.201.result.id`; string, optional) — Identifier of a Delegation.
    - maxLength: `32` · example: `"d933b1530bc56c9953cf8ce166da8004"`
  - `modified_at` (`ip-address-management-prefix-delegation-create-prefix-delegation.response.201.result.modified_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `parent_prefix_id` (`ip-address-management-prefix-delegation-create-prefix-delegation.response.201.result.parent_prefix_id`; string, optional) — Identifier of an IP Prefix.
    - maxLength: `32` · example: `"2af39739cc4e3b5910c918468bb89828"`

### 4XX

Create Prefix Delegation response failure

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

- `errors` (`ip-address-management-prefix-delegation-create-prefix-delegation.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`ip-address-management-prefix-delegation-create-prefix-delegation.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`ip-address-management-prefix-delegation-create-prefix-delegation.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`ip-address-management-prefix-delegation-create-prefix-delegation.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/addressing/prefixes/delegations/methods/create/index.md
