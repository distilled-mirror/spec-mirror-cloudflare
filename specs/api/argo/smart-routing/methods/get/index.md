---
title: "Get Argo Smart Routing setting"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Argo Smart Routing setting

Path: API Reference › Argo › Smart Routing

`GET /zones/{zone_id}/argo/smart_routing`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/argo/smart_routing`

Retrieves the value of Argo Smart Routing enablement setting.

Accepted token permissions (at least one required): `Workers Metadata Read-Only`, `Workers Editor`, `Workers Content Read-Only`, `Workers Admin`, `Zone Settings Write`, `Zone Settings Read`, `Workers Routes Write`, `Workers Routes Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`argo-smart-routing-get-argo-smart-routing-setting.path.zone_id`; string, required) — Specifies the zone associated with the API call.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf argo smart-routing get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/argo/smart_routing \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const smartRouting = await client.argo.smartRouting.get({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(smartRouting.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
smart_routing = client.argo.smart_routing.get(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(smart_routing.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/argo"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  smartRouting, err := client.Argo.SmartRouting.Get(context.TODO(), argo.SmartRoutingGetParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", smartRouting.ID)
}

```

### Terraform

```terraform
resource "cloudflare_argo_smart_routing" "example_argo_smart_routing" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
  value = "on"
}

# Import an existing cloudflare_argo_smart_routing:
# terraform import cloudflare_argo_smart_routing.example '<zone_id>'

data "cloudflare_argo_smart_routing" "example_argo_smart_routing" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

Get Argo Smart Routing enablement setting response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "editable": true,
    "id": "string",
    "modified_on": "2019-08-24T14:15:22Z",
    "value": "on"
  },
  "success": true
}
```

- `errors` (`argo-smart-routing-get-argo-smart-routing-setting.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`argo-smart-routing-get-argo-smart-routing-setting.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`argo-smart-routing-get-argo-smart-routing-setting.response.200.errors.message`; string, required)
- `messages` (`argo-smart-routing-get-argo-smart-routing-setting.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`argo-smart-routing-get-argo-smart-routing-setting.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`argo-smart-routing-get-argo-smart-routing-setting.response.200.messages.message`; string, required)
- `result` (`argo-smart-routing-get-argo-smart-routing-setting.response.200.result`; object, required)
  - `editable` (`argo-smart-routing-get-argo-smart-routing-setting.response.200.result.editable`; boolean, required) — Specifies if the setting is editable.
  - `id` (`argo-smart-routing-get-argo-smart-routing-setting.response.200.result.id`; string, required) — Specifies the identifier of the Argo Smart Routing setting.
  - `value` (`argo-smart-routing-get-argo-smart-routing-setting.response.200.result.value`; string, required) — Specifies the enablement value of Argo Smart Routing.
    - one of `"on"`, `"off"` · example: `"on"`
  - `modified_on` (`argo-smart-routing-get-argo-smart-routing-setting.response.200.result.modified_on`; string, optional) — Specifies the time when the setting was last modified.
    - format: `date-time`
- `success` (`argo-smart-routing-get-argo-smart-routing-setting.response.200.success`; boolean, required) — Describes a successful API response.
  - one of `true` · example: `true`

### 4XX

Get Argo Smart Routing enablement setting failure.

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

- `errors` (`argo-smart-routing-get-argo-smart-routing-setting.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`argo-smart-routing-get-argo-smart-routing-setting.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`argo-smart-routing-get-argo-smart-routing-setting.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`argo-smart-routing-get-argo-smart-routing-setting.response.4XX.success`; boolean, required) — Describes a failed API response.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/argo/smart-routing/methods/get/index.md
