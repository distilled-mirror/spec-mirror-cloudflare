---
title: "Download LOA Document"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Download LOA Document

Path: API Reference › Addressing › LOA Documents

`GET /accounts/{account_id}/addressing/loa_documents/{loa_document_id}/download`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/addressing/loa_documents/{loa_document_id}/download`

Download specified LOA document under the account.

Accepted token permissions (at least one required): `Magic Transit Read`, `Magic Transit Write`, `IP Prefixes: Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `loa_document_id` (`ip-address-management-prefixes-download-loa-document.path.loa_document_id`; string, required) — Identifier for the uploaded LOA document.
  - maxLength: `32` · example: `"d933b1530bc56c9953cf8ce166da8004"`
- `account_id` (`ip-address-management-prefixes-download-loa-document.path.account_id`; string, required) — Identifier of a Cloudflare account.
  - maxLength: `32` · example: `"258def64c72dae45f3e4c8516e2111f2"`

## Code samples

### cf CLI

```cf
cf addressing loa-documents get <loa-document-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/addressing/loa_documents/$LOA_DOCUMENT_ID/download \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const loaDocument = await client.addressing.loaDocuments.get('d933b1530bc56c9953cf8ce166da8004', {
  account_id: '258def64c72dae45f3e4c8516e2111f2',
});

console.log(loaDocument);

const content = await loaDocument.blob();
console.log(content);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
loa_document = client.addressing.loa_documents.get(
    loa_document_id="d933b1530bc56c9953cf8ce166da8004",
    account_id="258def64c72dae45f3e4c8516e2111f2",
)
print(loa_document)
content = loa_document.read()
print(content)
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
  loaDocument, err := client.Addressing.LOADocuments.Get(
    context.TODO(),
    "d933b1530bc56c9953cf8ce166da8004",
    addressing.LOADocumentGetParams{
      AccountID: cloudflare.F("258def64c72dae45f3e4c8516e2111f2"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", loaDocument)
}

```

## Responses

### 200

Download LOA Document response

#### Example

```text
string
```

#### Body (application/pdf)

Type: `string`

- format: `binary`

### 4XX

Download LOA Document response failure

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

- `errors` (`ip-address-management-prefixes-download-loa-document.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`ip-address-management-prefixes-download-loa-document.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`ip-address-management-prefixes-download-loa-document.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`ip-address-management-prefixes-download-loa-document.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/addressing/loa-documents/methods/get/index.md
