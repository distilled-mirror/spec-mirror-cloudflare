---
title: "Fetch all datasets"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Fetch all datasets

Path: API Reference › Zero Trust › DLP › Datasets

`GET /accounts/{account_id}/dlp/datasets`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/datasets`

Lists all DLP datasets configured for the account, including custom word lists and EDM datasets.

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-datasets-read-all.path.account_id`; string, required)

## Code samples

### cf CLI

```cf
cf zero-trust dlp datasets list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/datasets \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const dataset of client.zeroTrust.dlp.datasets.list({ account_id: 'account_id' })) {
  console.log(dataset.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.dlp.datasets.list(
    account_id="account_id",
)
page = page.result[0]
print(page.id)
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
  page, err := client.ZeroTrust.DLP.Datasets.List(context.TODO(), zero_trust.DLPDatasetListParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_zero_trust_dlp_datasets" "example_zero_trust_dlp_datasets" {
  account_id = "account_id"
}
```

## Responses

### 200

Datasets read successfully.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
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
  ]
}
```

- `errors` (`dlp-datasets-read-all.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-datasets-read-all.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-datasets-read-all.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-datasets-read-all.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-datasets-read-all.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-datasets-read-all.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-datasets-read-all.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-datasets-read-all.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-datasets-read-all.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-datasets-read-all.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-datasets-read-all.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-datasets-read-all.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-datasets-read-all.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-datasets-read-all.response.200.result`; array of object, optional)
  - `columns` (`dlp-datasets-read-all.response.200.result.columns`; array of object, required)
    - `entry_id` (`dlp-datasets-read-all.response.200.result.columns.entry_id`; string, required)
      - format: `uuid`
    - `header_name` (`dlp-datasets-read-all.response.200.result.columns.header_name`; string, required)
    - `num_cells` (`dlp-datasets-read-all.response.200.result.columns.num_cells`; integer, required)
      - format: `int64`
    - `upload_status` (`dlp-datasets-read-all.response.200.result.columns.upload_status`; string, required)
      - one of `"empty"`, `"uploading"`, `"pending"`, `"processing"`, `"failed"`, `"complete"`
  - `created_at` (`dlp-datasets-read-all.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `encoding_version` (`dlp-datasets-read-all.response.200.result.encoding_version`; integer, required)
    - format: `int32` · minimum: `0`
  - `id` (`dlp-datasets-read-all.response.200.result.id`; string, required)
    - format: `uuid`
  - `name` (`dlp-datasets-read-all.response.200.result.name`; string, required)
  - `num_cells` (`dlp-datasets-read-all.response.200.result.num_cells`; integer, required)
    - format: `int64`
  - `secret` (`dlp-datasets-read-all.response.200.result.secret`; boolean, required)
  - `status` (`dlp-datasets-read-all.response.200.result.status`; string, required)
    - one of `"empty"`, `"uploading"`, `"pending"`, `"processing"`, `"failed"`, `"complete"`
  - `updated_at` (`dlp-datasets-read-all.response.200.result.updated_at`; string, required) — Stores when the dataset was last updated. This includes name or description changes as well as uploads.
    - format: `date-time`
  - `uploads` (`dlp-datasets-read-all.response.200.result.uploads`; array of object, required)
    - `num_cells` (`dlp-datasets-read-all.response.200.result.uploads.num_cells`; integer, required)
      - format: `int64`
    - `status` (`dlp-datasets-read-all.response.200.result.uploads.status`; string, required)
      - one of `"empty"`, `"uploading"`, `"pending"`, `"processing"`, `"failed"`, `"complete"`
    - `version` (`dlp-datasets-read-all.response.200.result.uploads.version`; integer, required)
      - format: `int64`
  - `case_sensitive` (`dlp-datasets-read-all.response.200.result.case_sensitive`; boolean, optional)
  - `description` (`dlp-datasets-read-all.response.200.result.description`; string, optional, nullable) — The description of the dataset.

### 4XX

Datasets read failed.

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

- `errors` (`dlp-datasets-read-all.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-datasets-read-all.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-datasets-read-all.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-datasets-read-all.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/datasets/methods/list/index.md
