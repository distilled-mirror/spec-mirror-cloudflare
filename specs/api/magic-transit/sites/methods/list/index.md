---
title: "List Sites"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Sites

Path: API Reference › Magic Transit › Sites

`GET /accounts/{account_id}/magic/sites`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/sites`

Lists Sites associated with an account. Use connectorid query param to return sites where connectorid matches either site.ConnectorID or site.SecondaryConnectorID.

Accepted token permissions (at least one required): `Magic WAN Write`, `Magic WAN Read`, `Magic Transit Read`, `Magic Transit Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`magic-sites-list-sites.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `connectorid` (`magic-sites-list-sites.query.connectorid`; string, optional) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf magic-transit sites list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/sites \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const site of client.magicTransit.sites.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(site.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.magic_transit.sites.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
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
  page, err := client.MagicTransit.Sites.List(context.TODO(), magic_transit.SiteListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_magic_transit_site" "example_magic_transit_site" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  site_id = "023e105f4ecef8ad9ca31a8372d0c353"
}

data "cloudflare_magic_transit_sites" "example_magic_transit_sites" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  connectorid = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

List Sites response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "connector_id": "ac60d3d0435248289d446cedd870bcf4",
      "description": "string",
      "ha_mode": true,
      "id": "023e105f4ecef8ad9ca31a8372d0c353",
      "location": {
        "lat": 37.6192,
        "lon": 122.3816
      },
      "name": "site_1",
      "secondary_connector_id": "8d67040d3835dbcf46ce29da440dc482"
    }
  ],
  "success": true
}
```

- `errors` (`magic-sites-list-sites.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`magic-sites-list-sites.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-sites-list-sites.response.200.errors.message`; string, required)
- `messages` (`magic-sites-list-sites.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`magic-sites-list-sites.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-sites-list-sites.response.200.messages.message`; string, required)
- `result` (`magic-sites-list-sites.response.200.result`; array of object, required)
  - `connector_id` (`magic-sites-list-sites.response.200.result.connector_id`; string, optional) — Magic Connector identifier tag.
    - example: `"ac60d3d0435248289d446cedd870bcf4"`
  - `description` (`magic-sites-list-sites.response.200.result.description`; string, optional)
  - `ha_mode` (`magic-sites-list-sites.response.200.result.ha_mode`; boolean, optional) — Site high availability mode. If set to true, the site can have two connectors and runs in high availability mode.
    - example: `true`
  - `id` (`magic-sites-list-sites.response.200.result.id`; string, optional) — Identifier
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `location` (`magic-sites-list-sites.response.200.result.location`; object, optional) — Location of site in latitude and longitude.
    - `lat` (`magic-sites-list-sites.response.200.result.location.lat`; string, optional) — Latitude
      - example: `37.6192`
    - `lon` (`magic-sites-list-sites.response.200.result.location.lon`; string, optional) — Longitude
      - example: `122.3816`
  - `name` (`magic-sites-list-sites.response.200.result.name`; string, optional) — The name of the site.
    - example: `"site_1"`
  - `secondary_connector_id` (`magic-sites-list-sites.response.200.result.secondary_connector_id`; string, optional) — Magic Connector identifier tag. Used when high availability mode is on.
    - example: `"8d67040d3835dbcf46ce29da440dc482"`
- `success` (`magic-sites-list-sites.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

List Sites response failure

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

- `errors` (`magic-sites-list-sites.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`magic-sites-list-sites.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`magic-sites-list-sites.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`magic-sites-list-sites.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/sites/methods/list/index.md
