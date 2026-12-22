---
title: "Get extension"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get extension

Path: API Reference › Registrar Sandbox › Extensions

`GET /accounts/{account_id}/registrar-sandbox/extensions/{extension}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/registrar-sandbox/extensions/{extension}`

Returns metadata and JSON Schema documents describing the expected input
structure for registration and transfer operations on a specific
extension (TLD).

Supports HTTP conditional GET via `ETag`. Include the `ETag` value
from a previous response in an `If-None-Match` header to receive a
`304 Not Modified` when the data has not changed.

Accepted token permissions (at least one required): `Registrar Sandbox Domains Read`, `Registrar Sandbox Domains Admin`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`sandbox-registrar-extension-get.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `extension` (`sandbox-registrar-extension-get.path.extension`; string, required) — The extension name (e.g., `com`, `co.uk`).
  - example: `"com"`

## Code samples

### cf CLI

```cf
cf registrar-sandbox extensions get <extension>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/registrar-sandbox/extensions/$EXTENSION \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const extension = await client.registrarSandbox.extensions.get('com', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(extension.metadata);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
extension = client.registrar_sandbox.extensions.get(
    extension="com",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(extension.metadata)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/registrar_sandbox"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  extension, err := client.RegistrarSandbox.Extensions.Get(
    context.TODO(),
    "com",
    registrar_sandbox.ExtensionGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", extension.Metadata)
}

```

## Responses

### 200

Successfully returned extension.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "metadata": {
      "name": "string",
      "tld": "string"
    },
    "registration_schema": {},
    "transfer_schema": {}
  },
  "success": true
}
```

Headers:

- `ETag` (`sandbox-registrar-extension-get.response.200.header.ETag`; string, optional) — Opaque identifier for the current version of the response. Send this value in the `If-None-Match` header on subsequent requests to enable conditional GET.

Body:

- `errors` (`sandbox-registrar-extension-get.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`sandbox-registrar-extension-get.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`sandbox-registrar-extension-get.response.200.errors.message`; string, required)
  - `source` (`sandbox-registrar-extension-get.response.200.errors.source`; object, optional) — Location of the invalid value that caused the error.
    - `pointer` (`sandbox-registrar-extension-get.response.200.errors.source.pointer`; string, required) — JSON Pointer to the invalid or missing request value.
- `messages` (`sandbox-registrar-extension-get.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`sandbox-registrar-extension-get.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`sandbox-registrar-extension-get.response.200.messages.message`; string, required)
  - `source` (`sandbox-registrar-extension-get.response.200.messages.source`; object, optional) — Location of the invalid value that caused the error.
    - `pointer` (`sandbox-registrar-extension-get.response.200.messages.source.pointer`; string, required) — JSON Pointer to the invalid or missing request value.
- `result` (`sandbox-registrar-extension-get.response.200.result`; object, required) — Extension entry with metadata and JSON Schema documents for registration and transfer operations.
  - `metadata` (`sandbox-registrar-extension-get.response.200.result.metadata`; object, required) — Extension metadata.
    - `name` (`sandbox-registrar-extension-get.response.200.result.metadata.name`; string, required) — The full name of the extension. For example, "co.uk", or "uk".
    - `tld` (`sandbox-registrar-extension-get.response.200.result.metadata.tld`; string, required) — The TLD of the extension. For example, for "co.uk", it is "uk". For "uk", it is "uk".
  - `registration_schema` (`sandbox-registrar-extension-get.response.200.result.registration_schema`; object, required) — JSON Schema describing the expected input structure for registration operations on this extension.
  - `transfer_schema` (`sandbox-registrar-extension-get.response.200.result.transfer_schema`; object, required) — JSON Schema describing the expected input structure for transfer operations on this extension.
- `success` (`sandbox-registrar-extension-get.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 304

Not Modified — client cache is current. Returned when the request includes an `If-None-Match` header matching the current ETag.

### 4XX

Get extension failure.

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

- `errors` (`sandbox-registrar-extension-get.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`sandbox-registrar-extension-get.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`sandbox-registrar-extension-get.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`sandbox-registrar-extension-get.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/registrar-sandbox/extensions/methods/get/index.md
