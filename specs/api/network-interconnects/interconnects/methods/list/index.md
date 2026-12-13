---
title: "List existing interconnects"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List existing interconnects

Path: API Reference › Network Interconnects › Interconnects

`GET /accounts/{account_id}/cni/interconnects`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cni/interconnects`

Lists network interconnects of a single type configured for the account. The `type` query
parameter selects the type to list; when omitted, only `direct` interconnects are returned.

Accepted token permissions (at least one required): `Magic WAN Write`, `Magic WAN Read`, `Magic Transit Read`, `Magic Transit Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`list_interconnects.path.account_id`; string, required) — Customer account tag

## Query parameters

- `site` (`list_interconnects.query.site`; string, optional) — If specified, only show interconnects located at the given site
- `type` (`list_interconnects.query.type`; string, optional) — Type of interconnect to list, such as `direct` or `gcp_partner`. Defaults to `direct`.
- `cursor` (`list_interconnects.query.cursor`; integer, optional)
  - format: `int32`
- `limit` (`list_interconnects.query.limit`; integer, optional)
  - minimum: `0`

## Code samples

### cf CLI

```cf
cf network-interconnects interconnects list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cni/interconnects \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const interconnects = await client.networkInterconnects.interconnects.list({
  account_id: 'account_id',
});

console.log(interconnects.items);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
interconnects = client.network_interconnects.interconnects.list(
    account_id="account_id",
)
print(interconnects.items)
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
  interconnects, err := client.NetworkInterconnects.Interconnects.List(context.TODO(), network_interconnects.InterconnectListParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", interconnects.Items)
}

```

## Responses

### 200

List of matching interconnect objects

#### Example

```json
{
  "items": [
    {
      "name": "string",
      "type": "string",
      "ccr_device_name": "string",
      "facility": {
        "address": [
          "string"
        ],
        "name": "string"
      },
      "site": "string",
      "slot_id": "d523579d-6c79-4c6c-b245-75caa273f86e",
      "speed": "string",
      "virtual_port_reservation_id": "5b355d91-2e21-470c-bab0-29daec766686"
    }
  ],
  "next": 0
}
```

- `items` (`list_interconnects.response.200.items`; array of nsc\_Interconnect, required)
  - every option has:
    - `name` (`<option>.name`; string, required)
    - `type` (`<option>.type`; string, required)
    - `virtual_port_reservation_id` (`<option>.virtual_port_reservation_id`; string, required)
      - format: `uuid`
  - one of the following, each adding:
    - `nsc_Interconnect_Physical_Body` (`direct`)
      - `facility` (`nsc_Interconnect_Physical_Body.facility`; object, required)
        - `address` (`nsc_Interconnect_Physical_Body.facility.address`; array of string, required)
        - `name` (`nsc_Interconnect_Physical_Body.facility.name`; string, required)
      - `site` (`nsc_Interconnect_Physical_Body.site`; string, required) — A Cloudflare site name.
      - `slot_id` (`nsc_Interconnect_Physical_Body.slot_id`; string, required)
        - format: `uuid`
      - `speed` (`nsc_Interconnect_Physical_Body.speed`; string, required)
      - `ccr_device_name` (`nsc_Interconnect_Physical_Body.ccr_device_name`; string, optional, nullable)
    - `nsc_Interconnect_GcpPartner_Body` (`gcp_partner`)
      - `region` (`nsc_Interconnect_GcpPartner_Body.region`; string, required)
      - `speed` (`nsc_Interconnect_GcpPartner_Body.speed`; string, optional) — Bandwidth structure as visible through the customer-facing API.
        - one of `"50M"`, `"100M"`, `"200M"`, `"300M"`, `"400M"`, `"500M"`, `"1G"`, `"2G"`, `"5G"`, `"10G"`, `"20G"`, `"50G"`
  - discriminator: `type`
- `next` (`list_interconnects.response.200.next`; integer, optional, nullable)
  - format: `int32`

### 400

Bad request

### 500

Internal server error


Source: https://docs.cf-api-docs.workers.dev/api/network-interconnects/interconnects/methods/list/index.md
