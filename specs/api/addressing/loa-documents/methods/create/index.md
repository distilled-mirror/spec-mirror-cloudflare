---
title: "Upload LOA Document"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Upload LOA Document

Path: API Reference › Addressing › LOA Documents

`POST /accounts/{account_id}/addressing/loa_documents`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/addressing/loa_documents`

Submit LOA document (pdf format) under the account.

Accepted token permissions (at least one required): `Magic Transit Write`, `IP Prefixes: Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`ip-address-management-prefixes-upload-loa-document.path.account_id`; string, required) — Identifier of a Cloudflare account.
  - maxLength: `32` · example: `"258def64c72dae45f3e4c8516e2111f2"`

## Request body (multipart/form-data)

_Required._

- `loa_document` (`ip-address-management-prefixes-upload-loa-document.loa_document`; string, required) — LOA document to upload.
  - example: `"@document.pdf"`

## Example request

```text
{
  "loa_document": "@document.pdf"
}
```

## Code samples

### cf CLI

```cf
cf addressing loa-documents create
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const loaDocument = await client.addressing.loaDocuments.create({
  account_id: '258def64c72dae45f3e4c8516e2111f2',
  loa_document: '@document.pdf',
});

console.log(loaDocument.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
loa_document = client.addressing.loa_documents.create(
    account_id="258def64c72dae45f3e4c8516e2111f2",
    loa_document="@document.pdf",
)
print(loa_document.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/addressing"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  loaDocument, err := client.Addressing.LOADocuments.New(context.TODO(), addressing.LOADocumentNewParams{
    AccountID: cloudflare.F("258def64c72dae45f3e4c8516e2111f2"),
    LOADocument: cloudflare.F("@document.pdf"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", loaDocument.ID)
}

```

## Responses

### 201

Upload LOA Document response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "account_id": "258def64c72dae45f3e4c8516e2111f2",
    "auto_generated": true,
    "created": "2014-01-01T05:20:00.12345Z",
    "filename": "site_loa_doc.pdf",
    "id": "d933b1530bc56c9953cf8ce166da8004",
    "size_bytes": 444,
    "verified": true,
    "verified_at": "2019-08-24T14:15:22Z"
  }
}
```

- `errors` (`ip-address-management-prefixes-upload-loa-document.response.201.errors`; array of object, required)
  - example: `[]`
  - `code` (`ip-address-management-prefixes-upload-loa-document.response.201.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`ip-address-management-prefixes-upload-loa-document.response.201.errors.message`; string, required)
  - `documentation_url` (`ip-address-management-prefixes-upload-loa-document.response.201.errors.documentation_url`; string, optional)
  - `source` (`ip-address-management-prefixes-upload-loa-document.response.201.errors.source`; object, optional)
    - `pointer` (`ip-address-management-prefixes-upload-loa-document.response.201.errors.source.pointer`; string, optional)
- `messages` (`ip-address-management-prefixes-upload-loa-document.response.201.messages`; array of object, required)
  - example: `[]`
  - `code` (`ip-address-management-prefixes-upload-loa-document.response.201.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ip-address-management-prefixes-upload-loa-document.response.201.messages.message`; string, required)
  - `documentation_url` (`ip-address-management-prefixes-upload-loa-document.response.201.messages.documentation_url`; string, optional)
  - `source` (`ip-address-management-prefixes-upload-loa-document.response.201.messages.source`; object, optional)
    - `pointer` (`ip-address-management-prefixes-upload-loa-document.response.201.messages.source.pointer`; string, optional)
- `success` (`ip-address-management-prefixes-upload-loa-document.response.201.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`ip-address-management-prefixes-upload-loa-document.response.201.result`; object, optional)
  - `account_id` (`ip-address-management-prefixes-upload-loa-document.response.201.result.account_id`; string, optional) — Identifier of a Cloudflare account.
    - maxLength: `32` · example: `"258def64c72dae45f3e4c8516e2111f2"`
  - `auto_generated` (`ip-address-management-prefixes-upload-loa-document.response.201.result.auto_generated`; boolean, optional) — Whether the LOA has been auto-generated for the prefix owner by Cloudflare.
    - example: `true`
  - `created` (`ip-address-management-prefixes-upload-loa-document.response.201.result.created`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `filename` (`ip-address-management-prefixes-upload-loa-document.response.201.result.filename`; string, optional) — Name of LOA document. Max file size 10MB, and supported filetype is pdf.
    - example: `"site_loa_doc.pdf"`
  - `id` (`ip-address-management-prefixes-upload-loa-document.response.201.result.id`; string, optional, nullable) — Identifier for the uploaded LOA document.
    - maxLength: `32` · example: `"d933b1530bc56c9953cf8ce166da8004"`
  - `size_bytes` (`ip-address-management-prefixes-upload-loa-document.response.201.result.size_bytes`; integer, optional) — File size of the uploaded LOA document.
    - example: `444`
  - `verified` (`ip-address-management-prefixes-upload-loa-document.response.201.result.verified`; boolean, optional) — Whether the LOA has been verified by Cloudflare staff.
    - example: `true`
  - `verified_at` (`ip-address-management-prefixes-upload-loa-document.response.201.result.verified_at`; string, optional, nullable) — Timestamp of the moment the LOA was marked as validated.
    - format: `date-time`

### 4XX

Upload LOA Document response failure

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
  "success": false,
  "result": null
}
```

- `errors` (`ip-address-management-prefixes-upload-loa-document.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`ip-address-management-prefixes-upload-loa-document.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`ip-address-management-prefixes-upload-loa-document.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`ip-address-management-prefixes-upload-loa-document.response.4XX.result`; object, required, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/addressing/loa-documents/methods/create/index.md
