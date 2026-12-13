---
title: "Delete Signing Key"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Signing Key

Path: API Reference › Images › Keys

`DELETE /accounts/{account_id}/images/v1/keys/{signing_key_name}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/images/v1/keys/{signing_key_name}`

Delete a CF Images signing key with specified name. Returns all keys available.
When the last key is removed, a new default signing key will be generated.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `signing_key_name` (`cloudflare-images-keys-delete-signing-key.path.signing_key_name`; string, required)
  - maxLength: `20` · pattern: `^[a-zA-Z0-9]+$` · example: `"someKey"`
- `account_id` (`cloudflare-images-keys-delete-signing-key.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf images keys delete <signing-key-name>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/images/v1/keys/$SIGNING_KEY_NAME \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const key = await client.images.v1.keys.delete('someKey', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(key.keys);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
key = client.images.v1.keys.delete(
    signing_key_name="someKey",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(key.keys)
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
  key, err := client.Images.V1.Keys.Delete(
    context.TODO(),
    "someKey",
    images.V1KeyDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", key.Keys)
}

```

## Responses

### 200

Delete Signing Key response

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

- `errors` (`cloudflare-images-keys-delete-signing-key.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-keys-delete-signing-key.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-keys-delete-signing-key.response.200.errors.message`; string, required)
- `messages` (`cloudflare-images-keys-delete-signing-key.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-keys-delete-signing-key.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-keys-delete-signing-key.response.200.messages.message`; string, required)
- `result` (`cloudflare-images-keys-delete-signing-key.response.200.result`; object, required)
  - `keys` (`cloudflare-images-keys-delete-signing-key.response.200.result.keys`; array of object, optional)
    - `name` (`cloudflare-images-keys-delete-signing-key.response.200.result.keys.name`; string, optional) — Key name.
      - example: `"default"`
    - `value` (`cloudflare-images-keys-delete-signing-key.response.200.result.keys.value`; string, optional) — Key value.
      - example: `"Oix0bbNaT8Rge9PuyxUBrjI6zrgnsyJ5="`
- `success` (`cloudflare-images-keys-delete-signing-key.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Delete Signing Key response failure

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


Source: https://docs.cf-api-docs.workers.dev/api/images/keys/methods/delete/index.md
