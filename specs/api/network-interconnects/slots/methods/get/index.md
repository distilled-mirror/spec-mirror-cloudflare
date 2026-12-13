---
title: "Get information about the specified slot"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get information about the specified slot

Path: API Reference › Network Interconnects › Slots

`GET /accounts/{account_id}/cni/slots/{slot}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cni/slots/{slot}`

Gets information about a specific infrastructure slot allocation.

Accepted token permissions (at least one required): `Magic WAN Write`, `Magic WAN Read`, `Magic Transit Read`, `Magic Transit Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `slot` (`get_slot.path.slot`; string, required)
  - format: `uuid`
- `account_id` (`get_slot.path.account_id`; string, required) — Customer account tag

## Code samples

### cf CLI

```cf
cf network-interconnects slots get <slot>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cni/slots/$SLOT \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const slot = await client.networkInterconnects.slots.get('182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e', {
  account_id: 'account_id',
});

console.log(slot.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
slot = client.network_interconnects.slots.get(
    slot="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
)
print(slot.id)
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
  slot, err := client.NetworkInterconnects.Slots.Get(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    network_interconnects.SlotGetParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", slot.ID)
}

```

## Responses

### 200

Information about the specified slot

#### Example

```json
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
```

- `facility` (`get_slot.response.200.facility`; object, required)
  - `address` (`get_slot.response.200.facility.address`; array of string, required)
  - `name` (`get_slot.response.200.facility.name`; string, required)
- `id` (`get_slot.response.200.id`; string, required) — Slot ID
  - format: `uuid`
- `occupied` (`get_slot.response.200.occupied`; boolean, required) — Whether the slot is occupied or not
- `site` (`get_slot.response.200.site`; string, required)
- `speed` (`get_slot.response.200.speed`; string, required)
- `account` (`get_slot.response.200.account`; string, optional) — Customer account tag
- `ccr_device_name` (`get_slot.response.200.ccr_device_name`; string, optional, nullable)

### 400

Bad request

### 404

Slot not found

### 500

Internal server error


Source: https://docs.cf-api-docs.workers.dev/api/network-interconnects/slots/methods/get/index.md
