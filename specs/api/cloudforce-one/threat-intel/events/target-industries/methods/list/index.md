---
title: "List target industries used in datasets"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List target industries used in datasets

Path: API Reference › Cloudforce One › Threat Intel › Events › Target Industries

`GET /accounts/{account_id}/cloudforce-one/events/targetIndustries`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/targetIndustries`

Lists the target industries referenced by events in the datasets given by `datasetIds`, or in the default dataset when `datasetIds` is omitted. To list every target industry, use `threat-intel events target-industries catalog list`.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_TargetIndustryList.path.account_id`; string, required) — Account ID.

## Query parameters

- `datasetIds` (`get_TargetIndustryList.query.datasetIds`; array of string, optional) — Array of dataset IDs to query target industries from. If not provided, uses the default dataset.

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel events target-industries list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/targetIndustries \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const targetIndustries = await client.cloudforceOne.threatEvents.targetIndustries.list({
  account_id: 'account_id',
});

console.log(targetIndustries.items);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
target_industries = client.cloudforce_one.threat_events.target_industries.list(
    account_id="account_id",
)
print(target_industries.items)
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
  targetIndustries, err := client.CloudforceOne.ThreatEvents.TargetIndustries.List(context.TODO(), cloudforce_one.ThreatEventTargetIndustryListParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", targetIndustries.Items)
}

```

## Responses

### 200

Returns a list of target industries.

#### Example

```json
{
  "items": {
    "type": "string"
  },
  "type": "array"
}
```

- `items` (`get_TargetIndustryList.response.200.items`; object, required)
  - `type` (`get_TargetIndustryList.response.200.items.type`; string, required)
    - example: `"string"`
- `type` (`get_TargetIndustryList.response.200.type`; string, required)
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

- `errors` (`get_TargetIndustryList.response.400.errors`; array of object, required)
  - `message` (`get_TargetIndustryList.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_TargetIndustryList.response.400.result`; object, required)
- `success` (`get_TargetIndustryList.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/events/target-industries/methods/list/index.md
