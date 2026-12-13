---
title: "Create a new dataset"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a new dataset

Path: API Reference › Zero Trust › DLP › Datasets

`POST /accounts/{account_id}/dlp/datasets`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/datasets`

Creates a new DLP (Data Loss Prevention) dataset for storing custom detection patterns. Datasets can contain exact match data, word lists, or EDM (Exact Data Match) configurations.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-datasets-create.path.account_id`; string, required)

## Request body

_Required._

Dataset description.

- `name` (`dlp-datasets-create.name`; string, required)
- `case_sensitive` (`dlp-datasets-create.case_sensitive`; boolean, optional) — Only applies to custom word lists. Determines if the words should be matched in a case-sensitive manner Cannot be set to false if `secret` is true or undefined
- `description` (`dlp-datasets-create.description`; string, optional, nullable) — The description of the dataset.
- `encoding_version` (`dlp-datasets-create.encoding_version`; integer, optional) — Dataset encoding version Non-secret custom word lists with no header are always version 1. Secret EDM lists with no header are version 1. Multicolumn CSV with headers are version 2. Omitting this field provides the default value 0, which is interpreted the same as 1.
  - format: `int32` · minimum: `0`
- `secret` (`dlp-datasets-create.secret`; boolean, optional) — Generate a secret dataset. If true, the response will include a secret to use with the EDM encoder. If false, the response has no secret and the dataset is uploaded in plaintext.

## Example request

```json
{
  "case_sensitive": true,
  "description": "string",
  "encoding_version": 0,
  "name": "string",
  "secret": true
}
```

## Code samples

### cf CLI

```cf
cf zero-trust dlp datasets create \
    --name <name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/datasets \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"<name>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const datasetCreation = await client.zeroTrust.dlp.datasets.create({
  account_id: 'account_id',
  name: 'name',
});

console.log(datasetCreation.dataset);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
dataset_creation = client.zero_trust.dlp.datasets.create(
    account_id="account_id",
    name="name",
)
print(dataset_creation.dataset)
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
  datasetCreation, err := client.ZeroTrust.DLP.Datasets.New(context.TODO(), zero_trust.DLPDatasetNewParams{
    AccountID: cloudflare.F("account_id"),
    Name: cloudflare.F("name"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", datasetCreation.Dataset)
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

Dataset created successfully.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "dataset": {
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
    },
    "encoding_version": 0,
    "max_cells": 0,
    "secret": "pa$$word",
    "version": 0
  }
}
```

- `errors` (`dlp-datasets-create.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-datasets-create.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-datasets-create.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-datasets-create.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-datasets-create.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-datasets-create.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-datasets-create.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-datasets-create.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-datasets-create.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-datasets-create.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-datasets-create.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-datasets-create.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-datasets-create.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-datasets-create.response.200.result`; object, optional)
  - `dataset` (`dlp-datasets-create.response.200.result.dataset`; object, required)
    - `columns` (`dlp-datasets-create.response.200.result.dataset.columns`; array of object, required)
      - `entry_id` (`dlp-datasets-create.response.200.result.dataset.columns.entry_id`; string, required)
        - format: `uuid`
      - `header_name` (`dlp-datasets-create.response.200.result.dataset.columns.header_name`; string, required)
      - `num_cells` (`dlp-datasets-create.response.200.result.dataset.columns.num_cells`; integer, required)
        - format: `int64`
      - `upload_status` (`dlp-datasets-create.response.200.result.dataset.columns.upload_status`; string, required)
        - one of `"empty"`, `"uploading"`, `"pending"`, `"processing"`, `"failed"`, `"complete"`
    - `created_at` (`dlp-datasets-create.response.200.result.dataset.created_at`; string, required)
      - format: `date-time`
    - `encoding_version` (`dlp-datasets-create.response.200.result.dataset.encoding_version`; integer, required)
      - format: `int32` · minimum: `0`
    - `id` (`dlp-datasets-create.response.200.result.dataset.id`; string, required)
      - format: `uuid`
    - `name` (`dlp-datasets-create.response.200.result.dataset.name`; string, required)
    - `num_cells` (`dlp-datasets-create.response.200.result.dataset.num_cells`; integer, required)
      - format: `int64`
    - `secret` (`dlp-datasets-create.response.200.result.dataset.secret`; boolean, required)
    - `status` (`dlp-datasets-create.response.200.result.dataset.status`; string, required)
      - one of `"empty"`, `"uploading"`, `"pending"`, `"processing"`, `"failed"`, `"complete"`
    - `updated_at` (`dlp-datasets-create.response.200.result.dataset.updated_at`; string, required) — Stores when the dataset was last updated. This includes name or description changes as well as uploads.
      - format: `date-time`
    - `uploads` (`dlp-datasets-create.response.200.result.dataset.uploads`; array of object, required)
      - `num_cells` (`dlp-datasets-create.response.200.result.dataset.uploads.num_cells`; integer, required)
        - format: `int64`
      - `status` (`dlp-datasets-create.response.200.result.dataset.uploads.status`; string, required)
        - one of `"empty"`, `"uploading"`, `"pending"`, `"processing"`, `"failed"`, `"complete"`
      - `version` (`dlp-datasets-create.response.200.result.dataset.uploads.version`; integer, required)
        - format: `int64`
    - `case_sensitive` (`dlp-datasets-create.response.200.result.dataset.case_sensitive`; boolean, optional)
    - `description` (`dlp-datasets-create.response.200.result.dataset.description`; string, optional, nullable) — The description of the dataset.
  - `encoding_version` (`dlp-datasets-create.response.200.result.encoding_version`; integer, required) — Encoding version to use for dataset.
    - format: `int32` · minimum: `0`
  - `max_cells` (`dlp-datasets-create.response.200.result.max_cells`; integer, required)
    - format: `int64` · minimum: `0`
  - `version` (`dlp-datasets-create.response.200.result.version`; integer, required) — The version to use when uploading the dataset.
    - format: `int64`
  - `secret` (`dlp-datasets-create.response.200.result.secret`; string, optional) — The secret to use for Exact Data Match datasets. This is not present in Custom Wordlists.
    - format: `password`

### 4XX

Dataset creation failed.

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

- `errors` (`dlp-datasets-create.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-datasets-create.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-datasets-create.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-datasets-create.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/datasets/methods/create/index.md
