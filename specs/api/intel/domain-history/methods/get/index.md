---
title: "Get Domain History"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Domain History

Path: API Reference › Intel › Domain History

`GET /accounts/{account_id}/intel/domain-history`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/intel/domain-history`

Gets historical security threat and content categories currently and previously assigned to a domain.

Accepted token permissions (at least one required): `Intel Write`, `Intel Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`domain-history-get-domain-history.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `domain` (`domain-history-get-domain-history.query.domain`; string, optional)
  - example: `"example.com"`

## Code samples

### cf CLI

```cf
cf intel domain-history get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/intel/domain-history \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const domainHistories = await client.intel.domainHistory.get({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(domainHistories);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
domain_histories = client.intel.domain_history.get(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(domain_histories)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/intel"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  domainHistories, err := client.Intel.DomainHistory.Get(context.TODO(), intel.DomainHistoryGetParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", domainHistories)
}

```

## Responses

### 200

Get Domain History response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "categorizations": [
        {
          "categories": [
            {
              "id": 155,
              "name": "Technology"
            }
          ],
          "end": "2021-04-30",
          "start": "2021-04-01"
        }
      ],
      "domain": "cloudflare.com"
    }
  ],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000
  }
}
```

- `errors` (`domain-history-get-domain-history.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`domain-history-get-domain-history.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`domain-history-get-domain-history.response.200.errors.message`; string, required)
- `messages` (`domain-history-get-domain-history.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`domain-history-get-domain-history.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`domain-history-get-domain-history.response.200.messages.message`; string, required)
- `result` (`domain-history-get-domain-history.response.200.result`; array of object, required)
  - `categorizations` (`domain-history-get-domain-history.response.200.result.categorizations`; array of object, optional)
    - `categories` (`domain-history-get-domain-history.response.200.result.categorizations.categories`; array of object, optional)
      - example: `[{"id":155,"name":"Technology"}]`
      - `id` (`domain-history-get-domain-history.response.200.result.categorizations.categories.id`; integer, optional)
        - example: `155`
      - `name` (`domain-history-get-domain-history.response.200.result.categorizations.categories.name`; string, optional)
        - example: `"Technology"`
    - `end` (`domain-history-get-domain-history.response.200.result.categorizations.end`; string, optional)
      - format: `date` · example: `"2021-04-30"`
    - `start` (`domain-history-get-domain-history.response.200.result.categorizations.start`; string, optional)
      - format: `date` · example: `"2021-04-01"`
  - `domain` (`domain-history-get-domain-history.response.200.result.domain`; string, optional)
    - example: `"cloudflare.com"`
- `success` (`domain-history-get-domain-history.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`domain-history-get-domain-history.response.200.result_info`; object, optional)
  - `count` (`domain-history-get-domain-history.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`domain-history-get-domain-history.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`domain-history-get-domain-history.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`domain-history-get-domain-history.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`

### 4XX

Get Domain History response failure.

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
  "success": false,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000
  }
}
```

- `errors` (`domain-history-get-domain-history.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`domain-history-get-domain-history.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`domain-history-get-domain-history.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`domain-history-get-domain-history.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`
- `result_info` (`domain-history-get-domain-history.response.4XX.result_info`; object, optional)
  - `count` (`domain-history-get-domain-history.response.4XX.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`domain-history-get-domain-history.response.4XX.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`domain-history-get-domain-history.response.4XX.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`domain-history-get-domain-history.response.4XX.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`


Source: https://docs.cf-api-docs.workers.dev/api/intel/domain-history/methods/get/index.md
