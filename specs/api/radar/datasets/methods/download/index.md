---
title: "Get dataset download URL"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get dataset download URL

Path: API Reference › Radar › Datasets

`POST /radar/datasets/download`

URL: `https://api.cloudflare.com/client/v4/radar/datasets/download`

Retrieves an URL to download a single dataset.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `format` (`radar-post-reports-dataset-download-url.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Request body

- `datasetId` (`radar-post-reports-dataset-download-url.datasetId`; integer, required)
  - example: `3`

## Example request

```json
{
  "datasetId": 3
}
```

## Code samples

### cf CLI

```cf
cf radar datasets download \
    --dataset-id <dataset-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/radar/datasets/download \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"datasetId":3}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.radar.datasets.download({ datasetId: 3 });

console.log(response.dataset);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.radar.datasets.download(
    dataset_id=3,
)
print(response.dataset)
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
  response, err := client.Radar.Datasets.Download(context.TODO(), radar.DatasetDownloadParams{
    DatasetID: cloudflare.F(int64(3)),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Dataset)
}

```

## Responses

### 200

Successful response.

#### Example

```json
{
  "result": {
    "dataset": {
      "url": "https://example.com/download"
    }
  }
}
```

- `result` (`radar-post-reports-dataset-download-url.response.200.result`; object, required)
  - `dataset` (`radar-post-reports-dataset-download-url.response.200.result.dataset`; object, required)
    - `url` (`radar-post-reports-dataset-download-url.response.200.result.dataset.url`; string, required)
      - example: `"https://example.com/download"`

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

- `errors` (`radar-post-reports-dataset-download-url.response.400.errors`; array of object, required)
  - `message` (`radar-post-reports-dataset-download-url.response.400.errors.message`; string, required)
- `result` (`radar-post-reports-dataset-download-url.response.400.result`; object, required)
- `success` (`radar-post-reports-dataset-download-url.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/datasets/methods/download/index.md
