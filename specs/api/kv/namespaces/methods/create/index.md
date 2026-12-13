---
title: "Create a namespace"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a namespace

Path: API Reference › KV › Namespaces

`POST /accounts/{account_id}/storage/kv/namespaces`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/storage/kv/namespaces`

Creates a Workers KV namespace in the specified account with the given title. Returns `400` if the account already owns a namespace with that title; an existing namespace must be explicitly deleted before it can be replaced. An optional jurisdiction restricts where data is durably stored and can only be set at creation time.

Accepted token permissions (at least one required): `Workers KV Storage Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`workers-kv-namespace-create-a-namespace.path.account_id`; string, required) — ID of the Cloudflare account that owns the Workers KV namespaces.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `title` (`workers-kv-namespace-create-a-namespace.title`; string, required) — Human-readable string name for a Workers KV namespace.
  - maxLength: `512` · example: `"My Own Namespace"`
- `jurisdiction` (`workers-kv-namespace-create-a-namespace.jurisdiction`; string, optional) — Specify the jurisdiction to restrict the KV namespace to durably store data within. Can only be set at namespace creation time.
  - one of `"eu"`, `"fedramp"`, `"us"` · example: `"eu"`
- `mode` (`workers-kv-namespace-create-a-namespace.mode`; string, optional) — The mode of the Workers KV namespace. Specify `instant` when creating a namespace to create a KV Instant namespace. Omit this field when creating a namespace to create a classic namespace. Currently, `instant` is the only supported explicit value.
  - one of `"instant"` · example: `"instant"`

## Example request

```json
{
  "jurisdiction": "eu",
  "mode": "instant",
  "title": "My Own Namespace"
}
```

## Code samples

### cf CLI

```cf
cf kv namespaces create \
    --title <title>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/storage/kv/namespaces \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"title":"My Own Namespace"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const namespace = await client.kv.namespaces.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  title: 'My Own Namespace',
});

console.log(namespace.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
namespace = client.kv.namespaces.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    title="My Own Namespace",
)
print(namespace.id)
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
  namespace, err := client.KV.Namespaces.New(context.TODO(), kv.NamespaceNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Title: cloudflare.F("My Own Namespace"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", namespace.ID)
}

```

### Terraform

```terraform
resource "cloudflare_workers_kv_namespace" "example_workers_kv_namespace" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  title = "My Own Namespace"
  jurisdiction = "eu"
  mode = "instant"
}

# Import an existing cloudflare_workers_kv_namespace:
# terraform import cloudflare_workers_kv_namespace.example '<account_id>/<namespace_id>'
```

## Responses

### 200

Create a Namespace response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "0f2ac74b498b48028cb68387c421e279",
    "jurisdiction": "eu",
    "mode": "instant",
    "supports_url_encoding": true,
    "title": "My Own Namespace"
  }
}
```

- `errors` (`workers-kv-namespace-create-a-namespace.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`workers-kv-namespace-create-a-namespace.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`workers-kv-namespace-create-a-namespace.response.200.errors.message`; string, required)
- `messages` (`workers-kv-namespace-create-a-namespace.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`workers-kv-namespace-create-a-namespace.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`workers-kv-namespace-create-a-namespace.response.200.messages.message`; string, required)
- `success` (`workers-kv-namespace-create-a-namespace.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`workers-kv-namespace-create-a-namespace.response.200.result`; object, optional)
  - `id` (`workers-kv-namespace-create-a-namespace.response.200.result.id`; string, required) — ID of the Workers KV namespace.
    - maxLength: `32` · example: `"0f2ac74b498b48028cb68387c421e279"`
  - `title` (`workers-kv-namespace-create-a-namespace.response.200.result.title`; string, required) — Human-readable string name for a Workers KV namespace.
    - maxLength: `512` · example: `"My Own Namespace"`
  - `jurisdiction` (`workers-kv-namespace-create-a-namespace.response.200.result.jurisdiction`; string, optional) — Specify the jurisdiction to restrict the KV namespace to durably store data within. Can only be set at namespace creation time.
    - one of `"eu"`, `"fedramp"`, `"us"` · example: `"eu"`
  - `mode` (`workers-kv-namespace-create-a-namespace.response.200.result.mode`; string, optional) — The mode of the Workers KV namespace. Specify `instant` when creating a namespace to create a KV Instant namespace. Omit this field when creating a namespace to create a classic namespace. Currently, `instant` is the only supported explicit value.
    - one of `"instant"` · example: `"instant"`
  - `supports_url_encoding` (`workers-kv-namespace-create-a-namespace.response.200.result.supports_url_encoding`; boolean, optional) — True if keys written on the URL will be URL-decoded before storing. For example, if set to "true", a key written on the URL as "%3F" will be stored as "?".
    - example: `true`

### 4XX

Create a Namespace response failure.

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

- `errors` (`workers-kv-namespace-create-a-namespace.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`workers-kv-namespace-create-a-namespace.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`workers-kv-namespace-create-a-namespace.response.4XX.result`; object, required, nullable)
- `success` (`workers-kv-namespace-create-a-namespace.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/kv/namespaces/methods/create/index.md
