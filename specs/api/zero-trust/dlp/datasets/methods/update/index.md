---
title: "Update details about a dataset"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update details about a dataset

Path: API Reference › Zero Trust › DLP › Datasets

`PUT /accounts/{account_id}/dlp/datasets/{dataset_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/datasets/{dataset_id}`

Updates the configuration of an existing DLP dataset, such as its name, description, or detection settings.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-datasets-update.path.account_id`; string, required)
- `dataset_id` (`dlp-datasets-update.path.dataset_id`; string, required)
  - format: `uuid`

## Request body

_Required._

Dataset description.

- `case_sensitive` (`dlp-datasets-update.case_sensitive`; boolean, optional) — Determines if the words should be matched in a case-sensitive manner. Only required for custom word lists.
- `description` (`dlp-datasets-update.description`; string, optional, nullable) — The description of the dataset.
- `name` (`dlp-datasets-update.name`; string, optional, nullable) — The name of the dataset, must be unique.

## Example request

```json
{
  "case_sensitive": true,
  "description": "string",
  "name": "string"
}
```

## Code samples

### cf CLI

```cf
cf zero-trust dlp datasets update <dataset-id>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/datasets/$DATASET_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const dataset = await client.zeroTrust.dlp.datasets.update('182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e', {
  account_id: 'account_id',
});

console.log(dataset.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
dataset = client.zero_trust.dlp.datasets.update(
    dataset_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
)
print(dataset.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  dataset, err := client.ZeroTrust.DLP.Datasets.Update(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    zero_trust.DLPDatasetUpdateParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", dataset.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_dlp_dataset" "example_zero_trust_dlp_dataset" {
  account_id = "account_id"
  name = "name"
  case_sensitive = true
  description = "description"
  encoding_version = 0
  secret = true
}
```

## Responses

### 200

Dataset updated successfully.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "case_sensitive": true,
    "columns": [
      {
        "entry_id": "31513983-613b-4481-b270-ae929f358bae",
        "header_name": "string",
        "num_cells": 0,
        "upload_status": "empty"
      }
    ],
    "created_at": "2019-08-24T14:15:22Z",
    "description": "string",
    "encoding_version": 0,
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "name": "string",
    "num_cells": 0,
    "secret": true,
    "status": "empty",
    "updated_at": "2019-08-24T14:15:22Z",
    "uploads": [
      {
        "num_cells": 0,
        "status": "empty",
        "version": 0
      }
    ]
  }
}
```

- `errors` (`dlp-datasets-update.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-datasets-update.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-datasets-update.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-datasets-update.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-datasets-update.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-datasets-update.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-datasets-update.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-datasets-update.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-datasets-update.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-datasets-update.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-datasets-update.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-datasets-update.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-datasets-update.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-datasets-update.response.200.result`; object, optional)
  - `columns` (`dlp-datasets-update.response.200.result.columns`; array of object, required)
    - `entry_id` (`dlp-datasets-update.response.200.result.columns.entry_id`; string, required)
      - format: `uuid`
    - `header_name` (`dlp-datasets-update.response.200.result.columns.header_name`; string, required)
    - `num_cells` (`dlp-datasets-update.response.200.result.columns.num_cells`; integer, required)
      - format: `int64`
    - `upload_status` (`dlp-datasets-update.response.200.result.columns.upload_status`; string, required)
      - one of `"empty"`, `"uploading"`, `"pending"`, `"processing"`, `"failed"`, `"complete"`
  - `created_at` (`dlp-datasets-update.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `encoding_version` (`dlp-datasets-update.response.200.result.encoding_version`; integer, required)
    - format: `int32` · minimum: `0`
  - `id` (`dlp-datasets-update.response.200.result.id`; string, required)
    - format: `uuid`
  - `name` (`dlp-datasets-update.response.200.result.name`; string, required)
  - `num_cells` (`dlp-datasets-update.response.200.result.num_cells`; integer, required)
    - format: `int64`
  - `secret` (`dlp-datasets-update.response.200.result.secret`; boolean, required)
  - `status` (`dlp-datasets-update.response.200.result.status`; string, required)
    - one of `"empty"`, `"uploading"`, `"pending"`, `"processing"`, `"failed"`, `"complete"`
  - `updated_at` (`dlp-datasets-update.response.200.result.updated_at`; string, required) — Stores when the dataset was last updated. This includes name or description changes as well as uploads.
    - format: `date-time`
  - `uploads` (`dlp-datasets-update.response.200.result.uploads`; array of object, required)
    - `num_cells` (`dlp-datasets-update.response.200.result.uploads.num_cells`; integer, required)
      - format: `int64`
    - `status` (`dlp-datasets-update.response.200.result.uploads.status`; string, required)
      - one of `"empty"`, `"uploading"`, `"pending"`, `"processing"`, `"failed"`, `"complete"`
    - `version` (`dlp-datasets-update.response.200.result.uploads.version`; integer, required)
      - format: `int64`
  - `case_sensitive` (`dlp-datasets-update.response.200.result.case_sensitive`; boolean, optional)
  - `description` (`dlp-datasets-update.response.200.result.description`; string, optional, nullable) — The description of the dataset.

### 4XX

Dataset update failed.

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`dlp-datasets-update.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-datasets-update.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-datasets-update.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-datasets-update.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/datasets/methods/update/index.md
