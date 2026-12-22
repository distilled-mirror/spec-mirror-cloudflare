---
title: "Create an ingress rule"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create an ingress rule

Path: API Reference › Intel › Sinkholes › Ingresses

`POST /zones/{zone_id}/intel/sinkholes/{sinkhole_id}/ingresses`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/intel/sinkholes/{sinkhole_id}/ingresses`

Create a new ingress rule for the specified sinkhole. The CIDR block must be a Cloudflare BYOIP associated with your account. The zone_id must be a zone with the ability to create Spectrum Apps. The sinkhole must belong to the same account as the zone.

Accepted token permissions (at least one required): `Intel Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`sinkhole-config-create-ingress.path.zone_id`; string, required) — The unique identifier for the Cloudflare zone.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `sinkhole_id` (`sinkhole-config-create-ingress.path.sinkhole_id`; string, required) — The unique identifier for the sinkhole.
  - example: `"93defa6e909e464e8c89a85859f36d3c"`

## Request body

_Required._

- `cidr` (`sinkhole-config-create-ingress.cidr`; string, required) — The CIDR block for the ingress rule in IPv4 or IPv6 notation (e.g., 192.0.2.0/24). Provide a Cloudflare BYOIP CIDR that your account owns.

## Example request

```json
{
  "cidr": "string"
}
```

## Code samples

### cf CLI

```cf
cf intel sinkholes ingresses create <sinkhole-id> \
    --cidr <cidr>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/zones/$ZONE_ID/intel/sinkholes/$SINKHOLE_ID/ingresses \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"cidr":"<cidr>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const ingress = await client.intel.sinkholes.ingresses.create('93defa6e909e464e8c89a85859f36d3c', {
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  cidr: 'cidr',
});

console.log(ingress.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
ingress = client.intel.sinkholes.ingresses.create(
    sinkhole_id="93defa6e909e464e8c89a85859f36d3c",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    cidr="cidr",
)
print(ingress.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/intel"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIKey("144c9defac04969c7bfad8efaa8ea194"),
    option.WithAPIEmail("user@example.com"),
  )
  ingress, err := client.Intel.Sinkholes.Ingresses.New(
    context.TODO(),
    "93defa6e909e464e8c89a85859f36d3c",
    intel.SinkholeIngressNewParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      CIDR: cloudflare.F("cidr"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", ingress.ID)
}

```

## Responses

### 201

Ingress created.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "cidr": "192.0.2.0/24",
    "created_on": "2023-06-01T10:00:00Z",
    "id": "de32ae5203724ed08dcc26e971a4d22f",
    "modified_on": "2023-06-15T14:30:00Z",
    "sinkhole_id": "93defa6e909e464e8c89a85859f36d3c",
    "zone_tag": "4c961e9d94f40aa922775483b9ee18cf"
  }
}
```

Headers:

- `Location` (`sinkhole-config-create-ingress.response.201.header.Location`; string, optional) — URI of the created ingress.

Body:

- `errors` (`sinkhole-config-create-ingress.response.201.errors`; array of object, required)
  - example: `[]`
  - `code` (`sinkhole-config-create-ingress.response.201.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`sinkhole-config-create-ingress.response.201.errors.message`; string, required)
  - `documentation_url` (`sinkhole-config-create-ingress.response.201.errors.documentation_url`; string, optional)
  - `source` (`sinkhole-config-create-ingress.response.201.errors.source`; object, optional)
    - `pointer` (`sinkhole-config-create-ingress.response.201.errors.source.pointer`; string, optional)
- `messages` (`sinkhole-config-create-ingress.response.201.messages`; array of object, required)
  - example: `[]`
  - `code` (`sinkhole-config-create-ingress.response.201.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`sinkhole-config-create-ingress.response.201.messages.message`; string, required)
  - `documentation_url` (`sinkhole-config-create-ingress.response.201.messages.documentation_url`; string, optional)
  - `source` (`sinkhole-config-create-ingress.response.201.messages.source`; object, optional)
    - `pointer` (`sinkhole-config-create-ingress.response.201.messages.source.pointer`; string, optional)
- `success` (`sinkhole-config-create-ingress.response.201.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`sinkhole-config-create-ingress.response.201.result`; object, optional)
  - example: `{"cidr":"192.0.2.0/24","created_on":"2023-06-01T10:00:00Z","id":"de32ae5203724ed08dcc26e971a4d22f","modified_on":"2023-06-15T14:30:00Z","sinkhole_id":"93defa6e909e464e8c89a85859f36d3c","zone_tag":"4c961e9d94f40aa922775483b9ee18cf"}`
  - `cidr` (`sinkhole-config-create-ingress.response.201.result.cidr`; string, optional) — The CIDR block for the ingress rule.
  - `created_on` (`sinkhole-config-create-ingress.response.201.result.created_on`; string, optional) — The date and time when the ingress rule was created.
    - format: `date-time`
  - `id` (`sinkhole-config-create-ingress.response.201.result.id`; string, optional) — The unique identifier for the ingress rule.
  - `modified_on` (`sinkhole-config-create-ingress.response.201.result.modified_on`; string, optional) — The date and time when the ingress rule was last modified.
    - format: `date-time`
  - `sinkhole_id` (`sinkhole-config-create-ingress.response.201.result.sinkhole_id`; string, optional) — The sinkhole this ingress rule belongs to.
  - `zone_tag` (`sinkhole-config-create-ingress.response.201.result.zone_tag`; string, optional) — The zone tag associated with this ingress rule.

### 4XX

Error response.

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

- `errors` (`sinkhole-config-create-ingress.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`sinkhole-config-create-ingress.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`sinkhole-config-create-ingress.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`sinkhole-config-create-ingress.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/intel/sinkholes/ingresses/methods/create/index.md
