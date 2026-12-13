---
title: "Download image"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Download image

Path: API Reference › Images

`GET /accounts/{account_id}/images/v1/{image_id}/blob`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/images/v1/{image_id}/blob`

Download an image from CF Images. For most images this will be the originally uploaded file. For larger images it can be a near-lossless version of the original.

Accepted token permissions (at least one required): `Images Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `image_id` (`cloudflare-images-base-image.path.image_id`; string, required) — Image unique identifier.
  - maxLength: `32` · example: `"107b9558-dd06-4bbd-5fef-9c2c16bb7900"`
- `account_id` (`cloudflare-images-base-image.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf images get-blob <image-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/images/v1/$IMAGE_ID/blob \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const blob = await client.images.v1.blobs.get('image_id', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(blob);

const content = await blob.blob();
console.log(content);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
blob = client.images.v1.blobs.get(
    image_id="image_id",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(blob)
content = blob.read()
print(content)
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
  blob, err := client.Images.V1.Blobs.Get(
    context.TODO(),
    "image_id",
    images.V1BlobGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", blob)
}

```

## Responses

### 200

Base image response. Returns uploaded image data.

#### Example

```text
string
```

#### Body (image/*)

Type: `string`

- format: `binary`

### 4XX

Base image response failure

#### Example

```json
"<image blob data>"
```

Any of the following:

- `images_image_response_blob`
  - any of the following:
    - `string`
    - `object`
- `images_api-response-common-failure`
  - `errors` (`images_api-response-common-failure.errors`; array of object, required)
    - example: `[{"code":7003,"message":"No route for the URI"}]`
  - `messages` (`images_api-response-common-failure.messages`; array of object, required)
    - example: `[]`
  - `result` (`images_api-response-common-failure.result`; object, required, nullable)
    - one of `null`
  - `success` (`images_api-response-common-failure.success`; boolean, required) — Whether the API call was successful
    - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/images/methods/get-blob/index.md
