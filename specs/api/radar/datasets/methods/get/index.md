---
title: "Get dataset CSV stream"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get dataset CSV stream

Path: API Reference › Radar › Datasets

`GET /radar/datasets/{alias}`

URL: `https://api.cloudflare.com/client/v4/radar/datasets/{alias}`

Retrieves the CSV content of a given dataset by alias or ID. When getting the content by alias the latest dataset is returned, optionally filtered by the latest available at a given date.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `alias` (`radar-get-reports-dataset-download.path.alias`; string, required) — Dataset alias or ID.
  - example: `"ranking_top_1000"`

## Code samples

### cf CLI

```cf
cf radar datasets get <alias>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/datasets/$ALIAS \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const dataset = await client.radar.datasets.get('ranking_top_1000');

console.log(dataset);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
dataset = client.radar.datasets.get(
    "ranking_top_1000",
)
print(dataset)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  dataset, err := client.Radar.Datasets.Get(context.TODO(), "ranking_top_1000")
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", dataset)
}

```

## Responses

### 200

Successful response.

#### Example

```text
string
```

#### Body (text/csv)

Type: `string`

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

- `errors` (`radar-get-reports-dataset-download.response.400.errors`; array of object, required)
  - `message` (`radar-get-reports-dataset-download.response.400.errors.message`; string, required)
- `result` (`radar-get-reports-dataset-download.response.400.result`; object, required)
- `success` (`radar-get-reports-dataset-download.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/datasets/methods/get/index.md
