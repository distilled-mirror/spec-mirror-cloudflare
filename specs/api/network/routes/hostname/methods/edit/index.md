---
title: "Update hostname route"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update hostname route

Path: API Reference › Network › Routes › Hostname

`PATCH /accounts/{account_id}/zerotrust/routes/hostname/{hostname_route_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/zerotrust/routes/hostname/{hostname_route_id}`

Updates a hostname route in place. If `match_type` is omitted, the existing match type is preserved.

Accepted token permissions (at least one required): `Cloudflare One Networks Write`, `Cloudflare Tunnel Write`.

## Authentication

Requires one of the following:

- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`zero-trust-networks-route-hostname-update.path.account_id`; string, required) — Cloudflare account ID
  - maxLength: `32` · example: `"699d98642c564d2e855e9661899b7252"`
- `hostname_route_id` (`zero-trust-networks-route-hostname-update.path.hostname_route_id`; string, required) — The hostname route ID.
  - format: `uuid` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`

## Request body

_Required._

- `comment` (`zero-trust-networks-route-hostname-update.comment`; string, optional) — An optional description of the hostname route.
  - default: `""` · example: `"example comment"`
- `hostname` (`zero-trust-networks-route-hostname-update.hostname`; string, optional) — The hostname of the route. Exact routes require a canonical lowercase ASCII/Punycode hostname, without a trailing dot or wildcards. Suffix routes normalize the hostname when it is written.
  - example: `"office-1.local"`
- `match_type` (`zero-trust-networks-route-hostname-update.match_type`; string, optional) — Whether the route matches only its hostname (`exact`) or also all of its subdomains (`suffix`). Routes created before match types were introduced use `suffix`.
  - one of `"suffix"`, `"exact"` · example: `"suffix"`
- `tunnel_id` (`zero-trust-networks-route-hostname-update.tunnel_id`; string, optional) — UUID of the tunnel.
  - format: `uuid` · maxLength: `36` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`

## Example request

```json
{
  "comment": "example comment",
  "hostname": "office-1.local",
  "match_type": "suffix",
  "tunnel_id": "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"
}
```

## Code samples

### cf CLI

```cf
cf network routes hostname edit <hostname-route-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/zerotrust/routes/hostname/$HOSTNAME_ROUTE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"comment":"example comment","hostname":"office-1.local","match_type":"suffix","tunnel_id":"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const hostnameRoute = await client.zeroTrust.networks.hostnameRoutes.edit(
  'f70ff985-a4ef-4643-bbbc-4a0ed4fc8415',
  { account_id: '699d98642c564d2e855e9661899b7252' },
);

console.log(hostnameRoute.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
hostname_route = client.zero_trust.networks.hostname_routes.edit(
    hostname_route_id="f70ff985-a4ef-4643-bbbc-4a0ed4fc8415",
    account_id="699d98642c564d2e855e9661899b7252",
)
print(hostname_route.id)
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
  hostnameRoute, err := client.ZeroTrust.Networks.HostnameRoutes.Edit(
    context.TODO(),
    "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415",
    zero_trust.NetworkHostnameRouteEditParams{
      AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", hostnameRoute.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_network_hostname_route" "example_zero_trust_network_hostname_route" {
  account_id = "699d98642c564d2e855e9661899b7252"
  comment = "example comment"
  hostname = "office-1.local"
  tunnel_id = "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"
}

# Import an existing cloudflare_zero_trust_network_hostname_route:
# terraform import cloudflare_zero_trust_network_hostname_route.example '<account_id>/<hostname_route_id>'
```

## Responses

### 200

Update hostname route response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "comment": "example comment",
    "created_at": "2021-01-25T18:22:34.317854Z",
    "deleted_at": "2009-11-10T23:00:00.000000Z",
    "hostname": "office-1.local",
    "id": "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415",
    "match_type": "suffix",
    "tun_type": "cfd_tunnel",
    "tunnel_id": "f70ff985-a4ef-4643-bbbc-4a0ed4fc8415",
    "tunnel_name": "api-tunnel"
  },
  "success": true
}
```

- `errors` (`zero-trust-networks-route-hostname-update.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-networks-route-hostname-update.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-networks-route-hostname-update.response.200.errors.message`; string, required)
  - `context` (`zero-trust-networks-route-hostname-update.response.200.errors.context`; object, optional) — Optional error-specific context.
- `messages` (`zero-trust-networks-route-hostname-update.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-networks-route-hostname-update.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-networks-route-hostname-update.response.200.messages.message`; string, required)
  - `context` (`zero-trust-networks-route-hostname-update.response.200.messages.context`; object, optional) — Optional error-specific context.
- `result` (`zero-trust-networks-route-hostname-update.response.200.result`; object, required)
  - `comment` (`zero-trust-networks-route-hostname-update.response.200.result.comment`; string, optional) — An optional description of the hostname route.
    - default: `""` · example: `"example comment"`
  - `created_at` (`zero-trust-networks-route-hostname-update.response.200.result.created_at`; string, optional) — Timestamp of when the resource was created.
    - format: `date-time` · example: `"2021-01-25T18:22:34.317854Z"`
  - `deleted_at` (`zero-trust-networks-route-hostname-update.response.200.result.deleted_at`; string, optional) — Timestamp of when the resource was deleted. If `null`, the resource has not been deleted.
    - format: `date-time` · example: `"2009-11-10T23:00:00.000000Z"`
  - `hostname` (`zero-trust-networks-route-hostname-update.response.200.result.hostname`; string, optional) — The hostname of the route. Exact routes require a canonical lowercase ASCII/Punycode hostname, without a trailing dot or wildcards. Suffix routes normalize the hostname when it is written.
    - example: `"office-1.local"`
  - `id` (`zero-trust-networks-route-hostname-update.response.200.result.id`; string, optional) — The hostname route ID.
    - format: `uuid` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`
  - `match_type` (`zero-trust-networks-route-hostname-update.response.200.result.match_type`; string, optional) — Whether the route matches only its hostname (`exact`) or also all of its subdomains (`suffix`). Routes created before match types were introduced use `suffix`.
    - one of `"suffix"`, `"exact"` · example: `"suffix"`
  - `tun_type` (`zero-trust-networks-route-hostname-update.response.200.result.tun_type`; string, optional) — The type of tunnel.
    - one of `"cfd_tunnel"`, `"warp_connector"` · example: `"cfd_tunnel"`
  - `tunnel_id` (`zero-trust-networks-route-hostname-update.response.200.result.tunnel_id`; string, optional) — UUID of the tunnel.
    - format: `uuid` · maxLength: `36` · example: `"f70ff985-a4ef-4643-bbbc-4a0ed4fc8415"`
  - `tunnel_name` (`zero-trust-networks-route-hostname-update.response.200.result.tunnel_name`; string, optional) — The name of the tunnel the route points to. Returned only by the list and resolve operations.
    - example: `"api-tunnel"`
- `success` (`zero-trust-networks-route-hostname-update.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Update hostname route response failure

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

- `errors` (`zero-trust-networks-route-hostname-update.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-networks-route-hostname-update.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zero-trust-networks-route-hostname-update.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-networks-route-hostname-update.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/network/routes/hostname/methods/edit/index.md
