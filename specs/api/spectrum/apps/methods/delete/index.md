---
title: "Delete Spectrum application"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Spectrum application

Path: API Reference › Spectrum › Apps

`DELETE /zones/{zone_id}/spectrum/apps/{app_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/spectrum/apps/{app_id}`

Deletes a previously existing application.

Accepted token permissions (at least one required): `Zone Settings Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `app_id` (`spectrum-applications-delete-spectrum-application.path.app_id`; string, required) — App identifier.
  - maxLength: `32`
- `zone_id` (`spectrum-applications-delete-spectrum-application.path.zone_id`; string, required) — Zone identifier.
  - maxLength: `32`

## Code samples

### cf CLI

```cf
cf spectrum apps delete <app-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/zones/$ZONE_ID/spectrum/apps/$APP_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const app = await client.spectrum.apps.delete('023e105f4ecef8ad9ca31a8372d0c353', {
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(app.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
app = client.spectrum.apps.delete(
    app_id="023e105f4ecef8ad9ca31a8372d0c353",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(app.id)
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
  app, err := client.Spectrum.Apps.Delete(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    spectrum.AppDeleteParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", app.ID)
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

Delete Spectrum application response.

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

- `errors` (`spectrum-applications-delete-spectrum-application.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`spectrum-applications-delete-spectrum-application.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`spectrum-applications-delete-spectrum-application.response.200.errors.message`; string, required)
  - `documentation_url` (`spectrum-applications-delete-spectrum-application.response.200.errors.documentation_url`; string, optional)
  - `source` (`spectrum-applications-delete-spectrum-application.response.200.errors.source`; object, optional)
    - `pointer` (`spectrum-applications-delete-spectrum-application.response.200.errors.source.pointer`; string, optional)
- `messages` (`spectrum-applications-delete-spectrum-application.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`spectrum-applications-delete-spectrum-application.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`spectrum-applications-delete-spectrum-application.response.200.messages.message`; string, required)
  - `documentation_url` (`spectrum-applications-delete-spectrum-application.response.200.messages.documentation_url`; string, optional)
  - `source` (`spectrum-applications-delete-spectrum-application.response.200.messages.source`; object, optional)
    - `pointer` (`spectrum-applications-delete-spectrum-application.response.200.messages.source.pointer`; string, optional)
- `success` (`spectrum-applications-delete-spectrum-application.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`spectrum-applications-delete-spectrum-application.response.200.result`; object, optional, nullable)
  - `id` (`spectrum-applications-delete-spectrum-application.response.200.result.id`; string, required) — Identifier.
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

### 4XX

Delete Spectrum application response failure.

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

- `errors` (`spectrum-applications-delete-spectrum-application.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`spectrum-applications-delete-spectrum-application.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`spectrum-applications-delete-spectrum-application.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`spectrum-applications-delete-spectrum-application.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/spectrum/apps/methods/delete/index.md
