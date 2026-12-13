---
title: "Update BGP Prefix"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update BGP Prefix

Path: API Reference › Addressing › Prefixes › BGP Prefixes

`PATCH /accounts/{account_id}/addressing/prefixes/{prefix_id}/bgp/prefixes/{bgp_prefix_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/addressing/prefixes/{prefix_id}/bgp/prefixes/{bgp_prefix_id}`

Update the properties of a BGP Prefix, such as the on demand advertisement status (advertised or withdrawn).

Accepted token permissions (at least one required): `Magic Transit Write`, `IP Prefixes: Write`, `IP Prefixes: BGP On Demand Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`ip-address-management-prefixes-update-bgp-prefix.path.account_id`; string, required) — Identifier of a Cloudflare account.
  - maxLength: `32` · example: `"258def64c72dae45f3e4c8516e2111f2"`
- `prefix_id` (`ip-address-management-prefixes-update-bgp-prefix.path.prefix_id`; string, required) — Identifier of an IP Prefix.
  - maxLength: `32` · example: `"2af39739cc4e3b5910c918468bb89828"`
- `bgp_prefix_id` (`ip-address-management-prefixes-update-bgp-prefix.path.bgp_prefix_id`; string, required) — Identifier of BGP Prefix.
  - maxLength: `32` · example: `"7009ba364c7a5760798ceb430e603b74"`

## Request body

_Required._

- `asn_prepend_count` (`ip-address-management-prefixes-update-bgp-prefix.asn_prepend_count`; integer, optional) — Number of times to prepend the Cloudflare ASN to the BGP AS-Path attribute
  - maximum: `3` · minimum: `0` · default: `0` · example: `2`
- `auto_advertise_withdraw` (`ip-address-management-prefixes-update-bgp-prefix.auto_advertise_withdraw`; boolean, optional) — Determines if Cloudflare advertises a BYOIP BGP prefix even when there is no matching BGP prefix in the Magic routing table. When true, Cloudflare will automatically withdraw the BGP prefix when there are no matching BGP routes, and will resume advertising when there is at least one matching BGP route.
  - default: `false` · example: `true`
- `on_demand` (`ip-address-management-prefixes-update-bgp-prefix.on_demand`; object, optional)
  - `advertised` (`ip-address-management-prefixes-update-bgp-prefix.on_demand.advertised`; boolean, optional)

## Example request

```json
{
  "asn_prepend_count": 2,
  "auto_advertise_withdraw": true,
  "on_demand": {
    "advertised": true
  }
}
```

## Code samples

### cf CLI

```cf
cf addressing prefixes bgp-prefixes edit <bgp-prefix-id> \
    --prefix-id <prefix-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/addressing/prefixes/$PREFIX_ID/bgp/prefixes/$BGP_PREFIX_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"asn_prepend_count":2,"auto_advertise_withdraw":true}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const bgpPrefix = await client.addressing.prefixes.bgpPrefixes.edit(
  '7009ba364c7a5760798ceb430e603b74',
  { account_id: '258def64c72dae45f3e4c8516e2111f2', prefix_id: '2af39739cc4e3b5910c918468bb89828' },
);

console.log(bgpPrefix.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
bgp_prefix = client.addressing.prefixes.bgp_prefixes.edit(
    bgp_prefix_id="7009ba364c7a5760798ceb430e603b74",
    account_id="258def64c72dae45f3e4c8516e2111f2",
    prefix_id="2af39739cc4e3b5910c918468bb89828",
)
print(bgp_prefix.id)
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
  bgpPrefix, err := client.Addressing.Prefixes.BGPPrefixes.Edit(
    context.TODO(),
    "2af39739cc4e3b5910c918468bb89828",
    "7009ba364c7a5760798ceb430e603b74",
    addressing.PrefixBGPPrefixEditParams{
      AccountID: cloudflare.F("258def64c72dae45f3e4c8516e2111f2"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", bgpPrefix.ID)
}

```

## Responses

### 200

Update BGP Prefix response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "asn": 13335,
    "asn_prepend_count": 2,
    "auto_advertise_withdraw": true,
    "bgp_signal_opts": {
      "enabled": false,
      "modified_at": "2014-01-01T05:20:00.12345Z"
    },
    "cidr": "192.0.2.0/24",
    "created_at": "2014-01-01T05:20:00.12345Z",
    "id": "7009ba364c7a5760798ceb430e603b74",
    "modified_at": "2014-01-01T05:20:00.12345Z",
    "on_demand": {
      "advertised": true,
      "advertised_modified_at": "2014-01-01T05:20:00.12345Z",
      "on_demand_enabled": true,
      "on_demand_locked": false
    }
  }
}
```

- `errors` (`ip-address-management-prefixes-update-bgp-prefix.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`ip-address-management-prefixes-update-bgp-prefix.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`ip-address-management-prefixes-update-bgp-prefix.response.200.errors.message`; string, required)
  - `documentation_url` (`ip-address-management-prefixes-update-bgp-prefix.response.200.errors.documentation_url`; string, optional)
  - `source` (`ip-address-management-prefixes-update-bgp-prefix.response.200.errors.source`; object, optional)
    - `pointer` (`ip-address-management-prefixes-update-bgp-prefix.response.200.errors.source.pointer`; string, optional)
- `messages` (`ip-address-management-prefixes-update-bgp-prefix.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`ip-address-management-prefixes-update-bgp-prefix.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ip-address-management-prefixes-update-bgp-prefix.response.200.messages.message`; string, required)
  - `documentation_url` (`ip-address-management-prefixes-update-bgp-prefix.response.200.messages.documentation_url`; string, optional)
  - `source` (`ip-address-management-prefixes-update-bgp-prefix.response.200.messages.source`; object, optional)
    - `pointer` (`ip-address-management-prefixes-update-bgp-prefix.response.200.messages.source.pointer`; string, optional)
- `success` (`ip-address-management-prefixes-update-bgp-prefix.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`ip-address-management-prefixes-update-bgp-prefix.response.200.result`; object, optional)
  - `asn` (`ip-address-management-prefixes-update-bgp-prefix.response.200.result.asn`; integer, optional, nullable) — Autonomous System Number (ASN) the prefix will be advertised under.
    - example: `13335`
  - `asn_prepend_count` (`ip-address-management-prefixes-update-bgp-prefix.response.200.result.asn_prepend_count`; integer, optional) — Number of times to prepend the Cloudflare ASN to the BGP AS-Path attribute
    - maximum: `3` · minimum: `0` · default: `0` · example: `2`
  - `auto_advertise_withdraw` (`ip-address-management-prefixes-update-bgp-prefix.response.200.result.auto_advertise_withdraw`; boolean, optional) — Determines if Cloudflare advertises a BYOIP BGP prefix even when there is no matching BGP prefix in the Magic routing table. When true, Cloudflare will automatically withdraw the BGP prefix when there are no matching BGP routes, and will resume advertising when there is at least one matching BGP route.
    - default: `false` · example: `true`
  - `bgp_signal_opts` (`ip-address-management-prefixes-update-bgp-prefix.response.200.result.bgp_signal_opts`; object, optional)
    - `enabled` (`ip-address-management-prefixes-update-bgp-prefix.response.200.result.bgp_signal_opts.enabled`; boolean, optional) — Whether control of advertisement of the prefix to the Internet is enabled to be performed via BGP signal
      - example: `false`
    - `modified_at` (`ip-address-management-prefixes-update-bgp-prefix.response.200.result.bgp_signal_opts.modified_at`; string, optional, nullable) — Last time BGP signaling control was toggled. This field is null if BGP signaling has never been enabled.
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `cidr` (`ip-address-management-prefixes-update-bgp-prefix.response.200.result.cidr`; string, optional) — IP Prefix in Classless Inter-Domain Routing format.
    - example: `"192.0.2.0/24"`
  - `created_at` (`ip-address-management-prefixes-update-bgp-prefix.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `id` (`ip-address-management-prefixes-update-bgp-prefix.response.200.result.id`; string, optional) — Identifier of BGP Prefix.
    - maxLength: `32` · example: `"7009ba364c7a5760798ceb430e603b74"`
  - `modified_at` (`ip-address-management-prefixes-update-bgp-prefix.response.200.result.modified_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `on_demand` (`ip-address-management-prefixes-update-bgp-prefix.response.200.result.on_demand`; object, optional)
    - `advertised` (`ip-address-management-prefixes-update-bgp-prefix.response.200.result.on_demand.advertised`; boolean, optional, nullable) — Prefix advertisement status to the Internet. This field is only not 'null' if on demand is enabled.
      - example: `true`
    - `advertised_modified_at` (`ip-address-management-prefixes-update-bgp-prefix.response.200.result.on_demand.advertised_modified_at`; string, optional, nullable) — Last time the advertisement status was changed. This field is only not 'null' if on demand is enabled.
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `on_demand_enabled` (`ip-address-management-prefixes-update-bgp-prefix.response.200.result.on_demand.on_demand_enabled`; boolean, optional) — Whether advertisement of the prefix to the Internet may be dynamically enabled or disabled.
      - example: `true`
    - `on_demand_locked` (`ip-address-management-prefixes-update-bgp-prefix.response.200.result.on_demand.on_demand_locked`; boolean, optional) — Whether the advertisement status of the prefix is locked, meaning it cannot be changed.
      - example: `false`

### 4XX

Update BGP Prefix response failure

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
  "result": null
}
```

- `errors` (`ip-address-management-prefixes-update-bgp-prefix.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`ip-address-management-prefixes-update-bgp-prefix.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`ip-address-management-prefixes-update-bgp-prefix.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`ip-address-management-prefixes-update-bgp-prefix.response.4XX.result`; object, required, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/addressing/prefixes/bgp-prefixes/methods/edit/index.md
