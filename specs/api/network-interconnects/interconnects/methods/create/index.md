---
title: "Create a new interconnect"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a new interconnect

Path: API Reference › Network Interconnects › Interconnects

`POST /accounts/{account_id}/cni/interconnects`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cni/interconnects`

Creates a new network interconnect for connecting Cloudflare's network to external networks.
Interconnects provide dedicated bandwidth and reduced latency for traffic exchange.

Accepted token permissions (at least one required): `Magic WAN Write`, `Magic Transit Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`create_interconnect.path.account_id`; string, required) — Customer account tag

## Request body

_Required._

Every option has:

- `account` (`<option>.account`; string, required)
- `type` (`<option>.type`; string, required)

One of the following, each adding:

- `nsc_InterconnectCreate_Physical_Body` (`direct`)
  - `slot_id` (`nsc_InterconnectCreate_Physical_Body.slot_id`; string, required)
    - format: `uuid`
  - `speed` (`nsc_InterconnectCreate_Physical_Body.speed`; string, optional, nullable)
- `nsc_InterconnectCreate_GcpPartner_Body` (`gcp_partner`)
  - `bandwidth` (`nsc_InterconnectCreate_GcpPartner_Body.bandwidth`; string, required) — Bandwidth structure as visible through the customer-facing API.
    - one of `"50M"`, `"100M"`, `"200M"`, `"300M"`, `"400M"`, `"500M"`, `"1G"`, `"2G"`, `"5G"`, `"10G"`, `"20G"`, `"50G"`
  - `pairing_key` (`nsc_InterconnectCreate_GcpPartner_Body.pairing_key`; string, required) — Pairing key provided by GCP

Discriminator: `type`

## Example request

```json
{
  "account": "string",
  "type": "string",
  "slot_id": "d523579d-6c79-4c6c-b245-75caa273f86e",
  "speed": "string"
}
```

## Code samples

### cf CLI

```cf
cf network-interconnects interconnects create \
    --account <account> \
    --type <type>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cni/interconnects \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"account":"<account>","type":"<type>","slot_id":"<slot_id>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const interconnect = await client.networkInterconnects.interconnects.create({
  account_id: 'account_id',
  account: 'account',
  slot_id: '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  type: 'type',
});

console.log(interconnect);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
interconnect = client.network_interconnects.interconnects.create(
    account_id="account_id",
    account="account",
    slot_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    type="type",
)
print(interconnect)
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
  interconnect, err := client.NetworkInterconnects.Interconnects.New(context.TODO(), network_interconnects.InterconnectNewParams{
    AccountID: cloudflare.F("account_id"),
    Body: network_interconnects.InterconnectNewParamsBodyNscInterconnectCreatePhysicalBody{
      Account: cloudflare.F("account"),
      SlotID: cloudflare.F("182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"),
      Type: cloudflare.F("type"),
    },
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", interconnect)
}

```

## Responses

### 200

Information about the new interconnect

#### Example

```json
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
```

Every option has:

- `name` (`<option>.name`; string, required)
- `type` (`<option>.type`; string, required)
- `virtual_port_reservation_id` (`<option>.virtual_port_reservation_id`; string, required)
  - format: `uuid`

One of the following, each adding:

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

Discriminator: `type`

### 400

Bad request

### 500

Internal server error


Source: https://docs.cf-api-docs.workers.dev/api/network-interconnects/interconnects/methods/create/index.md
