---
title: "Update an ingress rule"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update an ingress rule

Path: API Reference › Intel › Sinkholes › Ingresses

`PUT /zones/{zone_id}/intel/sinkholes/{sinkhole_id}/ingresses/{ingress_id}`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/intel/sinkholes/{sinkhole_id}/ingresses/{ingress_id}`

Replaces the specified ingress rule. The sinkhole must belong to the same account as the zone.

Accepted token permissions (at least one required): `Intel Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`sinkhole-config-update-ingress.path.zone_id`; string, required) — The unique identifier for the Cloudflare zone.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `sinkhole_id` (`sinkhole-config-update-ingress.path.sinkhole_id`; string, required) — The unique identifier for the sinkhole.
  - example: `"93defa6e909e464e8c89a85859f36d3c"`
- `ingress_id` (`sinkhole-config-update-ingress.path.ingress_id`; string, required) — The unique identifier for the ingress rule.
  - example: `"de32ae5203724ed08dcc26e971a4d22f"`

## Request body

_Required._

- `cidr` (`sinkhole-config-update-ingress.cidr`; string, required) — The CIDR block for the ingress rule in IPv4 or IPv6 notation (e.g., 192.0.2.0/24). Provide a Cloudflare BYOIP CIDR that your account owns.

## Example request

```json
{
  "cidr": "string"
}
```

## Code samples

### cf CLI

```cf
cf intel sinkholes ingresses update <ingress-id> \
    --sinkhole-id <sinkhole-id> \
    --cidr <cidr>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/zones/$ZONE_ID/intel/sinkholes/$SINKHOLE_ID/ingresses/$INGRESS_ID \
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

const ingress = await client.intel.sinkholes.ingresses.update('de32ae5203724ed08dcc26e971a4d22f', {
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
  sinkhole_id: '93defa6e909e464e8c89a85859f36d3c',
  cidr: 'cidr',
});

console.log(ingress);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
ingress = client.intel.sinkholes.ingresses.update(
    ingress_id="de32ae5203724ed08dcc26e971a4d22f",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
    sinkhole_id="93defa6e909e464e8c89a85859f36d3c",
    cidr="cidr",
)
print(ingress)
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
  ingress, err := client.Intel.Sinkholes.Ingresses.Update(
    context.TODO(),
    "93defa6e909e464e8c89a85859f36d3c",
    "de32ae5203724ed08dcc26e971a4d22f",
    intel.SinkholeIngressUpdateParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      CIDR: cloudflare.F("cidr"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", ingress)
}

```

## Responses

### 200

Successful response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {}
}
```

- `errors` (`sinkhole-config-update-ingress.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`sinkhole-config-update-ingress.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`sinkhole-config-update-ingress.response.200.errors.message`; string, required)
  - `documentation_url` (`sinkhole-config-update-ingress.response.200.errors.documentation_url`; string, optional)
  - `source` (`sinkhole-config-update-ingress.response.200.errors.source`; object, optional)
    - `pointer` (`sinkhole-config-update-ingress.response.200.errors.source.pointer`; string, optional)
- `messages` (`sinkhole-config-update-ingress.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`sinkhole-config-update-ingress.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`sinkhole-config-update-ingress.response.200.messages.message`; string, required)
  - `documentation_url` (`sinkhole-config-update-ingress.response.200.messages.documentation_url`; string, optional)
  - `source` (`sinkhole-config-update-ingress.response.200.messages.source`; object, optional)
    - `pointer` (`sinkhole-config-update-ingress.response.200.messages.source.pointer`; string, optional)
- `success` (`sinkhole-config-update-ingress.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`sinkhole-config-update-ingress.response.200.result`; object, optional)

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

- `errors` (`sinkhole-config-update-ingress.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`sinkhole-config-update-ingress.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`sinkhole-config-update-ingress.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`sinkhole-config-update-ingress.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/intel/sinkholes/ingresses/methods/update/index.md
