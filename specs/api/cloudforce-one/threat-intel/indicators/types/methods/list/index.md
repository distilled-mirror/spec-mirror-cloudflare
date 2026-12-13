---
title: "List indicator types"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List indicator types

Path: API Reference › Cloudforce One › Threat Intel › Indicators › Types

`GET /accounts/{account_id}/cloudforce-one/events/indicator-types`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/indicator-types`

Lists the indicator types used in the datasets given by `datasetIds`, which accepts dataset UUIDs or one scope value used alone. Without `datasetIds`, every dataset you can read is included, analytics datasets too.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_IndicatorTypesList.path.account_id`; string, required) — Account ID.

## Query parameters

- `datasetIds` (`get_IndicatorTypesList.query.datasetIds`; array of string, optional) — Dataset UUIDs to query, or one standalone scope value: 'operational' for readable intelligence datasets (isAnalytics=false), 'analytics' for readable analytics datasets (isAnalytics=true), or 'all'/'*' for every readable dataset including analytics datasets. If not provided, queries all accessible datasets, including analytics datasets.

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel indicators types list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/indicator-types \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const types = await client.cloudforceOne.threatEvents.indicators.types.list({
  account_id: 'account_id',
});

console.log(types.items);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
types = client.cloudforce_one.threat_events.indicators.types.list(
    account_id="account_id",
)
print(types.items)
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
  types, err := client.CloudforceOne.ThreatEvents.Indicators.Types.List(context.TODO(), cloudforce_one.ThreatEventIndicatorTypeListParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", types.Items)
}

```

## Responses

### 200

Returns a list of indicator types.

#### Example

```json
{
  "items": {
    "type": "string"
  },
  "type": "array"
}
```

- `items` (`get_IndicatorTypesList.response.200.items`; object, required)
  - `type` (`get_IndicatorTypesList.response.200.items.type`; string, required)
    - example: `"string"`
- `type` (`get_IndicatorTypesList.response.200.type`; string, required)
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

- `errors` (`get_IndicatorTypesList.response.400.errors`; array of object, required)
  - `message` (`get_IndicatorTypesList.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_IndicatorTypesList.response.400.result`; object, required)
- `success` (`get_IndicatorTypesList.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/indicators/types/methods/list/index.md
