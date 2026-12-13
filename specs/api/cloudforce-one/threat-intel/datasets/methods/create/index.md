---
title: "Create a dataset"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a dataset

Path: API Reference › Cloudforce One › Threat Intel › Datasets

`POST /accounts/{account_id}/cloudforce-one/events/dataset/create`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/dataset/create`

Creates a dataset for grouping events. Set `isPublic` to true to let anyone search it; otherwise only the account can.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_DatasetCreate.path.account_id`; string, required) — Account ID.

## Request body

- `isPublic` (`post_DatasetCreate.isPublic`; boolean, required) — If true, then anyone can search the dataset. If false, then its limited to the account.
- `name` (`post_DatasetCreate.name`; string, required) — Used to describe the dataset within the account context.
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
cf cloudforce-one threat-intel datasets create \
    --is-public \
    --name <name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/dataset/create \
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

const dataset = await client.cloudforceOne.threatEvents.datasets.create({
  account_id: 'account_id',
  isPublic: true,
  name: 'x',
});

console.log(dataset.uuid);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
dataset = client.cloudforce_one.threat_events.datasets.create(
    account_id="account_id",
    is_public=True,
    name="x",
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
  dataset, err := client.CloudforceOne.ThreatEvents.Datasets.New(context.TODO(), cloudforce_one.ThreatEventDatasetNewParams{
    AccountID: cloudflare.F("account_id"),
    IsPublic: cloudflare.F(true),
    Name: cloudflare.F("x"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", dataset.UUID)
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

- `isAnalytics` (`post_DatasetCreate.response.200.isAnalytics`; boolean, required)
  - example: `true`
- `isPublic` (`post_DatasetCreate.response.200.isPublic`; boolean, required)
  - example: `true`
- `name` (`post_DatasetCreate.response.200.name`; string, required)
  - example: `"friendly dataset name"`
- `uuid` (`post_DatasetCreate.response.200.uuid`; string, required)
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

- `errors` (`post_DatasetCreate.response.400.errors`; array of object, required)
  - `message` (`post_DatasetCreate.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`post_DatasetCreate.response.400.result`; object, required)
- `success` (`post_DatasetCreate.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/datasets/methods/create/index.md
