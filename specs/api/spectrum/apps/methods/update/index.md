---
title: "Update Spectrum application configuration using a name for the origin"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Spectrum application configuration using a name for the origin

Path: API Reference › Spectrum › Apps

`PUT /zones/{zone_id}/spectrum/apps/{app_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/spectrum/apps/{app_id}`

Updates a previously existing application's configuration that uses a name for the origin.

Accepted token permissions (at least one required): `Zone Settings Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `app_id` (`spectrum-applications-update-spectrum-application-configuration-using-a-name-for-the-origin.path.app_id`; string, required) — App identifier.
  - maxLength: `32`
- `zone_id` (`spectrum-applications-update-spectrum-application-configuration-using-a-name-for-the-origin.path.zone_id`; string, required) — Zone identifier.
  - maxLength: `32`

## Request body

_Required._

Every option has:

- `created_on` (`<option>.created_on`; string, required) — When the Application was created.
  - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
- `id` (`<option>.id`; string, required) — App identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `modified_on` (`<option>.modified_on`; string, required) — When the Application was last modified.
  - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
- `dns` (`<option>.dns`; object, required) — The name and type of DNS record for the Spectrum application.
  - `name` (`<option>.dns.name`; string, optional) — The name of the DNS record associated with the application.
    - format: `hostname` · example: `"ssh.example.com"`
  - `type` (`<option>.dns.type`; string, optional) — The type of DNS record associated with the application.
    - one of `"CNAME"`, `"ADDRESS"` · example: `"CNAME"`
- `protocol` (`<option>.protocol`; string, required) — The port configuration at Cloudflare's edge. May specify a single port, for example `"tcp/1000"`, or a range of ports, for example `"tcp/1000-2000"`.
  - example: `"tcp/22"`
- `origin_direct` (`<option>.origin_direct`; array of string, optional) — List of origin IP addresses. Array may contain multiple IP addresses for load balancing.
  - format: `URI`
- `origin_worker_id` (`<option>.origin_worker_id`; string, optional) — Optional Worker script tag (worker ID) to use as the application's origin. Requires traffic_type "worker"; mutually exclusive with origin_direct, origin_dns, origin_port, proxy_protocol, and argo_smart_routing. For TCP applications, tls may be "off" or "flexible"; UDP applications require tls "off".
  - pattern: `^[0-9a-f]{32}$` · example: `"277b7815c871434b960b60729659000a"`
- `origin_worker_name` (`<option>.origin_worker_name`; string, optional) — Name of the Worker origin. Omitted when the Worker is not found or its name cannot be resolved.
- `origin_worker_status` (`<option>.origin_worker_status`; string, optional) — Lookup status of the Worker origin. Unknown indicates that its name could not be resolved. Only returned for Worker origins.
  - one of `"available"`, `"not_found"`, `"unknown"`

One of the following, each adding:

- `spectrum-config_app_config`
  - `traffic_type` (`spectrum-config_app_config.traffic_type`; string, required) — Determines how data travels from the edge to your origin. When set to "direct", Spectrum will send traffic directly to your origin, and the application's type is derived from the `protocol`. When set to "http" or "https", Spectrum will apply Cloudflare's HTTP/HTTPS features as it sends traffic to your origin, and the application type matches this property exactly. When set to "worker", traffic is sent to the Worker specified by `origin_worker_id`.
    - one of `"direct"`, `"http"`, `"https"`, `"worker"` · default: `"direct"` · example: `"direct"`
  - `argo_smart_routing` (`spectrum-config_app_config.argo_smart_routing`; boolean, optional) — Enables Argo Smart Routing for this application. Notes: Only available for TCP or UDP applications with traffic_type set to "direct".
    - default: `false` · example: `true`
  - `edge_alpn_protocols` (`spectrum-config_app_config.edge_alpn_protocols`; array of string, optional) — ALPN protocol IDs the edge offers on client TLS connections, in preference order, for example `["h2"]` for gRPC or `["postgresql"]` for PostgreSQL direct TLS. When set, clients that offer none of these protocols, or no ALPN at all, are disconnected. Empty means no ALPN. Notes: Requires tls "flexible", "full" or "strict", and is not available with traffic_type "ftp". IDs are case-sensitive and unique, each 1 to 255 bytes; the list encodes to at most 65535 bytes, counting each ID plus one length byte.
    - maxLength: `255` · minLength: `1` · example: `["h2"]`
  - `edge_ips` (`spectrum-config_app_config.edge_ips`; spectrum-config\_edge\_ips, optional) — The anycast edge IP configuration for the hostname of this application.
    - default: `{"connectivity":"all","type":"dynamic"}`
    - one of the following:
      - `object`
        - `connectivity` (`spectrum-config_app_config.edge_ips.1.connectivity`; string, optional) — The IP versions supported for inbound connections on Spectrum anycast IPs.
          - one of `"all"`, `"ipv4"`, `"ipv6"` · example: `"all"`
        - `type` (`spectrum-config_app_config.edge_ips.1.type`; string, optional) — The type of edge IP configuration specified. Dynamically allocated edge IPs use Spectrum anycast IPs in accordance with the connectivity you specify. Only valid with CNAME DNS names.
          - one of `"dynamic"` · example: `"dynamic"`
      - `object`
        - `ips` (`spectrum-config_app_config.edge_ips.2.ips`; array of string, optional) — The array of customer owned IPs we broadcast via anycast for this hostname and application.
          - example: `["192.0.2.1"]`
        - `type` (`spectrum-config_app_config.edge_ips.2.type`; string, optional) — The type of edge IP configuration specified. Statically allocated edge IPs use customer IPs in accordance with the ips array you specify. Only valid with ADDRESS DNS names.
          - one of `"static"` · example: `"static"`
  - `ip_firewall` (`spectrum-config_app_config.ip_firewall`; boolean, optional) — Enables IP Access Rules for this application. Notes: Only available for TCP applications.
    - default: `false` · example: `false`
  - `origin_dns` (`spectrum-config_app_config.origin_dns`; object, optional) — The name and type of DNS record for the Spectrum application.
    - `name` (`spectrum-config_app_config.origin_dns.name`; string, optional) — The name of the DNS record associated with the origin.
      - format: `hostname` · example: `"origin.example.com"`
    - `ttl` (`spectrum-config_app_config.origin_dns.ttl`; integer, optional) — The TTL of our resolution of your DNS record in seconds.
      - minimum: `600`
    - `type` (`spectrum-config_app_config.origin_dns.type`; string, optional) — The type of DNS record associated with the origin. "" is used to specify a combination of A/AAAA records.
      - one of `""`, `"A"`, `"AAAA"`, `"SRV"` · example: `""`
  - `origin_port` (`spectrum-config_app_config.origin_port`; spectrum-config\_origin\_port, optional) — The destination port at the origin. Only specified in conjunction with origin_dns. May use an integer to specify a single origin port, for example `1000`, or a string to specify a range of origin ports, for example `"1000-2000"`. Notes: If specifying a port range, the number of ports in the range must match the number of ports specified in the "protocol" field.
    - maximum: `65535` · minimum: `1` · example: `22`
    - any of the following: `integer`, `string`
  - `proxy_protocol` (`spectrum-config_app_config.proxy_protocol`; string, optional) — Enables Proxy Protocol to the origin. Refer to [Enable Proxy protocol](https://developers.cloudflare.com/spectrum/getting-started/proxy-protocol/) for implementation details on PROXY Protocol V1, PROXY Protocol V2, and Simple Proxy Protocol.
    - one of `"off"`, `"v1"`, `"v2"`, `"simple"` · default: `"off"` · example: `"off"`
  - `tls` (`spectrum-config_app_config.tls`; string, optional) — The type of TLS termination associated with the application.
    - one of `"off"`, `"flexible"`, `"full"`, `"strict"` · default: `"off"` · example: `"off"`
  - `virtual_network_id` (`spectrum-config_app_config.virtual_network_id`; string, optional) — Optional UUID of a virtual network for routing origin traffic through tunnel virtual networks.
    - format: `uuid` · example: `"aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee"`
- `spectrum-config_paygo_app_config`
  - `traffic_type` (`spectrum-config_paygo_app_config.traffic_type`; string, optional) — Determines how traffic is sent to the origin. If absent, defaults to "direct". Direct mode uses origin_direct. Worker mode requires origin_worker_id, TCP or UDP with a single port, and CNAME DNS; origin_worker_id and origin_direct are mutually exclusive. A PAYG zone may have at most one Worker application per transport (one TCP and one UDP); creating another for the same transport, or converting another application to Worker while that quota is full, is rejected with error code 11034 and HTTP status 400.
    - one of `"direct"`, `"worker"` · default: `"direct"`

## Example request

```json
{
  "argo_smart_routing": true,
  "dns": {
    "name": "ssh.example.com",
    "type": "CNAME"
  },
  "edge_alpn_protocols": [
    "h2"
  ],
  "edge_ips": {
    "connectivity": "all",
    "type": "dynamic"
  },
  "ip_firewall": false,
  "origin_direct": [
    "tcp://127.0.0.1:8080"
  ],
  "origin_dns": {
    "name": "origin.example.com",
    "ttl": 600,
    "type": ""
  },
  "origin_port": 22,
  "origin_worker_id": "277b7815c871434b960b60729659000a",
  "protocol": "tcp/22",
  "proxy_protocol": "off",
  "tls": "off",
  "traffic_type": "direct",
  "virtual_network_id": "aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee"
}
```

## Code samples

### cf CLI

```cf
cf spectrum apps update <app-id> \
    --protocol <protocol>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/zones/$ZONE_ID/spectrum/apps/$APP_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"created_on":"2014-01-01T05:20:00.12345Z","id":"023e105f4ecef8ad9ca31a8372d0c353","modified_on":"2014-01-01T05:20:00.12345Z","dns":{},"protocol":"tcp/22","traffic_type":"direct"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const app = await client.spectrum.apps.update('023e105f4ecef8ad9ca31a8372d0c353', {
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  dns: {},
  protocol: 'tcp/22',
  traffic_type: 'direct',
});

console.log(app);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
app = client.spectrum.apps.update(
    app_id="023e105f4ecef8ad9ca31a8372d0c353",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    dns={},
    protocol="tcp/22",
    traffic_type="direct",
)
print(app)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/spectrum"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  app, err := client.Spectrum.Apps.Update(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    spectrum.AppUpdateParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Body: spectrum.AppUpdateParamsBodySpectrumConfigAppConfig{
        DNS: cloudflare.F(spectrum.DNSParam{

        }),
        Protocol: cloudflare.F("tcp/22"),
        TrafficType: cloudflare.F(spectrum.AppUpdateParamsBodySpectrumConfigAppConfigTrafficTypeDirect),
      },
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", app)
}

```

### Terraform

```terraform
resource "cloudflare_spectrum_application" "example_spectrum_application" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  dns = {
    name = "ssh.example.com"
    type = "CNAME"
  }
  protocol = "tcp/22"
  traffic_type = "direct"
  argo_smart_routing = true
  edge_ips = {
    connectivity = "all"
    type = "dynamic"
  }
  ip_firewall = false
  origin_direct = ["tcp://127.0.0.1:8080"]
  origin_dns = {
    name = "origin.example.com"
    ttl = 600
    type = ""
  }
  origin_port = 22
  origin_worker_id = "277b7815c871434b960b60729659000a"
  proxy_protocol = "off"
  tls = "off"
  virtual_network_id = "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
}

# Import an existing cloudflare_spectrum_application:
# terraform import cloudflare_spectrum_application.example '<zone_id>/<app_id>'
```

## Responses

### 200

Update Spectrum application configuration using a name for the origin response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created_on": "2014-01-01T05:20:00.12345Z",
    "id": "023e105f4ecef8ad9ca31a8372d0c353",
    "modified_on": "2014-01-01T05:20:00.12345Z",
    "argo_smart_routing": true,
    "dns": {
      "name": "ssh.example.com",
      "type": "CNAME"
    },
    "edge_alpn_protocols": [
      "h2"
    ],
    "edge_ips": {
      "connectivity": "all",
      "type": "dynamic"
    },
    "ip_firewall": false,
    "origin_direct": [
      "tcp://127.0.0.1:8080"
    ],
    "origin_dns": {
      "name": "origin.example.com",
      "ttl": 600,
      "type": ""
    },
    "origin_port": 22,
    "origin_worker_id": "277b7815c871434b960b60729659000a",
    "origin_worker_name": "string",
    "origin_worker_status": "available",
    "protocol": "tcp/22",
    "proxy_protocol": "off",
    "tls": "off",
    "traffic_type": "direct",
    "virtual_network_id": "aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee"
  }
}
```

- `errors` (`spectrum-applications-update-spectrum-application-configuration-using-a-name-for-the-origin.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`spectrum-applications-update-spectrum-application-configuration-using-a-name-for-the-origin.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`spectrum-applications-update-spectrum-application-configuration-using-a-name-for-the-origin.response.200.errors.message`; string, required)
  - `documentation_url` (`spectrum-applications-update-spectrum-application-configuration-using-a-name-for-the-origin.response.200.errors.documentation_url`; string, optional)
  - `source` (`spectrum-applications-update-spectrum-application-configuration-using-a-name-for-the-origin.response.200.errors.source`; object, optional)
    - `pointer` (`spectrum-applications-update-spectrum-application-configuration-using-a-name-for-the-origin.response.200.errors.source.pointer`; string, optional)
- `messages` (`spectrum-applications-update-spectrum-application-configuration-using-a-name-for-the-origin.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`spectrum-applications-update-spectrum-application-configuration-using-a-name-for-the-origin.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`spectrum-applications-update-spectrum-application-configuration-using-a-name-for-the-origin.response.200.messages.message`; string, required)
  - `documentation_url` (`spectrum-applications-update-spectrum-application-configuration-using-a-name-for-the-origin.response.200.messages.documentation_url`; string, optional)
  - `source` (`spectrum-applications-update-spectrum-application-configuration-using-a-name-for-the-origin.response.200.messages.source`; object, optional)
    - `pointer` (`spectrum-applications-update-spectrum-application-configuration-using-a-name-for-the-origin.response.200.messages.source.pointer`; string, optional)
- `success` (`spectrum-applications-update-spectrum-application-configuration-using-a-name-for-the-origin.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`spectrum-applications-update-spectrum-application-configuration-using-a-name-for-the-origin.response.200.result`; one of, optional)
  - every option has:
    - `created_on` (`<option>.created_on`; string, required) — When the Application was created.
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `id` (`<option>.id`; string, required) — App identifier.
      - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `modified_on` (`<option>.modified_on`; string, required) — When the Application was last modified.
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `dns` (`<option>.dns`; object, required) — The name and type of DNS record for the Spectrum application.
      - `name` (`<option>.dns.name`; string, optional) — The name of the DNS record associated with the application.
        - format: `hostname` · example: `"ssh.example.com"`
      - `type` (`<option>.dns.type`; string, optional) — The type of DNS record associated with the application.
        - one of `"CNAME"`, `"ADDRESS"` · example: `"CNAME"`
    - `protocol` (`<option>.protocol`; string, required) — The port configuration at Cloudflare's edge. May specify a single port, for example `"tcp/1000"`, or a range of ports, for example `"tcp/1000-2000"`.
      - example: `"tcp/22"`
    - `origin_direct` (`<option>.origin_direct`; array of string, optional) — List of origin IP addresses. Array may contain multiple IP addresses for load balancing.
      - format: `URI`
    - `origin_worker_id` (`<option>.origin_worker_id`; string, optional) — Optional Worker script tag (worker ID) to use as the application's origin. Requires traffic_type "worker"; mutually exclusive with origin_direct, origin_dns, origin_port, proxy_protocol, and argo_smart_routing. For TCP applications, tls may be "off" or "flexible"; UDP applications require tls "off".
      - pattern: `^[0-9a-f]{32}$` · example: `"277b7815c871434b960b60729659000a"`
    - `origin_worker_name` (`<option>.origin_worker_name`; string, optional) — Name of the Worker origin. Omitted when the Worker is not found or its name cannot be resolved.
    - `origin_worker_status` (`<option>.origin_worker_status`; string, optional) — Lookup status of the Worker origin. Unknown indicates that its name could not be resolved. Only returned for Worker origins.
      - one of `"available"`, `"not_found"`, `"unknown"`
  - one of the following, each adding:
    - `spectrum-config_app_config`
      - `traffic_type` (`spectrum-config_app_config.traffic_type`; string, required) — Determines how data travels from the edge to your origin. When set to "direct", Spectrum will send traffic directly to your origin, and the application's type is derived from the `protocol`. When set to "http" or "https", Spectrum will apply Cloudflare's HTTP/HTTPS features as it sends traffic to your origin, and the application type matches this property exactly. When set to "worker", traffic is sent to the Worker specified by `origin_worker_id`.
        - one of `"direct"`, `"http"`, `"https"`, `"worker"` · default: `"direct"` · example: `"direct"`
      - `argo_smart_routing` (`spectrum-config_app_config.argo_smart_routing`; boolean, optional) — Enables Argo Smart Routing for this application. Notes: Only available for TCP or UDP applications with traffic_type set to "direct".
        - default: `false` · example: `true`
      - `edge_alpn_protocols` (`spectrum-config_app_config.edge_alpn_protocols`; array of string, optional) — ALPN protocol IDs the edge offers on client TLS connections, in preference order, for example `["h2"]` for gRPC or `["postgresql"]` for PostgreSQL direct TLS. When set, clients that offer none of these protocols, or no ALPN at all, are disconnected. Empty means no ALPN. Notes: Requires tls "flexible", "full" or "strict", and is not available with traffic_type "ftp". IDs are case-sensitive and unique, each 1 to 255 bytes; the list encodes to at most 65535 bytes, counting each ID plus one length byte.
        - maxLength: `255` · minLength: `1` · example: `["h2"]`
      - `edge_ips` (`spectrum-config_app_config.edge_ips`; spectrum-config\_edge\_ips, optional) — The anycast edge IP configuration for the hostname of this application.
        - default: `{"connectivity":"all","type":"dynamic"}`
        - one of the following:
          - `object`
            - `connectivity` (`spectrum-config_app_config.edge_ips.1.connectivity`; string, optional) — The IP versions supported for inbound connections on Spectrum anycast IPs.
              - one of `"all"`, `"ipv4"`, `"ipv6"` · example: `"all"`
            - `type` (`spectrum-config_app_config.edge_ips.1.type`; string, optional) — The type of edge IP configuration specified. Dynamically allocated edge IPs use Spectrum anycast IPs in accordance with the connectivity you specify. Only valid with CNAME DNS names.
              - one of `"dynamic"` · example: `"dynamic"`
          - `object`
            - `ips` (`spectrum-config_app_config.edge_ips.2.ips`; array of string, optional) — The array of customer owned IPs we broadcast via anycast for this hostname and application.
              - example: `["192.0.2.1"]`
            - `type` (`spectrum-config_app_config.edge_ips.2.type`; string, optional) — The type of edge IP configuration specified. Statically allocated edge IPs use customer IPs in accordance with the ips array you specify. Only valid with ADDRESS DNS names.
              - one of `"static"` · example: `"static"`
      - `ip_firewall` (`spectrum-config_app_config.ip_firewall`; boolean, optional) — Enables IP Access Rules for this application. Notes: Only available for TCP applications.
        - default: `false` · example: `false`
      - `origin_dns` (`spectrum-config_app_config.origin_dns`; object, optional) — The name and type of DNS record for the Spectrum application.
        - `name` (`spectrum-config_app_config.origin_dns.name`; string, optional) — The name of the DNS record associated with the origin.
          - format: `hostname` · example: `"origin.example.com"`
        - `ttl` (`spectrum-config_app_config.origin_dns.ttl`; integer, optional) — The TTL of our resolution of your DNS record in seconds.
          - minimum: `600`
        - `type` (`spectrum-config_app_config.origin_dns.type`; string, optional) — The type of DNS record associated with the origin. "" is used to specify a combination of A/AAAA records.
          - one of `""`, `"A"`, `"AAAA"`, `"SRV"` · example: `""`
      - `origin_port` (`spectrum-config_app_config.origin_port`; spectrum-config\_origin\_port, optional) — The destination port at the origin. Only specified in conjunction with origin_dns. May use an integer to specify a single origin port, for example `1000`, or a string to specify a range of origin ports, for example `"1000-2000"`. Notes: If specifying a port range, the number of ports in the range must match the number of ports specified in the "protocol" field.
        - maximum: `65535` · minimum: `1` · example: `22`
        - any of the following: `integer`, `string`
      - `proxy_protocol` (`spectrum-config_app_config.proxy_protocol`; string, optional) — Enables Proxy Protocol to the origin. Refer to [Enable Proxy protocol](https://developers.cloudflare.com/spectrum/getting-started/proxy-protocol/) for implementation details on PROXY Protocol V1, PROXY Protocol V2, and Simple Proxy Protocol.
        - one of `"off"`, `"v1"`, `"v2"`, `"simple"` · default: `"off"` · example: `"off"`
      - `tls` (`spectrum-config_app_config.tls`; string, optional) — The type of TLS termination associated with the application.
        - one of `"off"`, `"flexible"`, `"full"`, `"strict"` · default: `"off"` · example: `"off"`
      - `virtual_network_id` (`spectrum-config_app_config.virtual_network_id`; string, optional) — Optional UUID of a virtual network for routing origin traffic through tunnel virtual networks.
        - format: `uuid` · example: `"aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee"`
    - `spectrum-config_paygo_app_config`
      - `traffic_type` (`spectrum-config_paygo_app_config.traffic_type`; string, optional) — Determines how traffic is sent to the origin. If absent, defaults to "direct". Direct mode uses origin_direct. Worker mode requires origin_worker_id, TCP or UDP with a single port, and CNAME DNS; origin_worker_id and origin_direct are mutually exclusive. A PAYG zone may have at most one Worker application per transport (one TCP and one UDP); creating another for the same transport, or converting another application to Worker while that quota is full, is rejected with error code 11034 and HTTP status 400.
        - one of `"direct"`, `"worker"` · default: `"direct"`

### 4XX

Update Spectrum application configuration using a name for the origin response failure.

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

- `errors` (`spectrum-applications-update-spectrum-application-configuration-using-a-name-for-the-origin.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`spectrum-applications-update-spectrum-application-configuration-using-a-name-for-the-origin.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`spectrum-applications-update-spectrum-application-configuration-using-a-name-for-the-origin.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`spectrum-applications-update-spectrum-application-configuration-using-a-name-for-the-origin.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/spectrum/apps/methods/update/index.md
