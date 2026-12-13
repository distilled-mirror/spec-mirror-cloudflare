---
title: "List share resources by share ID"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List share resources by share ID

Path: API Reference › Resource Sharing › Resources

`GET /accounts/{account_id}/shares/{share_id}/resources`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/shares/{share_id}/resources`

List share resources by share ID.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`share-resources-list.path.account_id`; string, required) — Account identifier.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `share_id` (`share-resources-list.path.share_id`; string, required) — Share identifier tag.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"3fd85f74b32742f1bff64a85009dda07"`

## Query parameters

- `status` (`share-resources-list.query.status`; string, optional) — Filter share resources by status.
  - one of `"active"`, `"deleting"`, `"deleted"`
- `resource_type` (`share-resources-list.query.resource_type`; string, optional) — Filter share resources by resource_type.
  - one of `"custom-ruleset"`, `"gateway-policy"`, `"gateway-destination-ip"`, `"gateway-block-page-settings"`, `"gateway-extended-email-matching"`, `"idp-federation-grant"`, `"trust-grant"`
- `page` (`share-resources-list.query.page`; integer, optional) — Page number. Defaults to `1` when omitted.
  - minimum: `1` · default: `1` · example: `2`
- `per_page` (`share-resources-list.query.per_page`; integer, optional) — Number of objects to return per page. Defaults to `20` when omitted.
  - maximum: `100` · minimum: `1` · default: `20` · example: `20`

## Code samples

### cf CLI

```cf
cf resource-sharing resources list \
    --share-id <share-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/shares/$SHARE_ID/resources \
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
for await (const resourceListResponse of client.resourceSharing.resources.list(
  '3fd85f74b32742f1bff64a85009dda07',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
)) {
  console.log(resourceListResponse.id);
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
page = client.resource_sharing.resources.list(
    share_id="3fd85f74b32742f1bff64a85009dda07",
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
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/resource_sharing"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIKey("144c9defac04969c7bfad8efaa8ea194"),
    option.WithAPIEmail("user@example.com"),
  )
  page, err := client.ResourceSharing.Resources.List(
    context.TODO(),
    "3fd85f74b32742f1bff64a85009dda07",
    resource_sharing.ResourceListParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_share_resource" "example_share_resource" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  share_id = "3fd85f74b32742f1bff64a85009dda07"
  share_resource_id = "023e105f4ecef8ad9ca31a8372d0c353"
}

data "cloudflare_share_resources" "example_share_resources" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  share_id = "3fd85f74b32742f1bff64a85009dda07"
  resource_type = "custom-ruleset"
  status = "active"
}
```

## Responses

### 200

List account share resources response.

#### Example

```json
{
  "errors": [],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000,
    "total_pages": 50
  },
  "result": [
    {
      "created": "2023-09-21T18:56:32.624632Z",
      "id": "023e105f4ecef8ad9ca31a8372d0c353",
      "meta": {},
      "modified": "2023-09-21T18:56:32.624632Z",
      "resource_account_id": "023e105f4ecef8ad9ca31a8372d0c353",
      "resource_id": "0a679032-bbb2-4b7e-9acc-dd5c5cb27a17",
      "resource_type": "custom-ruleset",
      "resource_version": 0,
      "status": "active"
    }
  ]
}
```

- `errors` (`share-resources-list.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`share-resources-list.response.200.errors.code`; integer, required)
  - `message` (`share-resources-list.response.200.errors.message`; string, required)
- `success` (`share-resources-list.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result_info` (`share-resources-list.response.200.result_info`; object, optional)
  - `count` (`share-resources-list.response.200.result_info.count`; integer, optional) — Number of results on the current page.
    - example: `1`
  - `page` (`share-resources-list.response.200.result_info.page`; integer, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`share-resources-list.response.200.result_info.per_page`; integer, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`share-resources-list.response.200.result_info.total_count`; integer, optional) — Total number of results matching the current filters before pagination.
    - example: `2000`
  - `total_pages` (`share-resources-list.response.200.result_info.total_pages`; integer, optional) — Total number of pages using the given per page.
    - example: `50`
- `result` (`share-resources-list.response.200.result`; array of object, optional)
  - `created` (`share-resources-list.response.200.result.created`; string, required) — When the object was created.
    - format: `date-time` · example: `"2023-09-21T18:56:32.624632Z"`
  - `id` (`share-resources-list.response.200.result.id`; string, required) — Share Resource identifier.
    - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `meta` (`share-resources-list.response.200.result.meta`; object, required) — Resource Metadata.
  - `modified` (`share-resources-list.response.200.result.modified`; string, required) — When the object was last modified.
    - format: `date-time` · example: `"2023-09-21T18:56:32.624632Z"`
  - `resource_account_id` (`share-resources-list.response.200.result.resource_account_id`; string, required) — Account identifier.
    - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `resource_id` (`share-resources-list.response.200.result.resource_id`; string, required) — Identifier assigned by the service that owns the shared resource.
    - example: `"0a679032-bbb2-4b7e-9acc-dd5c5cb27a17"`
  - `resource_type` (`share-resources-list.response.200.result.resource_type`; string, required) — Resource Type.
    - one of `"custom-ruleset"`, `"gateway-policy"`, `"gateway-destination-ip"`, `"gateway-block-page-settings"`, `"gateway-extended-email-matching"`, `"idp-federation-grant"`, `"trust-grant"`
  - `resource_version` (`share-resources-list.response.200.result.resource_version`; integer, required) — Resource Version.
  - `status` (`share-resources-list.response.200.result.status`; string, required) — Resource Status.
    - one of `"active"`, `"deleting"`, `"deleted"`

### 4XX

List account share resources response failure.

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`share-resources-list.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `result` (`share-resources-list.response.4XX.result`; object, required, nullable)
- `success` (`share-resources-list.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`

### 5XX

List account share resources response failure.

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`share-resources-list.response.5XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `result` (`share-resources-list.response.5XX.result`; object, required, nullable)
- `success` (`share-resources-list.response.5XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/resource-sharing/resources/methods/list/index.md
