---
title: "Update Site LAN"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Site LAN

Path: API Reference › Magic Transit › Sites › LANs

`PUT /accounts/{account_id}/magic/sites/{site_id}/lans/{lan_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/sites/{site_id}/lans/{lan_id}`

Update a specific Site LAN.

Accepted token permissions (at least one required): `Magic WAN Write`, `Magic Transit Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `site_id` (`magic-site-lans-update-lan.path.site_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `account_id` (`magic-site-lans-update-lan.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `lan_id` (`magic-site-lans-update-lan.path.lan_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `bond_id` (`magic-site-lans-update-lan.bond_id`; integer, optional)
  - example: `2`
- `ha_link` (`magic-site-lans-update-lan.ha_link`; boolean, optional) — mark true to use this LAN for HA probing. only works for site with HA turned on. only one LAN can be set as the ha_link.
- `is_breakout` (`magic-site-lans-update-lan.is_breakout`; boolean, optional) — mark true to use this LAN for source-based breakout traffic
- `is_prioritized` (`magic-site-lans-update-lan.is_prioritized`; boolean, optional) — mark true to use this LAN for source-based prioritized traffic
- `name` (`magic-site-lans-update-lan.name`; string, optional)
- `nat` (`magic-site-lans-update-lan.nat`; object, optional)
  - `static_prefix` (`magic-site-lans-update-lan.nat.static_prefix`; string, optional) — A valid CIDR notation representing an IP range.
    - example: `"192.0.2.0/24"`
- `physport` (`magic-site-lans-update-lan.physport`; integer, optional)
  - example: `1`
- `remote_subnets` (`magic-site-lans-update-lan.remote_subnets`; array of object, optional)
  - `local_alias_prefix` (`magic-site-lans-update-lan.remote_subnets.local_alias_prefix`; string, required) — A valid CIDR notation representing an IP range.
    - example: `"192.0.2.0/24"`
  - `remote_prefix` (`magic-site-lans-update-lan.remote_subnets.remote_prefix`; string, required) — A valid CIDR notation representing an IP range.
    - example: `"192.0.2.0/24"`
- `routed_subnets` (`magic-site-lans-update-lan.routed_subnets`; array of object, optional)
  - `next_hop` (`magic-site-lans-update-lan.routed_subnets.next_hop`; string, required) — A valid IPv4 address.
    - example: `"192.0.2.1"`
  - `prefix` (`magic-site-lans-update-lan.routed_subnets.prefix`; string, required) — A valid CIDR notation representing an IP range.
    - example: `"192.0.2.0/24"`
  - `nat` (`magic-site-lans-update-lan.routed_subnets.nat`; object, optional)
    - `static_prefix` (`magic-site-lans-update-lan.routed_subnets.nat.static_prefix`; string, optional) — A valid CIDR notation representing an IP range.
      - example: `"192.0.2.0/24"`
- `static_addressing` (`magic-site-lans-update-lan.static_addressing`; object, optional) — If the site is not configured in high availability mode, this configuration is optional (if omitted, use DHCP). However, if in high availability mode, static_address is required along with secondary and virtual address.
  - `address` (`magic-site-lans-update-lan.static_addressing.address`; string, required) — A valid CIDR notation representing an IP range.
    - example: `"192.0.2.0/24"`
  - `dhcp_relay` (`magic-site-lans-update-lan.static_addressing.dhcp_relay`; object, optional)
    - `server_addresses` (`magic-site-lans-update-lan.static_addressing.dhcp_relay.server_addresses`; array of string, optional) — List of DHCP server IPs.
  - `dhcp_server` (`magic-site-lans-update-lan.static_addressing.dhcp_server`; object, optional)
    - `dhcp_options` (`magic-site-lans-update-lan.static_addressing.dhcp_server.dhcp_options`; array of object, optional) — Optional list of custom DHCP options to include in DHCP responses. Only valid when DHCP server is enabled.
      - `code` (`magic-site-lans-update-lan.static_addressing.dhcp_server.dhcp_options.code`; integer, required) — DHCP option number (1-254). Options 0 and 255 are reserved by RFC 2132. Options 3, 6, and 51 are not allowed because they conflict with connector-managed configuration.
        - maximum: `254` · minimum: `1`
      - `type` (`magic-site-lans-update-lan.static_addressing.dhcp_server.dhcp_options.type`; string, required) — The type of the option value. text: a string (max 255 bytes). hex: colon-separated hex bytes (e.g. "01:04:aa:bb:cc", max 255 bytes). ip: an IPv4 address (e.g. "10.20.30.40"). byte: an unsigned integer 0-255 (1 byte). short: an unsigned integer 0-65535 (2 bytes). integer: an unsigned integer 0-4294967295 (4 bytes).
        - one of `"text"`, `"hex"`, `"ip"`, `"byte"`, `"short"`, `"integer"`
      - `value` (`magic-site-lans-update-lan.static_addressing.dhcp_server.dhcp_options.value`; string, required) — The option value, interpreted according to the type field.
    - `dhcp_pool_end` (`magic-site-lans-update-lan.static_addressing.dhcp_server.dhcp_pool_end`; string, optional) — A valid IPv4 address.
      - example: `"192.0.2.1"`
    - `dhcp_pool_start` (`magic-site-lans-update-lan.static_addressing.dhcp_server.dhcp_pool_start`; string, optional) — A valid IPv4 address.
      - example: `"192.0.2.1"`
    - `dns_server` (`magic-site-lans-update-lan.static_addressing.dhcp_server.dns_server`; string, optional, deprecated) — A valid IPv4 address.
      - example: `"192.0.2.1"`
    - `dns_servers` (`magic-site-lans-update-lan.static_addressing.dhcp_server.dns_servers`; array of string, optional)
    - `reservations` (`magic-site-lans-update-lan.static_addressing.dhcp_server.reservations`; map of string, optional) — Mapping of MAC addresses to IP addresses
      - example: `{"00:11:22:33:44:55":"192.0.2.100","AA:BB:CC:DD:EE:FF":"192.168.1.101"}`
  - `secondary_address` (`magic-site-lans-update-lan.static_addressing.secondary_address`; string, optional) — A valid CIDR notation representing an IP range.
    - example: `"192.0.2.0/24"`
  - `virtual_address` (`magic-site-lans-update-lan.static_addressing.virtual_address`; string, optional) — A valid CIDR notation representing an IP range.
    - example: `"192.0.2.0/24"`
- `vlan_tag` (`magic-site-lans-update-lan.vlan_tag`; integer, optional) — VLAN ID. Use zero for untagged.
  - example: `42`

## Example request

```json
{
  "bond_id": 2,
  "ha_link": true,
  "is_breakout": true,
  "is_prioritized": true,
  "name": "string",
  "nat": {
    "static_prefix": "192.0.2.0/24"
  },
  "physport": 1,
  "remote_subnets": [
    {
      "local_alias_prefix": "192.0.2.0/24",
      "remote_prefix": "192.0.2.0/24"
    }
  ],
  "routed_subnets": [
    {
      "nat": {
        "static_prefix": "192.0.2.0/24"
      },
      "next_hop": "192.0.2.1",
      "prefix": "192.0.2.0/24"
    }
  ],
  "static_addressing": {
    "address": "192.0.2.0/24",
    "dhcp_relay": {
      "server_addresses": [
        "192.0.2.1"
      ]
    },
    "dhcp_server": {
      "dhcp_options": [
        {
          "code": 66,
          "type": "ip",
          "value": "10.20.30.40"
        }
      ],
      "dhcp_pool_end": "192.0.2.1",
      "dhcp_pool_start": "192.0.2.1",
      "dns_server": "192.0.2.1",
      "dns_servers": [
        "192.0.2.1"
      ],
      "reservations": {
        "00:11:22:33:44:55": "192.0.2.100",
        "AA:BB:CC:DD:EE:FF": "192.168.1.101"
      }
    },
    "secondary_address": "192.0.2.0/24",
    "virtual_address": "192.0.2.0/24"
  },
  "vlan_tag": 42
}
```

## Code samples

### cf CLI

```cf
cf magic-transit sites lans update <lan-id> \
    --site-id <site-id>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/sites/$SITE_ID/lans/$LAN_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"bond_id":2,"physport":1,"vlan_tag":42}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const lan = await client.magicTransit.sites.lans.update('023e105f4ecef8ad9ca31a8372d0c353', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  site_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(lan.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
lan = client.magic_transit.sites.lans.update(
    lan_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    site_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(lan.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/magic_transit"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  lan, err := client.MagicTransit.Sites.LANs.Update(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    "023e105f4ecef8ad9ca31a8372d0c353",
    magic_transit.SiteLANUpdateParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", lan.ID)
}

```

### Terraform

```terraform
resource "cloudflare_magic_transit_site_lan" "example_magic_transit_site_lan" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  site_id = "023e105f4ecef8ad9ca31a8372d0c353"
  bond_id = 2
  ha_link = true
  is_breakout = true
  is_prioritized = true
  name = "name"
  nat = {
    static_prefix = "192.0.2.0/24"
  }
  physport = 1
  remote_subnets = [{
    local_alias_prefix = "192.0.2.0/24"
    remote_prefix = "192.0.2.0/24"
  }]
  routed_subnets = [{
    next_hop = "192.0.2.1"
    prefix = "192.0.2.0/24"
    nat = {
      static_prefix = "192.0.2.0/24"
    }
  }]
  static_addressing = {
    address = "192.0.2.0/24"
    dhcp_relay = {
      server_addresses = ["192.0.2.1"]
    }
    dhcp_server = {
      dhcp_options = [{
        code = 66
        type = "ip"
        value = "10.20.30.40"
      }]
      dhcp_pool_end = "192.0.2.1"
      dhcp_pool_start = "192.0.2.1"
      dns_server = "192.0.2.1"
      dns_servers = ["192.0.2.1"]
      reservations = {
        "00:11:22:33:44:55" = "192.0.2.100"
        "AA:BB:CC:DD:EE:FF" = "192.168.1.101"
      }
    }
    secondary_address = "192.0.2.0/24"
    virtual_address = "192.0.2.0/24"
  }
  vlan_tag = 42
}

# Import an existing cloudflare_magic_transit_site_lan:
# terraform import cloudflare_magic_transit_site_lan.example '<account_id>/<site_id>/<lan_id>'
```

## Responses

### 200

Update Site LAN response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "bond_id": 2,
    "ha_link": true,
    "id": "023e105f4ecef8ad9ca31a8372d0c353",
    "is_breakout": true,
    "is_prioritized": true,
    "name": "string",
    "nat": {
      "static_prefix": "192.0.2.0/24"
    },
    "physport": 1,
    "remote_subnets": [
      {
        "local_alias_prefix": "192.0.2.0/24",
        "remote_prefix": "192.0.2.0/24"
      }
    ],
    "routed_subnets": [
      {
        "nat": {
          "static_prefix": "192.0.2.0/24"
        },
        "next_hop": "192.0.2.1",
        "prefix": "192.0.2.0/24"
      }
    ],
    "site_id": "023e105f4ecef8ad9ca31a8372d0c353",
    "static_addressing": {
      "address": "192.0.2.0/24",
      "dhcp_relay": {
        "server_addresses": [
          "192.0.2.1"
        ]
      },
      "dhcp_server": {
        "dhcp_options": [
          {
            "code": 66,
            "type": "ip",
            "value": "10.20.30.40"
          }
        ],
        "dhcp_pool_end": "192.0.2.1",
        "dhcp_pool_start": "192.0.2.1",
        "dns_server": "192.0.2.1",
        "dns_servers": [
          "192.0.2.1"
        ],
        "reservations": {
          "00:11:22:33:44:55": "192.0.2.100",
          "AA:BB:CC:DD:EE:FF": "192.168.1.101"
        }
      },
      "secondary_address": "192.0.2.0/24",
      "virtual_address": "192.0.2.0/24"
    },
    "vlan_tag": 42
  },
  "success": true
}
```

- `errors` (`magic-site-lans-update-lan.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`magic-site-lans-update-lan.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-site-lans-update-lan.response.200.errors.message`; string, required)
- `messages` (`magic-site-lans-update-lan.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`magic-site-lans-update-lan.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-site-lans-update-lan.response.200.messages.message`; string, required)
- `result` (`magic-site-lans-update-lan.response.200.result`; object, required)
  - `bond_id` (`magic-site-lans-update-lan.response.200.result.bond_id`; integer, optional)
    - example: `2`
  - `ha_link` (`magic-site-lans-update-lan.response.200.result.ha_link`; boolean, optional) — mark true to use this LAN for HA probing. only works for site with HA turned on. only one LAN can be set as the ha_link.
  - `id` (`magic-site-lans-update-lan.response.200.result.id`; string, optional) — Identifier
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `is_breakout` (`magic-site-lans-update-lan.response.200.result.is_breakout`; boolean, optional) — mark true to use this LAN for source-based breakout traffic
  - `is_prioritized` (`magic-site-lans-update-lan.response.200.result.is_prioritized`; boolean, optional) — mark true to use this LAN for source-based prioritized traffic
  - `name` (`magic-site-lans-update-lan.response.200.result.name`; string, optional)
  - `nat` (`magic-site-lans-update-lan.response.200.result.nat`; object, optional)
    - `static_prefix` (`magic-site-lans-update-lan.response.200.result.nat.static_prefix`; string, optional) — A valid CIDR notation representing an IP range.
      - example: `"192.0.2.0/24"`
  - `physport` (`magic-site-lans-update-lan.response.200.result.physport`; integer, optional)
    - example: `1`
  - `remote_subnets` (`magic-site-lans-update-lan.response.200.result.remote_subnets`; array of object, optional)
    - `local_alias_prefix` (`magic-site-lans-update-lan.response.200.result.remote_subnets.local_alias_prefix`; string, required) — A valid CIDR notation representing an IP range.
      - example: `"192.0.2.0/24"`
    - `remote_prefix` (`magic-site-lans-update-lan.response.200.result.remote_subnets.remote_prefix`; string, required) — A valid CIDR notation representing an IP range.
      - example: `"192.0.2.0/24"`
  - `routed_subnets` (`magic-site-lans-update-lan.response.200.result.routed_subnets`; array of object, optional)
    - `next_hop` (`magic-site-lans-update-lan.response.200.result.routed_subnets.next_hop`; string, required) — A valid IPv4 address.
      - example: `"192.0.2.1"`
    - `prefix` (`magic-site-lans-update-lan.response.200.result.routed_subnets.prefix`; string, required) — A valid CIDR notation representing an IP range.
      - example: `"192.0.2.0/24"`
    - `nat` (`magic-site-lans-update-lan.response.200.result.routed_subnets.nat`; object, optional)
      - `static_prefix` (`magic-site-lans-update-lan.response.200.result.routed_subnets.nat.static_prefix`; string, optional) — A valid CIDR notation representing an IP range.
        - example: `"192.0.2.0/24"`
  - `site_id` (`magic-site-lans-update-lan.response.200.result.site_id`; string, optional) — Identifier
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `static_addressing` (`magic-site-lans-update-lan.response.200.result.static_addressing`; object, optional) — If the site is not configured in high availability mode, this configuration is optional (if omitted, use DHCP). However, if in high availability mode, static_address is required along with secondary and virtual address.
    - `address` (`magic-site-lans-update-lan.response.200.result.static_addressing.address`; string, required) — A valid CIDR notation representing an IP range.
      - example: `"192.0.2.0/24"`
    - `dhcp_relay` (`magic-site-lans-update-lan.response.200.result.static_addressing.dhcp_relay`; object, optional)
      - `server_addresses` (`magic-site-lans-update-lan.response.200.result.static_addressing.dhcp_relay.server_addresses`; array of string, optional) — List of DHCP server IPs.
    - `dhcp_server` (`magic-site-lans-update-lan.response.200.result.static_addressing.dhcp_server`; object, optional)
      - `dhcp_options` (`magic-site-lans-update-lan.response.200.result.static_addressing.dhcp_server.dhcp_options`; array of object, optional) — Optional list of custom DHCP options to include in DHCP responses. Only valid when DHCP server is enabled.
        - `code` (`magic-site-lans-update-lan.response.200.result.static_addressing.dhcp_server.dhcp_options.code`; integer, required) — DHCP option number (1-254). Options 0 and 255 are reserved by RFC 2132. Options 3, 6, and 51 are not allowed because they conflict with connector-managed configuration.
          - maximum: `254` · minimum: `1`
        - `type` (`magic-site-lans-update-lan.response.200.result.static_addressing.dhcp_server.dhcp_options.type`; string, required) — The type of the option value. text: a string (max 255 bytes). hex: colon-separated hex bytes (e.g. "01:04:aa:bb:cc", max 255 bytes). ip: an IPv4 address (e.g. "10.20.30.40"). byte: an unsigned integer 0-255 (1 byte). short: an unsigned integer 0-65535 (2 bytes). integer: an unsigned integer 0-4294967295 (4 bytes).
          - one of `"text"`, `"hex"`, `"ip"`, `"byte"`, `"short"`, `"integer"`
        - `value` (`magic-site-lans-update-lan.response.200.result.static_addressing.dhcp_server.dhcp_options.value`; string, required) — The option value, interpreted according to the type field.
      - `dhcp_pool_end` (`magic-site-lans-update-lan.response.200.result.static_addressing.dhcp_server.dhcp_pool_end`; string, optional) — A valid IPv4 address.
        - example: `"192.0.2.1"`
      - `dhcp_pool_start` (`magic-site-lans-update-lan.response.200.result.static_addressing.dhcp_server.dhcp_pool_start`; string, optional) — A valid IPv4 address.
        - example: `"192.0.2.1"`
      - `dns_server` (`magic-site-lans-update-lan.response.200.result.static_addressing.dhcp_server.dns_server`; string, optional, deprecated) — A valid IPv4 address.
        - example: `"192.0.2.1"`
      - `dns_servers` (`magic-site-lans-update-lan.response.200.result.static_addressing.dhcp_server.dns_servers`; array of string, optional)
      - `reservations` (`magic-site-lans-update-lan.response.200.result.static_addressing.dhcp_server.reservations`; map of string, optional) — Mapping of MAC addresses to IP addresses
        - example: `{"00:11:22:33:44:55":"192.0.2.100","AA:BB:CC:DD:EE:FF":"192.168.1.101"}`
    - `secondary_address` (`magic-site-lans-update-lan.response.200.result.static_addressing.secondary_address`; string, optional) — A valid CIDR notation representing an IP range.
      - example: `"192.0.2.0/24"`
    - `virtual_address` (`magic-site-lans-update-lan.response.200.result.static_addressing.virtual_address`; string, optional) — A valid CIDR notation representing an IP range.
      - example: `"192.0.2.0/24"`
  - `vlan_tag` (`magic-site-lans-update-lan.response.200.result.vlan_tag`; integer, optional) — VLAN ID. Use zero for untagged.
    - example: `42`
- `success` (`magic-site-lans-update-lan.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Update Site LAN response failure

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

- `errors` (`magic-site-lans-update-lan.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`magic-site-lans-update-lan.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`magic-site-lans-update-lan.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`magic-site-lans-update-lan.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/sites/lans/methods/update/index.md
