---
title: "List target industries in a dataset (legacy)"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List target industries in a dataset (legacy)

> **Deprecated.**

Path: API Reference › Cloudforce One › Threat Intel › Events › Target Industries › Legacy

`GET /accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}/targetIndustries`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}/targetIndustries`

Legacy. Use `threat-intel events target-industries list` (`GET /events/targetIndustries`) instead.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_TargetIndustryListByDataset.path.account_id`; string, required) — Account ID.
- `dataset_id` (`get_TargetIndustryListByDataset.path.dataset_id`; string, required) — Dataset UUID.
  - format: `uuid`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/dataset/$DATASET_ID/targetIndustries \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const byDatasets = await client.cloudforceOne.threatEvents.targetIndustries.byDataset.list(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: 'account_id' },
);

console.log(byDatasets.items);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
by_datasets = client.cloudforce_one.threat_events.target_industries.by_dataset.list(
    dataset_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
)
print(by_datasets.items)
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
  byDatasets, err := client.CloudforceOne.ThreatEvents.TargetIndustries.ByDataset.List(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    cloudforce_one.ThreatEventTargetIndustryByDatasetListParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", byDatasets.Items)
}

```

## Responses

### 200

Returns a list of target industries for the dataset.

#### Example

```json
{
  "items": {
    "type": "string"
  },
  "type": "array"
}
```

- `items` (`get_TargetIndustryListByDataset.response.200.items`; object, required)
  - `type` (`get_TargetIndustryListByDataset.response.200.items.type`; string, required)
    - example: `"string"`
- `type` (`get_TargetIndustryListByDataset.response.200.type`; string, required)
  - example: `"array"`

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

- `errors` (`get_TargetIndustryListByDataset.response.400.errors`; array of object, required)
  - `message` (`get_TargetIndustryListByDataset.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_TargetIndustryListByDataset.response.400.result`; object, required)
- `success` (`get_TargetIndustryListByDataset.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/events/target-industries/legacy/methods/list/index.md
