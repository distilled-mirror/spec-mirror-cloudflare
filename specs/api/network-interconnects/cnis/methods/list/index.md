---
title: "List existing CNI objects"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List existing CNI objects

Path: API Reference › Network Interconnects › CNIs

`GET /accounts/{account_id}/cni/cnis`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cni/cnis`

Lists all Cloud Network Interconnects (CNIs) configured for the account, showing connection
status and parameters.

Accepted token permissions (at least one required): `Magic WAN Write`, `Magic WAN Read`, `Magic Transit Read`, `Magic Transit Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`list_cnis.path.account_id`; string, required) — Customer account tag

## Query parameters

- `slot` (`list_cnis.query.slot`; string, optional) — If specified, only show CNIs associated with the specified slot
- `tunnel_id` (`list_cnis.query.tunnel_id`; string, optional) — If specified, only show cnis associated with the specified tunnel id
- `cursor` (`list_cnis.query.cursor`; integer, optional)
  - format: `int32`
- `limit` (`list_cnis.query.limit`; integer, optional)
  - minimum: `0`

## Code samples

### cf CLI

```cf
cf network-interconnects cnis list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cni/cnis \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const cnis = await client.networkInterconnects.cnis.list({ account_id: 'account_id' });

console.log(cnis.items);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
cnis = client.network_interconnects.cnis.list(
    account_id="account_id",
)
print(cnis.items)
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
  cnis, err := client.NetworkInterconnects.CNIs.List(context.TODO(), network_interconnects.CNIListParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", cnis.Items)
}

```

## Responses

### 200

List of matching CNI objects

#### Example

```json
{
  "items": [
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
  ],
  "next": 0
}
```

- `items` (`list_cnis.response.200.items`; array of object, required)
  - `account` (`list_cnis.response.200.items.account`; string, required) — Customer account tag
  - `cust_ip` (`list_cnis.response.200.items.cust_ip`; string, required) — Customer end of the point-to-point link This should always be inside the same prefix as `p2p_ip`.
    - format: `A.B.C.D/N` · example: `"192.168.3.4/31"`
  - `id` (`list_cnis.response.200.items.id`; string, required)
    - format: `uuid`
  - `interconnect` (`list_cnis.response.200.items.interconnect`; string, required) — Interconnect identifier hosting this CNI
  - `magic` (`list_cnis.response.200.items.magic`; object, required)
    - `conduit_name` (`list_cnis.response.200.items.magic.conduit_name`; string, required)
    - `description` (`list_cnis.response.200.items.magic.description`; string, required)
    - `mtu` (`list_cnis.response.200.items.magic.mtu`; integer, required)
      - format: `int32` · minimum: `0`
  - `p2p_ip` (`list_cnis.response.200.items.p2p_ip`; string, required) — Cloudflare end of the point-to-point link
    - format: `A.B.C.D/N` · example: `"192.168.3.4/31"`
  - `bgp` (`list_cnis.response.200.items.bgp`; object, optional, nullable) — BGP Control settings. For non-GCP CNIs, null disables BGP Control. GCP CNIs require BGP configuration, so explicit null is rejected; omission preserves stored settings or repairs missing settings with the Google defaults.
    - `customer_asn` (`list_cnis.response.200.items.bgp.customer_asn`; integer, required) — ASN used on the customer end of the BGP session
      - format: `int32` · minimum: `0`
    - `extra_prefixes` (`list_cnis.response.200.items.bgp.extra_prefixes`; array of string, required) — Extra set of static prefixes to advertise to the customer's end of the session Prefixes containing host bits will be normalized to contain network bits only. Duplicates are not allowed.
      - format: `A.B.C.D/N` · example: `["192.168.3.4/31"]`
    - `md5_key` (`list_cnis.response.200.items.bgp.md5_key`; string, optional, nullable) — MD5 key to use for session authentication. Note that *this is not a security measure*. MD5 is not a valid security mechanism, and the key is not treated as a secret value. This is *only* supported for preventing misconfiguration, not for defending against malicious attacks. The MD5 key, if set, must be of non-zero length and consist only of the following types of character: * ASCII alphanumerics: `[a-zA-Z0-9]` * Special characters in the set `'!@#$%^&*()+[]{}<>/.,;:_-~`= \|` In other words, MD5 keys may contain any printable ASCII character aside from newline (0x0A), quotation mark (`"`), vertical tab (0x0B), carriage return (0x0D), tab (0x09), form feed (0x0C), and the question mark (`?`). Requests specifying an MD5 key with one or more of these disallowed characters will be rejected.
  - `bgp_mode` (`list_cnis.response.200.items.bgp_mode`; string, optional, nullable) — Controls the customer-facing route exchange behavior. Omitting this field during an update preserves the current mode. When enabling BGP on a BGP-disabled CNI, an omitted or null mode defaults to AdvertiseOnly. Otherwise, null clears the explicitly selected mode.
    - one of `"dynamic_route_exchange"`, `"advertise_only"`
- `next` (`list_cnis.response.200.next`; integer, optional, nullable)
  - format: `int32`

### 400

Bad request

### 404

Account not found

### 500

Internal server error


Source: https://docs.cf-api-docs.workers.dev/api/network-interconnects/cnis/methods/list/index.md
