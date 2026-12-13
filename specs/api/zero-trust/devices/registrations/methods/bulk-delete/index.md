---
title: "Delete registrations"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete registrations

Path: API Reference › Zero Trust › Devices › Registrations

`DELETE /accounts/{account_id}/devices/registrations`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/devices/registrations`

Deletes a list of WARP registrations.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`delete-registrations.path.account_id`; string, required)

## Query parameters

- `id` (`delete-registrations.query.id`; array of string, required) — A list of registration IDs to delete.

## Code samples

### cf CLI

```cf
cf zero-trust devices registrations bulk-delete \
    --id <id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/devices/registrations \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "id=$ID"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.zeroTrust.devices.registrations.bulkDelete({
  account_id: 'account_id',
  id: ['string'],
});

console.log(response);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.zero_trust.devices.registrations.bulk_delete(
    account_id="account_id",
    id=["string"],
)
print(response)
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
  response, err := client.ZeroTrust.Devices.Registrations.BulkDelete(context.TODO(), zero_trust.DeviceRegistrationBulkDeleteParams{
    AccountID: cloudflare.F("account_id"),
    ID: cloudflare.F([]string{"string"}),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response)
}

```

## Responses

### 200

Delete a list of registrations response.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {},
  "result_info": {
    "count": 1,
    "cursor": "ais86dftf.asdf7ba8",
    "per_page": 10,
    "total_count": null
  },
  "success": true
}
```

- `errors` (`delete-registrations.response.200.errors`; array of object, required)
  - `code` (`delete-registrations.response.200.errors.code`; integer, required)
  - `message` (`delete-registrations.response.200.errors.message`; string, required)
- `messages` (`delete-registrations.response.200.messages`; array of object, required)
  - `code` (`delete-registrations.response.200.messages.code`; integer, required)
  - `message` (`delete-registrations.response.200.messages.message`; string, required)
- `result` (`delete-registrations.response.200.result`; object, required, nullable)
- `success` (`delete-registrations.response.200.success`; boolean, required) — Whether the API call was successful.
- `result_info` (`delete-registrations.response.200.result_info`; object, optional) — V4 public API Pagination/Cursor info.
  - example: `{"count":1,"cursor":"ais86dftf.asdf7ba8","per_page":10,"total_count":null}`
  - `count` (`delete-registrations.response.200.result_info.count`; integer, required) — Number of records in the response.
  - `cursor` (`delete-registrations.response.200.result_info.cursor`; string, required) — Opaque token to request the next set of records.
  - `per_page` (`delete-registrations.response.200.result_info.per_page`; integer, required) — The limit for the number of records in the response.
  - `total_count` (`delete-registrations.response.200.result_info.total_count`; integer, optional, nullable) — Total number of records available.

### 4XX

Client error response.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`delete-registrations.response.4XX.errors`; array of object, required)
  - `code` (`delete-registrations.response.4XX.errors.code`; integer, required)
  - `message` (`delete-registrations.response.4XX.errors.message`; string, required)
- `messages` (`delete-registrations.response.4XX.messages`; array of object, required)
  - `code` (`delete-registrations.response.4XX.messages.code`; integer, required)
  - `message` (`delete-registrations.response.4XX.messages.message`; string, required)
- `result` (`delete-registrations.response.4XX.result`; object, required, nullable)
- `success` (`delete-registrations.response.4XX.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/devices/registrations/methods/bulk-delete/index.md
