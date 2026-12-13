---
title: "List Spectrum application protocols"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Spectrum application protocols

Path: API Reference › Spectrum › Protocols

`GET /zones/{zone_id}/spectrum/protocols`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/spectrum/protocols`

Retrieves a list of Spectrum application protocols available for a zone.

Accepted token permissions (at least one required): `Zone Settings Write`, `Zone Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`spectrum-applications-list-spectrum-application-protocols.path.zone_id`; string, required) — Zone identifier.
  - maxLength: `32`

## Code samples

### cf CLI

```cf
cf spectrum protocols list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/spectrum/protocols \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const protocolListResponse of client.spectrum.protocols.list({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(protocolListResponse.description);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.spectrum.protocols.list(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.description)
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
  page, err := client.Spectrum.Protocols.List(context.TODO(), spectrum.ProtocolListParams{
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
data "cloudflare_spectrum_protocols" "example_spectrum_protocols" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

List Spectrum application protocols response.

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
      "description": "Minecraft Game Server",
      "name": "Minecraft",
      "ports": [
        25565
      ],
      "transport": "tcp"
    }
  ]
}
```

- `errors` (`spectrum-applications-list-spectrum-application-protocols.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`spectrum-applications-list-spectrum-application-protocols.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`spectrum-applications-list-spectrum-application-protocols.response.200.errors.message`; string, required)
  - `documentation_url` (`spectrum-applications-list-spectrum-application-protocols.response.200.errors.documentation_url`; string, optional)
  - `source` (`spectrum-applications-list-spectrum-application-protocols.response.200.errors.source`; object, optional)
    - `pointer` (`spectrum-applications-list-spectrum-application-protocols.response.200.errors.source.pointer`; string, optional)
- `messages` (`spectrum-applications-list-spectrum-application-protocols.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`spectrum-applications-list-spectrum-application-protocols.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`spectrum-applications-list-spectrum-application-protocols.response.200.messages.message`; string, required)
  - `documentation_url` (`spectrum-applications-list-spectrum-application-protocols.response.200.messages.documentation_url`; string, optional)
  - `source` (`spectrum-applications-list-spectrum-application-protocols.response.200.messages.source`; object, optional)
    - `pointer` (`spectrum-applications-list-spectrum-application-protocols.response.200.messages.source.pointer`; string, optional)
- `success` (`spectrum-applications-list-spectrum-application-protocols.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`spectrum-applications-list-spectrum-application-protocols.response.200.result_info`; object, optional)
  - `count` (`spectrum-applications-list-spectrum-application-protocols.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`spectrum-applications-list-spectrum-application-protocols.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`spectrum-applications-list-spectrum-application-protocols.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`spectrum-applications-list-spectrum-application-protocols.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`spectrum-applications-list-spectrum-application-protocols.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`spectrum-applications-list-spectrum-application-protocols.response.200.result`; array of object, optional)
  - `description` (`spectrum-applications-list-spectrum-application-protocols.response.200.result.description`; string, required) — The full name of the application protocol.
    - example: `"Minecraft Game Server"`
  - `name` (`spectrum-applications-list-spectrum-application-protocols.response.200.result.name`; string, required) — The short name of the application protocol.
    - example: `"Minecraft"`
  - `ports` (`spectrum-applications-list-spectrum-application-protocols.response.200.result.ports`; array of integer, required) — The available listening ports for the given protocol.
    - maximum: `65535` · minimum: `1` · example: `[25565]`
  - `transport` (`spectrum-applications-list-spectrum-application-protocols.response.200.result.transport`; string, required) — The transport layer protocol used by the application protocol
    - example: `"tcp"`

### 4XX

List Spectrum application protocols response failure.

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

- `errors` (`spectrum-applications-list-spectrum-application-protocols.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`spectrum-applications-list-spectrum-application-protocols.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`spectrum-applications-list-spectrum-application-protocols.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`spectrum-applications-list-spectrum-application-protocols.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/spectrum/protocols/methods/list/index.md
