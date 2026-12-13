---
title: "List account shares"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List account shares

Path: API Reference › Resource Sharing

`GET /accounts/{account_id}/shares`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/shares`

Lists all account shares.

Accepted token permissions (at least one required): `Resource Sharing Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`shares-list.path.account_id`; string, required) — Account identifier.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `status` (`shares-list.query.status`; string, optional) — Filter shares by status.
  - one of `"active"`, `"deleting"`, `"deleted"`
- `kind` (`shares-list.query.kind`; string, optional) — Filter shares by kind.
  - one of `"sent"`, `"received"`
- `target_type` (`shares-list.query.target_type`; string, optional) — Filter shares by target_type.
  - one of `"account"`, `"organization"`
- `resource_types` (`shares-list.query.resource_types`; array of string, optional) — Filter share resources by resource_types.
- `order` (`shares-list.query.order`; string, optional) — Order shares by values in the given field.
  - one of `"name"`, `"created"` · default: `"created"`
- `direction` (`shares-list.query.direction`; string, optional) — Direction to sort objects.
  - one of `"asc"`, `"desc"` · default: `"asc"`
- `page` (`shares-list.query.page`; integer, optional) — Page number. Defaults to `1` when omitted.
  - minimum: `1` · default: `1` · example: `2`
- `per_page` (`shares-list.query.per_page`; integer, optional) — Number of objects to return per page. Defaults to `20` when omitted.
  - maximum: `100` · minimum: `1` · default: `20` · example: `20`
- `include_resources` (`shares-list.query.include_resources`; boolean, optional) — Include resources in the response.
  - example: `true`
- `include_recipient_counts` (`shares-list.query.include_recipient_counts`; boolean, optional) — Include recipient counts in the response.
  - example: `true`
- `include_tags_from` (`shares-list.query.include_tags_from`; string, optional) — Include share tags in the response. `api` reads tags from the tag service; `mirror` reads a local, eventually consistent replica. If the tag lookup fails, the response omits `tags`.
  - one of `"api"`, `"mirror"`
- `tag` (`shares-list.query.tag`; array of string, optional) — Filter shares by tag. Each value is either `key=value` (matches shares whose tags contain that key/value pair) or `key` alone (matches shares that have any value for that key). May be repeated; multiple `tag` parameters are ANDed together. Maximum 20 `tag` parameters per request.

## Code samples

### cf CLI

```cf
cf resource-sharing list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/shares \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const resourceSharingListResponse of client.resourceSharing.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(resourceSharingListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.resource_sharing.list(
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
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.ResourceSharing.List(context.TODO(), resource_sharing.ResourceSharingListParams{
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
data "cloudflare_share" "example_share" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  share_id = "3fd85f74b32742f1bff64a85009dda07"
  include_recipient_counts = true
  include_resources = true
  include_tags_from = "api"
}

data "cloudflare_shares" "example_shares" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  include_recipient_counts = true
  include_resources = true
  include_tags_from = "api"
  kind = "sent"
  resource_types = ["custom-ruleset"]
  status = "active"
  tag = ["env=production"]
  target_type = "account"
}
```

## Responses

### 200

List account shares response.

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
      "account_id": "023e105f4ecef8ad9ca31a8372d0c353",
      "account_name": "Account A",
      "associated_recipient_count": 10,
      "associating_recipient_count": 1,
      "created": "2023-09-21T18:56:32.624632Z",
      "disassociated_recipient_count": 0,
      "disassociating_recipient_count": 0,
      "id": "3fd85f74b32742f1bff64a85009dda07",
      "kind": "sent",
      "modified": "2023-09-21T18:56:32.624632Z",
      "name": "My Shared WAF Managed Rule",
      "organization_id": "023e105f4ecef8ad9ca31a8372d0c353",
      "resources": [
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
      ],
      "status": "active",
      "tags": {
        "property1": "string",
        "property2": "string"
      },
      "target_type": "account"
    }
  ]
}
```

- `errors` (`shares-list.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`shares-list.response.200.errors.code`; integer, required)
  - `message` (`shares-list.response.200.errors.message`; string, required)
- `success` (`shares-list.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result_info` (`shares-list.response.200.result_info`; object, optional)
  - `count` (`shares-list.response.200.result_info.count`; integer, optional) — Number of results on the current page.
    - example: `1`
  - `page` (`shares-list.response.200.result_info.page`; integer, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`shares-list.response.200.result_info.per_page`; integer, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`shares-list.response.200.result_info.total_count`; integer, optional) — Total number of results matching the current filters before pagination.
    - example: `2000`
  - `total_pages` (`shares-list.response.200.result_info.total_pages`; integer, optional) — Total number of pages using the given per page.
    - example: `50`
- `result` (`shares-list.response.200.result`; array of object, optional)
  - `account_id` (`shares-list.response.200.result.account_id`; string, required) — Account identifier.
    - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `account_name` (`shares-list.response.200.result.account_name`; string, required) — The display name of an account.
    - example: `"Account A"`
  - `created` (`shares-list.response.200.result.created`; string, required) — When the object was created.
    - format: `date-time` · example: `"2023-09-21T18:56:32.624632Z"`
  - `id` (`shares-list.response.200.result.id`; string, required) — Share identifier tag.
    - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"3fd85f74b32742f1bff64a85009dda07"`
  - `modified` (`shares-list.response.200.result.modified`; string, required) — When the object was last modified.
    - format: `date-time` · example: `"2023-09-21T18:56:32.624632Z"`
  - `name` (`shares-list.response.200.result.name`; string, required) — The name of the share.
    - example: `"My Shared WAF Managed Rule"`
  - `organization_id` (`shares-list.response.200.result.organization_id`; string, required) — Organization identifier.
    - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `status` (`shares-list.response.200.result.status`; string, required)
    - one of `"active"`, `"deleting"`, `"deleted"`
  - `target_type` (`shares-list.response.200.result.target_type`; string, required)
    - one of `"account"`, `"organization"`
  - `associated_recipient_count` (`shares-list.response.200.result.associated_recipient_count`; integer, optional) — The number of recipients in the 'associated' state. This field is only included when requested via the 'include_recipient_counts' parameter.
    - example: `10`
  - `associating_recipient_count` (`shares-list.response.200.result.associating_recipient_count`; integer, optional) — The number of recipients in the 'associating' state. This field is only included when requested via the 'include_recipient_counts' parameter.
    - example: `1`
  - `disassociated_recipient_count` (`shares-list.response.200.result.disassociated_recipient_count`; integer, optional) — The number of recipients in the 'disassociated' state. This field is only included when requested via the 'include_recipient_counts' parameter.
    - example: `0`
  - `disassociating_recipient_count` (`shares-list.response.200.result.disassociating_recipient_count`; integer, optional) — The number of recipients in the 'disassociating' state. This field is only included when requested via the 'include_recipient_counts' parameter.
    - example: `0`
  - `kind` (`shares-list.response.200.result.kind`; string, optional)
    - one of `"sent"`, `"received"`
  - `resources` (`shares-list.response.200.result.resources`; array of object, optional) — A list of resources that are part of the share. This field is only included when requested via the 'include_resources' parameter.
    - `created` (`shares-list.response.200.result.resources.created`; string, required) — When the object was created.
      - format: `date-time` · example: `"2023-09-21T18:56:32.624632Z"`
    - `id` (`shares-list.response.200.result.resources.id`; string, required) — Share Resource identifier.
      - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `meta` (`shares-list.response.200.result.resources.meta`; object, required) — Resource Metadata.
    - `modified` (`shares-list.response.200.result.resources.modified`; string, required) — When the object was last modified.
      - format: `date-time` · example: `"2023-09-21T18:56:32.624632Z"`
    - `resource_account_id` (`shares-list.response.200.result.resources.resource_account_id`; string, required) — Account identifier.
      - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `resource_id` (`shares-list.response.200.result.resources.resource_id`; string, required) — Identifier assigned by the service that owns the shared resource.
      - example: `"0a679032-bbb2-4b7e-9acc-dd5c5cb27a17"`
    - `resource_type` (`shares-list.response.200.result.resources.resource_type`; string, required) — Resource Type.
      - one of `"custom-ruleset"`, `"gateway-policy"`, `"gateway-destination-ip"`, `"gateway-block-page-settings"`, `"gateway-extended-email-matching"`, `"idp-federation-grant"`, `"trust-grant"`
    - `resource_version` (`shares-list.response.200.result.resources.resource_version`; integer, required) — Resource Version.
    - `status` (`shares-list.response.200.result.resources.status`; string, required) — Resource Status.
      - one of `"active"`, `"deleting"`, `"deleted"`
  - `tags` (`shares-list.response.200.result.tags`; map of string, optional) — Tags associated with the share. Included in create and update responses when tags are supplied, and in read responses when the `include_tags_from` parameter is set.

### 4XX

List account shares response failure.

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

- `errors` (`shares-list.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `result` (`shares-list.response.4XX.result`; object, required, nullable)
- `success` (`shares-list.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`

### 5XX

List account shares response failure.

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

- `errors` (`shares-list.response.5XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `result` (`shares-list.response.5XX.result`; object, required, nullable)
- `success` (`shares-list.response.5XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/resource-sharing/methods/list/index.md
