---
title: "List event categories used in datasets"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List event categories used in datasets

Path: API Reference › Cloudforce One › Threat Intel › Events › Categories

`GET /accounts/{account_id}/cloudforce-one/events/categories`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/categories`

Lists the event categories used by events in the datasets given by `datasetIds`, or in the default dataset when `datasetIds` is omitted. Dataset scope values are not supported. To list every category, use `threat-intel events categories catalog list`.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_CategoryList.path.account_id`; string, required) — Account ID.

## Query parameters

- `datasetIds` (`get_CategoryList.query.datasetIds`; array of string, optional) — Array of dataset IDs to query categories from. If not provided, uses the default dataset.

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel events categories list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/categories \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const categories = await client.cloudforceOne.threatEvents.categories.list({
  account_id: 'account_id',
});

console.log(categories);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
categories = client.cloudforce_one.threat_events.categories.list(
    account_id="account_id",
)
print(categories)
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
  categories, err := client.CloudforceOne.ThreatEvents.Categories.List(context.TODO(), cloudforce_one.ThreatEventCategoryListParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", categories)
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

- `killChain` (`get_CategoryList.response.200.killChain`; number, required)
- `name` (`get_CategoryList.response.200.name`; string, required)
  - example: `"name"`
- `uuid` (`get_CategoryList.response.200.uuid`; string, required)
  - example: `"12345678-1234-1234-1234-1234567890ab"`
- `mitreAttack` (`get_CategoryList.response.200.mitreAttack`; array of string, optional)
- `mitreCapec` (`get_CategoryList.response.200.mitreCapec`; array of string, optional)
- `shortname` (`get_CategoryList.response.200.shortname`; string, optional)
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

- `errors` (`get_CategoryList.response.400.errors`; array of object, required)
  - `message` (`get_CategoryList.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_CategoryList.response.400.result`; object, required)
- `success` (`get_CategoryList.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/events/categories/methods/list/index.md
