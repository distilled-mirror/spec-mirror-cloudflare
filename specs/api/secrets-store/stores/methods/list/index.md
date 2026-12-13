---
title: "List account stores"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List account stores

Path: API Reference › Secrets Store › Stores

`GET /accounts/{account_id}/secrets_store/stores`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/secrets_store/stores`

Lists account stores from an eventually consistent projection. Returns retryable HTTP 503 until initial backfill completes; empty accounts are ready immediately.

Accepted token permissions (at least one required): `Secrets Store Write`, `Secrets Store Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`secrets-store-list.path.account_id`; string, required) — Account identifier.
  - maxLength: `32` · example: `"985e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `direction` (`secrets-store-list.query.direction`; string, optional) — Direction to sort objects.
  - one of `"asc"`, `"desc"` · default: `"desc"`
- `page` (`secrets-store-list.query.page`; integer, optional) — Page number.
  - minimum: `0` · example: `2`
- `per_page` (`secrets-store-list.query.per_page`; integer, optional) — Number of objects to return per page.
  - maximum: `100` · minimum: `0` · example: `20`
- `order` (`secrets-store-list.query.order`; string, optional) — Order stores by values in the given field.
  - one of `"name"`, `"created"`, `"modified"` · default: `"created"`
- `search` (`secrets-store-list.query.search`; string, optional) — Search stores using a filter string, filtering across name.

## Code samples

### cf CLI

```cf
cf secrets-store stores list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/secrets_store/stores \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const storeListResponse of client.secretsStore.stores.list({
  account_id: '985e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(storeListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
page = client.secrets_store.stores.list(
    account_id="985e105f4ecef8ad9ca31a8372d0c353",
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
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/secrets_store"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIKey("144c9defac04969c7bfad8efaa8ea194"),
    option.WithAPIEmail("user@example.com"),
  )
  page, err := client.SecretsStore.Stores.List(context.TODO(), secrets_store.StoreListParams{
    AccountID: cloudflare.F("985e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_secrets_store" "example_secrets_store" {
  account_id = "985e105f4ecef8ad9ca31a8372d0c353"
  store_id = "023e105f4ecef8ad9ca31a8372d0c353"
}

data "cloudflare_secrets_stores" "example_secrets_stores" {
  account_id = "985e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

List account stores response.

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
    "total_count": 2000,
    "total_pages": 100
  },
  "result": [
    {
      "account_id": "985e105f4ecef8ad9ca31a8372d0c353",
      "created": "2023-09-21T18:56:32.624632Z",
      "id": "023e105f4ecef8ad9ca31a8372d0c353",
      "modified": "2023-09-21T18:56:32.624632Z",
      "name": "service_x_keys"
    }
  ]
}
```

- `errors` (`secrets-store-list.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`secrets-store-list.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`secrets-store-list.response.200.errors.message`; string, required)
  - `documentation_url` (`secrets-store-list.response.200.errors.documentation_url`; string, optional)
  - `source` (`secrets-store-list.response.200.errors.source`; object, optional)
    - `pointer` (`secrets-store-list.response.200.errors.source.pointer`; string, optional)
- `messages` (`secrets-store-list.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`secrets-store-list.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`secrets-store-list.response.200.messages.message`; string, required)
  - `documentation_url` (`secrets-store-list.response.200.messages.documentation_url`; string, optional)
  - `source` (`secrets-store-list.response.200.messages.source`; object, optional)
    - `pointer` (`secrets-store-list.response.200.messages.source.pointer`; string, optional)
- `success` (`secrets-store-list.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`secrets-store-list.response.200.result_info`; object, optional)
  - `count` (`secrets-store-list.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`secrets-store-list.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`secrets-store-list.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`secrets-store-list.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`secrets-store-list.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`secrets-store-list.response.200.result`; array of object, optional)
  - `created` (`secrets-store-list.response.200.result.created`; string, required) — When the secret was created.
    - format: `date-time` · example: `"2023-09-21T18:56:32.624632Z"`
  - `id` (`secrets-store-list.response.200.result.id`; string, required) — Store Identifier.
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `modified` (`secrets-store-list.response.200.result.modified`; string, required) — When the secret was modified.
    - format: `date-time` · example: `"2023-09-21T18:56:32.624632Z"`
  - `name` (`secrets-store-list.response.200.result.name`; string, required) — The name of the store.
    - example: `"service_x_keys"`
  - `account_id` (`secrets-store-list.response.200.result.account_id`; string, optional) — Account Identifier.
    - maxLength: `32` · example: `"985e105f4ecef8ad9ca31a8372d0c353"`

### 503

Service temporarily unavailable, including while initial store listing backfill is incomplete. Returns a generic error with a reference; retry the request.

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
  "success": false
}
```

- `errors` (`secrets-store-list.response.503.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`secrets-store-list.response.503.messages`; array of object, required)
  - example: `[]`
- `result` (`secrets-store-list.response.503.result`; object, required, nullable)
  - one of `null`
- `success` (`secrets-store-list.response.503.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 4XX

List account stores response failure.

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
  "success": false
}
```

- `errors` (`secrets-store-list.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`secrets-store-list.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`secrets-store-list.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`secrets-store-list.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/secrets-store/stores/methods/list/index.md
