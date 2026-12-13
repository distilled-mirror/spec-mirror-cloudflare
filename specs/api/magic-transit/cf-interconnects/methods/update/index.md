---
title: "Update interconnect"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update interconnect

Path: API Reference › Magic Transit › Cf Interconnects

`PUT /accounts/{account_id}/magic/cf_interconnects/{cf_interconnect_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/cf_interconnects/{cf_interconnect_id}`

Updates a specific interconnect associated with an account. Use `?validate_only=true` as an optional query parameter to only run validation without persisting changes.

Accepted token permissions (at least one required): `Magic WAN Write`, `Magic Transit Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `cf_interconnect_id` (`magic-interconnects-update-interconnect.path.cf_interconnect_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `account_id` (`magic-interconnects-update-interconnect.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Header parameters

- `x-magic-new-hc-target` (`magic-interconnects-update-interconnect.header.x-magic-new-hc-target`; boolean, optional) — If true, the health check target in the request and response bodies will be presented using the new object format. Defaults to false.

## Request body

_Required._

- `automatic_return_routing` (`magic-interconnects-update-interconnect.automatic_return_routing`; boolean, optional) — True if automatic stateful return routing should be enabled for a tunnel, false otherwise. Requires the `coupler_integration` account flag to be enabled; requests setting this to `true` without that flag will be rejected.
  - default: `false` · example: `true`
- `bgp` (`magic-interconnects-update-interconnect.bgp`; object, optional)
  - `as_no` (`magic-interconnects-update-interconnect.bgp.as_no`; integer, optional, deprecated) — Deprecated. Use customer_asn.
    - format: `int32`
  - `cloudflare_endpoint` (`magic-interconnects-update-interconnect.bgp.cloudflare_endpoint`; string, optional, deprecated) — Read-only for v1.5; derived from interface_address.
    - format: `ipv4`
  - `customer_asn` (`magic-interconnects-update-interconnect.bgp.customer_asn`; integer, optional) — ASN used on the customer end of the BGP session.
    - format: `int32`
  - `customer_endpoint` (`magic-interconnects-update-interconnect.bgp.customer_endpoint`; string, optional, deprecated) — Read-only for v1.5; derived from interface_address.
    - format: `ipv4`
  - `export_filter_id` (`magic-interconnects-update-interconnect.bgp.export_filter_id`; string, optional) — ID of the BGP filter profile applied to routes advertised to the customer.
    - example: `"a1b2c3d4e5f647890a1b2c3d4e5f6789"`
  - `extra_prefixes` (`magic-interconnects-update-interconnect.bgp.extra_prefixes`; array of string, optional) — IPv4 prefixes in this list will be advertised to the customer device, in addition to the routes in the Magic routing table. Each entry must be a network address in CIDR notation with no host bits set (for example `192.0.2.0/24`, not `192.0.2.1/24`) and must not repeat another entry.
    - format: `cidr`
  - `import_filter_id` (`magic-interconnects-update-interconnect.bgp.import_filter_id`; string, optional) — ID of the BGP filter profile applied to routes received from the customer.
    - example: `"a1b2c3d4e5f647890a1b2c3d4e5f6789"`
  - `md5_key` (`magic-interconnects-update-interconnect.bgp.md5_key`; string, optional) — MD5 key to use for session authentication. Note that *this is not a security measure*. MD5 is not a valid security mechanism, and the key is not treated as a secret value. This is *only* supported for preventing misconfiguration, not for defending against malicious attacks. The MD5 key, if set, must be of non-zero length and consist only of the following types of character: * ASCII alphanumerics: `[a-zA-Z0-9]` * Special characters in the set `'!@#$%^&*()+[]{}<>/.,;:_-~`= \|` In other words, MD5 keys may contain any printable ASCII character aside from newline (0x0A), quotation mark (`"`), vertical tab (0x0B), carriage return (0x0D), tab (0x09), form feed (0x0C), and the question mark (`?`). Requests specifying an MD5 key with one or more of these disallowed characters will be rejected.
- `description` (`magic-interconnects-update-interconnect.description`; string, optional) — An optional description of the interconnect.
  - example: `"Tunnel for Interconnect to ORD"`
- `gre` (`magic-interconnects-update-interconnect.gre`; object, optional) — Not configurable for version 1.5 interconnects; supplying it returns an error.
  - `cloudflare_endpoint` (`magic-interconnects-update-interconnect.gre.cloudflare_endpoint`; string, optional) — The IP address assigned to the Cloudflare side of the GRE tunnel created as part of the Interconnect.
    - example: `"203.0.113.1"`
- `health_check` (`magic-interconnects-update-interconnect.health_check`; object, optional)
  - `enabled` (`magic-interconnects-update-interconnect.health_check.enabled`; boolean, optional) — Determines whether to run healthchecks for a tunnel.
    - default: `true` · example: `true`
  - `rate` (`magic-interconnects-update-interconnect.health_check.rate`; string, optional) — How frequent the health check is run. The default value is `mid`.
    - one of `"low"`, `"mid"`, `"high"` · default: `"mid"` · example: `"low"`
  - `target` (`magic-interconnects-update-interconnect.health_check.target`; one of, optional) — The destination address in a request type health check. After the healthcheck is decapsulated at the customer end of the tunnel, the ICMP echo will be forwarded to this address. This field defaults to `customer_gre_endpoint address`. This field is ignored for bidirectional healthchecks as the interface_address (not assigned to the Cloudflare side of the tunnel) is used as the target. Must be in object form if the x-magic-new-hc-target header is set to true and string form if x-magic-new-hc-target is absent or set to false.
    - one of the following:
      - `magic_health_check_target`
        - `effective` (`magic_health_check_target.effective`; string, optional) — The effective health check target. If 'saved' is empty, then this field will be populated with the calculated default value on GET requests. Ignored in POST, PUT, and PATCH requests.
          - example: `"203.0.113.1"`
        - `saved` (`magic_health_check_target.saved`; string, optional) — The saved health check target. Setting the value to the empty string indicates that the calculated default value will be used.
          - example: `"203.0.113.1"`
      - `string`
  - `type` (`magic-interconnects-update-interconnect.health_check.type`; string, optional) — The type of healthcheck to run, reply or request. The default value is `reply`.
    - one of `"reply"`, `"request"` · default: `"reply"` · example: `"request"`
  - `direction` (`magic-interconnects-update-interconnect.health_check.direction`; string, optional) — The direction of the flow of the healthcheck. Either unidirectional, where the probe comes to you via the interconnect and the result comes back to Cloudflare via the open Internet, or bidirectional where both the probe and result come and go via the interconnect.
    - one of `"unidirectional"`, `"bidirectional"` · default: `"unidirectional"` · example: `"bidirectional"`
  - `source` (`magic-interconnects-update-interconnect.health_check.source`; string, optional) — The source IPv4 address used for bidirectional health checks. Supported only for version 1.5 interconnects. It is required when `direction` is `bidirectional` and must be omitted (and is cleared) when `direction` is `unidirectional`. The address must be within RFC1918 space, the approved link-local range 169.254.240.0/20, or the Cloudflare reserved range 198.41.199.224/27.
    - example: `"198.41.199.225"`
- `interface_address` (`magic-interconnects-update-interconnect.interface_address`; string, optional) — The IPv4 interface address for the interconnect. For MPLS Interconnects, use a /30 or /31 prefix. For GRE Interconnects, a /30 or /31 prefix may be used. Version 1.5 interconnects require a /31 prefix and may also use a prefix from the account's authorized prefixes; otherwise, select the subnet from RFC 1918 or the approved link-local ranges.
  - example: `"192.0.2.0/31"`
- `interface_address6` (`magic-interconnects-update-interconnect.interface_address6`; string, optional) — A 127 bit IPV6 prefix from within the virtual_subnet6 prefix space with the address being the first IP of the subnet and not same as the address of virtual_subnet6. Eg if virtual_subnet6 is 2606:54c1:7:0:a9fe:12d2::/127 , interface_address6 could be 2606:54c1:7:0:a9fe:12d2:1:200/127
  - example: `"2606:54c1:7:0:a9fe:12d2:1:200/127"`
- `mtu` (`magic-interconnects-update-interconnect.mtu`; integer, optional) — The Maximum Transmission Unit (MTU) in bytes for the interconnect. The minimum value is 576.
  - default: `1476`
- `name` (`magic-interconnects-update-interconnect.name`; string, optional) — The name of the interconnect. The name cannot share a name with other tunnels.
  - example: `"pni_ord"`

## Example request

```json
{
  "automatic_return_routing": true,
  "bgp": {
    "as_no": 0,
    "cloudflare_endpoint": "192.168.0.1",
    "customer_asn": 0,
    "customer_endpoint": "192.168.0.1",
    "export_filter_id": "a1b2c3d4e5f647890a1b2c3d4e5f6789",
    "extra_prefixes": [
      "string"
    ],
    "import_filter_id": "a1b2c3d4e5f647890a1b2c3d4e5f6789",
    "md5_key": "string"
  },
  "description": "Tunnel for Interconnect to ORD",
  "gre": {
    "cloudflare_endpoint": "203.0.113.1"
  },
  "health_check": {
    "enabled": true,
    "rate": "low",
    "target": {
      "saved": "203.0.113.1"
    },
    "type": "request",
    "direction": "bidirectional",
    "source": "198.41.199.225"
  },
  "interface_address": "192.0.2.0/31",
  "interface_address6": "2606:54c1:7:0:a9fe:12d2:1:200/127",
  "mtu": 1476,
  "name": "pni_ord"
}
```

## Code samples

### cf CLI

```cf
cf magic-transit cf-interconnects update <cf-interconnect-id>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/cf_interconnects/$CF_INTERCONNECT_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"automatic_return_routing":true,"description":"Tunnel for Interconnect to ORD","interface_address":"192.0.2.0/31","interface_address6":"2606:54c1:7:0:a9fe:12d2:1:200/127","name":"pni_ord"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const cfInterconnect = await client.magicTransit.cfInterconnects.update(
  '023e105f4ecef8ad9ca31a8372d0c353',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(cfInterconnect.modified);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
cf_interconnect = client.magic_transit.cf_interconnects.update(
    cf_interconnect_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(cf_interconnect.modified)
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
  cfInterconnect, err := client.MagicTransit.CfInterconnects.Update(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    magic_transit.CfInterconnectUpdateParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", cfInterconnect.Modified)
}

```

## Responses

### 200

Update interconnect response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "modified": true,
    "modified_interconnect": {
      "automatic_return_routing": true,
      "bgp": {
        "as_no": 0,
        "cloudflare_endpoint": "192.168.0.1",
        "customer_asn": 0,
        "customer_endpoint": "192.168.0.1",
        "export_filter_id": "a1b2c3d4e5f647890a1b2c3d4e5f6789",
        "extra_prefixes": [
          "string"
        ],
        "import_filter_id": "a1b2c3d4e5f647890a1b2c3d4e5f6789",
        "md5_key": "string"
      },
      "colo_name": "pni_ord",
      "created_on": "2017-06-14T00:00:00Z",
      "description": "Tunnel for Interconnect to ORD",
      "gre": {
        "cloudflare_endpoint": "203.0.113.1"
      },
      "health_check": {
        "enabled": true,
        "rate": "low",
        "target": {
          "effective": "203.0.113.1",
          "saved": "203.0.113.1"
        },
        "type": "request",
        "direction": "bidirectional",
        "source": "198.41.199.225"
      },
      "id": "c4a7362d577a6c3019a474fd6f485821",
      "interface_address": "192.0.2.0/31",
      "interface_address6": "2606:54c1:7:0:a9fe:12d2:1:200/127",
      "modified_on": "2017-06-14T05:20:00Z",
      "mtu": 1476,
      "name": "pni_ord",
      "version": "1.5",
      "virtual_port_reservation_id": "string"
    }
  },
  "success": true
}
```

- `errors` (`magic-interconnects-update-interconnect.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`magic-interconnects-update-interconnect.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-interconnects-update-interconnect.response.200.errors.message`; string, required)
- `messages` (`magic-interconnects-update-interconnect.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`magic-interconnects-update-interconnect.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-interconnects-update-interconnect.response.200.messages.message`; string, required)
- `result` (`magic-interconnects-update-interconnect.response.200.result`; object, required)
  - `modified` (`magic-interconnects-update-interconnect.response.200.result.modified`; boolean, optional)
    - example: `true`
  - `modified_interconnect` (`magic-interconnects-update-interconnect.response.200.result.modified_interconnect`; object, optional)
    - `automatic_return_routing` (`magic-interconnects-update-interconnect.response.200.result.modified_interconnect.automatic_return_routing`; boolean, optional) — True if automatic stateful return routing should be enabled for a tunnel, false otherwise. Requires the `coupler_integration` account flag to be enabled; requests setting this to `true` without that flag will be rejected.
      - default: `false` · example: `true`
    - `bgp` (`magic-interconnects-update-interconnect.response.200.result.modified_interconnect.bgp`; object, optional)
      - `as_no` (`magic-interconnects-update-interconnect.response.200.result.modified_interconnect.bgp.as_no`; integer, optional, deprecated) — Deprecated. Use customer_asn.
        - format: `int32`
      - `cloudflare_endpoint` (`magic-interconnects-update-interconnect.response.200.result.modified_interconnect.bgp.cloudflare_endpoint`; string, optional, deprecated) — Read-only for v1.5; derived from interface_address.
        - format: `ipv4`
      - `customer_asn` (`magic-interconnects-update-interconnect.response.200.result.modified_interconnect.bgp.customer_asn`; integer, optional) — ASN used on the customer end of the BGP session.
        - format: `int32`
      - `customer_endpoint` (`magic-interconnects-update-interconnect.response.200.result.modified_interconnect.bgp.customer_endpoint`; string, optional, deprecated) — Read-only for v1.5; derived from interface_address.
        - format: `ipv4`
      - `export_filter_id` (`magic-interconnects-update-interconnect.response.200.result.modified_interconnect.bgp.export_filter_id`; string, optional) — ID of the BGP filter profile applied to routes advertised to the customer.
        - example: `"a1b2c3d4e5f647890a1b2c3d4e5f6789"`
      - `extra_prefixes` (`magic-interconnects-update-interconnect.response.200.result.modified_interconnect.bgp.extra_prefixes`; array of string, optional) — IPv4 prefixes in this list will be advertised to the customer device, in addition to the routes in the Magic routing table. Each entry must be a network address in CIDR notation with no host bits set (for example `192.0.2.0/24`, not `192.0.2.1/24`) and must not repeat another entry.
        - format: `cidr`
      - `import_filter_id` (`magic-interconnects-update-interconnect.response.200.result.modified_interconnect.bgp.import_filter_id`; string, optional) — ID of the BGP filter profile applied to routes received from the customer.
        - example: `"a1b2c3d4e5f647890a1b2c3d4e5f6789"`
      - `md5_key` (`magic-interconnects-update-interconnect.response.200.result.modified_interconnect.bgp.md5_key`; string, optional) — MD5 key to use for session authentication. Note that *this is not a security measure*. MD5 is not a valid security mechanism, and the key is not treated as a secret value. This is *only* supported for preventing misconfiguration, not for defending against malicious attacks. The MD5 key, if set, must be of non-zero length and consist only of the following types of character: * ASCII alphanumerics: `[a-zA-Z0-9]` * Special characters in the set `'!@#$%^&*()+[]{}<>/.,;:_-~`= \|` In other words, MD5 keys may contain any printable ASCII character aside from newline (0x0A), quotation mark (`"`), vertical tab (0x0B), carriage return (0x0D), tab (0x09), form feed (0x0C), and the question mark (`?`). Requests specifying an MD5 key with one or more of these disallowed characters will be rejected.
    - `colo_name` (`magic-interconnects-update-interconnect.response.200.result.modified_interconnect.colo_name`; string, optional) — The name of the interconnect. The name cannot share a name with other tunnels.
      - example: `"pni_ord"`
    - `created_on` (`magic-interconnects-update-interconnect.response.200.result.modified_interconnect.created_on`; string, optional) — The date and time the tunnel was created.
      - format: `date-time` · example: `"2017-06-14T00:00:00Z"`
    - `description` (`magic-interconnects-update-interconnect.response.200.result.modified_interconnect.description`; string, optional) — An optional description of the interconnect.
      - example: `"Tunnel for Interconnect to ORD"`
    - `gre` (`magic-interconnects-update-interconnect.response.200.result.modified_interconnect.gre`; object, optional) — Omitted in responses for version 1.5 interconnects.
      - `cloudflare_endpoint` (`magic-interconnects-update-interconnect.response.200.result.modified_interconnect.gre.cloudflare_endpoint`; string, optional) — The IP address assigned to the Cloudflare side of the GRE tunnel created as part of the Interconnect.
        - example: `"203.0.113.1"`
    - `health_check` (`magic-interconnects-update-interconnect.response.200.result.modified_interconnect.health_check`; object, optional)
      - `enabled` (`magic-interconnects-update-interconnect.response.200.result.modified_interconnect.health_check.enabled`; boolean, optional) — Determines whether to run healthchecks for a tunnel.
        - default: `true` · example: `true`
      - `rate` (`magic-interconnects-update-interconnect.response.200.result.modified_interconnect.health_check.rate`; string, optional) — How frequent the health check is run. The default value is `mid`.
        - one of `"low"`, `"mid"`, `"high"` · default: `"mid"` · example: `"low"`
      - `target` (`magic-interconnects-update-interconnect.response.200.result.modified_interconnect.health_check.target`; one of, optional) — The destination address in a request type health check. After the healthcheck is decapsulated at the customer end of the tunnel, the ICMP echo will be forwarded to this address. This field defaults to `customer_gre_endpoint address`. This field is ignored for bidirectional healthchecks as the interface_address (not assigned to the Cloudflare side of the tunnel) is used as the target. Must be in object form if the x-magic-new-hc-target header is set to true and string form if x-magic-new-hc-target is absent or set to false.
        - one of the following:
          - `magic_health_check_target`
            - `effective` (`magic_health_check_target.effective`; string, optional) — The effective health check target. If 'saved' is empty, then this field will be populated with the calculated default value on GET requests. Ignored in POST, PUT, and PATCH requests.
              - example: `"203.0.113.1"`
            - `saved` (`magic_health_check_target.saved`; string, optional) — The saved health check target. Setting the value to the empty string indicates that the calculated default value will be used.
              - example: `"203.0.113.1"`
          - `string`
      - `type` (`magic-interconnects-update-interconnect.response.200.result.modified_interconnect.health_check.type`; string, optional) — The type of healthcheck to run, reply or request. The default value is `reply`.
        - one of `"reply"`, `"request"` · default: `"reply"` · example: `"request"`
      - `direction` (`magic-interconnects-update-interconnect.response.200.result.modified_interconnect.health_check.direction`; string, optional) — The direction of the flow of the healthcheck. Either unidirectional, where the probe comes to you via the interconnect and the result comes back to Cloudflare via the open Internet, or bidirectional where both the probe and result come and go via the interconnect.
        - one of `"unidirectional"`, `"bidirectional"` · default: `"unidirectional"` · example: `"bidirectional"`
      - `source` (`magic-interconnects-update-interconnect.response.200.result.modified_interconnect.health_check.source`; string, optional) — The source IPv4 address used for bidirectional health checks. Supported only for version 1.5 interconnects. It is required when `direction` is `bidirectional` and must be omitted (and is cleared) when `direction` is `unidirectional`. The address must be within RFC1918 space, the approved link-local range 169.254.240.0/20, or the Cloudflare reserved range 198.41.199.224/27.
        - example: `"198.41.199.225"`
    - `id` (`magic-interconnects-update-interconnect.response.200.result.modified_interconnect.id`; string, optional) — Identifier
      - maxLength: `32` · example: `"c4a7362d577a6c3019a474fd6f485821"`
    - `interface_address` (`magic-interconnects-update-interconnect.response.200.result.modified_interconnect.interface_address`; string, optional) — The IPv4 interface address for the interconnect. For MPLS Interconnects, use a /30 or /31 prefix. For GRE Interconnects, a /30 or /31 prefix may be used. Version 1.5 interconnects require a /31 prefix and may also use a prefix from the account's authorized prefixes; otherwise, select the subnet from RFC 1918 or the approved link-local ranges.
      - example: `"192.0.2.0/31"`
    - `interface_address6` (`magic-interconnects-update-interconnect.response.200.result.modified_interconnect.interface_address6`; string, optional) — A 127 bit IPV6 prefix from within the virtual_subnet6 prefix space with the address being the first IP of the subnet and not same as the address of virtual_subnet6. Eg if virtual_subnet6 is 2606:54c1:7:0:a9fe:12d2::/127 , interface_address6 could be 2606:54c1:7:0:a9fe:12d2:1:200/127
      - example: `"2606:54c1:7:0:a9fe:12d2:1:200/127"`
    - `modified_on` (`magic-interconnects-update-interconnect.response.200.result.modified_interconnect.modified_on`; string, optional) — The date and time the tunnel was last modified.
      - format: `date-time` · example: `"2017-06-14T05:20:00Z"`
    - `mtu` (`magic-interconnects-update-interconnect.response.200.result.modified_interconnect.mtu`; integer, optional) — The Maximum Transmission Unit (MTU) in bytes for the interconnect. The minimum value is 576.
      - default: `1476`
    - `name` (`magic-interconnects-update-interconnect.response.200.result.modified_interconnect.name`; string, optional) — The name of the interconnect. The name cannot share a name with other tunnels.
      - example: `"pni_ord"`
    - `version` (`magic-interconnects-update-interconnect.response.200.result.modified_interconnect.version`; string, optional) — Immutable interconnect version configured at creation time. One of: - "1" - "1.5" - "2"
      - example: `"1.5"`
    - `virtual_port_reservation_id` (`magic-interconnects-update-interconnect.response.200.result.modified_interconnect.virtual_port_reservation_id`; string, optional) — An identifier that correlates this interconnect with the corresponding V2 CNI interconnect resource.
      - maxLength: `32` · example: `"c4a7362d577a6c3019a474fd6f485821"`
- `success` (`magic-interconnects-update-interconnect.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Update interconnect response failure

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

- `errors` (`magic-interconnects-update-interconnect.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`magic-interconnects-update-interconnect.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`magic-interconnects-update-interconnect.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`magic-interconnects-update-interconnect.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/cf-interconnects/methods/update/index.md
