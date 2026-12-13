---
title: "Sets the column information for a multi-column upload"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Sets the column information for a multi-column upload

Path: API Reference › Zero Trust › DLP › Datasets

`POST /accounts/{account_id}/dlp/datasets/{dataset_id}/versions/{version}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/datasets/{dataset_id}/versions/{version}`

This is used for multi-column EDMv2 datasets. The EDMv2 format can only be
created in the Cloudflare dashboard. The columns in the response appear in
the same order as in the request.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-datasets-define-columns.path.account_id`; string, required)
- `dataset_id` (`dlp-datasets-define-columns.path.dataset_id`; string, required)
  - format: `uuid`
- `version` (`dlp-datasets-define-columns.path.version`; integer, required)
  - format: `int64`

## Request body

_Required._

array of new columns to create for this dataset version.

- `header_name` (`dlp-datasets-define-columns.header_name`; string, required)
- `num_cells` (`dlp-datasets-define-columns.num_cells`; integer, required)
  - format: `int64` · minimum: `0`

And one of the following:

- `Existing Column`
  - `entry_id` (`dlp-datasets-define-columns.1.entry_id`; string, required)
    - format: `uuid`
- `New Column`
  - `entry_name` (`dlp-datasets-define-columns.2.entry_name`; string, required)

## Example request

```json
[
  {
    "entry_id": "31513983-613b-4481-b270-ae929f358bae",
    "header_name": "string",
    "num_cells": 0
  }
]
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/datasets/$DATASET_ID/versions/$VERSION \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '[{"header_name":"<header_name>","num_cells":0}]'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const versionCreateResponse of client.zeroTrust.dlp.datasets.versions.create(0, {
  account_id: 'account_id',
  dataset_id: '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  body: [{ entry_id: '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e' }],
})) {
  console.log(versionCreateResponse.entry_id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.dlp.datasets.versions.create(
    version=0,
    account_id="account_id",
    dataset_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    body=[{
        "entry_id": "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
    }],
)
page = page.result[0]
print(page.entry_id)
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
  page, err := client.ZeroTrust.DLP.Datasets.Versions.New(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    int64(0),
    zero_trust.DLPDatasetVersionNewParams{
      AccountID: cloudflare.F("account_id"),
      Body: []zero_trust.DLPDatasetVersionNewParamsBodyUnion{zero_trust.DLPDatasetVersionNewParamsBodyExistingColumn{
        EntryID: cloudflare.F("182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"),
      }},
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Dataset columns created successfully.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "entry_id": "31513983-613b-4481-b270-ae929f358bae",
      "header_name": "string",
      "num_cells": 0,
      "upload_status": "empty"
    }
  ]
}
```

- `errors` (`dlp-datasets-define-columns.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-datasets-define-columns.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-datasets-define-columns.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-datasets-define-columns.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-datasets-define-columns.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-datasets-define-columns.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-datasets-define-columns.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-datasets-define-columns.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-datasets-define-columns.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-datasets-define-columns.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-datasets-define-columns.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-datasets-define-columns.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-datasets-define-columns.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-datasets-define-columns.response.200.result`; array of object, optional)
  - `entry_id` (`dlp-datasets-define-columns.response.200.result.entry_id`; string, required)
    - format: `uuid`
  - `header_name` (`dlp-datasets-define-columns.response.200.result.header_name`; string, required)
  - `num_cells` (`dlp-datasets-define-columns.response.200.result.num_cells`; integer, required)
    - format: `int64`
  - `upload_status` (`dlp-datasets-define-columns.response.200.result.upload_status`; string, required)
    - one of `"empty"`, `"uploading"`, `"pending"`, `"processing"`, `"failed"`, `"complete"`

### 4XX

Failed to create dataset columns.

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

- `errors` (`dlp-datasets-define-columns.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-datasets-define-columns.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-datasets-define-columns.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-datasets-define-columns.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/datasets/methods/define-columns/index.md
