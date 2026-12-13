---
title: "List CF1 Sites"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List CF1 Sites

Path: API Reference › Magic Transit › CF1 Sites

`GET /accounts/{account_id}/magic/cf1_sites`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/magic/cf1_sites`

Lists CF1 Sites associated with an account. A CF1 Site represents a physical customer network location with optional geographic coordinates.

Accepted token permissions (at least one required): `Magic WAN Write`, `Magic WAN Read`, `Magic Transit Read`, `Magic Transit Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`magic-cf1-sites-list-cf1-sites.path.account_id`; string, required) — Identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf magic-transit cf1-sites list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/magic/cf1_sites \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const cf1Site of client.magicTransit.cf1Sites.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(cf1Site.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.magic_transit.cf1_sites.list(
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
  page, err := client.MagicTransit.Cf1Sites.List(context.TODO(), magic_transit.Cf1SiteListParams{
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
data "cloudflare_magic_transit_cf1_sites" "example_magic_transit_cf1_sites" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

List CF1 Sites response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "created_on": "2019-08-24T14:15:22Z",
      "description": "Launch Pad 34",
      "id": "023e105f4ecef8ad9ca31a8372d0c353",
      "location": {
        "lat": 28.521339842093845,
        "long": -80.56092644815843,
        "name": "Cape Canaveral"
      },
      "modified_on": "2019-08-24T14:15:22Z",
      "name": "Pad 34"
    }
  ],
  "success": true
}
```

- `errors` (`magic-cf1-sites-list-cf1-sites.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`magic-cf1-sites-list-cf1-sites.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-cf1-sites-list-cf1-sites.response.200.errors.message`; string, required)
- `messages` (`magic-cf1-sites-list-cf1-sites.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`magic-cf1-sites-list-cf1-sites.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`magic-cf1-sites-list-cf1-sites.response.200.messages.message`; string, required)
- `result` (`magic-cf1-sites-list-cf1-sites.response.200.result`; array of object, required)
  - `name` (`magic-cf1-sites-list-cf1-sites.response.200.result.name`; string, required) — A human-provided name describing the CF1 Site that should be unique within the account.
    - example: `"Pad 34"`
  - `created_on` (`magic-cf1-sites-list-cf1-sites.response.200.result.created_on`; string, optional)
    - format: `date-time`
  - `description` (`magic-cf1-sites-list-cf1-sites.response.200.result.description`; string, optional) — A human-provided description of the CF1 Site.
    - example: `"Launch Pad 34"`
  - `id` (`magic-cf1-sites-list-cf1-sites.response.200.result.id`; string, optional) — Identifier
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `location` (`magic-cf1-sites-list-cf1-sites.response.200.result.location`; object, optional)
    - `lat` (`magic-cf1-sites-list-cf1-sites.response.200.result.location.lat`; number, optional) — Latitude of the CF1 Site.
      - format: `float` · example: `28.521339842093845`
    - `long` (`magic-cf1-sites-list-cf1-sites.response.200.result.location.long`; number, optional) — Longitude of the CF1 Site.
      - format: `float` · example: `-80.56092644815843`
    - `name` (`magic-cf1-sites-list-cf1-sites.response.200.result.location.name`; string, optional) — Name of nearest town, city, or village.
      - example: `"Cape Canaveral"`
  - `modified_on` (`magic-cf1-sites-list-cf1-sites.response.200.result.modified_on`; string, optional)
    - format: `date-time`
- `success` (`magic-cf1-sites-list-cf1-sites.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

List CF1 Sites response failure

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

- `errors` (`magic-cf1-sites-list-cf1-sites.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`magic-cf1-sites-list-cf1-sites.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`magic-cf1-sites-list-cf1-sites.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`magic-cf1-sites-list-cf1-sites.response.4XX.success`; boolean, required) — Whether the API call was successful
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/magic-transit/cf1-sites/methods/list/index.md
