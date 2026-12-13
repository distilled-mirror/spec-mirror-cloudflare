---
title: "Get a dataset"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a dataset

Path: API Reference › Cloudforce One › Threat Intel › Datasets

`GET /accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}`

Returns a dataset by its ID.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_DatasetRead.path.account_id`; string, required) — Account ID.
- `dataset_id` (`get_DatasetRead.path.dataset_id`; string, required) — Dataset ID.
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel datasets get <dataset-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/dataset/$DATASET_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const dataset = await client.cloudforceOne.threatEvents.datasets.get(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: 'account_id' },
);

console.log(dataset.uuid);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
dataset = client.cloudforce_one.threat_events.datasets.get(
    dataset_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
)
print(dataset.uuid)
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
  dataset, err := client.CloudforceOne.ThreatEvents.Datasets.Get(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    cloudforce_one.ThreatEventDatasetGetParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", dataset.UUID)
}

```

## Responses

### 200

Returns a dataset.

#### Example

```json
{
  "isAnalytics": true,
  "isPublic": true,
  "name": "friendly dataset name",
  "uuid": "12345678-1234-1234-1234-1234567890ab"
}
```

- `isAnalytics` (`get_DatasetRead.response.200.isAnalytics`; boolean, required)
  - example: `true`
- `isPublic` (`get_DatasetRead.response.200.isPublic`; boolean, required)
  - example: `true`
- `name` (`get_DatasetRead.response.200.name`; string, required)
  - example: `"friendly dataset name"`
- `uuid` (`get_DatasetRead.response.200.uuid`; string, required)
  - example: `"12345678-1234-1234-1234-1234567890ab"`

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

- `errors` (`get_DatasetRead.response.400.errors`; array of object, required)
  - `message` (`get_DatasetRead.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_DatasetRead.response.400.result`; object, required)
- `success` (`get_DatasetRead.response.400.success`; boolean, required)

### 404

Not Found.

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

- `errors` (`get_DatasetRead.response.404.errors`; array of object, required)
  - `message` (`get_DatasetRead.response.404.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_DatasetRead.response.404.result`; object, required)
- `success` (`get_DatasetRead.response.404.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/datasets/methods/get/index.md
