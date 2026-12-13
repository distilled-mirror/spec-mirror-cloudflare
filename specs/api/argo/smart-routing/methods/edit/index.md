---
title: "Patch Argo Smart Routing setting"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Patch Argo Smart Routing setting

Path: API Reference › Argo › Smart Routing

`PATCH /zones/{zone_id}/argo/smart_routing`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/argo/smart_routing`

Configures the value of the Argo Smart Routing enablement setting.

Accepted token permissions (at least one required): `Zone Settings Write`, `Workers Routes Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`argo-smart-routing-patch-argo-smart-routing-setting.path.zone_id`; string, required) — Specifies the zone associated with the API call.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `value` (`argo-smart-routing-patch-argo-smart-routing-setting.value`; string, required) — Specifies the enablement value of Argo Smart Routing.
  - one of `"on"`, `"off"` · example: `"on"`

## Example request

```json
{
  "value": "on"
}
```

## Code samples

### cf CLI

```cf
cf argo smart-routing edit \
    --value <value>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/zones/$ZONE_ID/argo/smart_routing \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"value":"on"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.argo.smartRouting.edit({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  value: 'on',
});

console.log(response.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.argo.smart_routing.edit(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    value="on",
)
print(response.id)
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
  response, err := client.Argo.SmartRouting.Edit(context.TODO(), argo.SmartRoutingEditParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Value: cloudflare.F(argo.SmartRoutingEditParamsValueOn),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ID)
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
```

## Responses

### 200

Patch Argo Smart Routing enablement setting response.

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

- `errors` (`argo-smart-routing-patch-argo-smart-routing-setting.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`argo-smart-routing-patch-argo-smart-routing-setting.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`argo-smart-routing-patch-argo-smart-routing-setting.response.200.errors.message`; string, required)
- `messages` (`argo-smart-routing-patch-argo-smart-routing-setting.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`argo-smart-routing-patch-argo-smart-routing-setting.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`argo-smart-routing-patch-argo-smart-routing-setting.response.200.messages.message`; string, required)
- `result` (`argo-smart-routing-patch-argo-smart-routing-setting.response.200.result`; object, required)
  - `editable` (`argo-smart-routing-patch-argo-smart-routing-setting.response.200.result.editable`; boolean, required) — Specifies if the setting is editable.
  - `id` (`argo-smart-routing-patch-argo-smart-routing-setting.response.200.result.id`; string, required) — Specifies the identifier of the Argo Smart Routing setting.
  - `value` (`argo-smart-routing-patch-argo-smart-routing-setting.response.200.result.value`; string, required) — Specifies the enablement value of Argo Smart Routing.
    - one of `"on"`, `"off"` · example: `"on"`
  - `modified_on` (`argo-smart-routing-patch-argo-smart-routing-setting.response.200.result.modified_on`; string, optional) — Specifies the time when the setting was last modified.
    - format: `date-time`
- `success` (`argo-smart-routing-patch-argo-smart-routing-setting.response.200.success`; boolean, required) — Describes a successful API response.
  - one of `true` · example: `true`

### 4XX

Patch Argo Smart Routing enablement setting failure.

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

- `errors` (`argo-smart-routing-patch-argo-smart-routing-setting.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`argo-smart-routing-patch-argo-smart-routing-setting.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`argo-smart-routing-patch-argo-smart-routing-setting.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`argo-smart-routing-patch-argo-smart-routing-setting.response.4XX.success`; boolean, required) — Describes a failed API response.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/argo/smart-routing/methods/edit/index.md
