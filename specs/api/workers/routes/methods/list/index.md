---
title: "List Worker Routes"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Worker Routes

Path: API Reference › Workers › Routes

`GET /zones/{zone_id}/workers/routes`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/workers/routes`

Returns Worker routes for a zone.

Accepted token permissions (at least one required): `Workers Metadata Read-Only`, `Workers Routes Write`, `Workers Routes Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`worker-routes-list-routes.path.zone_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/workers/routes \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const routeListResponse of client.workers.routes.list({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(routeListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.workers.routes.list(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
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
  "github.com/cloudflare/cloudflare-go/workers"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Workers.Routes.List(context.TODO(), workers.RouteListParams{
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
data "cloudflare_workers_routes" "example_workers_routes" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

List Routes response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "id": "023e105f4ecef8ad9ca31a8372d0c353",
      "pattern": "example.com/*",
      "script": "my-workers-script"
    }
  ]
}
```

- `errors` (`worker-routes-list-routes.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`worker-routes-list-routes.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`worker-routes-list-routes.response.200.errors.message`; string, required)
  - `documentation_url` (`worker-routes-list-routes.response.200.errors.documentation_url`; string, optional)
  - `source` (`worker-routes-list-routes.response.200.errors.source`; object, optional)
    - `pointer` (`worker-routes-list-routes.response.200.errors.source.pointer`; string, optional)
- `messages` (`worker-routes-list-routes.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`worker-routes-list-routes.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`worker-routes-list-routes.response.200.messages.message`; string, required)
  - `documentation_url` (`worker-routes-list-routes.response.200.messages.documentation_url`; string, optional)
  - `source` (`worker-routes-list-routes.response.200.messages.source`; object, optional)
    - `pointer` (`worker-routes-list-routes.response.200.messages.source.pointer`; string, optional)
- `success` (`worker-routes-list-routes.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`worker-routes-list-routes.response.200.result`; array of object, required)
  - `id` (`worker-routes-list-routes.response.200.result.id`; string, required) — Identifier.
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `pattern` (`worker-routes-list-routes.response.200.result.pattern`; string, required) — Pattern to match incoming requests against. [Learn more](https://developers.cloudflare.com/workers/configuration/routing/routes/#matching-behavior).
    - example: `"example.com/*"`
  - `script` (`worker-routes-list-routes.response.200.result.script`; string, optional) — Name of the script to run if the route matches.
    - example: `"my-workers-script"`

### 4XX

List Routes response failure.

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

- `errors` (`worker-routes-list-routes.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`worker-routes-list-routes.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`worker-routes-list-routes.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`worker-routes-list-routes.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers/routes/methods/list/index.md
