---
title: "Create CF1 Site Ramps"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create CF1 Site Ramps

Path: API Reference › Magic Transit › CF1 Sites › Ramps

`POST /accounts/{account_id}/magic/cf1_sites/{cf1_site_id}/ramps`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/cf1_sites/{cf1_site_id}/ramps`

Creates ramps (network connections) for a CF1 Site.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`magic-cf1-sites-create-cf1-site-ramps.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `cf1_site_id` (`magic-cf1-sites-create-cf1-site-ramps.path.cf1_site_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `type` (`magic-cf1-sites-create-cf1-site-ramps.type`; string, required) — The type of network connection (ramp) linking a CF1 Site to Cloudflare's network.
  - one of `"gre"`, `"gre_interconnect"`, `"mpls_interconnect"`, `"mconn"`, `"ipsec"`

## Example request

```json
[
  {
    "type": "gre"
  }
]
```

## Code samples

### cf CLI

```cf
cf magic-transit cf1-sites ramps create <cf1-site-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/cf1_sites/$CF1_SITE_ID/ramps \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '[{"source_ramp_id":"023e105f4ecef8ad9ca31a8372d0c353","type":"gre"}]'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const ramp of client.magicTransit.cf1Sites.ramps.create(
  '023e105f4ecef8ad9ca31a8372d0c353',
  {
    account_id: '023e105f4ecef8ad9ca31a8372d0c353',
    body: [{ source_ramp_id: '023e105f4ecef8ad9ca31a8372d0c353', type: 'gre' }],
  },
)) {
  console.log(ramp.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.magic_transit.cf1_sites.ramps.create(
    cf1_site_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    body=[{
        "source_ramp_id": "023e105f4ecef8ad9ca31a8372d0c353",
        "type": "gre",
    }],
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
  "github.com/cloudflare/cloudflare-go/magic_transit"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.MagicTransit.Cf1Sites.Ramps.New(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    magic_transit.Cf1SiteRampNewParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Body: []magic_transit.Cf1SiteRampNewParamsBody{magic_transit.Cf1SiteRampNewParamsBody{
        SourceRampID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
        Type: cloudflare.F(magic_transit.RampTypeGRE),
      }},
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Create CF1 Site Ramps response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "created_on": "2019-08-24T14:15:22Z",
      "description": "Primary CF GRE tunnel",
      "gre": {
        "managed_by": "string"
      },
      "gre_interconnect": {
        "managed_by": "string"
      },
      "id": "023e105f4ecef8ad9ca31a8372d0c353",
      "ipsec": {
        "managed_by": "string"
      },
      "mconn": {
        "managed_by": "string"
      },
      "modified_on": "2019-08-24T14:15:22Z",
      "mpls_interconnect": {
        "managed_by": "string"
      },
      "name": "primary_gre_ramp",
      "type": "gre"
    }
  ],
  "success": true
}
```

- `errors` (`magic-cf1-sites-create-cf1-site-ramps.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`magic-cf1-sites-create-cf1-site-ramps.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-cf1-sites-create-cf1-site-ramps.response.200.errors.message`; string, required)
- `messages` (`magic-cf1-sites-create-cf1-site-ramps.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`magic-cf1-sites-create-cf1-site-ramps.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-cf1-sites-create-cf1-site-ramps.response.200.messages.message`; string, required)
- `result` (`magic-cf1-sites-create-cf1-site-ramps.response.200.result`; array of magic\_cf1\_site\_ramp, required)
  - `created_on` (`magic-cf1-sites-create-cf1-site-ramps.response.200.result.created_on`; string, required)
    - format: `date-time`
  - `id` (`magic-cf1-sites-create-cf1-site-ramps.response.200.result.id`; string, required) — Identifier
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `modified_on` (`magic-cf1-sites-create-cf1-site-ramps.response.200.result.modified_on`; string, required)
    - format: `date-time`
  - `name` (`magic-cf1-sites-create-cf1-site-ramps.response.200.result.name`; string, required) — A human-provided name describing the ramp that should be unique within the CF1 Site.
    - example: `"primary_gre_ramp"`
  - `type` (`magic-cf1-sites-create-cf1-site-ramps.response.200.result.type`; string, required) — The type of network connection (ramp) linking a CF1 Site to Cloudflare's network.
    - one of `"gre"`, `"gre_interconnect"`, `"mpls_interconnect"`, `"mconn"`, `"ipsec"`
  - `description` (`magic-cf1-sites-create-cf1-site-ramps.response.200.result.description`; string, optional) — A human-provided description of the ramp.
    - example: `"Primary CF GRE tunnel"`
  - `gre` (`magic-cf1-sites-create-cf1-site-ramps.response.200.result.gre`; object, optional)
    - `managed_by` (`magic-cf1-sites-create-cf1-site-ramps.response.200.result.gre.managed_by`; string, optional) — URL reference to the source network resource that this ramp is managed by.
  - `gre_interconnect` (`magic-cf1-sites-create-cf1-site-ramps.response.200.result.gre_interconnect`; object, optional)
    - `managed_by` (`magic-cf1-sites-create-cf1-site-ramps.response.200.result.gre_interconnect.managed_by`; string, optional) — URL reference to the source network resource that this ramp is managed by.
  - `ipsec` (`magic-cf1-sites-create-cf1-site-ramps.response.200.result.ipsec`; object, optional)
    - `managed_by` (`magic-cf1-sites-create-cf1-site-ramps.response.200.result.ipsec.managed_by`; string, optional) — URL reference to the source network resource that this ramp is managed by.
  - `mconn` (`magic-cf1-sites-create-cf1-site-ramps.response.200.result.mconn`; object, optional)
    - `managed_by` (`magic-cf1-sites-create-cf1-site-ramps.response.200.result.mconn.managed_by`; string, optional) — URL reference to the source network resource that this ramp is managed by.
  - `mpls_interconnect` (`magic-cf1-sites-create-cf1-site-ramps.response.200.result.mpls_interconnect`; object, optional)
    - `managed_by` (`magic-cf1-sites-create-cf1-site-ramps.response.200.result.mpls_interconnect.managed_by`; string, optional) — URL reference to the source network resource that this ramp is managed by.
  - and one of the following: `object`, `object`, `object`, `object`, `object`
- `success` (`magic-cf1-sites-create-cf1-site-ramps.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Create CF1 Site Ramps response failure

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

- `errors` (`magic-cf1-sites-create-cf1-site-ramps.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`magic-cf1-sites-create-cf1-site-ramps.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`magic-cf1-sites-create-cf1-site-ramps.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`magic-cf1-sites-create-cf1-site-ramps.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/cf1-sites/ramps/methods/create/index.md
