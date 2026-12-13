---
title: "Upload a new version of a multi-column dataset"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Upload a new version of a multi-column dataset

Path: API Reference › Zero Trust › DLP › Datasets

`POST /accounts/{account_id}/dlp/datasets/{dataset_id}/versions/{version}/entries/{entry_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/datasets/{dataset_id}/versions/{version}/entries/{entry_id}`

This is used for multi-column EDMv2 datasets. The EDMv2 format can only be
created in the Cloudflare dashboard.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-datasets-upload-dataset-column.path.account_id`; string, required)
- `dataset_id` (`dlp-datasets-upload-dataset-column.path.dataset_id`; string, required)
  - format: `uuid`
- `version` (`dlp-datasets-upload-dataset-column.path.version`; integer, required)
  - format: `int64`
- `entry_id` (`dlp-datasets-upload-dataset-column.path.entry_id`; string, required)
  - format: `uuid`

## Request body (application/octet-stream)

_Required._

Dataset content.

Type: `string`

- format: `binary`

## Example request

```text
string
```

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/datasets/$DATASET_ID/versions/$VERSION/entries/$ENTRY_ID \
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

const entry = await client.zeroTrust.dlp.datasets.versions.entries.create(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  fs.createReadStream('path/to/file'),
  {
    account_id: 'account_id',
    dataset_id: '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
    version: 0,
  },
);

console.log(entry.entry_id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
entry = client.zero_trust.dlp.datasets.versions.entries.create(
    entry_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    dataset_version_entry=b"Example data",
    account_id="account_id",
    dataset_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    version=0,
)
print(entry.entry_id)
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
  entry, err := client.ZeroTrust.DLP.Datasets.Versions.Entries.New(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    int64(0),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    io.Reader(bytes.NewBuffer([]byte("Example data"))),
    zero_trust.DLPDatasetVersionEntryNewParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", entry.EntryID)
}

```

## Responses

### 200

Dataset column uploaded successfully.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "entry_id": "31513983-613b-4481-b270-ae929f358bae",
    "header_name": "string",
    "num_cells": 0,
    "upload_status": "empty"
  }
}
```

- `errors` (`dlp-datasets-upload-dataset-column.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-datasets-upload-dataset-column.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-datasets-upload-dataset-column.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-datasets-upload-dataset-column.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-datasets-upload-dataset-column.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-datasets-upload-dataset-column.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-datasets-upload-dataset-column.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-datasets-upload-dataset-column.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-datasets-upload-dataset-column.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-datasets-upload-dataset-column.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-datasets-upload-dataset-column.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-datasets-upload-dataset-column.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-datasets-upload-dataset-column.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-datasets-upload-dataset-column.response.200.result`; object, optional)
  - `entry_id` (`dlp-datasets-upload-dataset-column.response.200.result.entry_id`; string, required)
    - format: `uuid`
  - `header_name` (`dlp-datasets-upload-dataset-column.response.200.result.header_name`; string, required)
  - `num_cells` (`dlp-datasets-upload-dataset-column.response.200.result.num_cells`; integer, required)
    - format: `int64`
  - `upload_status` (`dlp-datasets-upload-dataset-column.response.200.result.upload_status`; string, required)
    - one of `"empty"`, `"uploading"`, `"pending"`, `"processing"`, `"failed"`, `"complete"`

### 4XX

Failed to upload dataset column.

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

- `errors` (`dlp-datasets-upload-dataset-column.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-datasets-upload-dataset-column.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-datasets-upload-dataset-column.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-datasets-upload-dataset-column.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/datasets/methods/upload-column/index.md
