---
title: "Search Threat Signals articles using AI Search"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Search Threat Signals articles using AI Search

Path: API Reference › Cloudforce One › Threat Signals

`GET /accounts/{account_id}/cloudforce-one/v2/threat-signals/search`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/threat-signals/search`

Searches the account's Threat Signals articles using keyword and semantic retrieval.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`searchThreatSignals.path.account_id`; string, required)

## Query parameters

- `query` (`searchThreatSignals.query.query`; string, required) — Keyword and semantic article-search text, from 1 to 1000 characters.
  - maxLength: `1000` · minLength: `1`
- `max_results` (`searchThreatSignals.query.max_results`; any of, optional) — Maximum search matches to request, an integer from 1 to 50. Defaults to 20 when omitted or empty; multiple matches from one article can produce fewer returned articles.
  - any of the following:
    - `string`: one of `""`
    - `string`
- `feed_id` (`searchThreatSignals.query.feed_id`; array of string, optional) — Optional repeatable feed UUID filter, up to 40 feeds. Results come only from articles in the selected feeds.
  - example: `["550e8400-e29b-41d4-a716-446655440000"]`

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-signals search \
    --query <query>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/threat-signals/search \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "query=$QUERY"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.cloudforceOne.threatSignals.search.search({
  account_id: 'account_id',
  query: 'x',
});

console.log(response.count);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.cloudforce_one.threat_signals.search.search(
    account_id="account_id",
    query="x",
)
print(response.count)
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
  response, err := client.CloudforceOne.ThreatSignals.Search.Search(context.TODO(), cloudforce_one.ThreatSignalSearchSearchParams{
    AccountID: cloudflare.F("account_id"),
    Query: cloudflare.F("x"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Count)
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
    "count": 0,
    "results": [
      {
        "article_id": "e4aad634-3311-4e79-b165-3911549b3b29",
        "dataset_id": "8c4c51f1-f6f3-43bc-b65d-7415e8ef22c0",
        "event_id": "a7a26ff2-e851-45b6-9634-d595f45458b7",
        "feed_id": "9369c69c-ec8e-4e41-ac71-b17373635837",
        "score": 0,
        "text": "string"
      }
    ]
  },
  "success": true
}
```

- `errors` (`searchThreatSignals.response.200.errors`; array of object, required)
  - `message` (`searchThreatSignals.response.200.errors.message`; string, required)
- `result` (`searchThreatSignals.response.200.result`; object, required)
  - `count` (`searchThreatSignals.response.200.result.count`; integer, required) — Number of unique article candidates returned in this response. Equal to results.length.
    - minimum: `0`
  - `results` (`searchThreatSignals.response.200.result.results`; array of object, required)
    - `article_id` (`searchThreatSignals.response.200.result.results.article_id`; string, required)
      - format: `uuid`
    - `dataset_id` (`searchThreatSignals.response.200.result.results.dataset_id`; string, required, nullable)
      - format: `uuid`
    - `event_id` (`searchThreatSignals.response.200.result.results.event_id`; string, required, nullable)
      - format: `uuid`
    - `feed_id` (`searchThreatSignals.response.200.result.results.feed_id`; string, required)
      - format: `uuid`
    - `score` (`searchThreatSignals.response.200.result.results.score`; number, required)
    - `text` (`searchThreatSignals.response.200.result.results.text`; string, required)
- `success` (`searchThreatSignals.response.200.success`; boolean, required)
  - one of `true`

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-signals/methods/search/index.md
