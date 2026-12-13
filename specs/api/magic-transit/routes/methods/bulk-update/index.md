---
title: "Update Many Routes"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Many Routes

Path: API Reference › Magic Transit › Routes

`PUT /accounts/{account_id}/magic/routes`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/routes`

Update multiple Magic static routes. Use `?validate_only=true` as an optional query parameter to run validation only without persisting changes. Only fields for a route that need to be changed need be provided.

Accepted token permissions (at least one required): `Magic WAN Write`, `Magic Transit Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`magic-static-routes-update-many-routes.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `routes` (`magic-static-routes-update-many-routes.routes`; array of unknown, required)
  - `nexthop` (`magic-static-routes-update-many-routes.routes.nexthop`; string, required) — The next-hop IP Address for the static route.
    - example: `"203.0.113.1"`
  - `prefix` (`magic-static-routes-update-many-routes.routes.prefix`; string, required) — IP Prefix in Classless Inter-Domain Routing format.
    - example: `"192.0.2.0/24"`
  - `priority` (`magic-static-routes-update-many-routes.routes.priority`; integer, required) — Priority of the static route.
  - `description` (`magic-static-routes-update-many-routes.routes.description`; string, optional) — An optional human provided description of the static route.
    - example: `"New route for new prefix 203.0.113.1"`
  - `scope` (`magic-static-routes-update-many-routes.routes.scope`; object, optional) — Used only for ECMP routes.
    - `colo_names` (`magic-static-routes-update-many-routes.routes.scope.colo_names`; array of string, optional) — List of colo names for the ECMP scope.
    - `colo_regions` (`magic-static-routes-update-many-routes.routes.scope.colo_regions`; array of string, optional) — List of colo regions for the ECMP scope.
  - `weight` (`magic-static-routes-update-many-routes.routes.weight`; integer, optional) — Optional weight of the ECMP scope - if provided.

## Example request

```json
{
  "routes": [
    {
      "description": "New route for new prefix 203.0.113.1",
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
  ]
}
```

## Code samples

### cf CLI

```cf
cf magic-transit routes bulk-update \
    --routes <routes>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/routes \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"routes":[{"id":"023e105f4ecef8ad9ca31a8372d0c353","nexthop":"203.0.113.1","prefix":"192.0.2.0/24","priority":0}]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.magicTransit.routes.bulkUpdate({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  routes: [
    {
      id: '023e105f4ecef8ad9ca31a8372d0c353',
      nexthop: '203.0.113.1',
      prefix: '192.0.2.0/24',
      priority: 0,
    },
  ],
});

console.log(response.modified);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.magic_transit.routes.bulk_update(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    routes=[{
        "id": "023e105f4ecef8ad9ca31a8372d0c353",
        "nexthop": "203.0.113.1",
        "prefix": "192.0.2.0/24",
        "priority": 0,
    }],
)
print(response.modified)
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
  response, err := client.MagicTransit.Routes.BulkUpdate(context.TODO(), magic_transit.RouteBulkUpdateParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Routes: cloudflare.F([]magic_transit.RouteBulkUpdateParamsRoute{magic_transit.RouteBulkUpdateParamsRoute{
      ID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Nexthop: cloudflare.F("203.0.113.1"),
      Prefix: cloudflare.F("192.0.2.0/24"),
      Priority: cloudflare.F(int64(0)),
    }}),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Modified)
}

```

## Responses

### 200

Update Many Routes response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "modified": true,
    "modified_routes": [
      {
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
    ]
  },
  "success": true
}
```

- `errors` (`magic-static-routes-update-many-routes.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`magic-static-routes-update-many-routes.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-static-routes-update-many-routes.response.200.errors.message`; string, required)
- `messages` (`magic-static-routes-update-many-routes.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`magic-static-routes-update-many-routes.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-static-routes-update-many-routes.response.200.messages.message`; string, required)
- `result` (`magic-static-routes-update-many-routes.response.200.result`; object, required)
  - `modified` (`magic-static-routes-update-many-routes.response.200.result.modified`; boolean, optional)
    - example: `true`
  - `modified_routes` (`magic-static-routes-update-many-routes.response.200.result.modified_routes`; array of object, optional)
    - `id` (`magic-static-routes-update-many-routes.response.200.result.modified_routes.id`; string, required) — Identifier
      - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `nexthop` (`magic-static-routes-update-many-routes.response.200.result.modified_routes.nexthop`; string, required) — The next-hop IP Address for the static route.
      - example: `"203.0.113.1"`
    - `prefix` (`magic-static-routes-update-many-routes.response.200.result.modified_routes.prefix`; string, required) — IP Prefix in Classless Inter-Domain Routing format.
      - example: `"192.0.2.0/24"`
    - `priority` (`magic-static-routes-update-many-routes.response.200.result.modified_routes.priority`; integer, required) — Priority of the static route.
    - `created_on` (`magic-static-routes-update-many-routes.response.200.result.modified_routes.created_on`; string, optional) — When the route was created.
      - format: `date-time` · example: `"2017-06-14T00:00:00Z"`
    - `description` (`magic-static-routes-update-many-routes.response.200.result.modified_routes.description`; string, optional) — An optional human provided description of the static route.
      - example: `"New route for new prefix 203.0.113.1"`
    - `modified_on` (`magic-static-routes-update-many-routes.response.200.result.modified_routes.modified_on`; string, optional) — When the route was last modified.
      - format: `date-time` · example: `"2017-06-14T05:20:00Z"`
    - `scope` (`magic-static-routes-update-many-routes.response.200.result.modified_routes.scope`; object, optional) — Used only for ECMP routes.
      - `colo_names` (`magic-static-routes-update-many-routes.response.200.result.modified_routes.scope.colo_names`; array of string, optional) — List of colo names for the ECMP scope.
      - `colo_regions` (`magic-static-routes-update-many-routes.response.200.result.modified_routes.scope.colo_regions`; array of string, optional) — List of colo regions for the ECMP scope.
    - `weight` (`magic-static-routes-update-many-routes.response.200.result.modified_routes.weight`; integer, optional) — Optional weight of the ECMP scope - if provided.
- `success` (`magic-static-routes-update-many-routes.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Update Many Routes response failure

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

- `errors` (`magic-static-routes-update-many-routes.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`magic-static-routes-update-many-routes.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`magic-static-routes-update-many-routes.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`magic-static-routes-update-many-routes.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/routes/methods/bulk-update/index.md
