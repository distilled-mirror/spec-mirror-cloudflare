---
title: "Upload a new version of a dataset"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Upload a new version of a dataset

Path: API Reference › Zero Trust › DLP › Datasets

`POST /accounts/{account_id}/dlp/datasets/{dataset_id}/upload/{version}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/datasets/{dataset_id}/upload/{version}`

This is used for single-column EDMv1 and Custom Word Lists. The EDM format
can only be created in the Cloudflare dashboard. For other clients, this
operation can only be used for non-secret Custom Word Lists. The body must
be a UTF-8 encoded, newline (NL or CRNL) separated list of words to be matched.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-datasets-upload-version.path.account_id`; string, required)
- `dataset_id` (`dlp-datasets-upload-version.path.dataset_id`; string, required)
  - format: `uuid`
- `version` (`dlp-datasets-upload-version.path.version`; integer, required)
  - format: `int64`

## Request body (application/octet-stream)

_Required._

Dataset. For custom wordlists this contains UTF-8 patterns separated by newline characters.

Type: `string`

- format: `binary`

## Example request

```text
string
```

## Code samples

### cf CLI

```cf
cf zero-trust dlp datasets upload <dataset-version> \
    --dataset-id <dataset-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/datasets/$DATASET_ID/upload/$VERSION \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/octet-stream' \
    --data-binary @request-body
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const dataset = await client.zeroTrust.dlp.datasets.upload.edit(
  0,
  fs.createReadStream('path/to/file'),
  { account_id: 'account_id', dataset_id: '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e' },
);

console.log(dataset.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
dataset = client.zero_trust.dlp.datasets.upload.edit(
    version=0,
    dataset=b"Example data",
    account_id="account_id",
    dataset_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
)
print(dataset.id)
```

### Go

```go
package main

import (
  "bytes"
  "context"
  "fmt"
  "io"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  dataset, err := client.ZeroTrust.DLP.Datasets.Upload.Edit(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    int64(0),
    io.Reader(bytes.NewBuffer([]byte("Example data"))),
    zero_trust.DLPDatasetUploadEditParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", dataset.ID)
}

```

## Responses

### 200

Dataset version uploaded successfully.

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

- `errors` (`dlp-datasets-upload-version.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-datasets-upload-version.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-datasets-upload-version.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-datasets-upload-version.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-datasets-upload-version.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-datasets-upload-version.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-datasets-upload-version.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-datasets-upload-version.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-datasets-upload-version.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-datasets-upload-version.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-datasets-upload-version.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-datasets-upload-version.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-datasets-upload-version.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-datasets-upload-version.response.200.result`; object, optional)
  - `columns` (`dlp-datasets-upload-version.response.200.result.columns`; array of object, required)
    - `entry_id` (`dlp-datasets-upload-version.response.200.result.columns.entry_id`; string, required)
      - format: `uuid`
    - `header_name` (`dlp-datasets-upload-version.response.200.result.columns.header_name`; string, required)
    - `num_cells` (`dlp-datasets-upload-version.response.200.result.columns.num_cells`; integer, required)
      - format: `int64`
    - `upload_status` (`dlp-datasets-upload-version.response.200.result.columns.upload_status`; string, required)
      - one of `"empty"`, `"uploading"`, `"pending"`, `"processing"`, `"failed"`, `"complete"`
  - `created_at` (`dlp-datasets-upload-version.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `encoding_version` (`dlp-datasets-upload-version.response.200.result.encoding_version`; integer, required)
    - format: `int32` · minimum: `0`
  - `id` (`dlp-datasets-upload-version.response.200.result.id`; string, required)
    - format: `uuid`
  - `name` (`dlp-datasets-upload-version.response.200.result.name`; string, required)
  - `num_cells` (`dlp-datasets-upload-version.response.200.result.num_cells`; integer, required)
    - format: `int64`
  - `secret` (`dlp-datasets-upload-version.response.200.result.secret`; boolean, required)
  - `status` (`dlp-datasets-upload-version.response.200.result.status`; string, required)
    - one of `"empty"`, `"uploading"`, `"pending"`, `"processing"`, `"failed"`, `"complete"`
  - `updated_at` (`dlp-datasets-upload-version.response.200.result.updated_at`; string, required) — Stores when the dataset was last updated. This includes name or description changes as well as uploads.
    - format: `date-time`
  - `uploads` (`dlp-datasets-upload-version.response.200.result.uploads`; array of object, required)
    - `num_cells` (`dlp-datasets-upload-version.response.200.result.uploads.num_cells`; integer, required)
      - format: `int64`
    - `status` (`dlp-datasets-upload-version.response.200.result.uploads.status`; string, required)
      - one of `"empty"`, `"uploading"`, `"pending"`, `"processing"`, `"failed"`, `"complete"`
    - `version` (`dlp-datasets-upload-version.response.200.result.uploads.version`; integer, required)
      - format: `int64`
  - `case_sensitive` (`dlp-datasets-upload-version.response.200.result.case_sensitive`; boolean, optional)
  - `description` (`dlp-datasets-upload-version.response.200.result.description`; string, optional, nullable) — The description of the dataset.

### 4XX

Dataset version upload failed.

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

- `errors` (`dlp-datasets-upload-version.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-datasets-upload-version.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-datasets-upload-version.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-datasets-upload-version.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/datasets/methods/upload/index.md
