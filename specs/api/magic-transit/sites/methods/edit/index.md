---
title: "Patch Site"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Patch Site

Path: API Reference › Magic Transit › Sites

`PATCH /accounts/{account_id}/magic/sites/{site_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/sites/{site_id}`

Patch a specific Site.

Accepted token permissions (at least one required): `Magic WAN Write`, `Magic Transit Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `site_id` (`magic-sites-patch-site.path.site_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `account_id` (`magic-sites-patch-site.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `connector_id` (`magic-sites-patch-site.connector_id`; string, optional) — Magic Connector identifier tag.
  - example: `"ac60d3d0435248289d446cedd870bcf4"`
- `description` (`magic-sites-patch-site.description`; string, optional)
- `ha_mode` (`magic-sites-patch-site.ha_mode`; boolean, optional) — Site high availability mode. If set to true, the site can have two connectors and runs in high availability mode.
  - example: `true`
- `location` (`magic-sites-patch-site.location`; object, optional) — Location of site in latitude and longitude.
  - `lat` (`magic-sites-patch-site.location.lat`; string, optional) — Latitude
    - example: `37.6192`
  - `lon` (`magic-sites-patch-site.location.lon`; string, optional) — Longitude
    - example: `122.3816`
- `name` (`magic-sites-patch-site.name`; string, optional) — The name of the site.
  - example: `"site_1"`
- `secondary_connector_id` (`magic-sites-patch-site.secondary_connector_id`; string, optional) — Magic Connector identifier tag. Used when high availability mode is on.
  - example: `"8d67040d3835dbcf46ce29da440dc482"`

## Example request

```json
{
  "connector_id": "ac60d3d0435248289d446cedd870bcf4",
  "description": "string",
  "ha_mode": true,
  "location": {
    "lat": 37.6192,
    "lon": 122.3816
  },
  "name": "site_1",
  "secondary_connector_id": "8d67040d3835dbcf46ce29da440dc482"
}
```

## Code samples

### cf CLI

```cf
cf magic-transit sites edit <site-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/sites/$SITE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"connector_id":"ac60d3d0435248289d446cedd870bcf4","ha_mode":true,"name":"site_1","secondary_connector_id":"8d67040d3835dbcf46ce29da440dc482"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const site = await client.magicTransit.sites.edit('023e105f4ecef8ad9ca31a8372d0c353', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(site.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
site = client.magic_transit.sites.edit(
    site_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(site.id)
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
  site, err := client.MagicTransit.Sites.Edit(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    magic_transit.SiteEditParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", site.ID)
}

```

## Responses

### 200

Patch Site response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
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
  },
  "success": true
}
```

- `errors` (`magic-sites-patch-site.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`magic-sites-patch-site.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-sites-patch-site.response.200.errors.message`; string, required)
- `messages` (`magic-sites-patch-site.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`magic-sites-patch-site.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-sites-patch-site.response.200.messages.message`; string, required)
- `result` (`magic-sites-patch-site.response.200.result`; object, required)
  - `connector_id` (`magic-sites-patch-site.response.200.result.connector_id`; string, optional) — Magic Connector identifier tag.
    - example: `"ac60d3d0435248289d446cedd870bcf4"`
  - `description` (`magic-sites-patch-site.response.200.result.description`; string, optional)
  - `ha_mode` (`magic-sites-patch-site.response.200.result.ha_mode`; boolean, optional) — Site high availability mode. If set to true, the site can have two connectors and runs in high availability mode.
    - example: `true`
  - `id` (`magic-sites-patch-site.response.200.result.id`; string, optional) — Identifier
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `location` (`magic-sites-patch-site.response.200.result.location`; object, optional) — Location of site in latitude and longitude.
    - `lat` (`magic-sites-patch-site.response.200.result.location.lat`; string, optional) — Latitude
      - example: `37.6192`
    - `lon` (`magic-sites-patch-site.response.200.result.location.lon`; string, optional) — Longitude
      - example: `122.3816`
  - `name` (`magic-sites-patch-site.response.200.result.name`; string, optional) — The name of the site.
    - example: `"site_1"`
  - `secondary_connector_id` (`magic-sites-patch-site.response.200.result.secondary_connector_id`; string, optional) — Magic Connector identifier tag. Used when high availability mode is on.
    - example: `"8d67040d3835dbcf46ce29da440dc482"`
- `success` (`magic-sites-patch-site.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Patch Site response failure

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

- `errors` (`magic-sites-patch-site.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`magic-sites-patch-site.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`magic-sites-patch-site.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`magic-sites-patch-site.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/sites/methods/edit/index.md
