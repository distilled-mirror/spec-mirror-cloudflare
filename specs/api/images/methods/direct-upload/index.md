---
title: "Create authenticated direct upload URL V2"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create authenticated direct upload URL V2

Path: API Reference › Images

`POST /accounts/{account_id}/images/v2/direct_upload`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/images/v2/direct_upload`

Direct uploads allow users to upload images without API keys. A common use case are web apps, client-side applications, or mobile devices where users upload content directly to Cloudflare Images. This method creates a draft record for a future image. It returns an upload URL and an image identifier. To verify if the image itself has been uploaded, send an image details request (accounts/:account_identifier/images/v1/:identifier), and check that the `draft: true` property is not present.

Accepted token permissions (at least one required): `Images Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`cloudflare-images-create-authenticated-direct-upload-url-v-2.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body (multipart/form-data)

_Required._

- `creator` (`cloudflare-images-create-authenticated-direct-upload-url-v-2.creator`; string, optional) — Can set the creator field with an internal user ID.
- `expiry` (`cloudflare-images-create-authenticated-direct-upload-url-v-2.expiry`; string, optional) — The date after which the upload will not be accepted. Minimum: Now + 2 minutes. Maximum: Now + 6 hours.
  - format: `date-time` · default: `"Now + 30 minutes"` · example: `"2021-01-02T02:20:00Z"`
- `id` (`cloudflare-images-create-authenticated-direct-upload-url-v-2.id`; string, optional) — Optional Image Custom ID. Up to 1024 chars. Can include any number of subpaths, and utf8 characters. Cannot start nor end with a / (forward slash). Cannot be a UUID.
  - maxLength: `1024` · example: `"this/is/my-customid"`
- `metadata` (`cloudflare-images-create-authenticated-direct-upload-url-v-2.metadata`; object, optional) — User modifiable key-value store. Can be used for keeping references to another system of record, for managing images.
- `requireSignedURLs` (`cloudflare-images-create-authenticated-direct-upload-url-v-2.requireSignedURLs`; boolean, optional) — Indicates whether the image requires a signature token to be accessed.
  - default: `false` · example: `true`

## Example request

```text
{
  "creator": "string",
  "expiry": "2021-01-02T02:20:00Z",
  "id": "this/is/my-customid",
  "metadata": {},
  "requireSignedURLs": true
}
```

## Code samples

### cf CLI

```cf
cf images direct-upload
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const directUpload = await client.images.v2.directUploads.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(directUpload.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
direct_upload = client.images.v2.direct_uploads.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(direct_upload.id)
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
  directUpload, err := client.Images.V2.DirectUploads.New(context.TODO(), images.V2DirectUploadNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", directUpload.ID)
}

```

## Responses

### 200

Create authenticated direct upload URL V2 response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "id": "e22e9e6b-c02b-42fd-c405-6c32af5fe600",
    "uploadURL": "https://upload.imagedelivery.net/FxUufywByo0m2v3xhKSiU8/e22e9e6b-c02b-42fd-c405-6c32af5fe600"
  },
  "success": true
}
```

- `errors` (`cloudflare-images-create-authenticated-direct-upload-url-v-2.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-create-authenticated-direct-upload-url-v-2.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-create-authenticated-direct-upload-url-v-2.response.200.errors.message`; string, required)
- `messages` (`cloudflare-images-create-authenticated-direct-upload-url-v-2.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`cloudflare-images-create-authenticated-direct-upload-url-v-2.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`cloudflare-images-create-authenticated-direct-upload-url-v-2.response.200.messages.message`; string, required)
- `result` (`cloudflare-images-create-authenticated-direct-upload-url-v-2.response.200.result`; object, required)
  - `id` (`cloudflare-images-create-authenticated-direct-upload-url-v-2.response.200.result.id`; string, optional) — Image unique identifier.
    - maxLength: `32` · example: `"e22e9e6b-c02b-42fd-c405-6c32af5fe600"`
  - `uploadURL` (`cloudflare-images-create-authenticated-direct-upload-url-v-2.response.200.result.uploadURL`; string, optional) — The URL the unauthenticated upload can be performed to using a single HTTP POST (multipart/form-data) request.
    - example: `"https://upload.imagedelivery.net/FxUufywByo0m2v3xhKSiU8/e22e9e6b-c02b-42fd-c405-6c32af5fe600"`
- `success` (`cloudflare-images-create-authenticated-direct-upload-url-v-2.response.200.success`; boolean, required) — Whether the API call was successful
  - one of `true` · example: `true`

### 4XX

Create authenticated direct upload URL V2 response failure

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "id": "e22e9e6b-c02b-42fd-c405-6c32af5fe600",
    "uploadURL": "https://upload.imagedelivery.net/FxUufywByo0m2v3xhKSiU8/e22e9e6b-c02b-42fd-c405-6c32af5fe600"
  },
  "success": true
}
```

Any of the following:

- `images_image_direct_upload_response_v2`
  - `errors` (`images_image_direct_upload_response_v2.errors`; array of object, required)
    - example: `[]`
    - `code` (`images_image_direct_upload_response_v2.errors.code`; integer, required)
      - minimum: `1000`
    - `message` (`images_image_direct_upload_response_v2.errors.message`; string, required)
  - `messages` (`images_image_direct_upload_response_v2.messages`; array of object, required)
    - example: `[]`
    - `code` (`images_image_direct_upload_response_v2.messages.code`; integer, required)
      - minimum: `1000`
    - `message` (`images_image_direct_upload_response_v2.messages.message`; string, required)
  - `result` (`images_image_direct_upload_response_v2.result`; object, required)
    - `id` (`images_image_direct_upload_response_v2.result.id`; string, optional) — Image unique identifier.
      - maxLength: `32` · example: `"e22e9e6b-c02b-42fd-c405-6c32af5fe600"`
    - `uploadURL` (`images_image_direct_upload_response_v2.result.uploadURL`; string, optional) — The URL the unauthenticated upload can be performed to using a single HTTP POST (multipart/form-data) request.
      - example: `"https://upload.imagedelivery.net/FxUufywByo0m2v3xhKSiU8/e22e9e6b-c02b-42fd-c405-6c32af5fe600"`
  - `success` (`images_image_direct_upload_response_v2.success`; boolean, required) — Whether the API call was successful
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


Source: https://docs.cf-api-docs.workers.dev/api/images/methods/direct-upload/index.md
