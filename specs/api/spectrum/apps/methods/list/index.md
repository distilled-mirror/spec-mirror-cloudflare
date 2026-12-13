---
title: "List Spectrum applications"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Spectrum applications

Path: API Reference › Spectrum › Apps

`GET /zones/{zone_id}/spectrum/apps`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/spectrum/apps`

Retrieves a list of currently existing Spectrum applications inside a zone.

Accepted token permissions (at least one required): `Zone Settings Write`, `Zone Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`spectrum-applications-list-spectrum-applications.path.zone_id`; string, required) — Zone identifier.
  - maxLength: `32`

## Query parameters

- `page` (`spectrum-applications-list-spectrum-applications.query.page`; number, optional) — Page number of paginated results. This parameter is required in order to use other pagination parameters. If included in the query, `result_info` will be present in the response.
  - minimum: `1` · example: `1`
- `per_page` (`spectrum-applications-list-spectrum-applications.query.per_page`; number, optional) — Sets the maximum number of results per page.
  - maximum: `100` · minimum: `1` · default: `20`
- `direction` (`spectrum-applications-list-spectrum-applications.query.direction`; string, optional) — Sets the direction by which results are ordered.
  - one of `"asc"`, `"desc"` · default: `"asc"` · example: `"desc"`
- `order` (`spectrum-applications-list-spectrum-applications.query.order`; string, optional) — Application field by which results are ordered.
  - one of `"protocol"`, `"app_id"`, `"created_on"`, `"modified_on"`, `"dns"` · default: `"dns"` · example: `"protocol"`

## Code samples

### cf CLI

```cf
cf spectrum apps list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/spectrum/apps \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const appListResponse of client.spectrum.apps.list({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(appListResponse);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.spectrum.apps.list(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page)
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
  page, err := client.Spectrum.Apps.List(context.TODO(), spectrum.AppListParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_spectrum_application" "example_spectrum_application" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  app_id = "023e105f4ecef8ad9ca31a8372d0c353"
}

data "cloudflare_spectrum_applications" "example_spectrum_applications" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

List Spectrum applications response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000,
    "total_pages": 100
  },
  "result": [
    {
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
  ]
}
```

- `errors` (`spectrum-applications-list-spectrum-applications.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`spectrum-applications-list-spectrum-applications.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`spectrum-applications-list-spectrum-applications.response.200.errors.message`; string, required)
  - `documentation_url` (`spectrum-applications-list-spectrum-applications.response.200.errors.documentation_url`; string, optional)
  - `source` (`spectrum-applications-list-spectrum-applications.response.200.errors.source`; object, optional)
    - `pointer` (`spectrum-applications-list-spectrum-applications.response.200.errors.source.pointer`; string, optional)
- `messages` (`spectrum-applications-list-spectrum-applications.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`spectrum-applications-list-spectrum-applications.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`spectrum-applications-list-spectrum-applications.response.200.messages.message`; string, required)
  - `documentation_url` (`spectrum-applications-list-spectrum-applications.response.200.messages.documentation_url`; string, optional)
  - `source` (`spectrum-applications-list-spectrum-applications.response.200.messages.source`; object, optional)
    - `pointer` (`spectrum-applications-list-spectrum-applications.response.200.messages.source.pointer`; string, optional)
- `success` (`spectrum-applications-list-spectrum-applications.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`spectrum-applications-list-spectrum-applications.response.200.result_info`; object, optional)
  - `count` (`spectrum-applications-list-spectrum-applications.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`spectrum-applications-list-spectrum-applications.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`spectrum-applications-list-spectrum-applications.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`spectrum-applications-list-spectrum-applications.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`spectrum-applications-list-spectrum-applications.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`spectrum-applications-list-spectrum-applications.response.200.result`; one of, optional)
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
    - `array<unknown>` (`spectrum-applications-list-spectrum-applications.response.200.result.1`)
      - `traffic_type` (`spectrum-applications-list-spectrum-applications.response.200.result.1.traffic_type`; string, required) — Determines how data travels from the edge to your origin. When set to "direct", Spectrum will send traffic directly to your origin, and the application's type is derived from the `protocol`. When set to "http" or "https", Spectrum will apply Cloudflare's HTTP/HTTPS features as it sends traffic to your origin, and the application type matches this property exactly. When set to "worker", traffic is sent to the Worker specified by `origin_worker_id`.
        - one of `"direct"`, `"http"`, `"https"`, `"worker"` · default: `"direct"` · example: `"direct"`
      - `argo_smart_routing` (`spectrum-applications-list-spectrum-applications.response.200.result.1.argo_smart_routing`; boolean, optional) — Enables Argo Smart Routing for this application. Notes: Only available for TCP or UDP applications with traffic_type set to "direct".
        - default: `false` · example: `true`
      - `edge_alpn_protocols` (`spectrum-applications-list-spectrum-applications.response.200.result.1.edge_alpn_protocols`; array of string, optional) — ALPN protocol IDs the edge offers on client TLS connections, in preference order, for example `["h2"]` for gRPC or `["postgresql"]` for PostgreSQL direct TLS. When set, clients that offer none of these protocols, or no ALPN at all, are disconnected. Empty means no ALPN. Notes: Requires tls "flexible", "full" or "strict", and is not available with traffic_type "ftp". IDs are case-sensitive and unique, each 1 to 255 bytes; the list encodes to at most 65535 bytes, counting each ID plus one length byte.
        - maxLength: `255` · minLength: `1` · example: `["h2"]`
      - `edge_ips` (`spectrum-applications-list-spectrum-applications.response.200.result.1.edge_ips`; spectrum-config\_edge\_ips, optional) — The anycast edge IP configuration for the hostname of this application.
        - default: `{"connectivity":"all","type":"dynamic"}`
        - one of the following:
          - `object`
            - `connectivity` (`spectrum-applications-list-spectrum-applications.response.200.result.1.edge_ips.1.connectivity`; string, optional) — The IP versions supported for inbound connections on Spectrum anycast IPs.
              - one of `"all"`, `"ipv4"`, `"ipv6"` · example: `"all"`
            - `type` (`spectrum-applications-list-spectrum-applications.response.200.result.1.edge_ips.1.type`; string, optional) — The type of edge IP configuration specified. Dynamically allocated edge IPs use Spectrum anycast IPs in accordance with the connectivity you specify. Only valid with CNAME DNS names.
              - one of `"dynamic"` · example: `"dynamic"`
          - `object`
            - `ips` (`spectrum-applications-list-spectrum-applications.response.200.result.1.edge_ips.2.ips`; array of string, optional) — The array of customer owned IPs we broadcast via anycast for this hostname and application.
              - example: `["192.0.2.1"]`
            - `type` (`spectrum-applications-list-spectrum-applications.response.200.result.1.edge_ips.2.type`; string, optional) — The type of edge IP configuration specified. Statically allocated edge IPs use customer IPs in accordance with the ips array you specify. Only valid with ADDRESS DNS names.
              - one of `"static"` · example: `"static"`
      - `ip_firewall` (`spectrum-applications-list-spectrum-applications.response.200.result.1.ip_firewall`; boolean, optional) — Enables IP Access Rules for this application. Notes: Only available for TCP applications.
        - default: `false` · example: `false`
      - `origin_dns` (`spectrum-applications-list-spectrum-applications.response.200.result.1.origin_dns`; object, optional) — The name and type of DNS record for the Spectrum application.
        - `name` (`spectrum-applications-list-spectrum-applications.response.200.result.1.origin_dns.name`; string, optional) — The name of the DNS record associated with the origin.
          - format: `hostname` · example: `"origin.example.com"`
        - `ttl` (`spectrum-applications-list-spectrum-applications.response.200.result.1.origin_dns.ttl`; integer, optional) — The TTL of our resolution of your DNS record in seconds.
          - minimum: `600`
        - `type` (`spectrum-applications-list-spectrum-applications.response.200.result.1.origin_dns.type`; string, optional) — The type of DNS record associated with the origin. "" is used to specify a combination of A/AAAA records.
          - one of `""`, `"A"`, `"AAAA"`, `"SRV"` · example: `""`
      - `origin_port` (`spectrum-applications-list-spectrum-applications.response.200.result.1.origin_port`; spectrum-config\_origin\_port, optional) — The destination port at the origin. Only specified in conjunction with origin_dns. May use an integer to specify a single origin port, for example `1000`, or a string to specify a range of origin ports, for example `"1000-2000"`. Notes: If specifying a port range, the number of ports in the range must match the number of ports specified in the "protocol" field.
        - maximum: `65535` · minimum: `1` · example: `22`
        - any of the following: `integer`, `string`
      - `proxy_protocol` (`spectrum-applications-list-spectrum-applications.response.200.result.1.proxy_protocol`; string, optional) — Enables Proxy Protocol to the origin. Refer to [Enable Proxy protocol](https://developers.cloudflare.com/spectrum/getting-started/proxy-protocol/) for implementation details on PROXY Protocol V1, PROXY Protocol V2, and Simple Proxy Protocol.
        - one of `"off"`, `"v1"`, `"v2"`, `"simple"` · default: `"off"` · example: `"off"`
      - `tls` (`spectrum-applications-list-spectrum-applications.response.200.result.1.tls`; string, optional) — The type of TLS termination associated with the application.
        - one of `"off"`, `"flexible"`, `"full"`, `"strict"` · default: `"off"` · example: `"off"`
      - `virtual_network_id` (`spectrum-applications-list-spectrum-applications.response.200.result.1.virtual_network_id`; string, optional) — Optional UUID of a virtual network for routing origin traffic through tunnel virtual networks.
        - format: `uuid` · example: `"aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee"`
    - `array<unknown>` (`spectrum-applications-list-spectrum-applications.response.200.result.2`)
      - `traffic_type` (`spectrum-applications-list-spectrum-applications.response.200.result.2.traffic_type`; string, optional) — Determines how traffic is sent to the origin. If absent, defaults to "direct". Direct mode uses origin_direct. Worker mode requires origin_worker_id, TCP or UDP with a single port, and CNAME DNS; origin_worker_id and origin_direct are mutually exclusive. A PAYG zone may have at most one Worker application per transport (one TCP and one UDP); creating another for the same transport, or converting another application to Worker while that quota is full, is rejected with error code 11034 and HTTP status 400.
        - one of `"direct"`, `"worker"` · default: `"direct"`

### 4XX

List Spectrum applications response failure.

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

- `errors` (`spectrum-applications-list-spectrum-applications.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`spectrum-applications-list-spectrum-applications.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`spectrum-applications-list-spectrum-applications.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`spectrum-applications-list-spectrum-applications.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/spectrum/apps/methods/list/index.md
