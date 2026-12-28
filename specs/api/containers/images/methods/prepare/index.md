---
title: "Prepare a container image"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Prepare a container image

Path: API Reference › Containers › Images

`POST /accounts/{account_id}/containers/image-preparations`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/containers/image-preparations`

Idempotently starts or observes preparation of the runtime artifacts required to run one digest-pinned managed container image on Cloudflare's network. Returns 202 while durable preparation continues and 200 when the image is ready or preparation has reached a terminal error.

Accepted token permissions (at least one required): `Workers Containers Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`prepareContainerImage.path.account_id`; string, required) — Account identifier.
  - example: `"account-123"`

## Request body

_Required._

- `image` (`prepareContainerImage.image`; string, required) — Image url.

## Example request

```json
{
  "image": "string"
}
```

## Code samples

### cf CLI

```cf
cf containers images prepare \
    --image <image>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/containers/image-preparations \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"image":"<image>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.containers.images.prepare({
  account_id: 'account-123',
  image: 'image',
});

console.log(response.image);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.containers.images.prepare(
    account_id="account-123",
    image="image",
)
print(response.image)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/containers"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.Containers.Images.Prepare(context.TODO(), containers.ImagePrepareParams{
    AccountID: cloudflare.F("account-123"),
    Image: cloudflare.F("image"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Image)
}

```

## Responses

### 200

The container image is ready or preparation reached a terminal error.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "artifact_digest": "string",
    "image": "string",
    "reason": "string",
    "status": "pending"
  }
}
```

- `errors` (`prepareContainerImage.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`prepareContainerImage.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`prepareContainerImage.response.200.errors.message`; string, required)
  - `documentation_url` (`prepareContainerImage.response.200.errors.documentation_url`; string, optional)
  - `source` (`prepareContainerImage.response.200.errors.source`; object, optional)
    - `pointer` (`prepareContainerImage.response.200.errors.source.pointer`; string, optional)
- `messages` (`prepareContainerImage.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`prepareContainerImage.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`prepareContainerImage.response.200.messages.message`; string, required)
  - `documentation_url` (`prepareContainerImage.response.200.messages.documentation_url`; string, optional)
  - `source` (`prepareContainerImage.response.200.messages.source`; object, optional)
    - `pointer` (`prepareContainerImage.response.200.messages.source.pointer`; string, optional)
- `success` (`prepareContainerImage.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`prepareContainerImage.response.200.result`; object, required) — Durable preparation state for a container image.
  - `image` (`prepareContainerImage.response.200.result.image`; string, required) — Image url.
  - `status` (`prepareContainerImage.response.200.result.status`; string, required) — Current durable preparation state for a container image.
    - one of `"pending"`, `"ready"`, `"error"`
  - `artifact_digest` (`prepareContainerImage.response.200.result.artifact_digest`; string, optional) — Digest of the prepared runtime artifact when status is ready.
    - pattern: `^sha256:[a-f0-9]{64}$`
  - `reason` (`prepareContainerImage.response.200.result.reason`; string, optional) — Human-readable pending or terminal error detail.

### 202

Container image preparation is still in progress.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "artifact_digest": "string",
    "image": "string",
    "reason": "string",
    "status": "pending"
  }
}
```

- `errors` (`prepareContainerImage.response.202.errors`; array of object, required)
  - example: `[]`
  - `code` (`prepareContainerImage.response.202.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`prepareContainerImage.response.202.errors.message`; string, required)
  - `documentation_url` (`prepareContainerImage.response.202.errors.documentation_url`; string, optional)
  - `source` (`prepareContainerImage.response.202.errors.source`; object, optional)
    - `pointer` (`prepareContainerImage.response.202.errors.source.pointer`; string, optional)
- `messages` (`prepareContainerImage.response.202.messages`; array of object, required)
  - example: `[]`
  - `code` (`prepareContainerImage.response.202.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`prepareContainerImage.response.202.messages.message`; string, required)
  - `documentation_url` (`prepareContainerImage.response.202.messages.documentation_url`; string, optional)
  - `source` (`prepareContainerImage.response.202.messages.source`; object, optional)
    - `pointer` (`prepareContainerImage.response.202.messages.source.pointer`; string, optional)
- `success` (`prepareContainerImage.response.202.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`prepareContainerImage.response.202.result`; object, required) — Durable preparation state for a container image.
  - `image` (`prepareContainerImage.response.202.result.image`; string, required) — Image url.
  - `status` (`prepareContainerImage.response.202.result.status`; string, required) — Current durable preparation state for a container image.
    - one of `"pending"`, `"ready"`, `"error"`
  - `artifact_digest` (`prepareContainerImage.response.202.result.artifact_digest`; string, optional) — Digest of the prepared runtime artifact when status is ready.
    - pattern: `^sha256:[a-f0-9]{64}$`
  - `reason` (`prepareContainerImage.response.202.result.reason`; string, optional) — Human-readable pending or terminal error detail.

### 400

Bad Request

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
  "success": true
}
```

- `errors` (`prepareContainerImage.response.400.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`prepareContainerImage.response.400.messages`; array of object, required)
  - example: `[]`
- `result` (`prepareContainerImage.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`prepareContainerImage.response.400.success`; boolean, required) — Whether the API call was successful.

### 401

Unauthorized.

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
  "success": true
}
```

- `errors` (`prepareContainerImage.response.401.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`prepareContainerImage.response.401.messages`; array of object, required)
  - example: `[]`
- `result` (`prepareContainerImage.response.401.result`; object, required, nullable)
  - one of `null`
- `success` (`prepareContainerImage.response.401.success`; boolean, required) — Whether the API call was successful.

### 403

The account does not have the required capability for this operation.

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
  "success": true
}
```

- `errors` (`prepareContainerImage.response.403.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`prepareContainerImage.response.403.messages`; array of object, required)
  - example: `[]`
- `result` (`prepareContainerImage.response.403.result`; object, required, nullable)
  - one of `null`
- `success` (`prepareContainerImage.response.403.success`; boolean, required) — Whether the API call was successful.

### 500

An internal error has occurred.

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
  "success": true
}
```

- `errors` (`prepareContainerImage.response.500.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`prepareContainerImage.response.500.messages`; array of object, required)
  - example: `[]`
- `result` (`prepareContainerImage.response.500.result`; object, required, nullable)
  - one of `null`
- `success` (`prepareContainerImage.response.500.success`; boolean, required) — Whether the API call was successful.


Source: https://docs.cf-api-docs.workers.dev/api/containers/images/methods/prepare/index.md
