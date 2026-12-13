---
title: "List datasets"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List datasets

Path: API Reference › Cloudforce One › Threat Intel › Datasets

`GET /accounts/{account_id}/cloudforce-one/events/dataset`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/dataset`

Lists the account's datasets. Set `includeDeleted` to include deleted datasets.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_DatasetList.path.account_id`; string, required) — Account ID.

## Query parameters

- `includeDeleted` (`get_DatasetList.query.includeDeleted`; boolean, optional) — When true, include soft-deleted datasets in the response. Each item includes a `deletedAt` field (ISO 8601 or null). Default: false.

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel datasets list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/dataset \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const datasets = await client.cloudforceOne.threatEvents.datasets.list({
  account_id: 'account_id',
});

console.log(datasets);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
datasets = client.cloudforce_one.threat_events.datasets.list(
    account_id="account_id",
)
print(datasets)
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
  datasets, err := client.CloudforceOne.ThreatEvents.Datasets.List(context.TODO(), cloudforce_one.ThreatEventDatasetListParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", datasets)
}

```

## Responses

### 200

Returns a list of dataset in an account.

#### Example

```json
[
  {
    "deletedAt": "string",
    "indicatorWriteMode": "full",
    "isAnalytics": true,
    "isPublic": true,
    "name": "friendly dataset name",
    "uuid": "12345678-1234-1234-1234-1234567890ab"
  }
]
```

- `indicatorWriteMode` (`get_DatasetList.response.200.indicatorWriteMode`; string, required) — Effective indicator mutation capability after account/dataset authorization and dataset storage capability are applied. API Gateway method permissions are separate and must also allow the requested operation.
  - one of `"read_only"`, `"create_only"`, `"full"` · example: `"full"`
- `isAnalytics` (`get_DatasetList.response.200.isAnalytics`; boolean, required)
  - example: `true`
- `isPublic` (`get_DatasetList.response.200.isPublic`; boolean, required)
  - example: `true`
- `name` (`get_DatasetList.response.200.name`; string, required)
  - example: `"friendly dataset name"`
- `uuid` (`get_DatasetList.response.200.uuid`; string, required)
  - example: `"12345678-1234-1234-1234-1234567890ab"`
- `deletedAt` (`get_DatasetList.response.200.deletedAt`; string, optional)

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

- `errors` (`get_DatasetList.response.400.errors`; array of object, required)
  - `message` (`get_DatasetList.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_DatasetList.response.400.result`; object, required)
- `success` (`get_DatasetList.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/datasets/methods/list/index.md
