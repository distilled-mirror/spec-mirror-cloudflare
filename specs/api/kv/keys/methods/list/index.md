---
title: "List keys in a namespace"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List keys in a namespace

Path: API Reference › KV › Keys

`GET /accounts/{account_id}/storage/kv/namespaces/{namespace_id}/keys`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/storage/kv/namespaces/{namespace_id}/keys`

Lists key names in the specified Workers KV namespace, with expiration times and metadata when present. Use `prefix` to filter names and `cursor` to request the next page. Values are not included.

Accepted token permissions (at least one required): `Workers KV Storage Write`, `Workers KV Storage Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `namespace_id` (`workers-kv-namespace-list-a-namespace'-s-keys.path.namespace_id`; string, required) — ID of the Workers KV namespace.
  - maxLength: `32` · example: `"0f2ac74b498b48028cb68387c421e279"`
- `account_id` (`workers-kv-namespace-list-a-namespace'-s-keys.path.account_id`; string, required) — ID of the Cloudflare account that owns the Workers KV namespaces.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `limit` (`workers-kv-namespace-list-a-namespace'-s-keys.query.limit`; number, optional) — Maximum number of keys to return in one response. Pass `result_info.cursor` from the response as `cursor` to request the next page.
  - maximum: `1000` · minimum: `10` · default: `1000`
- `prefix` (`workers-kv-namespace-list-a-namespace'-s-keys.query.prefix`; string, optional) — Filters returned keys by a name prefix. Exact matches and any key names that begin with the prefix will be returned.
  - example: `"My-Prefix"`
- `cursor` (`workers-kv-namespace-list-a-namespace'-s-keys.query.cursor`; string, optional) — Opaque pagination token from `result_info.cursor` in the previous response. Pass it unchanged to request the next page of keys.
  - example: `"6Ck1la0VxJ0djhidm1MdX2FyDGxLKVeeHZZmORS_8XeSuhz9SjIJRaSa2lnsF01tQOHrfTGAP3R5X1Kv5iVUuMbNKhWNAXHOl6ePB0TUL8nw"`

## Code samples

### cf CLI

```cf
cf kv keys list \
    --namespace-id <namespace-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/storage/kv/namespaces/$NAMESPACE_ID/keys \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const key of client.kv.namespaces.keys.list('0f2ac74b498b48028cb68387c421e279', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(key.name);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.kv.namespaces.keys.list(
    namespace_id="0f2ac74b498b48028cb68387c421e279",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.name)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/kv"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.KV.Namespaces.Keys.List(
    context.TODO(),
    "0f2ac74b498b48028cb68387c421e279",
    kv.NamespaceKeyListParams{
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

List a Namespace's Keys response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "expiration": 1577836800,
      "metadata": {
        "someMetadataKey": "someMetadataValue"
      },
      "name": "My-Key"
    }
  ],
  "result_info": {
    "count": 1,
    "cursor": "6Ck1la0VxJ0djhidm1MdX2FyDGxLKVeeHZZmORS_8XeSuhz9SjIJRaSa2lnsF01tQOHrfTGAP3R5X1Kv5iVUuMbNKhWNAXHOl6ePB0TUL8nw"
  }
}
```

- `errors` (`workers-kv-namespace-list-a-namespace'-s-keys.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`workers-kv-namespace-list-a-namespace'-s-keys.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`workers-kv-namespace-list-a-namespace'-s-keys.response.200.errors.message`; string, required)
- `messages` (`workers-kv-namespace-list-a-namespace'-s-keys.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`workers-kv-namespace-list-a-namespace'-s-keys.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`workers-kv-namespace-list-a-namespace'-s-keys.response.200.messages.message`; string, required)
- `success` (`workers-kv-namespace-list-a-namespace'-s-keys.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`workers-kv-namespace-list-a-namespace'-s-keys.response.200.result`; array of object, optional)
  - `name` (`workers-kv-namespace-list-a-namespace'-s-keys.response.200.result.name`; string, required) — A key's name. The name may be at most 512 bytes. All printable, non-whitespace characters are valid. Use percent-encoding to define key names as part of a URL.
    - maxLength: `512` · example: `"My-Key"`
  - `expiration` (`workers-kv-namespace-list-a-namespace'-s-keys.response.200.result.expiration`; number, optional) — The time, measured in number of seconds since the UNIX epoch, at which the key will expire. This property is omitted for keys that will not expire.
    - example: `1577836800`
  - `metadata` (`workers-kv-namespace-list-a-namespace'-s-keys.response.200.result.metadata`; workers-kv\_list\_metadata, optional) — Arbitrary JSON that is associated with a key.
    - example: `{"someMetadataKey":"someMetadataValue"}`
    - any of the following:
      - `string`
      - `number`
      - `integer`
      - `boolean`
      - `object`
      - `array<unknown>`
        - any of the following:
          - `string`
          - `number`
          - `integer`
          - `boolean`
          - `object`
          - `array<unknown>`
- `result_info` (`workers-kv-namespace-list-a-namespace'-s-keys.response.200.result_info`; object, optional)
  - `count` (`workers-kv-namespace-list-a-namespace'-s-keys.response.200.result_info.count`; number, optional) — Total results returned based on your list parameters.
    - example: `1`
  - `cursor` (`workers-kv-namespace-list-a-namespace'-s-keys.response.200.result_info.cursor`; string, optional) — Opaque pagination token returned in `result_info.cursor`. Pass it unchanged as the `cursor` query parameter to request the next page of keys.
    - example: `"6Ck1la0VxJ0djhidm1MdX2FyDGxLKVeeHZZmORS_8XeSuhz9SjIJRaSa2lnsF01tQOHrfTGAP3R5X1Kv5iVUuMbNKhWNAXHOl6ePB0TUL8nw"`

### 4XX

List a Namespace's Keys response failure.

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
  "result": {},
  "success": false
}
```

- `errors` (`workers-kv-namespace-list-a-namespace'-s-keys.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`workers-kv-namespace-list-a-namespace'-s-keys.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`workers-kv-namespace-list-a-namespace'-s-keys.response.4XX.result`; object, required, nullable)
- `success` (`workers-kv-namespace-list-a-namespace'-s-keys.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/kv/keys/methods/list/index.md
