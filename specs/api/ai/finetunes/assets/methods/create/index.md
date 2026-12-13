---
title: "Upload a Finetune Asset"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Upload a Finetune Asset

Path: API Reference › AI › Finetunes › Assets

`POST /accounts/{account_id}/ai/finetunes/{finetune_id}/finetune-assets`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai/finetunes/{finetune_id}/finetune-assets`

Uploads training data assets for a Workers AI fine-tuning job.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `Workers AI Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`workers-ai-upload-finetune-asset.path.account_id`; string, required)
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `finetune_id` (`workers-ai-upload-finetune-asset.path.finetune_id`; string, required)
  - example: `"bc451aef-f723-4b26-a6b2-901afd2e7a8a"`

## Request body (multipart/form-data)

Finetune asset file upload.

- `file` (`workers-ai-upload-finetune-asset.file`; string, required) — File to upload.
  - format: `binary`
- `file_name` (`workers-ai-upload-finetune-asset.file_name`; string, required) — Name of the file (adapter_config.json or adapter_model.safetensors).

## Example request

```text
{
  "file": "<file>",
  "file_name": "string"
}
```

## Code samples

### cf CLI

```cf
cf ai finetunes assets create <finetune-id>
```

### TypeScript

```typescript
import fs from 'fs';
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const asset = await client.ai.finetunes.assets.create('bc451aef-f723-4b26-a6b2-901afd2e7a8a', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  file: fs.createReadStream('path/to/file'),
  file_name: 'file_name',
});

console.log(asset.success);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
asset = client.ai.finetunes.assets.create(
    finetune_id="bc451aef-f723-4b26-a6b2-901afd2e7a8a",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    file=b"Example data",
    file_name="file_name",
)
print(asset.success)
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
  "github.com/cloudflare/cloudflare-go/ai"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  asset, err := client.AI.Finetunes.Assets.New(
    context.TODO(),
    "bc451aef-f723-4b26-a6b2-901afd2e7a8a",
    ai.FinetuneAssetNewParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      File: cloudflare.F(io.Reader(bytes.NewBuffer([]byte("Example data")))),
      FileName: cloudflare.F("file_name"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", asset.Success)
}

```

## Responses

### 200

Returns successfully if finetunes were uploaded.

#### Example

```json
{
  "success": true
}
```

- `success` (`workers-ai-upload-finetune-asset.response.200.success`; boolean, required)

### 400

Finetune creation failed.

#### Example

```json
{
  "errors": [
    {}
  ],
  "success": true
}
```

- `errors` (`workers-ai-upload-finetune-asset.response.400.errors`; array of object, required)
- `success` (`workers-ai-upload-finetune-asset.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/ai/finetunes/assets/methods/create/index.md
