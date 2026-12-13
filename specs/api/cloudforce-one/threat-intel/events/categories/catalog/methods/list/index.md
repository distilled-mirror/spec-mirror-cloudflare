---
title: "List all event categories"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List all event categories

Path: API Reference › Cloudforce One › Threat Intel › Events › Categories › Catalog

`GET /accounts/{account_id}/cloudforce-one/events/categories/catalog`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/categories/catalog`

Lists every event category in the catalog, whether or not an event uses it. To list only the categories used in specific datasets, use `threat-intel events categories list`.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_CategoryListComplete.path.account_id`; string, required) — Account ID.

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel events categories catalog list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/categories/catalog \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const catalogs = await client.cloudforceOne.threatEvents.categories.catalog.list({
  account_id: 'account_id',
});

console.log(catalogs);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
catalogs = client.cloudforce_one.threat_events.categories.catalog.list(
    account_id="account_id",
)
print(catalogs)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/cloudforce_one"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  catalogs, err := client.CloudforceOne.ThreatEvents.Categories.Catalog.List(context.TODO(), cloudforce_one.ThreatEventCategoryCatalogListParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", catalogs)
}

```

## Responses

### 200

Returns a list of categories.

#### Example

```json
[
  {
    "killChain": 0,
    "mitreAttack": [
      "T1234"
    ],
    "mitreCapec": [
      "123"
    ],
    "name": "name",
    "shortname": "shortname",
    "uuid": "12345678-1234-1234-1234-1234567890ab"
  }
]
```

- `killChain` (`get_CategoryListComplete.response.200.killChain`; number, required)
- `name` (`get_CategoryListComplete.response.200.name`; string, required)
  - example: `"name"`
- `uuid` (`get_CategoryListComplete.response.200.uuid`; string, required)
  - example: `"12345678-1234-1234-1234-1234567890ab"`
- `mitreAttack` (`get_CategoryListComplete.response.200.mitreAttack`; array of string, optional)
- `mitreCapec` (`get_CategoryListComplete.response.200.mitreCapec`; array of string, optional)
- `shortname` (`get_CategoryListComplete.response.200.shortname`; string, optional)
  - example: `"shortname"`

### 400

Bad Request.

#### Example

```json
{
  "errors": [
    {
      "message": "An error occurred."
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`get_CategoryListComplete.response.400.errors`; array of object, required)
  - `message` (`get_CategoryListComplete.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_CategoryListComplete.response.400.result`; object, required)
- `success` (`get_CategoryListComplete.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/events/categories/catalog/methods/list/index.md
