---
title: "Update a dataset"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a dataset

Path: API Reference › Cloudforce One › Threat Intel › Datasets

`PATCH /accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/dataset/{dataset_id}`

Updates a dataset's `name` and `isPublic` setting. Both fields are required.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`patch_DatasetUpdate.path.account_id`; string, required) — Account ID.
- `dataset_id` (`patch_DatasetUpdate.path.dataset_id`; string, required) — Dataset ID.
  - format: `uuid`

## Request body

- `isPublic` (`patch_DatasetUpdate.isPublic`; boolean, required) — If true, then anyone can search the dataset. If false, then its limited to the account.
- `name` (`patch_DatasetUpdate.name`; string, required) — Used to describe the dataset within the account context.
  - minLength: `1`

## Example request

```json
{
  "isPublic": true,
  "name": "string"
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel datasets edit <dataset-id> \
    --is-public \
    --name <name>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/dataset/$DATASET_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"isPublic":true,"name":"<name>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.cloudforceOne.threatEvents.datasets.edit(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  {
    account_id: 'account_id',
    isPublic: true,
    name: 'x',
  },
);

console.log(response.uuid);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.cloudforce_one.threat_events.datasets.edit(
    dataset_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
    is_public=True,
    name="x",
)
print(response.uuid)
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
  response, err := client.CloudforceOne.ThreatEvents.Datasets.Edit(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    cloudforce_one.ThreatEventDatasetEditParams{
      AccountID: cloudflare.F("account_id"),
      IsPublic: cloudflare.F(true),
      Name: cloudflare.F("x"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.UUID)
}

```

## Responses

### 200

Returns dataset information.

#### Example

```json
{
  "isAnalytics": true,
  "isPublic": true,
  "name": "friendly dataset name",
  "uuid": "12345678-1234-1234-1234-1234567890ab"
}
```

- `isAnalytics` (`patch_DatasetUpdate.response.200.isAnalytics`; boolean, required)
  - example: `true`
- `isPublic` (`patch_DatasetUpdate.response.200.isPublic`; boolean, required)
  - example: `true`
- `name` (`patch_DatasetUpdate.response.200.name`; string, required)
  - example: `"friendly dataset name"`
- `uuid` (`patch_DatasetUpdate.response.200.uuid`; string, required)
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

- `errors` (`patch_DatasetUpdate.response.400.errors`; array of object, required)
  - `message` (`patch_DatasetUpdate.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`patch_DatasetUpdate.response.400.result`; object, required)
- `success` (`patch_DatasetUpdate.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/datasets/methods/edit/index.md
