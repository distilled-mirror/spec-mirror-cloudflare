---
title: "Retrieve a list of all slots matching the specified parameters"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Retrieve a list of all slots matching the specified parameters

Path: API Reference › Network Interconnects › Slots

`GET /accounts/{account_id}/cni/slots`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cni/slots`

Lists all available infrastructure slots for the account, showing allocation status and
capacity.

Accepted token permissions (at least one required): `Magic WAN Write`, `Magic WAN Read`, `Magic Transit Read`, `Magic Transit Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`list_slots.path.account_id`; string, required) — Customer account tag

## Query parameters

- `address_contains` (`list_slots.query.address_contains`; string, optional) — If specified, only show slots with the given text in their address field
- `site` (`list_slots.query.site`; string, optional) — If specified, only show slots located at the given site
- `speed` (`list_slots.query.speed`; string, optional) — If specified, only show slots that support the given speed
- `occupied` (`list_slots.query.occupied`; boolean, optional) — If specified, only show slots with a specific occupied/unoccupied state
- `cursor` (`list_slots.query.cursor`; integer, optional)
  - format: `int32`
- `limit` (`list_slots.query.limit`; integer, optional)
  - minimum: `0`

## Code samples

### cf CLI

```cf
cf network-interconnects slots list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cni/slots \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const slots = await client.networkInterconnects.slots.list({ account_id: 'account_id' });

console.log(slots.items);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
slots = client.network_interconnects.slots.list(
    account_id="account_id",
)
print(slots.items)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/network_interconnects"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  slots, err := client.NetworkInterconnects.Slots.List(context.TODO(), network_interconnects.SlotListParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", slots.Items)
}

```

## Responses

### 200

List of matching slots

#### Example

```json
{
  "items": [
    {
      "account": "string",
      "ccr_device_name": "string",
      "facility": {
        "address": [
          "string"
        ],
        "name": "string"
      },
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "occupied": true,
      "site": "string",
      "speed": "string"
    }
  ],
  "next": 0
}
```

- `items` (`list_slots.response.200.items`; array of object, required)
  - `facility` (`list_slots.response.200.items.facility`; object, required)
    - `address` (`list_slots.response.200.items.facility.address`; array of string, required)
    - `name` (`list_slots.response.200.items.facility.name`; string, required)
  - `id` (`list_slots.response.200.items.id`; string, required) — Slot ID
    - format: `uuid`
  - `occupied` (`list_slots.response.200.items.occupied`; boolean, required) — Whether the slot is occupied or not
  - `site` (`list_slots.response.200.items.site`; string, required)
  - `speed` (`list_slots.response.200.items.speed`; string, required)
  - `account` (`list_slots.response.200.items.account`; string, optional) — Customer account tag
  - `ccr_device_name` (`list_slots.response.200.items.ccr_device_name`; string, optional, nullable)
- `next` (`list_slots.response.200.next`; integer, optional, nullable)
  - format: `int32`

### 400

Bad request

### 500

Internal server error


Source: https://docs.cf-api-docs.workers.dev/api/network-interconnects/slots/methods/list/index.md
