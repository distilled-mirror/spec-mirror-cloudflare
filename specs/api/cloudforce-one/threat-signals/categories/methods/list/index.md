---
title: "List Threat Signals feed categories"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Threat Signals feed categories

Path: API Reference › Cloudforce One › Threat Signals › Categories

`GET /accounts/{account_id}/cloudforce-one/v2/threat-signals/categories`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/threat-signals/categories`

Lists the predefined categories that can be assigned to feeds.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`rssFeedCategoryList.path.account_id`; string, required)

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-signals categories list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/threat-signals/categories \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const categories = await client.cloudforceOne.threatSignals.categories.list({
  account_id: 'account_id',
});

console.log(categories.categories);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
categories = client.cloudforce_one.threat_signals.categories.list(
    account_id="account_id",
)
print(categories.categories)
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
  categories, err := client.CloudforceOne.ThreatSignals.Categories.List(context.TODO(), cloudforce_one.ThreatSignalCategoryListParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", categories.Categories)
}

```

## Responses

### 200

Threat Signals response.

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "result": {
    "categories": [
      {
        "description": "string",
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "name": "string"
      }
    ]
  },
  "success": true
}
```

- `errors` (`rssFeedCategoryList.response.200.errors`; array of object, required)
  - `message` (`rssFeedCategoryList.response.200.errors.message`; string, required)
- `result` (`rssFeedCategoryList.response.200.result`; object, required)
  - `categories` (`rssFeedCategoryList.response.200.result.categories`; array of object, required)
    - `description` (`rssFeedCategoryList.response.200.result.categories.description`; string, required) — Plain-language description of the category.
    - `id` (`rssFeedCategoryList.response.200.result.categories.id`; string, required) — Wire value accepted by the feed `category_id` field.
      - format: `uuid`
    - `name` (`rssFeedCategoryList.response.200.result.categories.name`; string, required) — Human-readable display label.
- `success` (`rssFeedCategoryList.response.200.success`; boolean, required)
  - one of `true`

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-signals/categories/methods/list/index.md
