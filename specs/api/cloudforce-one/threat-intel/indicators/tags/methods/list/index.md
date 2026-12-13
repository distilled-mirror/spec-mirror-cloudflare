---
title: "List tags on a dataset's indicators"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List tags on a dataset's indicators

Path: API Reference › Cloudforce One › Threat Intel › Indicators › Tags

`GET /accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}/indicators/tags`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}/indicators/tags`

Lists the tags applied to indicators in a dataset. Results are not paginated.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_IndicatorTagsList.path.account_id`; string, required) — Account ID.
- `dataset_id` (`get_IndicatorTagsList.path.dataset_id`; string, required) — Dataset ID.

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel indicators tags list \
    --dataset-id <dataset-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/dataset/$DATASET_ID/indicators/tags \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const tags = await client.cloudforceOne.threatEvents.indicators.byDataset.tags.list('dataset_id', {
  account_id: 'account_id',
});

console.log(tags);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
tags = client.cloudforce_one.threat_events.indicators.by_dataset.tags.list(
    dataset_id="dataset_id",
    account_id="account_id",
)
print(tags)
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
  tags, err := client.CloudforceOne.ThreatEvents.Indicators.ByDataset.Tags.List(
    context.TODO(),
    "dataset_id",
    cloudforce_one.ThreatEventIndicatorByDatasetTagListParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", tags)
}

```

## Responses

### 200

Returns an array of mirrored tags.

#### Example

```json
[
  {}
]
```

Type: `array<object>`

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

- `errors` (`get_IndicatorTagsList.response.400.errors`; array of object, required)
  - `message` (`get_IndicatorTagsList.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_IndicatorTagsList.response.400.result`; object, required)
- `success` (`get_IndicatorTagsList.response.400.success`; boolean, required)

### 404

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

- `errors` (`get_IndicatorTagsList.response.404.errors`; array of object, required)
  - `message` (`get_IndicatorTagsList.response.404.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_IndicatorTagsList.response.404.result`; object, required)
- `success` (`get_IndicatorTagsList.response.404.success`; boolean, required)

### 500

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

- `errors` (`get_IndicatorTagsList.response.500.errors`; array of object, required)
  - `message` (`get_IndicatorTagsList.response.500.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_IndicatorTagsList.response.500.result`; object, required)
- `success` (`get_IndicatorTagsList.response.500.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/indicators/tags/methods/list/index.md
