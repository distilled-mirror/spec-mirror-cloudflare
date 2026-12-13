---
title: "List namespaces"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List namespaces

Path: API Reference › KV › Namespaces

`GET /accounts/{account_id}/storage/kv/namespaces`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/storage/kv/namespaces`

Lists Workers KV namespaces owned by the specified account. Use `page` and `per_page` to select a page of results, and `order` and `direction` to control sorting.

Accepted token permissions (at least one required): `Workers KV Storage Metadata Read`, `Workers KV Storage Write`, `Workers KV Storage Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`workers-kv-namespace-list-namespaces.path.account_id`; string, required) — ID of the Cloudflare account that owns the Workers KV namespaces.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `page` (`workers-kv-namespace-list-namespaces.query.page`; number, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `per_page` (`workers-kv-namespace-list-namespaces.query.per_page`; number, optional) — Maximum number of results per page.
  - maximum: `1000` · minimum: `1` · default: `20`
- `order` (`workers-kv-namespace-list-namespaces.query.order`; string, optional) — Namespace field to sort by (`id` or `title`).
  - one of `"id"`, `"title"` · example: `"id"`
- `direction` (`workers-kv-namespace-list-namespaces.query.direction`; string, optional) — Sort namespaces in ascending (`asc`) or descending (`desc`) order.
  - one of `"asc"`, `"desc"` · example: `"asc"`

## Code samples

### cf CLI

```cf
cf kv namespaces list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/storage/kv/namespaces \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const namespace of client.kv.namespaces.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(namespace.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.kv.namespaces.list(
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
  "github.com/cloudflare/cloudflare-go/kv"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.KV.Namespaces.List(context.TODO(), kv.NamespaceListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_workers_kv_namespace" "example_workers_kv_namespace" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  namespace_id = "0f2ac74b498b48028cb68387c421e279"
}

data "cloudflare_workers_kv_namespaces" "example_workers_kv_namespaces" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  direction = "asc"
  order = "id"
}
```

## Responses

### 200

List Namespaces response.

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
    "total_count": 2000
  },
  "result": [
    {
      "id": "0f2ac74b498b48028cb68387c421e279",
      "jurisdiction": "eu",
      "mode": "instant",
      "supports_url_encoding": true,
      "title": "My Own Namespace"
    }
  ]
}
```

- `errors` (`workers-kv-namespace-list-namespaces.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`workers-kv-namespace-list-namespaces.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`workers-kv-namespace-list-namespaces.response.200.errors.message`; string, required)
- `messages` (`workers-kv-namespace-list-namespaces.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`workers-kv-namespace-list-namespaces.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`workers-kv-namespace-list-namespaces.response.200.messages.message`; string, required)
- `success` (`workers-kv-namespace-list-namespaces.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`workers-kv-namespace-list-namespaces.response.200.result_info`; object, optional)
  - `count` (`workers-kv-namespace-list-namespaces.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`workers-kv-namespace-list-namespaces.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`workers-kv-namespace-list-namespaces.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`workers-kv-namespace-list-namespaces.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
- `result` (`workers-kv-namespace-list-namespaces.response.200.result`; array of object, optional)
  - `id` (`workers-kv-namespace-list-namespaces.response.200.result.id`; string, required) — ID of the Workers KV namespace.
    - maxLength: `32` · example: `"0f2ac74b498b48028cb68387c421e279"`
  - `title` (`workers-kv-namespace-list-namespaces.response.200.result.title`; string, required) — Human-readable string name for a Workers KV namespace.
    - maxLength: `512` · example: `"My Own Namespace"`
  - `jurisdiction` (`workers-kv-namespace-list-namespaces.response.200.result.jurisdiction`; string, optional) — Specify the jurisdiction to restrict the KV namespace to durably store data within. Can only be set at namespace creation time.
    - one of `"eu"`, `"fedramp"`, `"us"` · example: `"eu"`
  - `mode` (`workers-kv-namespace-list-namespaces.response.200.result.mode`; string, optional) — The mode of the Workers KV namespace. Specify `instant` when creating a namespace to create a KV Instant namespace. Omit this field when creating a namespace to create a classic namespace. Currently, `instant` is the only supported explicit value.
    - one of `"instant"` · example: `"instant"`
  - `supports_url_encoding` (`workers-kv-namespace-list-namespaces.response.200.result.supports_url_encoding`; boolean, optional) — True if keys written on the URL will be URL-decoded before storing. For example, if set to "true", a key written on the URL as "%3F" will be stored as "?".
    - example: `true`

### 4XX

List Namespaces response failure.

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

- `errors` (`workers-kv-namespace-list-namespaces.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`workers-kv-namespace-list-namespaces.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`workers-kv-namespace-list-namespaces.response.4XX.result`; object, required, nullable)
- `success` (`workers-kv-namespace-list-namespaces.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/kv/namespaces/methods/list/index.md
