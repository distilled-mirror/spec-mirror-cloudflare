---
title: "List hostname routes"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List hostname routes

Path: API Reference › Network › Routes › Hostname

`GET /accounts/{account_id}/zerotrust/routes/hostname`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/zerotrust/routes/hostname`

Lists and filters hostname routes in an account.

Accepted token permissions (at least one required): `Cloudflare One Networks Write`, `Cloudflare One Networks Read`, `Cloudflare Tunnel Write`, `Cloudflare Tunnel Read`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`zero-trust-networks-route-hostname-list.path.account_id`; string, required) — Cloudflare account ID
  - maxLength: `32` · example: `"699d98642c564d2e855e9661899b7252"`

## Query parameters

- `id` (`zero-trust-networks-route-hostname-list.query.id`; string, optional) — The hostname route ID.
  - format: `uuid` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`
- `hostname` (`zero-trust-networks-route-hostname-list.query.hostname`; string, optional) — If set, only list hostname routes that contain a substring of the given value, the filter is case-insensitive.
  - example: `"office-1.local"`
- `match_type` (`zero-trust-networks-route-hostname-list.query.match_type`; string, optional) — If set, only list hostname routes with the given match type. If omitted, return both exact and suffix routes.
  - one of `"suffix"`, `"exact"` · example: `"suffix"`
- `hostname_suffix` (`zero-trust-networks-route-hostname-list.query.hostname_suffix`; string, optional) — If set, only list routes whose hostname is the given name or a subdomain of it, on DNS label boundaries. For example, `example.com` matches `example.com` and `ssh.example.com`, but not `notexample.com`. The filter is normalized to a canonical hostname and applies to both exact and suffix routes.
  - example: `"example.com"`
- `tunnel_id` (`zero-trust-networks-route-hostname-list.query.tunnel_id`; string, optional) — If set, only list hostname routes that point to a specific tunnel.
  - format: `uuid` · maxLength: `36` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`
- `comment` (`zero-trust-networks-route-hostname-list.query.comment`; string, optional) — If set, only list hostname routes with the given comment.
  - example: `"example%20comment"`
- `existed_at` (`zero-trust-networks-route-hostname-list.query.existed_at`; string, optional) — If provided, include only resources that were created (and not deleted) before this time. URL encoded.
  - format: `url-encoded-date-time` · example: `"2019-10-12T07%3A20%3A50.52Z"`
- `is_deleted` (`zero-trust-networks-route-hostname-list.query.is_deleted`; boolean, optional) — If `true`, only return deleted hostname routes. If `false`, exclude deleted hostname routes.
  - default: `false` · example: `true`
- `per_page` (`zero-trust-networks-route-hostname-list.query.per_page`; number, optional) — Number of results to display.
  - maximum: `1000` · minimum: `1`
- `page` (`zero-trust-networks-route-hostname-list.query.page`; number, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`

## Code samples

### cf CLI

```cf
cf network routes hostname list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/zerotrust/routes/hostname \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const hostnameRoute of client.zeroTrust.networks.hostnameRoutes.list({
  account_id: '699d98642c564d2e855e9661899b7252',
})) {
  console.log(hostnameRoute.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.networks.hostname_routes.list(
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
  page, err := client.ZeroTrust.Networks.HostnameRoutes.List(context.TODO(), zero_trust.NetworkHostnameRouteListParams{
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
data "cloudflare_zero_trust_network_hostname_route" "example_zero_trust_network_hostname_route" {
  account_id = "699d98642c564d2e855e9661899b7252"
  hostname_route_id = "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"
}

data "cloudflare_zero_trust_network_hostname_routes" "example_zero_trust_network_hostname_routes" {
  account_id = "699d98642c564d2e855e9661899b7252"
  id = "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"
  comment = "example%20comment"
  existed_at = "2019-10-12T07%3A20%3A50.52Z"
  hostname = "office-1.local"
  tunnel_id = "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"
}
```

## Responses

### 200

List hostname routes response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "comment": "example comment",
      "created_at": "2021-01-25T18:22:34.317854Z",
      "deleted_at": "2009-11-10T23:00:00.000000Z",
      "hostname": "office-1.local",
      "id": "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415",
      "match_type": "suffix",
      "tun_type": "cfd_tunnel",
      "tunnel_id": "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415",
      "tunnel_name": "api-tunnel"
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

- `errors` (`zero-trust-networks-route-hostname-list.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-networks-route-hostname-list.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-networks-route-hostname-list.response.200.errors.message`; string, required)
  - `context` (`zero-trust-networks-route-hostname-list.response.200.errors.context`; object, optional) — Optional error-specific context.
- `messages` (`zero-trust-networks-route-hostname-list.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-networks-route-hostname-list.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-networks-route-hostname-list.response.200.messages.message`; string, required)
  - `context` (`zero-trust-networks-route-hostname-list.response.200.messages.context`; object, optional) — Optional error-specific context.
- `result` (`zero-trust-networks-route-hostname-list.response.200.result`; array of object, required)
  - `comment` (`zero-trust-networks-route-hostname-list.response.200.result.comment`; string, optional) — An optional description of the hostname route.
    - default: `""` · example: `"example comment"`
  - `created_at` (`zero-trust-networks-route-hostname-list.response.200.result.created_at`; string, optional) — Timestamp of when the resource was created.
    - format: `date-time` · example: `"2021-01-25T18:22:34.317854Z"`
  - `deleted_at` (`zero-trust-networks-route-hostname-list.response.200.result.deleted_at`; string, optional) — Timestamp of when the resource was deleted. If `null`, the resource has not been deleted.
    - format: `date-time` · example: `"2009-11-10T23:00:00.000000Z"`
  - `hostname` (`zero-trust-networks-route-hostname-list.response.200.result.hostname`; string, optional) — The hostname of the route. Exact routes require a canonical lowercase ASCII/Punycode hostname, without a trailing dot or wildcards. Suffix routes normalize the hostname when it is written.
    - example: `"office-1.local"`
  - `id` (`zero-trust-networks-route-hostname-list.response.200.result.id`; string, optional) — The hostname route ID.
    - format: `uuid` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`
  - `match_type` (`zero-trust-networks-route-hostname-list.response.200.result.match_type`; string, optional) — Whether the route matches only its hostname (`exact`) or also all of its subdomains (`suffix`). Routes created before match types were introduced use `suffix`.
    - one of `"suffix"`, `"exact"` · example: `"suffix"`
  - `tun_type` (`zero-trust-networks-route-hostname-list.response.200.result.tun_type`; string, optional) — The type of tunnel.
    - one of `"cfd_tunnel"`, `"warp_connector"` · example: `"cfd_tunnel"`
  - `tunnel_id` (`zero-trust-networks-route-hostname-list.response.200.result.tunnel_id`; string, optional) — UUID of the tunnel.
    - format: `uuid` · maxLength: `36` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`
  - `tunnel_name` (`zero-trust-networks-route-hostname-list.response.200.result.tunnel_name`; string, optional) — The name of the tunnel the route points to. Returned only by the list and resolve operations.
    - example: `"api-tunnel"`
- `success` (`zero-trust-networks-route-hostname-list.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`
- `result_info` (`zero-trust-networks-route-hostname-list.response.200.result_info`; object, optional)
  - `count` (`zero-trust-networks-route-hostname-list.response.200.result_info.count`; number, optional) — Total number of results for the requested service
    - example: `1`
  - `page` (`zero-trust-networks-route-hostname-list.response.200.result_info.page`; number, optional) — Current page within paginated list of results
    - example: `1`
  - `per_page` (`zero-trust-networks-route-hostname-list.response.200.result_info.per_page`; number, optional) — Number of results per page of results
    - example: `20`
  - `total_count` (`zero-trust-networks-route-hostname-list.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters
    - example: `2000`

### 4XX

List hostname routes failure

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

- `errors` (`zero-trust-networks-route-hostname-list.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-networks-route-hostname-list.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zero-trust-networks-route-hostname-list.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-networks-route-hostname-list.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/network/routes/hostname/methods/list/index.md
