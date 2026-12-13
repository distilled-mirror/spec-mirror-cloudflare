---
title: "List Internet services categories"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Internet services categories

Path: API Reference › Radar › Ranking › Internet Services

`GET /radar/ranking/internet_services/categories`

URL: `https://api.cloudflare.com/client/v4/radar/ranking/internet_services/categories`

Retrieves the list of Internet services categories.

Accepted token permissions (at least one required): `User Details Write`, `User Details Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Query parameters

- `limit` (`radar-get-ranking-internet-services-categories.query.limit`; integer, optional) — Limits the number of objects returned in the response.
  - example: `5`
- `name` (`radar-get-ranking-internet-services-categories.query.name`; array of string, optional) — Array of names used to label the series in the response.
- `date` (`radar-get-ranking-internet-services-categories.query.date`; array of string, optional) — Filters results by the specified array of dates.
  - example: `"2022-09-19T00:00:00Z"`
- `format` (`radar-get-ranking-internet-services-categories.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"json"`

## Code samples

### cf CLI

```cf
cf radar ranking internet-services categories
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/ranking/internet_services/categories \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.radar.ranking.internetServices.categories();

console.log(response.categories_0);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.radar.ranking.internet_services.categories()
print(response.categories_0)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/radar"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.Radar.Ranking.InternetServices.Categories(context.TODO(), radar.RankingInternetServiceCategoriesParams{

  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Categories0)
}

```

## Responses

### 200

Successful response.

#### Example

```json
{
  "result": {
    "categories_0": [
      {
        "name": "Generative AI"
      }
    ]
  },
  "success": true
}
```

- `result` (`radar-get-ranking-internet-services-categories.response.200.result`; object, required)
  - `categories_0` (`radar-get-ranking-internet-services-categories.response.200.result.categories_0`; array of object, required)
    - `name` (`radar-get-ranking-internet-services-categories.response.200.result.categories_0.name`; string, required)
      - example: `"Generative AI"`
- `success` (`radar-get-ranking-internet-services-categories.response.200.success`; boolean, required)
  - example: `true`

### 400

Bad request.

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`radar-get-ranking-internet-services-categories.response.400.errors`; array of object, required)
  - `message` (`radar-get-ranking-internet-services-categories.response.400.errors.message`; string, required)
- `result` (`radar-get-ranking-internet-services-categories.response.400.result`; object, required)
- `success` (`radar-get-ranking-internet-services-categories.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/ranking/internet-services/methods/categories/index.md
