---
title: "Update a Zero Trust Gateway location"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a Zero Trust Gateway location

Path: API Reference › Zero Trust › Gateway › Locations

`PUT /accounts/{account_id}/gateway/locations/{location_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/gateway/locations/{location_id}`

Update a configured Zero Trust Gateway location.

Accepted token permissions (at least one required): `Cloudflare Zero Trust Secure DNS Locations Write`, `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `location_id` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.path.location_id`; string, required)
  - example: `"ed35569b41ce4d1facfe683550f54086"`
- `account_id` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.path.account_id`; string, required) — Specify the Cloudflare account identifier.
  - example: `"699d98642c564d2e855e9661899b7252"`

## Request body

_Required._

- `name` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.name`; string, required) — Specify the location name.
  - example: `"Austin Office Location"`
- `client_default` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.client_default`; boolean, optional) — Indicate whether this location is the default location.
  - default: `false` · example: `false`
- `dns64_enabled` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.dns64_enabled`; boolean, optional) — Enable DNS64 synthesis for DNS queries matched to this location. When updating a location, omitting this field resets it to false.
  - default: `false` · example: `false`
- `dns_destination_ips_id` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.dns_destination_ips_id`; string, optional) — Specify the identifier of the pair of IPv4 addresses assigned to this location. When creating a location, if this field is absent or set to null, the pair of shared IPv4 addresses (0e4a32c6-6fb8-4858-9296-98f51631e8e6) is auto-assigned. When updating a location, if this field is absent or set to null, the pre-assigned pair remains unchanged.
  - example: `"0e4a32c6-6fb8-4858-9296-98f51631e8e6"`
- `ecs_support` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.ecs_support`; boolean, optional) — Indicate whether the location must resolve EDNS queries.
  - default: `false` · example: `false`
- `endpoints` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.endpoints`; object, optional, nullable) — Configure the destination endpoints for this location.
  - `doh` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.endpoints.doh`; object, required)
    - `enabled` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.endpoints.doh.enabled`; boolean, optional) — Indicate whether the DOH endpoint is enabled for this location.
      - example: `true`
    - `networks` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.endpoints.doh.networks`; array of object, optional, nullable) — Specify the list of allowed source IP network ranges for this endpoint. When the list is empty, the endpoint allows all source IPs. The list takes effect only if the endpoint is enabled for this location.
      - `network` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.endpoints.doh.networks.network`; string, required) — Specify the IP address or IP CIDR.
        - example: `"2001:85a3::/64"`
    - `require_token` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.endpoints.doh.require_token`; boolean, optional) — Specify whether the DOH endpoint requires user identity authentication.
      - example: `true`
  - `dot` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.endpoints.dot`; object, required)
    - `enabled` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.endpoints.dot.enabled`; boolean, optional) — Indicate whether the DOT endpoint is enabled for this location.
      - example: `true`
    - `networks` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.endpoints.dot.networks`; array of object, optional, nullable) — Specify the list of allowed source IP network ranges for this endpoint. When the list is empty, the endpoint allows all source IPs. The list takes effect only if the endpoint is enabled for this location.
      - `network` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.endpoints.dot.networks.network`; string, required) — Specify the IP address or IP CIDR.
        - example: `"2001:85a3::/64"`
  - `ipv4` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.endpoints.ipv4`; object, required)
    - `enabled` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.endpoints.ipv4.enabled`; boolean, optional) — Indicate whether the IPv4 endpoint is enabled for this location.
      - example: `true`
  - `ipv6` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.endpoints.ipv6`; object, required)
    - `enabled` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.endpoints.ipv6.enabled`; boolean, optional) — Indicate whether the IPV6 endpoint is enabled for this location.
      - example: `true`
    - `networks` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.endpoints.ipv6.networks`; array of object, optional, nullable) — Specify the list of allowed source IPv6 network ranges for this endpoint. When the list is empty, the endpoint allows all source IPs. The list takes effect only if the endpoint is enabled for this location.
      - `network` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.endpoints.ipv6.networks.network`; string, required) — Specify the IPv6 address or IPv6 CIDR.
        - example: `"2001:85a3::/64"`
- `max_ttl` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.max_ttl`; object, optional, nullable) — Controls how DNS response TTLs are capped for this location relative to the account `max_ttl_secs` setting. Omitting `max_ttl` on update resets it to `inherit`.
  - default: `{"mode":"inherit"}`
  - `mode` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.max_ttl.mode`; string, required) — `inherit` uses the account `max_ttl_secs`. `override` uses this location's `ttl_secs`. `disabled` leaves returned TTLs unchanged.
    - one of `"inherit"`, `"override"`, `"disabled"` · example: `"override"`
  - `ttl_secs` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.max_ttl.ttl_secs`; integer, optional, nullable) — Location-specific cap on DNS response TTLs, in seconds. Required when `mode` is `override`. Must be omitted when `mode` is `inherit` or `disabled`.
    - maximum: `36000` · minimum: `60` · example: `3600`
- `networks` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.networks`; array of object, optional, nullable) — Specify the list of network ranges from which requests at this location originate. The list takes effect only if it is non-empty and the IPv4 endpoint is enabled for this location.
  - `network` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.networks.network`; string, required) — Specify the IPv4 address or IPv4 CIDR. Limit IPv4 CIDRs to a maximum of /24.
    - example: `"192.0.2.1/32"`

## Example request

```json
{
  "client_default": false,
  "dns64_enabled": false,
  "dns_destination_ips_id": "0e4a32c6-6fb8-4858-9296-98f51631e8e6",
  "ecs_support": false,
  "endpoints": {
    "doh": {
      "enabled": true,
      "networks": [
        {
          "network": "2001:85a3::/64"
        }
      ],
      "require_token": true
    },
    "dot": {
      "enabled": true,
      "networks": [
        {
          "network": "2001:85a3::/64"
        }
      ]
    },
    "ipv4": {
      "enabled": true
    },
    "ipv6": {
      "enabled": true,
      "networks": [
        {
          "network": "2001:85a3::/64"
        }
      ]
    }
  },
  "max_ttl": {
    "mode": "inherit"
  },
  "name": "Austin Office Location",
  "networks": [
    {
      "network": "192.0.2.1/32"
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf zero-trust gateway locations update <location-id> \
    --name <name>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/locations/$LOCATION_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"Austin Office Location"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const location = await client.zeroTrust.gateway.locations.update(
  'ed35569b41ce4d1facfe683550f54086',
  { account_id: '699d98642c564d2e855e9661899b7252', name: 'Austin Office Location' },
);

console.log(location.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
location = client.zero_trust.gateway.locations.update(
    location_id="ed35569b41ce4d1facfe683550f54086",
    account_id="699d98642c564d2e855e9661899b7252",
    name="Austin Office Location",
)
print(location.id)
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
  location, err := client.ZeroTrust.Gateway.Locations.Update(
    context.TODO(),
    "ed35569b41ce4d1facfe683550f54086",
    zero_trust.GatewayLocationUpdateParams{
      AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
      Name: cloudflare.F("Austin Office Location"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", location.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_dns_location" "example_zero_trust_dns_location" {
  account_id = "699d98642c564d2e855e9661899b7252"
  name = "Austin Office Location"
  client_default = false
  dns_destination_ips_id = "0e4a32c6-6fb8-4858-9296-98f51631e8e6"
  dns64_enabled = false
  ecs_support = false
  endpoints = {
    doh = {
      enabled = true
      networks = [{
        network = "2001:85a3::/64"
      }]
      require_token = true
    }
    dot = {
      enabled = true
      networks = [{
        network = "2001:85a3::/64"
      }]
    }
    ipv4 = {
      enabled = true
    }
    ipv6 = {
      enabled = true
      networks = [{
        network = "2001:85a3::/64"
      }]
    }
  }
  max_ttl = {
    mode = "override"
    ttl_secs = 3600
  }
  networks = [{
    network = "192.0.2.1/32"
  }]
}

# Import an existing cloudflare_zero_trust_dns_location:
# terraform import cloudflare_zero_trust_dns_location.example '<account_id>/<location_id>'
```

## Responses

### 200

Updates a Zero Trust Gateway location response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "client_default": false,
    "created_at": "2014-01-01T05:20:00.12345Z",
    "dns64_enabled": false,
    "dns_destination_ips_id": "0e4a32c6-6fb8-4858-9296-98f51631e8e6",
    "dns_destination_ipv6_block_id": "b08f7231-d458-495c-98ef-190604c9ee83",
    "doh_subdomain": "oli3n9zkz5",
    "ecs_support": false,
    "endpoints": {
      "doh": {
        "enabled": true,
        "networks": [
          {
            "network": "2001:85a3::/64"
          }
        ],
        "require_token": true
      },
      "dot": {
        "enabled": true,
        "networks": [
          {
            "network": "2001:85a3::/64"
          }
        ]
      },
      "ipv4": {
        "enabled": true
      },
      "ipv6": {
        "enabled": true,
        "networks": [
          {
            "network": "2001:85a3::/64"
          }
        ]
      }
    },
    "id": "ed35569b41ce4d1facfe683550f54086",
    "ip": "2001:0db8:85a3:0000:0000:8a2e:0370:7334",
    "ipv4_destination": "172.64.36.1",
    "ipv4_destination_backup": "172.64.36.2",
    "max_ttl": {
      "mode": "inherit"
    },
    "name": "Austin Office Location",
    "networks": [
      {
        "network": "192.0.2.1/32"
      }
    ],
    "updated_at": "2014-01-01T05:20:00.12345Z"
  }
}
```

- `errors` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.200.errors.message`; string, required)
- `messages` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.200.messages.message`; string, required)
- `success` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.200.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.200.result`; object, optional)
  - `client_default` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.200.result.client_default`; boolean, optional) — Indicate whether this location is the default location.
    - default: `false` · example: `false`
  - `created_at` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `dns64_enabled` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.200.result.dns64_enabled`; boolean, optional) — Enable DNS64 synthesis for DNS queries matched to this location. When updating a location, omitting this field resets it to false.
    - default: `false` · example: `false`
  - `dns_destination_ips_id` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.200.result.dns_destination_ips_id`; string, optional) — Indicate the identifier of the pair of IPv4 addresses assigned to this location.
    - default: `"0e4a32c6-6fb8-4858-9296-98f51631e8e6"` · example: `"0e4a32c6-6fb8-4858-9296-98f51631e8e6"`
  - `dns_destination_ipv6_block_id` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.200.result.dns_destination_ipv6_block_id`; string, optional, nullable) — Specify the UUID of the IPv6 block brought to the gateway so that this location's IPv6 address is allocated from the Bring Your Own IPv6 (BYOIPv6) block rather than the standard Cloudflare IPv6 block.
    - example: `"b08f7231-d458-495c-98ef-190604c9ee83"`
  - `doh_subdomain` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.200.result.doh_subdomain`; string, optional) — Specify the DNS over HTTPS domain that receives DNS requests. Gateway automatically generates this value.
    - example: `"oli3n9zkz5"`
  - `ecs_support` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.200.result.ecs_support`; boolean, optional) — Indicate whether the location must resolve EDNS queries.
    - default: `false` · example: `false`
  - `endpoints` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.200.result.endpoints`; object, optional, nullable) — Configure the destination endpoints for this location.
    - `doh` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.200.result.endpoints.doh`; object, required)
      - `enabled` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.200.result.endpoints.doh.enabled`; boolean, optional) — Indicate whether the DOH endpoint is enabled for this location.
        - example: `true`
      - `networks` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.200.result.endpoints.doh.networks`; array of object, optional, nullable) — Specify the list of allowed source IP network ranges for this endpoint. When the list is empty, the endpoint allows all source IPs. The list takes effect only if the endpoint is enabled for this location.
        - `network` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.200.result.endpoints.doh.networks.network`; string, required) — Specify the IP address or IP CIDR.
          - example: `"2001:85a3::/64"`
      - `require_token` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.200.result.endpoints.doh.require_token`; boolean, optional) — Specify whether the DOH endpoint requires user identity authentication.
        - example: `true`
    - `dot` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.200.result.endpoints.dot`; object, required)
      - `enabled` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.200.result.endpoints.dot.enabled`; boolean, optional) — Indicate whether the DOT endpoint is enabled for this location.
        - example: `true`
      - `networks` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.200.result.endpoints.dot.networks`; array of object, optional, nullable) — Specify the list of allowed source IP network ranges for this endpoint. When the list is empty, the endpoint allows all source IPs. The list takes effect only if the endpoint is enabled for this location.
        - `network` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.200.result.endpoints.dot.networks.network`; string, required) — Specify the IP address or IP CIDR.
          - example: `"2001:85a3::/64"`
    - `ipv4` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.200.result.endpoints.ipv4`; object, required)
      - `enabled` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.200.result.endpoints.ipv4.enabled`; boolean, optional) — Indicate whether the IPv4 endpoint is enabled for this location.
        - example: `true`
    - `ipv6` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.200.result.endpoints.ipv6`; object, required)
      - `enabled` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.200.result.endpoints.ipv6.enabled`; boolean, optional) — Indicate whether the IPV6 endpoint is enabled for this location.
        - example: `true`
      - `networks` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.200.result.endpoints.ipv6.networks`; array of object, optional, nullable) — Specify the list of allowed source IPv6 network ranges for this endpoint. When the list is empty, the endpoint allows all source IPs. The list takes effect only if the endpoint is enabled for this location.
        - `network` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.200.result.endpoints.ipv6.networks.network`; string, required) — Specify the IPv6 address or IPv6 CIDR.
          - example: `"2001:85a3::/64"`
  - `id` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.200.result.id`; string, optional)
    - example: `"ed35569b41ce4d1facfe683550f54086"`
  - `ip` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.200.result.ip`; string, optional) — Defines the automatically generated IPv6 destination IP assigned to this location. Gateway counts all DNS requests sent to this IP as requests under this location.
    - example: `"2001:0db8:85a3:0000:0000:8a2e:0370:7334"`
  - `ipv4_destination` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.200.result.ipv4_destination`; string, optional) — Show the primary destination IPv4 address from the pair identified dns_destination_ips_id. This field read-only.
    - example: `"172.64.36.1"`
  - `ipv4_destination_backup` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.200.result.ipv4_destination_backup`; string, optional) — Show the backup destination IPv4 address from the pair identified dns_destination_ips_id. This field read-only.
    - example: `"172.64.36.2"`
  - `max_ttl` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.200.result.max_ttl`; object, optional, nullable) — Controls how DNS response TTLs are capped for this location relative to the account `max_ttl_secs` setting. Omitting `max_ttl` on update resets it to `inherit`.
    - default: `{"mode":"inherit"}`
    - `mode` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.200.result.max_ttl.mode`; string, required) — `inherit` uses the account `max_ttl_secs`. `override` uses this location's `ttl_secs`. `disabled` leaves returned TTLs unchanged.
      - one of `"inherit"`, `"override"`, `"disabled"` · example: `"override"`
    - `ttl_secs` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.200.result.max_ttl.ttl_secs`; integer, optional, nullable) — Location-specific cap on DNS response TTLs, in seconds. Required when `mode` is `override`. Must be omitted when `mode` is `inherit` or `disabled`.
      - maximum: `36000` · minimum: `60` · example: `3600`
  - `name` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.200.result.name`; string, optional) — Specify the location name.
    - example: `"Austin Office Location"`
  - `networks` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.200.result.networks`; array of object, optional, nullable) — Specify the list of network ranges from which requests at this location originate. The list takes effect only if it is non-empty and the IPv4 endpoint is enabled for this location.
    - `network` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.200.result.networks.network`; string, required) — Specify the IPv4 address or IPv4 CIDR. Limit IPv4 CIDRs to a maximum of /24.
      - example: `"192.0.2.1/32"`
  - `updated_at` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.200.result.updated_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`

### 4XX

Updates a Zero Trust Gateway location response failure.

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

- `errors` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.4XX.messages.message`; string, required)
- `result` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-gateway-locations-update-zero-trust-gateway-location.response.4XX.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/gateway/locations/methods/update/index.md
