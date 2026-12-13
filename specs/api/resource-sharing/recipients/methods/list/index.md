---
title: "List share recipients by share ID"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List share recipients by share ID

Path: API Reference › Resource Sharing › Recipients

`GET /accounts/{account_id}/shares/{share_id}/recipients`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/shares/{share_id}/recipients`

List share recipients by share ID. Returns **all** recipients
regardless of their `association_status` (associating, associated,
disassociating, disassociated). Callers that want only "active"
recipients must filter client-side on the `association_status` field.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`share-recipients-list.path.account_id`; string, required) — Account identifier.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `share_id` (`share-recipients-list.path.share_id`; string, required) — Share identifier tag.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"3fd85f74b32742f1bff64a85009dda07"`

## Query parameters

- `include_resources` (`share-recipients-list.query.include_resources`; boolean, optional) — Include resources in the response.
  - example: `true`
- `page` (`share-recipients-list.query.page`; integer, optional) — Page number. Defaults to `1` when omitted.
  - minimum: `1` · default: `1` · example: `2`
- `per_page` (`share-recipients-list.query.per_page`; integer, optional) — Number of objects to return per page. Defaults to `20` when omitted.
  - maximum: `100` · minimum: `1` · default: `20` · example: `20`

## Code samples

### cf CLI

```cf
cf resource-sharing recipients list \
    --share-id <share-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/shares/$SHARE_ID/recipients \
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
for await (const recipientListResponse of client.resourceSharing.recipients.list(
  '3fd85f74b32742f1bff64a85009dda07',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
)) {
  console.log(recipientListResponse.id);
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
page = client.resource_sharing.recipients.list(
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
  page, err := client.ResourceSharing.Recipients.List(
    context.TODO(),
    "3fd85f74b32742f1bff64a85009dda07",
    resource_sharing.RecipientListParams{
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
data "cloudflare_share_recipients" "example_share_recipients" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  share_id = "3fd85f74b32742f1bff64a85009dda07"
  include_resources = true
}
```

## Responses

### 200

List account share recipients response.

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
      "association_status": "associating",
      "created": "2023-09-21T18:56:32.624632Z",
      "id": "3fd85f74b32742f1bff64a85009dda07",
      "modified": "2023-09-21T18:56:32.624632Z",
      "resources": [
        {
          "error": "Recipient is missing necessary entitlement",
          "resource_id": "0a679032-bbb2-4b7e-9acc-dd5c5cb27a17",
          "resource_version": 0,
          "terminal": true
        }
      ]
    }
  ]
}
```

- `errors` (`share-recipients-list.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`share-recipients-list.response.200.errors.code`; integer, required)
  - `message` (`share-recipients-list.response.200.errors.message`; string, required)
- `success` (`share-recipients-list.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result_info` (`share-recipients-list.response.200.result_info`; object, optional)
  - `count` (`share-recipients-list.response.200.result_info.count`; integer, optional) — Number of results on the current page.
    - example: `1`
  - `page` (`share-recipients-list.response.200.result_info.page`; integer, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`share-recipients-list.response.200.result_info.per_page`; integer, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`share-recipients-list.response.200.result_info.total_count`; integer, optional) — Total number of results matching the current filters before pagination.
    - example: `2000`
  - `total_pages` (`share-recipients-list.response.200.result_info.total_pages`; integer, optional) — Total number of pages using the given per page.
    - example: `50`
- `result` (`share-recipients-list.response.200.result`; array of object, optional)
  - `account_id` (`share-recipients-list.response.200.result.account_id`; string, required) — Account identifier.
    - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `association_status` (`share-recipients-list.response.200.result.association_status`; string, required) — The current state of the recipient relative to the share. The `desired_association_status` (not exposed in the response) tracks the target state set by the API; the background reconciliation workflow drives `current_association_status` toward it. - `associating` — The recipient was recently added; the workflow is pushing shared resources into the recipient account. - `associated` — Shared resources have been successfully applied to the recipient account. - `disassociating` — The recipient was removed (via DELETE or PUT replacement); the workflow is removing shared resources from the recipient account. - `disassociated` — Shared resources have been removed from the recipient account. The recipient record remains in the database.
    - one of `"associating"`, `"associated"`, `"disassociating"`, `"disassociated"`
  - `created` (`share-recipients-list.response.200.result.created`; string, required) — When the object was created.
    - format: `date-time` · example: `"2023-09-21T18:56:32.624632Z"`
  - `id` (`share-recipients-list.response.200.result.id`; string, required) — Share Recipient identifier tag.
    - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"3fd85f74b32742f1bff64a85009dda07"`
  - `modified` (`share-recipients-list.response.200.result.modified`; string, required) — When the object was last modified.
    - format: `date-time` · example: `"2023-09-21T18:56:32.624632Z"`
  - `resources` (`share-recipients-list.response.200.result.resources`; array of object, optional)
    - `error` (`share-recipients-list.response.200.result.resources.error`; string, required) — Error from the most recent attempt to apply the resource to the recipient. Empty string when no error has been recorded.
      - example: `"Recipient is missing necessary entitlement"`
    - `resource_id` (`share-recipients-list.response.200.result.resources.resource_id`; string, required) — Identifier assigned by the service that owns the shared resource.
      - example: `"0a679032-bbb2-4b7e-9acc-dd5c5cb27a17"`
    - `resource_version` (`share-recipients-list.response.200.result.resources.resource_version`; integer, required, nullable) — Resource version applied to the recipient, if reconciliation has occurred.
    - `terminal` (`share-recipients-list.response.200.result.resources.terminal`; boolean, required, nullable) — Whether the error is terminal or will be continually retried.
      - example: `true`

### 4XX

List account share recipients response failure.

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

- `errors` (`share-recipients-list.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `result` (`share-recipients-list.response.4XX.result`; object, required, nullable)
- `success` (`share-recipients-list.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`

### 5XX

List account share recipients response failure.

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

- `errors` (`share-recipients-list.response.5XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `result` (`share-recipients-list.response.5XX.result`; object, required, nullable)
- `success` (`share-recipients-list.response.5XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/resource-sharing/recipients/methods/list/index.md
