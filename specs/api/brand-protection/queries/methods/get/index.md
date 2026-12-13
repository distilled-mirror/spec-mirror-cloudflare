---
title: "List domain queries"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List domain queries

Path: API Reference › Brand Protection › Queries

`GET /accounts/{account_id}/cloudforce-one/v2/brand-protection/domain/queries`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/brand-protection/domain/queries`

Lists the account's saved domain queries, most recently updated first. Set `id` to return a single query object instead of an array. Set `page` or `per_page` to paginate the list; the response then includes `result_info`. Without them, every query is returned.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`, `Intel Write`, `Intel Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_GetDomainQueries.path.account_id`; string, required)
  - minLength: `1`

## Query parameters

- `id` (`get_GetDomainQueries.query.id`; string, optional) — ID of a domain query. When set, `result` is that single query object instead of an array, and `page` and `per_page` are ignored.
- `page` (`get_GetDomainQueries.query.page`; integer, optional) — Page number for paginated list requests. Defaults to 1 when only per_page is supplied. Omit page and per_page to return every query.
  - maximum: `1000000` · minimum: `0`
- `per_page` (`get_GetDomainQueries.query.per_page`; integer, optional) — Number of queries per page for paginated list requests. Defaults to 100 when only page is supplied. Maximum 100. Omit page and per_page to return every query.
  - maximum: `100` · minimum: `0`

## Code samples

### cf CLI

```cf
cf brand-protection queries get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/brand-protection/domain/queries \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const query = await client.brandProtection.v2.queries.get({ account_id: 'x' });

console.log(query);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
query = client.brand_protection.v2.queries.get(
    account_id="x",
)
print(query)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/brand_protection"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  query, err := client.BrandProtection.V2.Queries.Get(context.TODO(), brand_protection.V2QueryGetParams{
    AccountID: cloudflare.F("x"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", query)
}

```

## Responses

### 200

Successfully retrieved queries

#### Example

```json
{
  "errors": [
    {
      "code": "string",
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": "string",
      "message": "string"
    }
  ],
  "result": [
    {
      "created": "string",
      "parameters": {
        "max_time": "string",
        "min_time": "string",
        "string_matches": [
          {
            "pattern": "string"
          }
        ]
      },
      "query_id": 0,
      "query_tag": "string",
      "scan": true,
      "updated": "string"
    }
  ],
  "result_info": {
    "count": 0,
    "page": 0,
    "per_page": 0,
    "total_count": 0
  },
  "success": true
}
```

- `errors` (`get_GetDomainQueries.response.200.errors`; array of object, required)
  - `message` (`get_GetDomainQueries.response.200.errors.message`; string, required)
  - `code` (`get_GetDomainQueries.response.200.errors.code`; any of, optional)
    - any of the following: `string`, `number`
- `messages` (`get_GetDomainQueries.response.200.messages`; array of object, required)
  - `message` (`get_GetDomainQueries.response.200.messages.message`; string, required)
  - `code` (`get_GetDomainQueries.response.200.messages.code`; any of, optional)
    - any of the following: `string`, `number`
- `result` (`get_GetDomainQueries.response.200.result`; any of, required)
  - every option has:
    - `created` (`<option>.created`; string, required)
    - `parameters` (`<option>.parameters`; object, required, nullable)
      - `string_matches` (`<option>.parameters.string_matches`; array of object, required)
        - `pattern` (`<option>.parameters.string_matches.pattern`; string, required)
          - maxLength: `200` · minLength: `1`
      - `max_time` (`<option>.parameters.max_time`; string, optional)
      - `min_time` (`<option>.parameters.min_time`; string, optional)
    - `query_id` (`<option>.query_id`; integer, required)
    - `query_tag` (`<option>.query_tag`; string, required)
    - `scan` (`<option>.scan`; boolean, required)
    - `updated` (`<option>.updated`; string, required)
  - any of the following, each adding:
    - `array<object>` (`get_GetDomainQueries.response.200.result.1`)
    - `object` (`get_GetDomainQueries.response.200.result.2`)
- `success` (`get_GetDomainQueries.response.200.success`; boolean, required)
- `result_info` (`get_GetDomainQueries.response.200.result_info`; object, optional) — Present on paginated list responses when page or per_page is supplied.
  - `count` (`get_GetDomainQueries.response.200.result_info.count`; integer, required)
    - minimum: `0`
  - `page` (`get_GetDomainQueries.response.200.result_info.page`; integer, required)
    - minimum: `0`
  - `per_page` (`get_GetDomainQueries.response.200.result_info.per_page`; integer, required)
    - minimum: `0`
  - `total_count` (`get_GetDomainQueries.response.200.result_info.total_count`; integer, required)
    - minimum: `0`

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/brand-protection/queries/methods/get/index.md
