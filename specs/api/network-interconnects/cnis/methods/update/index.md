---
title: "Modify stored information about a CNI object"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Modify stored information about a CNI object

Path: API Reference › Network Interconnects › CNIs

`PUT /accounts/{account_id}/cni/cnis/{cni}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cni/cnis/{cni}`

Updates the configuration of an existing Cloud Network Interconnect (CNI), including
connection parameters and routing settings.

Accepted token permissions (at least one required): `Magic WAN Write`, `Magic Transit Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `cni` (`update_cni.path.cni`; string, required) — CNI ID to retrieve information about
  - format: `uuid`
- `account_id` (`update_cni.path.account_id`; string, required) — Customer account tag

## Request body

_Required._

- `account` (`update_cni.account`; string, required) — Customer account tag
- `cust_ip` (`update_cni.cust_ip`; string, required) — Customer end of the point-to-point link This should always be inside the same prefix as `p2p_ip`.
  - format: `A.B.C.D/N` · example: `"192.168.3.4/31"`
- `id` (`update_cni.id`; string, required)
  - format: `uuid`
- `interconnect` (`update_cni.interconnect`; string, required) — Interconnect identifier hosting this CNI
- `magic` (`update_cni.magic`; object, required)
  - `conduit_name` (`update_cni.magic.conduit_name`; string, required)
  - `description` (`update_cni.magic.description`; string, required)
  - `mtu` (`update_cni.magic.mtu`; integer, required)
    - format: `int32` · minimum: `0`
- `p2p_ip` (`update_cni.p2p_ip`; string, required) — Cloudflare end of the point-to-point link
  - format: `A.B.C.D/N` · example: `"192.168.3.4/31"`
- `bgp` (`update_cni.bgp`; object, optional, nullable) — BGP Control settings. For non-GCP CNIs, null disables BGP Control. GCP CNIs require BGP configuration, so explicit null is rejected; omission preserves stored settings or repairs missing settings with the Google defaults.
  - `customer_asn` (`update_cni.bgp.customer_asn`; integer, required) — ASN used on the customer end of the BGP session
    - format: `int32` · minimum: `0`
  - `extra_prefixes` (`update_cni.bgp.extra_prefixes`; array of string, required) — Extra set of static prefixes to advertise to the customer's end of the session Prefixes containing host bits will be normalized to contain network bits only. Duplicates are not allowed.
    - format: `A.B.C.D/N` · example: `["192.168.3.4/31"]`
  - `md5_key` (`update_cni.bgp.md5_key`; string, optional, nullable) — MD5 key to use for session authentication. Note that *this is not a security measure*. MD5 is not a valid security mechanism, and the key is not treated as a secret value. This is *only* supported for preventing misconfiguration, not for defending against malicious attacks. The MD5 key, if set, must be of non-zero length and consist only of the following types of character: * ASCII alphanumerics: `[a-zA-Z0-9]` * Special characters in the set `'!@#$%^&*()+[]{}<>/.,;:_-~`= \|` In other words, MD5 keys may contain any printable ASCII character aside from newline (0x0A), quotation mark (`"`), vertical tab (0x0B), carriage return (0x0D), tab (0x09), form feed (0x0C), and the question mark (`?`). Requests specifying an MD5 key with one or more of these disallowed characters will be rejected.
- `bgp_mode` (`update_cni.bgp_mode`; string, optional, nullable) — Controls the customer-facing route exchange behavior. Omitting this field during an update preserves the current mode. When enabling BGP on a BGP-disabled CNI, an omitted or null mode defaults to AdvertiseOnly. Otherwise, null clears the explicitly selected mode.
  - one of `"dynamic_route_exchange"`, `"advertise_only"`

## Example request

```json
{
  "account": "string",
  "bgp": {
    "customer_asn": 0,
    "extra_prefixes": [
      "192.168.3.4/31"
    ],
    "md5_key": "string"
  },
  "bgp_mode": "dynamic_route_exchange",
  "cust_ip": "192.168.3.4/31",
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "interconnect": "string",
  "magic": {
    "conduit_name": "string",
    "description": "string",
    "mtu": 0
  },
  "p2p_ip": "192.168.3.4/31"
}
```

## Code samples

### cf CLI

```cf
cf network-interconnects cnis update <cni> \
    --account <account> \
    --cust-ip <cust-ip> \
    --id <id> \
    --interconnect <interconnect> \
    --magic-conduit-name <magic-conduit-name> \
    --magic-description <magic-description> \
    --magic-mtu <magic-mtu> \
    --p2p-ip <p2p-ip>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cni/cnis/$CNI \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"account":"<account>","cust_ip":"192.168.3.4/31","id":"<id>","interconnect":"<interconnect>","magic":{"conduit_name":"<conduit_name>","description":"<description>","mtu":0},"p2p_ip":"192.168.3.4/31"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const cni = await client.networkInterconnects.cnis.update('182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e', {
  account_id: 'account_id',
  id: '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  account: 'account',
  cust_ip: '192.168.3.4/31',
  interconnect: 'interconnect',
  magic: {
    conduit_name: 'conduit_name',
    description: 'description',
    mtu: 0,
  },
  p2p_ip: '192.168.3.4/31',
});

console.log(cni.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
cni = client.network_interconnects.cnis.update(
    cni="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
    id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account="account",
    cust_ip="192.168.3.4/31",
    interconnect="interconnect",
    magic={
        "conduit_name": "conduit_name",
        "description": "description",
        "mtu": 0,
    },
    p2p_ip="192.168.3.4/31",
)
print(cni.id)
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
  cni, err := client.NetworkInterconnects.CNIs.Update(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    network_interconnects.CNIUpdateParams{
      AccountID: cloudflare.F("account_id"),
      ID: cloudflare.F("182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"),
      Account: cloudflare.F("account"),
      CustIP: cloudflare.F("192.168.3.4/31"),
      Interconnect: cloudflare.F("interconnect"),
      Magic: cloudflare.F(network_interconnects.CNIUpdateParamsMagic{
        ConduitName: cloudflare.F("conduit_name"),
        Description: cloudflare.F("description"),
        Mtu: cloudflare.F(int64(0)),
      }),
      P2pIP: cloudflare.F("192.168.3.4/31"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", cni.ID)
}

```

## Responses

### 200

CNI has been successfully modified

#### Example

```json
{
  "account": "string",
  "bgp": {
    "customer_asn": 0,
    "extra_prefixes": [
      "192.168.3.4/31"
    ],
    "md5_key": "string"
  },
  "bgp_mode": "dynamic_route_exchange",
  "cust_ip": "192.168.3.4/31",
  "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
  "interconnect": "string",
  "magic": {
    "conduit_name": "string",
    "description": "string",
    "mtu": 0
  },
  "p2p_ip": "192.168.3.4/31"
}
```

- `account` (`update_cni.response.200.account`; string, required) — Customer account tag
- `cust_ip` (`update_cni.response.200.cust_ip`; string, required) — Customer end of the point-to-point link This should always be inside the same prefix as `p2p_ip`.
  - format: `A.B.C.D/N` · example: `"192.168.3.4/31"`
- `id` (`update_cni.response.200.id`; string, required)
  - format: `uuid`
- `interconnect` (`update_cni.response.200.interconnect`; string, required) — Interconnect identifier hosting this CNI
- `magic` (`update_cni.response.200.magic`; object, required)
  - `conduit_name` (`update_cni.response.200.magic.conduit_name`; string, required)
  - `description` (`update_cni.response.200.magic.description`; string, required)
  - `mtu` (`update_cni.response.200.magic.mtu`; integer, required)
    - format: `int32` · minimum: `0`
- `p2p_ip` (`update_cni.response.200.p2p_ip`; string, required) — Cloudflare end of the point-to-point link
  - format: `A.B.C.D/N` · example: `"192.168.3.4/31"`
- `bgp` (`update_cni.response.200.bgp`; object, optional, nullable) — BGP Control settings. For non-GCP CNIs, null disables BGP Control. GCP CNIs require BGP configuration, so explicit null is rejected; omission preserves stored settings or repairs missing settings with the Google defaults.
  - `customer_asn` (`update_cni.response.200.bgp.customer_asn`; integer, required) — ASN used on the customer end of the BGP session
    - format: `int32` · minimum: `0`
  - `extra_prefixes` (`update_cni.response.200.bgp.extra_prefixes`; array of string, required) — Extra set of static prefixes to advertise to the customer's end of the session Prefixes containing host bits will be normalized to contain network bits only. Duplicates are not allowed.
    - format: `A.B.C.D/N` · example: `["192.168.3.4/31"]`
  - `md5_key` (`update_cni.response.200.bgp.md5_key`; string, optional, nullable) — MD5 key to use for session authentication. Note that *this is not a security measure*. MD5 is not a valid security mechanism, and the key is not treated as a secret value. This is *only* supported for preventing misconfiguration, not for defending against malicious attacks. The MD5 key, if set, must be of non-zero length and consist only of the following types of character: * ASCII alphanumerics: `[a-zA-Z0-9]` * Special characters in the set `'!@#$%^&*()+[]{}<>/.,;:_-~`= \|` In other words, MD5 keys may contain any printable ASCII character aside from newline (0x0A), quotation mark (`"`), vertical tab (0x0B), carriage return (0x0D), tab (0x09), form feed (0x0C), and the question mark (`?`). Requests specifying an MD5 key with one or more of these disallowed characters will be rejected.
- `bgp_mode` (`update_cni.response.200.bgp_mode`; string, optional, nullable) — Controls the customer-facing route exchange behavior. Omitting this field during an update preserves the current mode. When enabling BGP on a BGP-disabled CNI, an omitted or null mode defaults to AdvertiseOnly. Otherwise, null clears the explicitly selected mode.
  - one of `"dynamic_route_exchange"`, `"advertise_only"`

### 400

Bad request

### 404

CNI not found

### 500

Internal server error


Source: https://docs.cf-api-docs.workers.dev/api/network-interconnects/cnis/methods/update/index.md
