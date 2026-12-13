---
title: "Delete a variant"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a variant

Path: API Reference › Images › Variants

`DELETE /accounts/{account_id}/images/v1/variants/{variant_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/images/v1/variants/{variant_id}`

Delete a CF Images variant. This will purge the cache for all images associated with the variant.

Accepted token permissions (at least one required): `Images Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `variant_id` (`cloudflare-images-variants-delete-a-variant.path.variant_id`; string, required)
  - maxLength: `99` · pattern: `^[a-zA-Z0-9]+$` · example: `"hero"`
- `account_id` (`cloudflare-images-variants-delete-a-variant.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf images variants delete <variant-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/images/v1/variants/$VARIANT_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const variant = await client.images.v1.variants.delete('hero', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(variant);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
variant = client.images.v1.variants.delete(
    variant_id="hero",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(variant)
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
  variant, err := client.Images.V1.Variants.Delete(
    context.TODO(),
    "hero",
    images.V1VariantDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", variant)
}

```

### Terraform

```terraform
resource "cloudflare_image_variant" "example_image_variant" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  id = "hero"
  options = {
    fit = "scale-down"
    height = 768
    metadata = "none"
    width = 1366
  }
  never_require_signed_urls = true
}

# Import an existing cloudflare_image_variant:
# terraform import cloudflare_image_variant.example '<account_id>/<variant_id>'
```

## Responses

### 200

Delete a variant response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {},
  "success": true
}
```

- `errors` (`cloudflare-images-variants-delete-a-variant.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-variants-delete-a-variant.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-variants-delete-a-variant.response.200.errors.message`; string, required)
- `messages` (`cloudflare-images-variants-delete-a-variant.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-variants-delete-a-variant.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-variants-delete-a-variant.response.200.messages.message`; string, required)
- `result` (`cloudflare-images-variants-delete-a-variant.response.200.result`; object, required)
  - example: `{}`
- `success` (`cloudflare-images-variants-delete-a-variant.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Delete a variant response failure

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


Source: https://docs.cf-api-docs.workers.dev/api/images/variants/methods/delete/index.md
