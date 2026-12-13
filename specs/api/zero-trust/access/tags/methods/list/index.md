---
title: "List tags"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List tags

Path: API Reference › Zero Trust › Access › Tags

`GET /accounts/{account_id}/access/tags`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/tags`

List tags

Accepted token permissions (at least one required): `Access: Tags Write`, `Access: Tags Read`, `Zero Trust Read`, `Zero Trust Write`, `Access: Apps and Policies Write`, `Access: Apps and Policies Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`access-tags-list-tags.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `page` (`access-tags-list-tags.query.page`; integer, optional) — Page number of results.
  - default: `1`
- `per_page` (`access-tags-list-tags.query.per_page`; integer, optional) — Number of results per page.
  - maximum: `1000` · minimum: `1` · default: `50`

## Code samples

### cf CLI

```cf
cf zero-trust access tags list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/tags \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const tag of client.zeroTrust.access.tags.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(tag.name);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.access.tags.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.name)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.ZeroTrust.Access.Tags.List(context.TODO(), zero_trust.AccessTagListParams{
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
data "cloudflare_zero_trust_access_tags" "example_zero_trust_access_tags" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

List tags response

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
      "app_count": 1,
      "created_at": "2014-01-01T05:20:00.12345Z",
      "name": "engineers",
      "updated_at": "2014-01-01T05:20:00.12345Z"
    }
  ]
}
```

- `errors` (`access-tags-list-tags.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-tags-list-tags.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-tags-list-tags.response.200.errors.message`; string, required)
  - `documentation_url` (`access-tags-list-tags.response.200.errors.documentation_url`; string, optional)
  - `source` (`access-tags-list-tags.response.200.errors.source`; object, optional)
    - `pointer` (`access-tags-list-tags.response.200.errors.source.pointer`; string, optional)
- `messages` (`access-tags-list-tags.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-tags-list-tags.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-tags-list-tags.response.200.messages.message`; string, required)
  - `documentation_url` (`access-tags-list-tags.response.200.messages.documentation_url`; string, optional)
  - `source` (`access-tags-list-tags.response.200.messages.source`; object, optional)
    - `pointer` (`access-tags-list-tags.response.200.messages.source.pointer`; string, optional)
- `success` (`access-tags-list-tags.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`access-tags-list-tags.response.200.result_info`; object, optional)
  - `count` (`access-tags-list-tags.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`access-tags-list-tags.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`access-tags-list-tags.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`access-tags-list-tags.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`access-tags-list-tags.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`access-tags-list-tags.response.200.result`; array of object, optional)
  - `name` (`access-tags-list-tags.response.200.result.name`; string, required) — The name of the tag
    - example: `"engineers"`
  - `app_count` (`access-tags-list-tags.response.200.result.app_count`; integer, optional) — The number of applications that have this tag
    - example: `1`
  - `created_at` (`access-tags-list-tags.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `updated_at` (`access-tags-list-tags.response.200.result.updated_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`

### 4XX

List tags response failure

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

- `errors` (`access-tags-list-tags.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-tags-list-tags.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-tags-list-tags.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-tags-list-tags.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/tags/methods/list/index.md
