---
title: "Update GRE Tunnel"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update GRE Tunnel

Path: API Reference › Magic Transit › GRE Tunnels

`PUT /accounts/{account_id}/magic/gre_tunnels/{gre_tunnel_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/gre_tunnels/{gre_tunnel_id}`

Updates a specific GRE tunnel. Use `?validate_only=true` as an optional query parameter to only run validation without persisting changes.

Accepted token permissions (at least one required): `Magic WAN Write`, `Magic Transit Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `gre_tunnel_id` (`magic-gre-tunnels-update-gre-tunnel.path.gre_tunnel_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `account_id` (`magic-gre-tunnels-update-gre-tunnel.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Header parameters

- `x-magic-new-hc-target` (`magic-gre-tunnels-update-gre-tunnel.header.x-magic-new-hc-target`; boolean, optional) — If true, the health check target in the request and response bodies will be presented using the new object format. Defaults to false.

## Request body

_Required._

- `cloudflare_gre_endpoint` (`magic-gre-tunnels-update-gre-tunnel.cloudflare_gre_endpoint`; string, required) — The IP address assigned to the Cloudflare side of the GRE tunnel.
  - example: `"203.0.113.1"`
- `customer_gre_endpoint` (`magic-gre-tunnels-update-gre-tunnel.customer_gre_endpoint`; string, required) — The IP address assigned to the customer side of the GRE tunnel.
  - example: `"203.0.113.1"`
- `interface_address` (`magic-gre-tunnels-update-gre-tunnel.interface_address`; string, required) — A 31-bit prefix (/31 in CIDR notation) supporting two hosts, one for each side of the tunnel. Select the subnet from the following private IP space: 10.0.0.0–10.255.255.255, 172.16.0.0–172.31.255.255, 192.168.0.0–192.168.255.255.
  - example: `"192.0.2.0/31"`
- `name` (`magic-gre-tunnels-update-gre-tunnel.name`; string, required) — The name of the tunnel. The name cannot contain spaces or special characters, must be 15 characters or less, and cannot share a name with another GRE tunnel.
  - example: `"GRE_1"`
- `automatic_return_routing` (`magic-gre-tunnels-update-gre-tunnel.automatic_return_routing`; boolean, optional) — True if automatic stateful return routing should be enabled for a tunnel, false otherwise. Requires the `coupler_integration` account flag to be enabled; requests setting this to `true` without that flag will be rejected.
  - default: `false` · example: `true`
- `description` (`magic-gre-tunnels-update-gre-tunnel.description`; string, optional) — An optional description of the GRE tunnel.
  - example: `"Tunnel for ISP X"`
- `health_check` (`magic-gre-tunnels-update-gre-tunnel.health_check`; object, optional)
  - `enabled` (`magic-gre-tunnels-update-gre-tunnel.health_check.enabled`; boolean, optional) — Determines whether to run healthchecks for a tunnel.
    - default: `true` · example: `true`
  - `rate` (`magic-gre-tunnels-update-gre-tunnel.health_check.rate`; string, optional) — How frequent the health check is run. The default value is `mid`.
    - one of `"low"`, `"mid"`, `"high"` · default: `"mid"` · example: `"low"`
  - `target` (`magic-gre-tunnels-update-gre-tunnel.health_check.target`; one of, optional) — The destination address in a request type health check. After the healthcheck is decapsulated at the customer end of the tunnel, the ICMP echo will be forwarded to this address. This field defaults to `customer_gre_endpoint address`. This field is ignored for bidirectional healthchecks as the interface_address (not assigned to the Cloudflare side of the tunnel) is used as the target. Must be in object form if the x-magic-new-hc-target header is set to true and string form if x-magic-new-hc-target is absent or set to false.
    - one of the following:
      - `magic_health_check_target`
        - `effective` (`magic_health_check_target.effective`; string, optional) — The effective health check target. If 'saved' is empty, then this field will be populated with the calculated default value on GET requests. Ignored in POST, PUT, and PATCH requests.
          - example: `"203.0.113.1"`
        - `saved` (`magic_health_check_target.saved`; string, optional) — The saved health check target. Setting the value to the empty string indicates that the calculated default value will be used.
          - example: `"203.0.113.1"`
      - `string`
  - `type` (`magic-gre-tunnels-update-gre-tunnel.health_check.type`; string, optional) — The type of healthcheck to run, reply or request. The default value is `reply`.
    - one of `"reply"`, `"request"` · default: `"reply"` · example: `"request"`
  - `direction` (`magic-gre-tunnels-update-gre-tunnel.health_check.direction`; string, optional) — The direction of the flow of the healthcheck. Either unidirectional, where the probe comes to you via the tunnel and the result comes back to Cloudflare via the open Internet, or bidirectional where both the probe and result come and go via the tunnel.
    - one of `"unidirectional"`, `"bidirectional"` · default: `"unidirectional"` · example: `"bidirectional"`
- `interface_address6` (`magic-gre-tunnels-update-gre-tunnel.interface_address6`; string, optional) — A 127 bit IPV6 prefix from within the virtual_subnet6 prefix space with the address being the first IP of the subnet and not same as the address of virtual_subnet6. Eg if virtual_subnet6 is 2606:54c1:7:0:a9fe:12d2::/127 , interface_address6 could be 2606:54c1:7:0:a9fe:12d2:1:200/127
  - example: `"2606:54c1:7:0:a9fe:12d2:1:200/127"`
- `mtu` (`magic-gre-tunnels-update-gre-tunnel.mtu`; integer, optional) — Maximum Transmission Unit (MTU) in bytes for the GRE tunnel. The minimum value is 576.
  - default: `1476`
- `ttl` (`magic-gre-tunnels-update-gre-tunnel.ttl`; integer, optional) — Time To Live (TTL) in number of hops of the GRE tunnel.
  - default: `64`

## Example request

```json
{
  "automatic_return_routing": true,
  "cloudflare_gre_endpoint": "203.0.113.1",
  "customer_gre_endpoint": "203.0.113.1",
  "description": "Tunnel for ISP X",
  "health_check": {
    "enabled": true,
    "rate": "low",
    "target": {
      "saved": "203.0.113.1"
    },
    "type": "request",
    "direction": "bidirectional"
  },
  "interface_address": "192.0.2.0/31",
  "interface_address6": "2606:54c1:7:0:a9fe:12d2:1:200/127",
  "mtu": 1476,
  "name": "GRE_1",
  "ttl": 64
}
```

## Code samples

### cf CLI

```cf
cf magic-transit gre-tunnels update <gre-tunnel-id> \
    --cloudflare-gre-endpoint <cloudflare-gre-endpoint> \
    --customer-gre-endpoint <customer-gre-endpoint> \
    --interface-address <interface-address> \
    --name <name>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/gre_tunnels/$GRE_TUNNEL_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"cloudflare_gre_endpoint":"203.0.113.1","customer_gre_endpoint":"203.0.113.1","interface_address":"192.0.2.0/31","name":"GRE_1"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const greTunnel = await client.magicTransit.greTunnels.update('023e105f4ecef8ad9ca31a8372d0c353', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  cloudflare_gre_endpoint: '203.0.113.1',
  customer_gre_endpoint: '203.0.113.1',
  interface_address: '192.0.2.0/31',
  name: 'GRE_1',
});

console.log(greTunnel.modified);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
gre_tunnel = client.magic_transit.gre_tunnels.update(
    gre_tunnel_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    cloudflare_gre_endpoint="203.0.113.1",
    customer_gre_endpoint="203.0.113.1",
    interface_address="192.0.2.0/31",
    name="GRE_1",
)
print(gre_tunnel.modified)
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
  greTunnel, err := client.MagicTransit.GRETunnels.Update(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    magic_transit.GRETunnelUpdateParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      CloudflareGREEndpoint: cloudflare.F("203.0.113.1"),
      CustomerGREEndpoint: cloudflare.F("203.0.113.1"),
      InterfaceAddress: cloudflare.F("192.0.2.0/31"),
      Name: cloudflare.F("GRE_1"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", greTunnel.Modified)
}

```

### Terraform

```terraform
resource "cloudflare_magic_wan_gre_tunnel" "example_magic_wan_gre_tunnel" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  cloudflare_gre_endpoint = "203.0.113.1"
  customer_gre_endpoint = "203.0.113.1"
  interface_address = "192.0.2.0/31"
  name = "GRE_1"
  automatic_return_routing = true
  bgp = {
    customer_asn = 0
    export_filter_id = "a1b2c3d4e5f647890a1b2c3d4e5f6789"
    extra_prefixes = ["string"]
    import_filter_id = "a1b2c3d4e5f647890a1b2c3d4e5f6789"
    md5_key = "md5_key"
  }
  description = "Tunnel for ISP X"
  health_check = {
    direction = "bidirectional"
    enabled = true
    rate = "low"
    target = {
      saved = "203.0.113.1"
    }
    type = "request"
  }
  interface_address6 = "2606:54c1:7:0:a9fe:12d2:1:200/127"
  mtu = 0
  ttl = 0
}

# Import an existing cloudflare_magic_wan_gre_tunnel:
# terraform import cloudflare_magic_wan_gre_tunnel.example '<account_id>/<gre_tunnel_id>'
```

## Responses

### 200

Update GRE Tunnel response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "modified": true,
    "modified_gre_tunnel": {
      "automatic_return_routing": true,
      "bgp": {
        "customer_asn": 0,
        "export_filter_id": "a1b2c3d4e5f647890a1b2c3d4e5f6789",
        "extra_prefixes": [
          "string"
        ],
        "import_filter_id": "a1b2c3d4e5f647890a1b2c3d4e5f6789",
        "md5_key": "string"
      },
      "bgp_status": {
        "bgp_state": "string",
        "cf_speaker_ip": "192.168.0.1",
        "cf_speaker_port": 1,
        "customer_speaker_ip": "192.168.0.1",
        "customer_speaker_port": 1,
        "state": "BGP_DOWN",
        "tcp_established": true,
        "updated_at": "2019-08-24T14:15:22Z"
      },
      "cloudflare_gre_endpoint": "203.0.113.1",
      "created_on": "2017-06-14T00:00:00Z",
      "customer_gre_endpoint": "203.0.113.1",
      "description": "Tunnel for ISP X",
      "health_check": {
        "enabled": true,
        "rate": "low",
        "target": {
          "effective": "203.0.113.1",
          "saved": "203.0.113.1"
        },
        "type": "request",
        "direction": "bidirectional"
      },
      "id": "c4a7362d577a6c3019a474fd6f485821",
      "interface_address": "192.0.2.0/31",
      "interface_address6": "2606:54c1:7:0:a9fe:12d2:1:200/127",
      "modified_on": "2017-06-14T05:20:00Z",
      "mtu": 1476,
      "name": "GRE_1",
      "ttl": 64
    }
  },
  "success": true
}
```

- `errors` (`magic-gre-tunnels-update-gre-tunnel.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`magic-gre-tunnels-update-gre-tunnel.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-gre-tunnels-update-gre-tunnel.response.200.errors.message`; string, required)
- `messages` (`magic-gre-tunnels-update-gre-tunnel.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`magic-gre-tunnels-update-gre-tunnel.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-gre-tunnels-update-gre-tunnel.response.200.messages.message`; string, required)
- `result` (`magic-gre-tunnels-update-gre-tunnel.response.200.result`; object, required)
  - `modified` (`magic-gre-tunnels-update-gre-tunnel.response.200.result.modified`; boolean, optional)
    - example: `true`
  - `modified_gre_tunnel` (`magic-gre-tunnels-update-gre-tunnel.response.200.result.modified_gre_tunnel`; object, optional)
    - `cloudflare_gre_endpoint` (`magic-gre-tunnels-update-gre-tunnel.response.200.result.modified_gre_tunnel.cloudflare_gre_endpoint`; string, required) — The IP address assigned to the Cloudflare side of the GRE tunnel.
      - example: `"203.0.113.1"`
    - `customer_gre_endpoint` (`magic-gre-tunnels-update-gre-tunnel.response.200.result.modified_gre_tunnel.customer_gre_endpoint`; string, required) — The IP address assigned to the customer side of the GRE tunnel.
      - example: `"203.0.113.1"`
    - `id` (`magic-gre-tunnels-update-gre-tunnel.response.200.result.modified_gre_tunnel.id`; string, required) — Identifier
      - maxLength: `32` · example: `"c4a7362d577a6c3019a474fd6f485821"`
    - `interface_address` (`magic-gre-tunnels-update-gre-tunnel.response.200.result.modified_gre_tunnel.interface_address`; string, required) — A 31-bit prefix (/31 in CIDR notation) supporting two hosts, one for each side of the tunnel. Select the subnet from the following private IP space: 10.0.0.0–10.255.255.255, 172.16.0.0–172.31.255.255, 192.168.0.0–192.168.255.255.
      - example: `"192.0.2.0/31"`
    - `name` (`magic-gre-tunnels-update-gre-tunnel.response.200.result.modified_gre_tunnel.name`; string, required) — The name of the tunnel. The name cannot contain spaces or special characters, must be 15 characters or less, and cannot share a name with another GRE tunnel.
      - example: `"GRE_1"`
    - `automatic_return_routing` (`magic-gre-tunnels-update-gre-tunnel.response.200.result.modified_gre_tunnel.automatic_return_routing`; boolean, optional) — True if automatic stateful return routing should be enabled for a tunnel, false otherwise. Requires the `coupler_integration` account flag to be enabled; requests setting this to `true` without that flag will be rejected.
      - default: `false` · example: `true`
    - `bgp` (`magic-gre-tunnels-update-gre-tunnel.response.200.result.modified_gre_tunnel.bgp`; object, optional)
      - `customer_asn` (`magic-gre-tunnels-update-gre-tunnel.response.200.result.modified_gre_tunnel.bgp.customer_asn`; integer, required) — ASN used on the customer end of the BGP session
        - format: `int32` · minimum: `0`
      - `export_filter_id` (`magic-gre-tunnels-update-gre-tunnel.response.200.result.modified_gre_tunnel.bgp.export_filter_id`; string, optional) — ID of the BGP filter profile applied to routes advertised to the customer.
        - example: `"a1b2c3d4e5f647890a1b2c3d4e5f6789"`
      - `extra_prefixes` (`magic-gre-tunnels-update-gre-tunnel.response.200.result.modified_gre_tunnel.bgp.extra_prefixes`; array of string, optional) — Prefixes in this list will be advertised to the customer device, in addition to the routes in the Magic routing table. Each entry must be a network address in CIDR notation with no host bits set (for example `192.0.2.0/24`, not `192.0.2.1/24`) and must not repeat another entry. IPv6 prefixes are accepted only when the tunnel has an `interface_address6`.
        - format: `cidr`
      - `import_filter_id` (`magic-gre-tunnels-update-gre-tunnel.response.200.result.modified_gre_tunnel.bgp.import_filter_id`; string, optional) — ID of the BGP filter profile applied to routes received from the customer.
        - example: `"a1b2c3d4e5f647890a1b2c3d4e5f6789"`
      - `md5_key` (`magic-gre-tunnels-update-gre-tunnel.response.200.result.modified_gre_tunnel.bgp.md5_key`; string, optional) — MD5 key to use for session authentication. Note that *this is not a security measure*. MD5 is not a valid security mechanism, and the key is not treated as a secret value. This is *only* supported for preventing misconfiguration, not for defending against malicious attacks. The MD5 key, if set, must be of non-zero length and consist only of the following types of character: * ASCII alphanumerics: `[a-zA-Z0-9]` * Special characters in the set `'!@#$%^&*()+[]{}<>/.,;:_-~`= \|` In other words, MD5 keys may contain any printable ASCII character aside from newline (0x0A), quotation mark (`"`), vertical tab (0x0B), carriage return (0x0D), tab (0x09), form feed (0x0C), and the question mark (`?`). Requests specifying an MD5 key with one or more of these disallowed characters will be rejected.
    - `bgp_status` (`magic-gre-tunnels-update-gre-tunnel.response.200.result.modified_gre_tunnel.bgp_status`; object, optional)
      - `state` (`magic-gre-tunnels-update-gre-tunnel.response.200.result.modified_gre_tunnel.bgp_status.state`; string, required)
        - one of `"BGP_DOWN"`, `"BGP_UP"`, `"BGP_ESTABLISHING"`
      - `tcp_established` (`magic-gre-tunnels-update-gre-tunnel.response.200.result.modified_gre_tunnel.bgp_status.tcp_established`; boolean, required)
      - `updated_at` (`magic-gre-tunnels-update-gre-tunnel.response.200.result.modified_gre_tunnel.bgp_status.updated_at`; string, required)
        - format: `date-time`
      - `bgp_state` (`magic-gre-tunnels-update-gre-tunnel.response.200.result.modified_gre_tunnel.bgp_status.bgp_state`; string, optional)
      - `cf_speaker_ip` (`magic-gre-tunnels-update-gre-tunnel.response.200.result.modified_gre_tunnel.bgp_status.cf_speaker_ip`; string, optional)
        - format: `ipv4`
      - `cf_speaker_port` (`magic-gre-tunnels-update-gre-tunnel.response.200.result.modified_gre_tunnel.bgp_status.cf_speaker_port`; integer, optional)
        - maximum: `65535` · minimum: `1`
      - `customer_speaker_ip` (`magic-gre-tunnels-update-gre-tunnel.response.200.result.modified_gre_tunnel.bgp_status.customer_speaker_ip`; string, optional)
        - format: `ipv4`
      - `customer_speaker_port` (`magic-gre-tunnels-update-gre-tunnel.response.200.result.modified_gre_tunnel.bgp_status.customer_speaker_port`; integer, optional)
        - maximum: `65535` · minimum: `1`
    - `created_on` (`magic-gre-tunnels-update-gre-tunnel.response.200.result.modified_gre_tunnel.created_on`; string, optional) — The date and time the tunnel was created.
      - format: `date-time` · example: `"2017-06-14T00:00:00Z"`
    - `description` (`magic-gre-tunnels-update-gre-tunnel.response.200.result.modified_gre_tunnel.description`; string, optional) — An optional description of the GRE tunnel.
      - example: `"Tunnel for ISP X"`
    - `health_check` (`magic-gre-tunnels-update-gre-tunnel.response.200.result.modified_gre_tunnel.health_check`; object, optional)
      - `enabled` (`magic-gre-tunnels-update-gre-tunnel.response.200.result.modified_gre_tunnel.health_check.enabled`; boolean, optional) — Determines whether to run healthchecks for a tunnel.
        - default: `true` · example: `true`
      - `rate` (`magic-gre-tunnels-update-gre-tunnel.response.200.result.modified_gre_tunnel.health_check.rate`; string, optional) — How frequent the health check is run. The default value is `mid`.
        - one of `"low"`, `"mid"`, `"high"` · default: `"mid"` · example: `"low"`
      - `target` (`magic-gre-tunnels-update-gre-tunnel.response.200.result.modified_gre_tunnel.health_check.target`; one of, optional) — The destination address in a request type health check. After the healthcheck is decapsulated at the customer end of the tunnel, the ICMP echo will be forwarded to this address. This field defaults to `customer_gre_endpoint address`. This field is ignored for bidirectional healthchecks as the interface_address (not assigned to the Cloudflare side of the tunnel) is used as the target. Must be in object form if the x-magic-new-hc-target header is set to true and string form if x-magic-new-hc-target is absent or set to false.
        - one of the following:
          - `magic_health_check_target`
            - `effective` (`magic_health_check_target.effective`; string, optional) — The effective health check target. If 'saved' is empty, then this field will be populated with the calculated default value on GET requests. Ignored in POST, PUT, and PATCH requests.
              - example: `"203.0.113.1"`
            - `saved` (`magic_health_check_target.saved`; string, optional) — The saved health check target. Setting the value to the empty string indicates that the calculated default value will be used.
              - example: `"203.0.113.1"`
          - `string`
      - `type` (`magic-gre-tunnels-update-gre-tunnel.response.200.result.modified_gre_tunnel.health_check.type`; string, optional) — The type of healthcheck to run, reply or request. The default value is `reply`.
        - one of `"reply"`, `"request"` · default: `"reply"` · example: `"request"`
      - `direction` (`magic-gre-tunnels-update-gre-tunnel.response.200.result.modified_gre_tunnel.health_check.direction`; string, optional) — The direction of the flow of the healthcheck. Either unidirectional, where the probe comes to you via the tunnel and the result comes back to Cloudflare via the open Internet, or bidirectional where both the probe and result come and go via the tunnel.
        - one of `"unidirectional"`, `"bidirectional"` · default: `"unidirectional"` · example: `"bidirectional"`
    - `interface_address6` (`magic-gre-tunnels-update-gre-tunnel.response.200.result.modified_gre_tunnel.interface_address6`; string, optional) — A 127 bit IPV6 prefix from within the virtual_subnet6 prefix space with the address being the first IP of the subnet and not same as the address of virtual_subnet6. Eg if virtual_subnet6 is 2606:54c1:7:0:a9fe:12d2::/127 , interface_address6 could be 2606:54c1:7:0:a9fe:12d2:1:200/127
      - example: `"2606:54c1:7:0:a9fe:12d2:1:200/127"`
    - `modified_on` (`magic-gre-tunnels-update-gre-tunnel.response.200.result.modified_gre_tunnel.modified_on`; string, optional) — The date and time the tunnel was last modified.
      - format: `date-time` · example: `"2017-06-14T05:20:00Z"`
    - `mtu` (`magic-gre-tunnels-update-gre-tunnel.response.200.result.modified_gre_tunnel.mtu`; integer, optional) — Maximum Transmission Unit (MTU) in bytes for the GRE tunnel. The minimum value is 576.
      - default: `1476`
    - `ttl` (`magic-gre-tunnels-update-gre-tunnel.response.200.result.modified_gre_tunnel.ttl`; integer, optional) — Time To Live (TTL) in number of hops of the GRE tunnel.
      - default: `64`
- `success` (`magic-gre-tunnels-update-gre-tunnel.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Update GRE Tunnel response failure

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

- `errors` (`magic-gre-tunnels-update-gre-tunnel.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`magic-gre-tunnels-update-gre-tunnel.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`magic-gre-tunnels-update-gre-tunnel.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`magic-gre-tunnels-update-gre-tunnel.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/gre-tunnels/methods/update/index.md
