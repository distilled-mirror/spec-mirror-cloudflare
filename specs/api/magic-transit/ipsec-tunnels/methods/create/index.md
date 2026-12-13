---
title: "Create an IPsec tunnel"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create an IPsec tunnel

Path: API Reference › Magic Transit › Ipsec Tunnels

`POST /accounts/{account_id}/magic/ipsec_tunnels`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/ipsec_tunnels`

Creates a new IPsec tunnel associated with an account. Use `?validate_only=true` as an optional query parameter to only run validation without persisting changes.

Accepted token permissions (at least one required): `Magic WAN Write`, `Magic Transit Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`magic-ipsec-tunnels-create-ipsec-tunnels.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Header parameters

- `x-magic-new-hc-target` (`magic-ipsec-tunnels-create-ipsec-tunnels.header.x-magic-new-hc-target`; boolean, optional) — If true, the health check target in the request and response bodies will be presented using the new object format. Defaults to false.

## Request body

_Required._

- `cloudflare_endpoint` (`magic-ipsec-tunnels-create-ipsec-tunnels.cloudflare_endpoint`; string, required) — The IP address assigned to the Cloudflare side of the IPsec tunnel.
  - example: `"203.0.113.1"`
- `interface_address` (`magic-ipsec-tunnels-create-ipsec-tunnels.interface_address`; string, required) — A 31-bit prefix (/31 in CIDR notation) supporting two hosts, one for each side of the tunnel. Select the subnet from the following private IP space: 10.0.0.0–10.255.255.255, 172.16.0.0–172.31.255.255, 192.168.0.0–192.168.255.255.
  - example: `"192.0.2.0/31"`
- `name` (`magic-ipsec-tunnels-create-ipsec-tunnels.name`; string, required) — The name of the IPsec tunnel. The name cannot share a name with other tunnels.
  - example: `"IPsec_1"`
- `automatic_return_routing` (`magic-ipsec-tunnels-create-ipsec-tunnels.automatic_return_routing`; boolean, optional) — True if automatic stateful return routing should be enabled for a tunnel, false otherwise. Requires the `coupler_integration` account flag to be enabled; requests setting this to `true` without that flag will be rejected.
  - default: `false` · example: `true`
- `bgp` (`magic-ipsec-tunnels-create-ipsec-tunnels.bgp`; object, optional)
  - `customer_asn` (`magic-ipsec-tunnels-create-ipsec-tunnels.bgp.customer_asn`; integer, required) — ASN used on the customer end of the BGP session
    - format: `int32` · minimum: `0`
  - `export_filter_id` (`magic-ipsec-tunnels-create-ipsec-tunnels.bgp.export_filter_id`; string, optional) — ID of the BGP filter profile applied to routes advertised to the customer.
    - example: `"a1b2c3d4e5f647890a1b2c3d4e5f6789"`
  - `extra_prefixes` (`magic-ipsec-tunnels-create-ipsec-tunnels.bgp.extra_prefixes`; array of string, optional) — Prefixes in this list will be advertised to the customer device, in addition to the routes in the Magic routing table. Each entry must be a network address in CIDR notation with no host bits set (for example `192.0.2.0/24`, not `192.0.2.1/24`) and must not repeat another entry. IPv6 prefixes are accepted only when the tunnel has an `interface_address6`.
    - format: `cidr`
  - `import_filter_id` (`magic-ipsec-tunnels-create-ipsec-tunnels.bgp.import_filter_id`; string, optional) — ID of the BGP filter profile applied to routes received from the customer.
    - example: `"a1b2c3d4e5f647890a1b2c3d4e5f6789"`
  - `md5_key` (`magic-ipsec-tunnels-create-ipsec-tunnels.bgp.md5_key`; string, optional) — MD5 key to use for session authentication. Note that *this is not a security measure*. MD5 is not a valid security mechanism, and the key is not treated as a secret value. This is *only* supported for preventing misconfiguration, not for defending against malicious attacks. The MD5 key, if set, must be of non-zero length and consist only of the following types of character: * ASCII alphanumerics: `[a-zA-Z0-9]` * Special characters in the set `'!@#$%^&*()+[]{}<>/.,;:_-~`= \|` In other words, MD5 keys may contain any printable ASCII character aside from newline (0x0A), quotation mark (`"`), vertical tab (0x0B), carriage return (0x0D), tab (0x09), form feed (0x0C), and the question mark (`?`). Requests specifying an MD5 key with one or more of these disallowed characters will be rejected.
- `custom_remote_identities` (`magic-ipsec-tunnels-create-ipsec-tunnels.custom_remote_identities`; object, optional)
  - `fqdn_id` (`magic-ipsec-tunnels-create-ipsec-tunnels.custom_remote_identities.fqdn_id`; string, optional) — A custom IKE ID of type FQDN that may be used to identity the IPsec tunnel. The generated IKE IDs can still be used even if this custom value is specified. Must be of the form `<custom label>.<account ID>.custom.ipsec.cloudflare.com`. This custom ID does not need to be unique. Two IPsec tunnels may have the same custom fqdn_id. However, if another IPsec tunnel has the same value then the two tunnels cannot have the same cloudflare_endpoint.
- `customer_endpoint` (`magic-ipsec-tunnels-create-ipsec-tunnels.customer_endpoint`; string, optional) — The IP address assigned to the customer side of the IPsec tunnel. Not required, but must be set for proactive traceroutes to work.
  - example: `"203.0.113.1"`
- `description` (`magic-ipsec-tunnels-create-ipsec-tunnels.description`; string, optional) — An optional description forthe IPsec tunnel.
  - example: `"Tunnel for ISP X"`
- `health_check` (`magic-ipsec-tunnels-create-ipsec-tunnels.health_check`; object, optional)
  - `enabled` (`magic-ipsec-tunnels-create-ipsec-tunnels.health_check.enabled`; boolean, optional) — Determines whether to run healthchecks for a tunnel.
    - default: `true` · example: `true`
  - `rate` (`magic-ipsec-tunnels-create-ipsec-tunnels.health_check.rate`; string, optional) — How frequent the health check is run. The default value is `mid`.
    - one of `"low"`, `"mid"`, `"high"` · default: `"mid"` · example: `"low"`
  - `target` (`magic-ipsec-tunnels-create-ipsec-tunnels.health_check.target`; one of, optional) — The destination address in a request type health check. After the healthcheck is decapsulated at the customer end of the tunnel, the ICMP echo will be forwarded to this address. This field defaults to `customer_gre_endpoint address`. This field is ignored for bidirectional healthchecks as the interface_address (not assigned to the Cloudflare side of the tunnel) is used as the target. Must be in object form if the x-magic-new-hc-target header is set to true and string form if x-magic-new-hc-target is absent or set to false.
    - one of the following:
      - `magic_health_check_target`
        - `effective` (`magic_health_check_target.effective`; string, optional) — The effective health check target. If 'saved' is empty, then this field will be populated with the calculated default value on GET requests. Ignored in POST, PUT, and PATCH requests.
          - example: `"203.0.113.1"`
        - `saved` (`magic_health_check_target.saved`; string, optional) — The saved health check target. Setting the value to the empty string indicates that the calculated default value will be used.
          - example: `"203.0.113.1"`
      - `string`
  - `type` (`magic-ipsec-tunnels-create-ipsec-tunnels.health_check.type`; string, optional) — The type of healthcheck to run, reply or request. The default value is `reply`.
    - one of `"reply"`, `"request"` · default: `"reply"` · example: `"request"`
  - `direction` (`magic-ipsec-tunnels-create-ipsec-tunnels.health_check.direction`; string, optional) — The direction of the flow of the healthcheck. Either unidirectional, where the probe comes to you via the tunnel and the result comes back to Cloudflare via the open Internet, or bidirectional where both the probe and result come and go via the tunnel.
    - one of `"unidirectional"`, `"bidirectional"` · default: `"unidirectional"` · example: `"bidirectional"`
- `interface_address6` (`magic-ipsec-tunnels-create-ipsec-tunnels.interface_address6`; string, optional) — A 127 bit IPV6 prefix from within the virtual_subnet6 prefix space with the address being the first IP of the subnet and not same as the address of virtual_subnet6. Eg if virtual_subnet6 is 2606:54c1:7:0:a9fe:12d2::/127 , interface_address6 could be 2606:54c1:7:0:a9fe:12d2:1:200/127
  - example: `"2606:54c1:7:0:a9fe:12d2:1:200/127"`
- `psk` (`magic-ipsec-tunnels-create-ipsec-tunnels.psk`; string, optional) — A randomly generated or provided string for use in the IPsec tunnel.
  - example: `"O3bwKSjnaoCxDoUxjcq4Rk8ZKkezQUiy"`
- `replay_protection` (`magic-ipsec-tunnels-create-ipsec-tunnels.replay_protection`; boolean, optional) — If `true`, then IPsec replay protection will be supported in the Cloudflare-to-customer direction.
  - default: `false` · example: `false`

## Example request

```json
{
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
  "cloudflare_endpoint": "203.0.113.1",
  "custom_remote_identities": {
    "fqdn_id": "string"
  },
  "customer_endpoint": "203.0.113.1",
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
  "name": "IPsec_1",
  "psk": "O3bwKSjnaoCxDoUxjcq4Rk8ZKkezQUiy",
  "replay_protection": false
}
```

## Code samples

### cf CLI

```cf
cf magic-transit ipsec-tunnels create \
    --cloudflare-endpoint <cloudflare-endpoint> \
    --interface-address <interface-address> \
    --name <name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/ipsec_tunnels \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"cloudflare_endpoint":"203.0.113.1","interface_address":"192.0.2.0/31","name":"IPsec_1"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const ipsecTunnel = await client.magicTransit.ipsecTunnels.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  cloudflare_endpoint: '203.0.113.1',
  interface_address: '192.0.2.0/31',
  name: 'IPsec_1',
});

console.log(ipsecTunnel.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
ipsec_tunnel = client.magic_transit.ipsec_tunnels.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    cloudflare_endpoint="203.0.113.1",
    interface_address="192.0.2.0/31",
    name="IPsec_1",
)
print(ipsec_tunnel.id)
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
  ipsecTunnel, err := client.MagicTransit.IPSECTunnels.New(context.TODO(), magic_transit.IPSECTunnelNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    CloudflareEndpoint: cloudflare.F("203.0.113.1"),
    InterfaceAddress: cloudflare.F("192.0.2.0/31"),
    Name: cloudflare.F("IPsec_1"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", ipsecTunnel.ID)
}

```

### Terraform

```terraform
resource "cloudflare_magic_wan_ipsec_tunnel" "example_magic_wan_ipsec_tunnel" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  cloudflare_endpoint = "203.0.113.1"
  interface_address = "192.0.2.0/31"
  name = "IPsec_1"
  automatic_return_routing = true
  bgp = {
    customer_asn = 0
    export_filter_id = "a1b2c3d4e5f647890a1b2c3d4e5f6789"
    extra_prefixes = ["string"]
    import_filter_id = "a1b2c3d4e5f647890a1b2c3d4e5f6789"
    md5_key = "md5_key"
  }
  custom_remote_identities = {
    fqdn_id = "fqdn_id"
  }
  customer_endpoint = "203.0.113.1"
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
  psk = "O3bwKSjnaoCxDoUxjcq4Rk8ZKkezQUiy"
  replay_protection = false
}

# Import an existing cloudflare_magic_wan_ipsec_tunnel:
# terraform import cloudflare_magic_wan_ipsec_tunnel.example '<account_id>/<ipsec_tunnel_id>'
```

## Responses

### 200

Create IPsec tunnels response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "allow_null_cipher": true,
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
    "cloudflare_endpoint": "203.0.113.1",
    "created_on": "2017-06-14T00:00:00Z",
    "custom_remote_identities": {
      "fqdn_id": "string"
    },
    "customer_endpoint": "203.0.113.1",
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
    "name": "IPsec_1",
    "psk_metadata": {
      "last_generated_on": "2017-06-14T05:20:00Z"
    },
    "replay_protection": false
  },
  "success": true
}
```

- `errors` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.200.errors.message`; string, required)
- `messages` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.200.messages.message`; string, required)
- `result` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.200.result`; object, required)
  - `cloudflare_endpoint` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.200.result.cloudflare_endpoint`; string, required) — The IP address assigned to the Cloudflare side of the IPsec tunnel.
    - example: `"203.0.113.1"`
  - `id` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.200.result.id`; string, required) — Identifier
    - maxLength: `32` · example: `"c4a7362d577a6c3019a474fd6f485821"`
  - `interface_address` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.200.result.interface_address`; string, required) — A 31-bit prefix (/31 in CIDR notation) supporting two hosts, one for each side of the tunnel. Select the subnet from the following private IP space: 10.0.0.0–10.255.255.255, 172.16.0.0–172.31.255.255, 192.168.0.0–192.168.255.255.
    - example: `"192.0.2.0/31"`
  - `name` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.200.result.name`; string, required) — The name of the IPsec tunnel. The name cannot share a name with other tunnels.
    - example: `"IPsec_1"`
  - `allow_null_cipher` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.200.result.allow_null_cipher`; boolean, optional) — When `true`, the tunnel can use a null-cipher (`ENCR_NULL`) in the ESP tunnel (Phase 2).
    - example: `true`
  - `automatic_return_routing` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.200.result.automatic_return_routing`; boolean, optional) — True if automatic stateful return routing should be enabled for a tunnel, false otherwise. Requires the `coupler_integration` account flag to be enabled; requests setting this to `true` without that flag will be rejected.
    - default: `false` · example: `true`
  - `bgp` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.200.result.bgp`; object, optional)
    - `customer_asn` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.200.result.bgp.customer_asn`; integer, required) — ASN used on the customer end of the BGP session
      - format: `int32` · minimum: `0`
    - `export_filter_id` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.200.result.bgp.export_filter_id`; string, optional) — ID of the BGP filter profile applied to routes advertised to the customer.
      - example: `"a1b2c3d4e5f647890a1b2c3d4e5f6789"`
    - `extra_prefixes` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.200.result.bgp.extra_prefixes`; array of string, optional) — Prefixes in this list will be advertised to the customer device, in addition to the routes in the Magic routing table. Each entry must be a network address in CIDR notation with no host bits set (for example `192.0.2.0/24`, not `192.0.2.1/24`) and must not repeat another entry. IPv6 prefixes are accepted only when the tunnel has an `interface_address6`.
      - format: `cidr`
    - `import_filter_id` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.200.result.bgp.import_filter_id`; string, optional) — ID of the BGP filter profile applied to routes received from the customer.
      - example: `"a1b2c3d4e5f647890a1b2c3d4e5f6789"`
    - `md5_key` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.200.result.bgp.md5_key`; string, optional) — MD5 key to use for session authentication. Note that *this is not a security measure*. MD5 is not a valid security mechanism, and the key is not treated as a secret value. This is *only* supported for preventing misconfiguration, not for defending against malicious attacks. The MD5 key, if set, must be of non-zero length and consist only of the following types of character: * ASCII alphanumerics: `[a-zA-Z0-9]` * Special characters in the set `'!@#$%^&*()+[]{}<>/.,;:_-~`= \|` In other words, MD5 keys may contain any printable ASCII character aside from newline (0x0A), quotation mark (`"`), vertical tab (0x0B), carriage return (0x0D), tab (0x09), form feed (0x0C), and the question mark (`?`). Requests specifying an MD5 key with one or more of these disallowed characters will be rejected.
  - `bgp_status` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.200.result.bgp_status`; object, optional)
    - `state` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.200.result.bgp_status.state`; string, required)
      - one of `"BGP_DOWN"`, `"BGP_UP"`, `"BGP_ESTABLISHING"`
    - `tcp_established` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.200.result.bgp_status.tcp_established`; boolean, required)
    - `updated_at` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.200.result.bgp_status.updated_at`; string, required)
      - format: `date-time`
    - `bgp_state` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.200.result.bgp_status.bgp_state`; string, optional)
    - `cf_speaker_ip` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.200.result.bgp_status.cf_speaker_ip`; string, optional)
      - format: `ipv4`
    - `cf_speaker_port` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.200.result.bgp_status.cf_speaker_port`; integer, optional)
      - maximum: `65535` · minimum: `1`
    - `customer_speaker_ip` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.200.result.bgp_status.customer_speaker_ip`; string, optional)
      - format: `ipv4`
    - `customer_speaker_port` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.200.result.bgp_status.customer_speaker_port`; integer, optional)
      - maximum: `65535` · minimum: `1`
  - `created_on` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.200.result.created_on`; string, optional) — The date and time the tunnel was created.
    - format: `date-time` · example: `"2017-06-14T00:00:00Z"`
  - `custom_remote_identities` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.200.result.custom_remote_identities`; object, optional)
    - `fqdn_id` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.200.result.custom_remote_identities.fqdn_id`; string, optional) — A custom IKE ID of type FQDN that may be used to identity the IPsec tunnel. The generated IKE IDs can still be used even if this custom value is specified. Must be of the form `<custom label>.<account ID>.custom.ipsec.cloudflare.com`. This custom ID does not need to be unique. Two IPsec tunnels may have the same custom fqdn_id. However, if another IPsec tunnel has the same value then the two tunnels cannot have the same cloudflare_endpoint.
  - `customer_endpoint` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.200.result.customer_endpoint`; string, optional) — The IP address assigned to the customer side of the IPsec tunnel. Not required, but must be set for proactive traceroutes to work.
    - example: `"203.0.113.1"`
  - `description` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.200.result.description`; string, optional) — An optional description forthe IPsec tunnel.
    - example: `"Tunnel for ISP X"`
  - `health_check` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.200.result.health_check`; object, optional)
    - `enabled` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.200.result.health_check.enabled`; boolean, optional) — Determines whether to run healthchecks for a tunnel.
      - default: `true` · example: `true`
    - `rate` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.200.result.health_check.rate`; string, optional) — How frequent the health check is run. The default value is `mid`.
      - one of `"low"`, `"mid"`, `"high"` · default: `"mid"` · example: `"low"`
    - `target` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.200.result.health_check.target`; one of, optional) — The destination address in a request type health check. After the healthcheck is decapsulated at the customer end of the tunnel, the ICMP echo will be forwarded to this address. This field defaults to `customer_gre_endpoint address`. This field is ignored for bidirectional healthchecks as the interface_address (not assigned to the Cloudflare side of the tunnel) is used as the target. Must be in object form if the x-magic-new-hc-target header is set to true and string form if x-magic-new-hc-target is absent or set to false.
      - one of the following:
        - `magic_health_check_target`
          - `effective` (`magic_health_check_target.effective`; string, optional) — The effective health check target. If 'saved' is empty, then this field will be populated with the calculated default value on GET requests. Ignored in POST, PUT, and PATCH requests.
            - example: `"203.0.113.1"`
          - `saved` (`magic_health_check_target.saved`; string, optional) — The saved health check target. Setting the value to the empty string indicates that the calculated default value will be used.
            - example: `"203.0.113.1"`
        - `string`
    - `type` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.200.result.health_check.type`; string, optional) — The type of healthcheck to run, reply or request. The default value is `reply`.
      - one of `"reply"`, `"request"` · default: `"reply"` · example: `"request"`
    - `direction` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.200.result.health_check.direction`; string, optional) — The direction of the flow of the healthcheck. Either unidirectional, where the probe comes to you via the tunnel and the result comes back to Cloudflare via the open Internet, or bidirectional where both the probe and result come and go via the tunnel.
      - one of `"unidirectional"`, `"bidirectional"` · default: `"unidirectional"` · example: `"bidirectional"`
  - `interface_address6` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.200.result.interface_address6`; string, optional) — A 127 bit IPV6 prefix from within the virtual_subnet6 prefix space with the address being the first IP of the subnet and not same as the address of virtual_subnet6. Eg if virtual_subnet6 is 2606:54c1:7:0:a9fe:12d2::/127 , interface_address6 could be 2606:54c1:7:0:a9fe:12d2:1:200/127
    - example: `"2606:54c1:7:0:a9fe:12d2:1:200/127"`
  - `modified_on` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.200.result.modified_on`; string, optional) — The date and time the tunnel was last modified.
    - format: `date-time` · example: `"2017-06-14T05:20:00Z"`
  - `psk_metadata` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.200.result.psk_metadata`; object, optional) — The PSK metadata that includes when the PSK was generated.
    - `last_generated_on` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.200.result.psk_metadata.last_generated_on`; string, optional) — The date and time the tunnel was last modified.
      - format: `date-time` · example: `"2017-06-14T05:20:00Z"`
  - `replay_protection` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.200.result.replay_protection`; boolean, optional) — If `true`, then IPsec replay protection will be supported in the Cloudflare-to-customer direction.
    - default: `false` · example: `false`
- `success` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Create IPsec tunnels response failure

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

- `errors` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`magic-ipsec-tunnels-create-ipsec-tunnels.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/ipsec-tunnels/methods/create/index.md
