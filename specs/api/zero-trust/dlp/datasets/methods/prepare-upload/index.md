---
title: "Prepare to upload a new version of a dataset"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Prepare to upload a new version of a dataset

Path: API Reference › Zero Trust › DLP › Datasets

`POST /accounts/{account_id}/dlp/datasets/{dataset_id}/upload`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/datasets/{dataset_id}/upload`

Creates a new version of a DLP dataset, allowing you to stage changes before activation. Used for single-column EDM and custom word lists.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-datasets-create-version.path.account_id`; string, required)
- `dataset_id` (`dlp-datasets-create-version.path.dataset_id`; string, required)
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf zero-trust dlp datasets prepare-upload <dataset-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/datasets/$DATASET_ID/upload \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const newVersion = await client.zeroTrust.dlp.datasets.upload.create(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: 'account_id' },
);

console.log(newVersion.encoding_version);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
new_version = client.zero_trust.dlp.datasets.upload.create(
    dataset_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
)
print(new_version.encoding_version)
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
  newVersion, err := client.ZeroTrust.DLP.Datasets.Upload.New(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    zero_trust.DLPDatasetUploadNewParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", newVersion.EncodingVersion)
}

```

## Responses

### 200

Dataset version created successfully.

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
    "encoding_version": 0,
    "max_cells": 0,
    "secret": "pa$$word",
    "version": 0
  }
}
```

- `errors` (`dlp-datasets-create-version.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-datasets-create-version.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-datasets-create-version.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-datasets-create-version.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-datasets-create-version.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-datasets-create-version.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-datasets-create-version.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-datasets-create-version.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-datasets-create-version.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-datasets-create-version.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-datasets-create-version.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-datasets-create-version.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-datasets-create-version.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-datasets-create-version.response.200.result`; object, optional)
  - `encoding_version` (`dlp-datasets-create-version.response.200.result.encoding_version`; integer, required)
    - format: `int32` · minimum: `0`
  - `max_cells` (`dlp-datasets-create-version.response.200.result.max_cells`; integer, required)
    - format: `int64` · minimum: `0`
  - `version` (`dlp-datasets-create-version.response.200.result.version`; integer, required)
    - format: `int64`
  - `case_sensitive` (`dlp-datasets-create-version.response.200.result.case_sensitive`; boolean, optional)
  - `columns` (`dlp-datasets-create-version.response.200.result.columns`; array of object, optional)
    - `entry_id` (`dlp-datasets-create-version.response.200.result.columns.entry_id`; string, required)
      - format: `uuid`
    - `header_name` (`dlp-datasets-create-version.response.200.result.columns.header_name`; string, required)
    - `num_cells` (`dlp-datasets-create-version.response.200.result.columns.num_cells`; integer, required)
      - format: `int64`
    - `upload_status` (`dlp-datasets-create-version.response.200.result.columns.upload_status`; string, required)
      - one of `"empty"`, `"uploading"`, `"pending"`, `"processing"`, `"failed"`, `"complete"`
  - `secret` (`dlp-datasets-create-version.response.200.result.secret`; string, optional)
    - format: `password`

### 4XX

Dataset version creation failed.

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

- `errors` (`dlp-datasets-create-version.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-datasets-create-version.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-datasets-create-version.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-datasets-create-version.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/datasets/methods/prepare-upload/index.md
