---
title: "Posts a file to Binary Storage"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Posts a file to Binary Storage

Path: API Reference › Cloudforce One › Binary Storage

`POST /accounts/{account_id}/cloudforce-one/binary`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/binary`

Uploads a binary file to Cloudforce One's binary database for malware analysis and threat intelligence correlation.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_BinDBPost.path.account_id`; string, required) — Account ID.

## Request body (multipart/form-data)

_Required._

Binary file to be uploaded to the database.

- `file` (`post_BinDBPost.file`; string, required) — The binary file content to upload.
  - format: `binary`

## Example request

```text
{
  "file": "<file>"
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one binary-storage create
```

### TypeScript

```typescript
import fs from 'fs';
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const binaryStorage = await client.cloudforceOne.binaryStorage.create({
  account_id: 'account_id',
  file: fs.createReadStream('path/to/file'),
});

console.log(binaryStorage.content_type);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
binary_storage = client.cloudforce_one.binary_storage.create(
    account_id="account_id",
    file=b"Example data",
)
print(binary_storage.content_type)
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
  "github.com/cloudflare/cloudflare-go/cloudforce_one"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  binaryStorage, err := client.CloudforceOne.BinaryStorage.New(context.TODO(), cloudforce_one.BinaryStorageNewParams{
    AccountID: cloudflare.F("account_id"),
    File: cloudflare.F(io.Reader(bytes.NewBuffer([]byte("Example data")))),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", binaryStorage.ContentType)
}

```

## Responses

### 200

Returns file information

#### Example

```json
{
  "content_type": "text/plain",
  "md5": "5d84ade76d2a8387c81175bb0cbe6492",
  "sha1": "9aff6879626d957eafadda044e4f879aae1e7278",
  "sha256": "0000a7f2692ef479e2e3d02661568882cadec451cc8a64d4e7faca29810cd626"
}
```

- `content_type` (`post_BinDBPost.response.200.content_type`; string, required)
  - example: `"text/plain"`
- `md5` (`post_BinDBPost.response.200.md5`; string, required)
  - example: `"5d84ade76d2a8387c81175bb0cbe6492"`
- `sha1` (`post_BinDBPost.response.200.sha1`; string, required)
  - example: `"9aff6879626d957eafadda044e4f879aae1e7278"`
- `sha256` (`post_BinDBPost.response.200.sha256`; string, required)
  - example: `"0000a7f2692ef479e2e3d02661568882cadec451cc8a64d4e7faca29810cd626"`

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

- `errors` (`post_BinDBPost.response.400.errors`; array of object, required)
  - `message` (`post_BinDBPost.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`post_BinDBPost.response.400.result`; object, required)
- `success` (`post_BinDBPost.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/binary-storage/methods/create/index.md
