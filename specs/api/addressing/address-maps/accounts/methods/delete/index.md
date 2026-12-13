---
title: "Remove an account membership from an Address Map"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Remove an account membership from an Address Map

Path: API Reference › Addressing › Address Maps › Accounts

`DELETE /accounts/{account_id}/addressing/address_maps/{address_map_id}/accounts/{member_account_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/addressing/address_maps/{address_map_id}/accounts/{member_account_id}`

Remove an account as a member of a particular address map.

Accepted token permissions (at least one required): `Address Maps Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`ip-address-management-address-maps-remove-an-account-membership-from-an-address-map.path.account_id`; string, required) — Identifier of a Cloudflare account.
  - maxLength: `32` · example: `"258def64c72dae45f3e4c8516e2111f2"`
- `address_map_id` (`ip-address-management-address-maps-remove-an-account-membership-from-an-address-map.path.address_map_id`; string, required) — Identifier of an Address Map.
  - maxLength: `32` · example: `"055817b111884e0227e1be16a0be6ee0"`
- `member_account_id` (`ip-address-management-address-maps-remove-an-account-membership-from-an-address-map.path.member_account_id`; string, required) — Identifier of a Cloudflare account.
  - maxLength: `32` · example: `"258def64c72dae45f3e4c8516e2111f2"`

## Code samples

### cf CLI

```cf
cf addressing address-maps accounts delete <member-account-id> \
    --address-map-id <address-map-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/addressing/address_maps/$ADDRESS_MAP_ID/accounts/$MEMBER_ACCOUNT_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const account = await client.addressing.addressMaps.accounts.delete(
  '258def64c72dae45f3e4c8516e2111f2',
  {
    account_id: '258def64c72dae45f3e4c8516e2111f2',
    address_map_id: '055817b111884e0227e1be16a0be6ee0',
  },
);

console.log(account.errors);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
account = client.addressing.address_maps.accounts.delete(
    member_account_id="258def64c72dae45f3e4c8516e2111f2",
    account_id="258def64c72dae45f3e4c8516e2111f2",
    address_map_id="055817b111884e0227e1be16a0be6ee0",
)
print(account.errors)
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
  account, err := client.Addressing.AddressMaps.Accounts.Delete(
    context.TODO(),
    "055817b111884e0227e1be16a0be6ee0",
    "258def64c72dae45f3e4c8516e2111f2",
    addressing.AddressMapAccountDeleteParams{
      AccountID: cloudflare.F("258def64c72dae45f3e4c8516e2111f2"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", account.Errors)
}

```

## Responses

### 200

Remove an account membership from an Address Map response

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
  }
}
```

- `errors` (`ip-address-management-address-maps-remove-an-account-membership-from-an-address-map.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`ip-address-management-address-maps-remove-an-account-membership-from-an-address-map.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`ip-address-management-address-maps-remove-an-account-membership-from-an-address-map.response.200.errors.message`; string, required)
  - `documentation_url` (`ip-address-management-address-maps-remove-an-account-membership-from-an-address-map.response.200.errors.documentation_url`; string, optional)
  - `source` (`ip-address-management-address-maps-remove-an-account-membership-from-an-address-map.response.200.errors.source`; object, optional)
    - `pointer` (`ip-address-management-address-maps-remove-an-account-membership-from-an-address-map.response.200.errors.source.pointer`; string, optional)
- `messages` (`ip-address-management-address-maps-remove-an-account-membership-from-an-address-map.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`ip-address-management-address-maps-remove-an-account-membership-from-an-address-map.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ip-address-management-address-maps-remove-an-account-membership-from-an-address-map.response.200.messages.message`; string, required)
  - `documentation_url` (`ip-address-management-address-maps-remove-an-account-membership-from-an-address-map.response.200.messages.documentation_url`; string, optional)
  - `source` (`ip-address-management-address-maps-remove-an-account-membership-from-an-address-map.response.200.messages.source`; object, optional)
    - `pointer` (`ip-address-management-address-maps-remove-an-account-membership-from-an-address-map.response.200.messages.source.pointer`; string, optional)
- `success` (`ip-address-management-address-maps-remove-an-account-membership-from-an-address-map.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`ip-address-management-address-maps-remove-an-account-membership-from-an-address-map.response.200.result_info`; object, optional)
  - `count` (`ip-address-management-address-maps-remove-an-account-membership-from-an-address-map.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`ip-address-management-address-maps-remove-an-account-membership-from-an-address-map.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`ip-address-management-address-maps-remove-an-account-membership-from-an-address-map.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`ip-address-management-address-maps-remove-an-account-membership-from-an-address-map.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`ip-address-management-address-maps-remove-an-account-membership-from-an-address-map.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`

### 4XX

Remove an account membership from an Address Map response failure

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
  "success": false,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000,
    "total_pages": 100
  },
  "result": null
}
```

- `errors` (`ip-address-management-address-maps-remove-an-account-membership-from-an-address-map.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`ip-address-management-address-maps-remove-an-account-membership-from-an-address-map.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`ip-address-management-address-maps-remove-an-account-membership-from-an-address-map.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`ip-address-management-address-maps-remove-an-account-membership-from-an-address-map.response.4XX.result`; object, required, nullable)
  - one of `null`
- `result_info` (`ip-address-management-address-maps-remove-an-account-membership-from-an-address-map.response.4XX.result_info`; object, optional)
  - `count` (`ip-address-management-address-maps-remove-an-account-membership-from-an-address-map.response.4XX.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`ip-address-management-address-maps-remove-an-account-membership-from-an-address-map.response.4XX.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`ip-address-management-address-maps-remove-an-account-membership-from-an-address-map.response.4XX.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`ip-address-management-address-maps-remove-an-account-membership-from-an-address-map.response.4XX.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`ip-address-management-address-maps-remove-an-account-membership-from-an-address-map.response.4XX.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`


Source: https://docs.cf-api-docs.workers.dev/api/addressing/address-maps/accounts/methods/delete/index.md
