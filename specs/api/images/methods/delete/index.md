---
title: "Delete image"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete image

Path: API Reference › Images

`DELETE /accounts/{account_id}/images/v1/{image_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/images/v1/{image_id}`

Delete an image on Cloudflare Images. On success, all copies of the image are deleted and purged from cache.

Accepted token permissions (at least one required): `Images Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `image_id` (`cloudflare-images-delete-image.path.image_id`; string, required) — Image unique identifier.
  - maxLength: `32` · example: `"107b9558-dd06-4bbd-5fef-9c2c16bb7900"`
- `account_id` (`cloudflare-images-delete-image.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf images delete <image-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/images/v1/$IMAGE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const v1 = await client.images.v1.delete('image_id', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(v1);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
v1 = client.images.v1.delete(
    image_id="image_id",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(v1)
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
  v1, err := client.Images.V1.Delete(
    context.TODO(),
    "image_id",
    images.V1DeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", v1)
}

```

### Terraform

```terraform
resource "cloudflare_image" "example_image" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  id = "id"
  creator = "creator"
  file = "Example data"
  metadata = jsonencode({})
  require_signed_urls = true
  url = "https://example.com/path/to/logo.png"
}

# Import an existing cloudflare_image:
# terraform import cloudflare_image.example '<account_id>/<image_id>'
```

## Responses

### 200

Delete image response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {},
  "success": true
}
```

- `errors` (`cloudflare-images-delete-image.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-delete-image.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-delete-image.response.200.errors.message`; string, required)
- `messages` (`cloudflare-images-delete-image.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-delete-image.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-delete-image.response.200.messages.message`; string, required)
- `result` (`cloudflare-images-delete-image.response.200.result`; object, required)
  - example: `{}`
- `success` (`cloudflare-images-delete-image.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Delete image response failure

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {},
  "success": true
}
```

Any of the following:

- `images_deleted_response`
  - `errors` (`images_deleted_response.errors`; array of object, required)
    - example: `[]`
    - `code` (`images_deleted_response.errors.code`; integer, required)
      - minimum: `1000`
    - `message` (`images_deleted_response.errors.message`; string, required)
  - `messages` (`images_deleted_response.messages`; array of object, required)
    - example: `[]`
    - `code` (`images_deleted_response.messages.code`; integer, required)
      - minimum: `1000`
    - `message` (`images_deleted_response.messages.message`; string, required)
  - `result` (`images_deleted_response.result`; object, required)
    - example: `{}`
  - `success` (`images_deleted_response.success`; boolean, required) — Whether the API call was successful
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


Source: https://docs.cf-api-docs.workers.dev/api/images/methods/delete/index.md
