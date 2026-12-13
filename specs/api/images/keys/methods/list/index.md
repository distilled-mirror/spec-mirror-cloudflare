---
title: "List Signing Keys"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Signing Keys

Path: API Reference › Images › Keys

`GET /accounts/{account_id}/images/v1/keys`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/images/v1/keys`

List your CF Images signing keys.

Accepted token permissions (at least one required): `Images Metadata Read`, `Images Read`, `Images Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudflare-images-keys-list-signing-keys.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf images keys list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/images/v1/keys \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const keys = await client.images.v1.keys.list({ account_id: '023e105f4ecef8ad9ca31a8372d0c353' });

console.log(keys.keys);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
keys = client.images.v1.keys.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(keys.keys)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/images"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  keys, err := client.Images.V1.Keys.List(context.TODO(), images.V1KeyListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", keys.Keys)
}

```

## Responses

### 200

List Signing Keys response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "keys": [
      {
        "name": "default",
        "value": "Oix0bbNaT8Rge9PuyxUBrjI6zrgnsyJ5="
      }
    ]
  },
  "success": true
}
```

- `errors` (`cloudflare-images-keys-list-signing-keys.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-keys-list-signing-keys.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-keys-list-signing-keys.response.200.errors.message`; string, required)
- `messages` (`cloudflare-images-keys-list-signing-keys.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-keys-list-signing-keys.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-keys-list-signing-keys.response.200.messages.message`; string, required)
- `result` (`cloudflare-images-keys-list-signing-keys.response.200.result`; object, required)
  - `keys` (`cloudflare-images-keys-list-signing-keys.response.200.result.keys`; array of object, optional)
    - `name` (`cloudflare-images-keys-list-signing-keys.response.200.result.keys.name`; string, optional) — Key name.
      - example: `"default"`
    - `value` (`cloudflare-images-keys-list-signing-keys.response.200.result.keys.value`; string, optional) — Key value.
      - example: `"Oix0bbNaT8Rge9PuyxUBrjI6zrgnsyJ5="`
- `success` (`cloudflare-images-keys-list-signing-keys.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

List Signing Keys response failure

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "keys": [
      {
        "name": "default",
        "value": "Oix0bbNaT8Rge9PuyxUBrjI6zrgnsyJ5="
      }
    ]
  },
  "success": true
}
```

Any of the following:

- `images_image_key_response_collection`
  - `errors` (`images_image_key_response_collection.errors`; array of object, required)
    - example: `[]`
    - `code` (`images_image_key_response_collection.errors.code`; integer, required)
      - minimum: `1000`
    - `message` (`images_image_key_response_collection.errors.message`; string, required)
  - `messages` (`images_image_key_response_collection.messages`; array of object, required)
    - example: `[]`
    - `code` (`images_image_key_response_collection.messages.code`; integer, required)
      - minimum: `1000`
    - `message` (`images_image_key_response_collection.messages.message`; string, required)
  - `result` (`images_image_key_response_collection.result`; object, required)
    - `keys` (`images_image_key_response_collection.result.keys`; array of object, optional)
      - `name` (`images_image_key_response_collection.result.keys.name`; string, optional) — Key name.
        - example: `"default"`
      - `value` (`images_image_key_response_collection.result.keys.value`; string, optional) — Key value.
        - example: `"Oix0bbNaT8Rge9PuyxUBrjI6zrgnsyJ5="`
  - `success` (`images_image_key_response_collection.success`; boolean, required) — Whether the API call was successful
    - one of `true` · example: `true`
- `images_api-response-common-failure`
  - `errors` (`images_api-response-common-failure.errors`; array of object, required)
    - example: `[{"code":7003,"message":"No route for the URI"}]`
  - `messages` (`images_api-response-common-failure.messages`; array of object, required)
    - example: `[]`
  - `result` (`images_api-response-common-failure.result`; object, required, nullable)
    - one of `null`
  - `success` (`images_api-response-common-failure.success`; boolean, required) — Whether the API call was successful
    - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/images/keys/methods/list/index.md
