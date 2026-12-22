---
title: "List extensions"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List extensions

Path: API Reference › Registrar › Extensions

`GET /accounts/{account_id}/registrar/extensions`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/registrar/extensions`

Returns metadata and JSON Schema documents describing the expected input
structure for registration and transfer operations on each supported
extension (TLD).

This endpoint uses cursor-based pagination. Results are ordered by
extension name by default. To fetch the next page, pass the `cursor`
value from the `result_info` object in the response as the `cursor`
query parameter in your next request. An empty `cursor` string
indicates there are no more pages.

Supports HTTP conditional GET via `ETag`. Include the `ETag` value
from a previous response in an `If-None-Match` header to receive a
`304 Not Modified` when the data has not changed.

Accepted token permissions (at least one required): `Registrar Domains Admin`, `Registrar Domains Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`registrar-extension-list.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `name` (`registrar-extension-list.query.name`; string, optional) — Filter extensions by exact name match. For example, `name=com` returns only the `com` extension.
  - example: `"com"`
- `cursor` (`registrar-extension-list.query.cursor`; string, optional) — Opaque token from a previous response's `result_info.cursor`. Pass this value to fetch the next page of results. Omit (or pass an empty string) for the first page.
  - maxLength: `256`
- `per_page` (`registrar-extension-list.query.per_page`; integer, optional) — Number of items to return per page.
  - maximum: `50` · minimum: `1` · default: `20`
- `direction` (`registrar-extension-list.query.direction`; string, optional) — Sort direction for results. Defaults to ascending order.
  - one of `"asc"`, `"desc"` · default: `"asc"`
- `sort_by` (`registrar-extension-list.query.sort_by`; string, optional) — Column to sort results by. Defaults to `name` when omitted.
  - one of `"name"`, `"created_at"`, `"updated_at"` · default: `"name"`

## Code samples

### cf CLI

```cf
cf registrar extensions list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/registrar/extensions \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const extensionListResponse of client.registrar.extensions.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(extensionListResponse.metadata);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.registrar.extensions.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.metadata)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/registrar"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Registrar.Extensions.List(context.TODO(), registrar.ExtensionListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Successfully returned extensions.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": [
    {
      "metadata": {
        "name": "string",
        "tld": "string"
      },
      "registration_schema": {},
      "transfer_schema": {}
    }
  ],
  "success": true,
  "result_info": {
    "count": 0,
    "cursor": "string",
    "per_page": 0
  }
}
```

Headers:

- `ETag` (`registrar-extension-list.response.200.header.ETag`; string, optional) — Opaque identifier for the current version of the response. Send this value in the `If-None-Match` header on subsequent requests to enable conditional GET.

Body:

- `errors` (`registrar-extension-list.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`registrar-extension-list.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`registrar-extension-list.response.200.errors.message`; string, required)
  - `source` (`registrar-extension-list.response.200.errors.source`; object, optional) — Location of the invalid value that caused the error.
    - `pointer` (`registrar-extension-list.response.200.errors.source.pointer`; string, required) — JSON Pointer to the invalid or missing request value.
- `messages` (`registrar-extension-list.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`registrar-extension-list.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`registrar-extension-list.response.200.messages.message`; string, required)
  - `source` (`registrar-extension-list.response.200.messages.source`; object, optional) — Location of the invalid value that caused the error.
    - `pointer` (`registrar-extension-list.response.200.messages.source.pointer`; string, required) — JSON Pointer to the invalid or missing request value.
- `result` (`registrar-extension-list.response.200.result`; array of object, required)
  - `metadata` (`registrar-extension-list.response.200.result.metadata`; object, required) — Extension metadata.
    - `name` (`registrar-extension-list.response.200.result.metadata.name`; string, required) — The full name of the extension. For example, "co.uk", or "uk".
    - `tld` (`registrar-extension-list.response.200.result.metadata.tld`; string, required) — The TLD of the extension. For example, for "co.uk", it is "uk". For "uk", it is "uk".
  - `registration_schema` (`registrar-extension-list.response.200.result.registration_schema`; object, required) — JSON Schema describing the expected input structure for registration operations on this extension.
  - `transfer_schema` (`registrar-extension-list.response.200.result.transfer_schema`; object, required) — JSON Schema describing the expected input structure for transfer operations on this extension.
- `success` (`registrar-extension-list.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`registrar-extension-list.response.200.result_info`; object, optional) — Cursor-based pagination metadata.
  - `count` (`registrar-extension-list.response.200.result_info.count`; integer, optional) — Number of items in the current result set.
  - `cursor` (`registrar-extension-list.response.200.result_info.cursor`; string, optional) — Opaque token for the next page. Empty string when no more pages.
  - `per_page` (`registrar-extension-list.response.200.result_info.per_page`; integer, optional) — Number of items per page.

### 304

Not Modified — client cache is current. Returned when the request includes an `If-None-Match` header matching the current ETag.

### 4XX

List extensions failure.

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

- `errors` (`registrar-extension-list.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`registrar-extension-list.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`registrar-extension-list.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`registrar-extension-list.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/registrar/extensions/methods/list/index.md
