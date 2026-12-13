---
title: "List tunnel routes"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List tunnel routes

Path: API Reference › Network › Routes › CIDR

`GET /accounts/{account_id}/teamnet/routes`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/teamnet/routes`

Lists and filters private network routes in an account.

Accepted token permissions (at least one required): `Cloudflare One Networks Write`, `Cloudflare One Networks Read`, `Cloudflare Tunnel Write`, `Cloudflare Tunnel Read`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`tunnel-route-list-tunnel-routes.path.account_id`; string, required) — Cloudflare account ID
  - maxLength: `32` · example: `"699d98642c564d2e855e9661899b7252"`

## Query parameters

- `comment` (`tunnel-route-list-tunnel-routes.query.comment`; string, optional) — Optional remark describing the route.
  - maxLength: `100` · default: `""` · example: `"Example comment for this route."`
- `is_deleted` (`tunnel-route-list-tunnel-routes.query.is_deleted`; boolean, optional) — If `true`, only include deleted routes. If `false`, exclude deleted routes. If empty, all routes will be included.
- `network_subset` (`tunnel-route-list-tunnel-routes.query.network_subset`; string, optional) — If set, only list routes that are contained within this IP range.
- `network_superset` (`tunnel-route-list-tunnel-routes.query.network_superset`; string, optional) — If set, only list routes that contain this IP range.
- `existed_at` (`tunnel-route-list-tunnel-routes.query.existed_at`; string, optional) — If provided, include only resources that were created (and not deleted) before this time. URL encoded.
  - format: `url-encoded-date-time` · example: `"2019-10-12T07%3A20%3A50.52Z"`
- `tunnel_id` (`tunnel-route-list-tunnel-routes.query.tunnel_id`; string, optional) — UUID of the tunnel.
  - format: `uuid` · maxLength: `36` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`
- `route_id` (`tunnel-route-list-tunnel-routes.query.route_id`; string, optional) — UUID of the route.
  - maxLength: `36` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`
- `tun_types` (`tunnel-route-list-tunnel-routes.query.tun_types`; array of string, optional) — The types of tunnels to filter by, separated by commas.
  - example: `"cfd_tunnel,warp_connector"`
- `virtual_network_id` (`tunnel-route-list-tunnel-routes.query.virtual_network_id`; string, optional) — UUID of the virtual network.
  - format: `uuid` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`
- `per_page` (`tunnel-route-list-tunnel-routes.query.per_page`; number, optional) — Number of results to display.
  - maximum: `1000` · minimum: `1`
- `page` (`tunnel-route-list-tunnel-routes.query.page`; number, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`

## Code samples

### cf CLI

```cf
cf network routes cidr list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/teamnet/routes \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const teamnet of client.zeroTrust.networks.routes.list({
  account_id: '699d98642c564d2e855e9661899b7252',
})) {
  console.log(teamnet.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.networks.routes.list(
    account_id="699d98642c564d2e855e9661899b7252",
)
page = page.result[0]
print(page.id)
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
  page, err := client.ZeroTrust.Networks.Routes.List(context.TODO(), zero_trust.NetworkRouteListParams{
    AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_tunnel_cloudflared_route" "example_zero_trust_tunnel_cloudflared_route" {
  account_id = "699d98642c564d2e855e9661899b7252"
  network = "172.16.0.0/16"
  tunnel_id = "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"
  comment = "Example comment for this route."
  virtual_network_id = "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"
}

# Import an existing cloudflare_zero_trust_tunnel_cloudflared_route:
# terraform import cloudflare_zero_trust_tunnel_cloudflared_route.example '<account_id>/<route_id>'

data "cloudflare_zero_trust_tunnel_cloudflared_route" "example_zero_trust_tunnel_cloudflared_route" {
  account_id = "699d98642c564d2e855e9661899b7252"
  route_id = "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"
}

data "cloudflare_zero_trust_tunnel_cloudflared_routes" "example_zero_trust_tunnel_cloudflared_routes" {
  account_id = "699d98642c564d2e855e9661899b7252"
  existed_at = "2019-10-12T07%3A20%3A50.52Z"
  is_deleted = true
  network_subset = "172.16.0.0/16"
  network_superset = "172.16.0.0/16"
  route_id = "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"
  tun_types = ["cfd_tunnel"]
  tunnel_id = "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"
  virtual_network_id = "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"
}
```

## Responses

### 200

List tunnel routes response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "comment": "Example comment for this route.",
      "created_at": "2021-01-25T18:22:34.317854Z",
      "deleted_at": "2009-11-10T23:00:00Z",
      "id": "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415",
      "network": "172.16.0.0/16",
      "tun_type": "cfd_tunnel",
      "tunnel_id": "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415",
      "tunnel_name": "blog",
      "virtual_network_id": "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415",
      "virtual_network_name": "us-east-1-vpc"
    }
  ],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000
  }
}
```

- `errors` (`tunnel-route-list-tunnel-routes.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`tunnel-route-list-tunnel-routes.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`tunnel-route-list-tunnel-routes.response.200.errors.message`; string, required)
  - `context` (`tunnel-route-list-tunnel-routes.response.200.errors.context`; object, optional) — Optional error-specific context.
- `messages` (`tunnel-route-list-tunnel-routes.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`tunnel-route-list-tunnel-routes.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`tunnel-route-list-tunnel-routes.response.200.messages.message`; string, required)
  - `context` (`tunnel-route-list-tunnel-routes.response.200.messages.context`; object, optional) — Optional error-specific context.
- `result` (`tunnel-route-list-tunnel-routes.response.200.result`; array of object, required)
  - `comment` (`tunnel-route-list-tunnel-routes.response.200.result.comment`; string, optional) — Optional remark describing the route.
    - maxLength: `100` · default: `""` · example: `"Example comment for this route."`
  - `created_at` (`tunnel-route-list-tunnel-routes.response.200.result.created_at`; string, optional) — Timestamp of when the resource was created.
    - format: `date-time` · example: `"2021-01-25T18:22:34.317854Z"`
  - `deleted_at` (`tunnel-route-list-tunnel-routes.response.200.result.deleted_at`; string, optional) — Timestamp of when the resource was deleted. If `null`, the resource has not been deleted.
    - format: `date-time` · example: `"2009-11-10T23:00:00Z"`
  - `id` (`tunnel-route-list-tunnel-routes.response.200.result.id`; string, optional) — UUID of the route.
    - maxLength: `36` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`
  - `network` (`tunnel-route-list-tunnel-routes.response.200.result.network`; string, optional) — The private IPv4 or IPv6 range connected by the route, in CIDR notation.
    - example: `"172.16.0.0/16"`
  - `tun_type` (`tunnel-route-list-tunnel-routes.response.200.result.tun_type`; string, optional) — The type of tunnel.
    - one of `"cfd_tunnel"`, `"warp_connector"`, `"warp"`, `"magic"`, `"ip_sec"`, `"gre"`, `"cni"` · example: `"cfd_tunnel"`
  - `tunnel_id` (`tunnel-route-list-tunnel-routes.response.200.result.tunnel_id`; string, optional) — UUID of the tunnel.
    - format: `uuid` · maxLength: `36` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`
  - `tunnel_name` (`tunnel-route-list-tunnel-routes.response.200.result.tunnel_name`; string, optional) — A user-friendly name for a tunnel.
    - example: `"blog"`
  - `virtual_network_id` (`tunnel-route-list-tunnel-routes.response.200.result.virtual_network_id`; string, optional) — UUID of the virtual network.
    - format: `uuid` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`
  - `virtual_network_name` (`tunnel-route-list-tunnel-routes.response.200.result.virtual_network_name`; string, optional) — A user-friendly name for the virtual network.
    - maxLength: `256` · example: `"us-east-1-vpc"`
- `success` (`tunnel-route-list-tunnel-routes.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result_info` (`tunnel-route-list-tunnel-routes.response.200.result_info`; object, optional)
  - `count` (`tunnel-route-list-tunnel-routes.response.200.result_info.count`; number, optional) — Total number of results for the requested service
    - example: `1`
  - `page` (`tunnel-route-list-tunnel-routes.response.200.result_info.page`; number, optional) — Current page within paginated list of results
    - example: `1`
  - `per_page` (`tunnel-route-list-tunnel-routes.response.200.result_info.per_page`; number, optional) — Number of results per page of results
    - example: `20`
  - `total_count` (`tunnel-route-list-tunnel-routes.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters
    - example: `2000`

### 4XX

List tunnel routes response failure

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
  "success": false,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000
  }
}
```

- `errors` (`tunnel-route-list-tunnel-routes.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`tunnel-route-list-tunnel-routes.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`tunnel-route-list-tunnel-routes.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`tunnel-route-list-tunnel-routes.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`
- `result_info` (`tunnel-route-list-tunnel-routes.response.4XX.result_info`; object, optional)
  - `count` (`tunnel-route-list-tunnel-routes.response.4XX.result_info.count`; number, optional) — Total number of results for the requested service
    - example: `1`
  - `page` (`tunnel-route-list-tunnel-routes.response.4XX.result_info.page`; number, optional) — Current page within paginated list of results
    - example: `1`
  - `per_page` (`tunnel-route-list-tunnel-routes.response.4XX.result_info.per_page`; number, optional) — Number of results per page of results
    - example: `20`
  - `total_count` (`tunnel-route-list-tunnel-routes.response.4XX.result_info.total_count`; number, optional) — Total results available without any search parameters
    - example: `2000`


Source: https://docs.cf-api-docs.workers.dev/api/network/routes/cidr/methods/list/index.md
