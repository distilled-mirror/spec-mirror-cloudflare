---
title: "Delete Worker Route"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Worker Route

Path: API Reference › Workers › Routes

`DELETE /zones/{zone_id}/workers/routes/{route_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/workers/routes/{route_id}`

Deletes a Worker route.

Accepted token permissions (at least one required): `Workers Routes Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `route_id` (`worker-routes-delete-route.path.route_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `zone_id` (`worker-routes-delete-route.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/zones/$ZONE_ID/workers/routes/$ROUTE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const route = await client.workers.routes.delete('023e105f4ecef8ad9ca31a8372d0c353', {
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(route.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
route = client.workers.routes.delete(
    route_id="023e105f4ecef8ad9ca31a8372d0c353",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(route.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/workers"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  route, err := client.Workers.Routes.Delete(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    workers.RouteDeleteParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", route.ID)
}

```

### Terraform

```terraform
resource "cloudflare_workers_route" "example_workers_route" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  pattern = "example.com/*"
  script = "my-workers-script"
}

# Import an existing cloudflare_workers_route:
# terraform import cloudflare_workers_route.example '<zone_id>/<route_id>'
```

## Responses

### 200

Delete Route response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "023e105f4ecef8ad9ca31a8372d0c353"
  }
}
```

- `errors` (`worker-routes-delete-route.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`worker-routes-delete-route.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`worker-routes-delete-route.response.200.errors.message`; string, required)
  - `documentation_url` (`worker-routes-delete-route.response.200.errors.documentation_url`; string, optional)
  - `source` (`worker-routes-delete-route.response.200.errors.source`; object, optional)
    - `pointer` (`worker-routes-delete-route.response.200.errors.source.pointer`; string, optional)
- `messages` (`worker-routes-delete-route.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`worker-routes-delete-route.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`worker-routes-delete-route.response.200.messages.message`; string, required)
  - `documentation_url` (`worker-routes-delete-route.response.200.messages.documentation_url`; string, optional)
  - `source` (`worker-routes-delete-route.response.200.messages.source`; object, optional)
    - `pointer` (`worker-routes-delete-route.response.200.messages.source.pointer`; string, optional)
- `success` (`worker-routes-delete-route.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`worker-routes-delete-route.response.200.result`; object, required)
  - `id` (`worker-routes-delete-route.response.200.result.id`; string, optional) — Identifier.
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

### 4XX

Delete Route response failure.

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

- `errors` (`worker-routes-delete-route.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`worker-routes-delete-route.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`worker-routes-delete-route.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`worker-routes-delete-route.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers/routes/methods/delete/index.md
