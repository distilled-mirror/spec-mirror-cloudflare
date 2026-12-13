---
title: "List Objects in a Durable Object namespace"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Objects in a Durable Object namespace

Path: API Reference › Durable Objects › Namespaces › Objects

`GET /accounts/{account_id}/workers/durable_objects/namespaces/{id}/objects`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/durable_objects/namespaces/{id}/objects`

Returns the Durable Objects in a given Durable Object namespace.

Accepted token permissions (at least one required): `Workers Scripts Write`, `Workers Scripts Read`, `Workers Admin`, `Workers Editor`, `Workers Content Read-Only`, `Workers Metadata Read-Only`, `Individual Workers Admin`, `Individual Workers Editor`, `Individual Workers Content Read-Only`, `Individual Workers Metadata Read-Only`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`durable-objects-namespace-list-objects.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `id` (`durable-objects-namespace-list-objects.path.id`; string, required) — ID of the namespace.
  - example: `"5fd1cafff895419c8bcc647fc64ab8f0"`

## Query parameters

- `limit` (`durable-objects-namespace-list-objects.query.limit`; number, optional) — The number of objects to return. The cursor attribute may be used to iterate over the next batch of objects if there are more than the limit.
  - maximum: `10000` · minimum: `10` · default: `1000`
- `cursor` (`durable-objects-namespace-list-objects.query.cursor`; string, optional) — Opaque token indicating the position from which to continue when requesting the next set of records. A valid value for the cursor can be obtained from the cursors object in the result_info structure.
  - example: `"AAAAANuhDN7SjacTnSVsDu3WW1Lvst6dxJGTjRY5BhxPXdf6L6uTcpd_NVtjhn11OUYRsVEykxoUwF-JQU4dn6QylZSKTOJuG0indrdn_MlHpMRtsxgXjs-RPdHYIVm3odE_uvEQ_dTQGFm8oikZMohns34DLBgrQpc"`

## Code samples

### cf CLI

```cf
cf durable-objects namespaces objects list \
    --id <id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/durable_objects/namespaces/$ID/objects \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const durableObject of client.durableObjects.namespaces.objects.list(
  '5fd1cafff895419c8bcc647fc64ab8f0',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
)) {
  console.log(durableObject.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.durable_objects.namespaces.objects.list(
    id="5fd1cafff895419c8bcc647fc64ab8f0",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/durable_objects"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.DurableObjects.Namespaces.Objects.List(
    context.TODO(),
    "5fd1cafff895419c8bcc647fc64ab8f0",
    durable_objects.NamespaceObjectListParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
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

List Objects response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000,
    "total_pages": 100,
    "cursor": "AAAAANuhDN7SjacTnSVsDu3WW1Lvst6dxJGTjRY5BhxPXdf6L6uTcpd_NVtjhn11OUYRsVEykxoUwF-JQU4dn6QylZSKTOJuG0indrdn_MlHpMRtsxgXjs-RPdHYIVm3odE_uvEQ_dTQGFm8oikZMohns34DLBgrQpc"
  },
  "result": [
    {
      "hasStoredData": true,
      "id": "fe7803fc55b964e09d94666545aab688d360c6bda69ba349ced1e5f28d2fc2c8"
    }
  ]
}
```

- `errors` (`durable-objects-namespace-list-objects.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`durable-objects-namespace-list-objects.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`durable-objects-namespace-list-objects.response.200.errors.message`; string, required)
  - `documentation_url` (`durable-objects-namespace-list-objects.response.200.errors.documentation_url`; string, optional)
  - `source` (`durable-objects-namespace-list-objects.response.200.errors.source`; object, optional)
    - `pointer` (`durable-objects-namespace-list-objects.response.200.errors.source.pointer`; string, optional)
- `messages` (`durable-objects-namespace-list-objects.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`durable-objects-namespace-list-objects.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`durable-objects-namespace-list-objects.response.200.messages.message`; string, required)
  - `documentation_url` (`durable-objects-namespace-list-objects.response.200.messages.documentation_url`; string, optional)
  - `source` (`durable-objects-namespace-list-objects.response.200.messages.source`; object, optional)
    - `pointer` (`durable-objects-namespace-list-objects.response.200.messages.source.pointer`; string, optional)
- `success` (`durable-objects-namespace-list-objects.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`durable-objects-namespace-list-objects.response.200.result_info`; object, optional)
  - `count` (`durable-objects-namespace-list-objects.response.200.result_info.count`; number, optional) — Total results returned based on your list parameters.
    - example: `1`
  - `cursor` (`durable-objects-namespace-list-objects.response.200.result_info.cursor`; string, optional) — Opaque token indicating the position from which to continue when requesting the next set of records. A valid value for the cursor can be obtained from the cursors object in the result_info structure.
    - example: `"AAAAANuhDN7SjacTnSVsDu3WW1Lvst6dxJGTjRY5BhxPXdf6L6uTcpd_NVtjhn11OUYRsVEykxoUwF-JQU4dn6QylZSKTOJuG0indrdn_MlHpMRtsxgXjs-RPdHYIVm3odE_uvEQ_dTQGFm8oikZMohns34DLBgrQpc"`
- `result` (`durable-objects-namespace-list-objects.response.200.result`; array of object, optional)
  - `hasStoredData` (`durable-objects-namespace-list-objects.response.200.result.hasStoredData`; boolean, optional) — Whether the Durable Object has stored data.
    - example: `true`
  - `id` (`durable-objects-namespace-list-objects.response.200.result.id`; string, optional) — ID of the Durable Object.
    - example: `"fe7803fc55b964e09d94666545aab688d360c6bda69ba349ced1e5f28d2fc2c8"`

### 4XX

List Objects response failure.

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

- `errors` (`durable-objects-namespace-list-objects.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`durable-objects-namespace-list-objects.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`durable-objects-namespace-list-objects.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`durable-objects-namespace-list-objects.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/durable-objects/namespaces/objects/methods/list/index.md
