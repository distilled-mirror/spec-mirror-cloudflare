---
title: "List datasets"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List datasets

Path: API Reference › Radar › Datasets

`GET /radar/datasets`

URL: `https://api.cloudflare.com/client/v4/radar/datasets`

Retrieves a list of datasets.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `limit` (`radar-get-reports-datasets.query.limit`; integer, optional) — Limits the number of objects returned in the response.
  - minimum: `0` · default: `5` · example: `5`
- `offset` (`radar-get-reports-datasets.query.offset`; integer, optional) — Skips the specified number of objects before fetching the results.
  - minimum: `0` · example: `0`
- `datasetType` (`radar-get-reports-datasets.query.datasetType`; string, optional) — Filters results by dataset type.
  - one of `"RANKING_BUCKET"`, `"REPORT"` · default: `"RANKING_BUCKET"` · example: `"RANKING_BUCKET"`
- `date` (`radar-get-reports-datasets.query.date`; string, optional) — Filters results by the specified date.
  - format: `date` · example: `"2024-09-19"`
- `format` (`radar-get-reports-datasets.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar datasets list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/datasets \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const datasets = await client.radar.datasets.list();

console.log(datasets.datasets);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
datasets = client.radar.datasets.list()
print(datasets.datasets)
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
  datasets, err := client.Radar.Datasets.List(context.TODO(), radar.DatasetListParams{

  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", datasets.Datasets)
}

```

## Responses

### 200

Successful response.

#### Example

```json
{
  "result": {
    "datasets": [
      {
        "description": "This dataset contains a list of the op 20000 domains globally",
        "id": 3,
        "meta": {},
        "tags": [
          "global"
        ],
        "title": "Top bucket 20000 domains",
        "type": "RANKING_BUCKET"
      }
    ]
  },
  "success": true
}
```

- `result` (`radar-get-reports-datasets.response.200.result`; object, required)
  - `datasets` (`radar-get-reports-datasets.response.200.result.datasets`; array of object, required)
    - `description` (`radar-get-reports-datasets.response.200.result.datasets.description`; string, required)
      - example: `"This dataset contains a list of the op 20000 domains globally"`
    - `id` (`radar-get-reports-datasets.response.200.result.datasets.id`; integer, required)
      - example: `3`
    - `meta` (`radar-get-reports-datasets.response.200.result.datasets.meta`; object, required)
    - `tags` (`radar-get-reports-datasets.response.200.result.datasets.tags`; array of string, required)
    - `title` (`radar-get-reports-datasets.response.200.result.datasets.title`; string, required)
      - example: `"Top bucket 20000 domains"`
    - `type` (`radar-get-reports-datasets.response.200.result.datasets.type`; string, required)
      - example: `"RANKING_BUCKET"`
- `success` (`radar-get-reports-datasets.response.200.success`; boolean, required)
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

- `errors` (`radar-get-reports-datasets.response.400.errors`; array of object, required)
  - `message` (`radar-get-reports-datasets.response.400.errors.message`; string, required)
- `result` (`radar-get-reports-datasets.response.400.result`; object, required)
- `success` (`radar-get-reports-datasets.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/datasets/methods/list/index.md
