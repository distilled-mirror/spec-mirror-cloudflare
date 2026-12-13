---
title: "List Regions"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Regions

Path: API Reference › Load Balancers › Regions

`GET /accounts/{account_id}/load_balancers/regions`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/load_balancers/regions`

List all region mappings.

Accepted token permissions (at least one required): `Load Balancing: Monitors and Pools Write`, `Load Balancing: Monitors and Pools Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`load-balancer-regions-list-regions.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `subdivision_code` (`load-balancer-regions-list-regions.query.subdivision_code`; string, optional) — Two-letter subdivision code followed in ISO 3166-2.
  - example: `"CA"`
- `subdivision_code_a2` (`load-balancer-regions-list-regions.query.subdivision_code_a2`; string, optional) — Two-letter subdivision code followed in ISO 3166-2.
  - example: `"CA"`
- `country_code_a2` (`load-balancer-regions-list-regions.query.country_code_a2`; string, optional) — Two-letter alpha-2 country code followed in ISO 3166-1.
  - example: `"US"`

## Code samples

### cf CLI

```cf
cf load-balancers regions list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/load_balancers/regions \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const regions = await client.loadBalancers.regions.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(regions);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
regions = client.load_balancers.regions.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(regions)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/load_balancers"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  regions, err := client.LoadBalancers.Regions.List(context.TODO(), load_balancers.RegionListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", regions)
}

```

## Responses

### 200

List Regions response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {}
}
```

- `errors` (`load-balancer-regions-list-regions.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`load-balancer-regions-list-regions.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`load-balancer-regions-list-regions.response.200.errors.message`; string, required)
- `messages` (`load-balancer-regions-list-regions.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`load-balancer-regions-list-regions.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`load-balancer-regions-list-regions.response.200.messages.message`; string, required)
- `success` (`load-balancer-regions-list-regions.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`load-balancer-regions-list-regions.response.200.result`; object, required)

### 4XX

List Regions response failure.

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

- `errors` (`load-balancer-regions-list-regions.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`load-balancer-regions-list-regions.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`load-balancer-regions-list-regions.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`load-balancer-regions-list-regions.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/load-balancers/regions/methods/list/index.md
