---
title: "Route Details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Route Details

Path: API Reference › Magic Transit › Routes

`GET /accounts/{account_id}/magic/routes/{route_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/routes/{route_id}`

Get a specific Magic static route.

Accepted token permissions (at least one required): `Magic WAN Write`, `Magic WAN Read`, `Magic Transit Read`, `Magic Transit Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `route_id` (`magic-static-routes-route-details.path.route_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `account_id` (`magic-static-routes-route-details.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf magic-transit routes get <route-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/routes/$ROUTE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const route = await client.magicTransit.routes.get('023e105f4ecef8ad9ca31a8372d0c353', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(route.route);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
route = client.magic_transit.routes.get(
    route_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(route.route)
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
  route, err := client.MagicTransit.Routes.Get(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    magic_transit.RouteGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", route.Route)
}

```

### Terraform

```terraform
resource "cloudflare_magic_wan_static_route" "example_magic_wan_static_route" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  nexthop = "203.0.113.1"
  prefix = "192.0.2.0/24"
  priority = 0
  description = "New route for new prefix 203.0.113.1"
  scope = {
    colo_names = ["den01"]
    colo_regions = ["APAC"]
  }
  weight = 0
}

# Import an existing cloudflare_magic_wan_static_route:
# terraform import cloudflare_magic_wan_static_route.example '<account_id>/<route_id>'

data "cloudflare_magic_wan_static_route" "example_magic_wan_static_route" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  route_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

Route Details response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "route": {
      "created_on": "2017-06-14T00:00:00Z",
      "description": "New route for new prefix 203.0.113.1",
      "id": "023e105f4ecef8ad9ca31a8372d0c353",
      "modified_on": "2017-06-14T05:20:00Z",
      "nexthop": "203.0.113.1",
      "prefix": "192.0.2.0/24",
      "priority": 0,
      "scope": {
        "colo_names": [
          "den01"
        ],
        "colo_regions": [
          "APAC"
        ]
      },
      "weight": 0
    }
  },
  "success": true
}
```

- `errors` (`magic-static-routes-route-details.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`magic-static-routes-route-details.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-static-routes-route-details.response.200.errors.message`; string, required)
- `messages` (`magic-static-routes-route-details.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`magic-static-routes-route-details.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-static-routes-route-details.response.200.messages.message`; string, required)
- `result` (`magic-static-routes-route-details.response.200.result`; object, required)
  - `route` (`magic-static-routes-route-details.response.200.result.route`; object, optional)
    - `id` (`magic-static-routes-route-details.response.200.result.route.id`; string, required) — Identifier
      - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `nexthop` (`magic-static-routes-route-details.response.200.result.route.nexthop`; string, required) — The next-hop IP Address for the static route.
      - example: `"203.0.113.1"`
    - `prefix` (`magic-static-routes-route-details.response.200.result.route.prefix`; string, required) — IP Prefix in Classless Inter-Domain Routing format.
      - example: `"192.0.2.0/24"`
    - `priority` (`magic-static-routes-route-details.response.200.result.route.priority`; integer, required) — Priority of the static route.
    - `created_on` (`magic-static-routes-route-details.response.200.result.route.created_on`; string, optional) — When the route was created.
      - format: `date-time` · example: `"2017-06-14T00:00:00Z"`
    - `description` (`magic-static-routes-route-details.response.200.result.route.description`; string, optional) — An optional human provided description of the static route.
      - example: `"New route for new prefix 203.0.113.1"`
    - `modified_on` (`magic-static-routes-route-details.response.200.result.route.modified_on`; string, optional) — When the route was last modified.
      - format: `date-time` · example: `"2017-06-14T05:20:00Z"`
    - `scope` (`magic-static-routes-route-details.response.200.result.route.scope`; object, optional) — Used only for ECMP routes.
      - `colo_names` (`magic-static-routes-route-details.response.200.result.route.scope.colo_names`; array of string, optional) — List of colo names for the ECMP scope.
      - `colo_regions` (`magic-static-routes-route-details.response.200.result.route.scope.colo_regions`; array of string, optional) — List of colo regions for the ECMP scope.
    - `weight` (`magic-static-routes-route-details.response.200.result.route.weight`; integer, optional) — Optional weight of the ECMP scope - if provided.
- `success` (`magic-static-routes-route-details.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Route Details response failure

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

- `errors` (`magic-static-routes-route-details.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`magic-static-routes-route-details.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`magic-static-routes-route-details.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`magic-static-routes-route-details.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/routes/methods/get/index.md
