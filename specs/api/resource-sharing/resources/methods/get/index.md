---
title: "Get share resource by ID"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get share resource by ID

Path: API Reference › Resource Sharing › Resources

`GET /accounts/{account_id}/shares/{share_id}/resources/{share_resource_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/shares/{share_id}/resources/{share_resource_id}`

Get share resource by ID.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`share-resources-get-by-id.path.account_id`; string, required) — Account identifier.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `share_id` (`share-resources-get-by-id.path.share_id`; string, required) — Share identifier tag.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"3fd85f74b32742f1bff64a85009dda07"`
- `share_resource_id` (`share-resources-get-by-id.path.share_resource_id`; string, required) — Share Resource identifier.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf resource-sharing resources get <share-resource-id> \
    --share-id <share-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/shares/$SHARE_ID/resources/$SHARE_RESOURCE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const resource = await client.resourceSharing.resources.get('023e105f4ecef8ad9ca31a8372d0c353', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  share_id: '3fd85f74b32742f1bff64a85009dda07',
});

console.log(resource.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
resource = client.resource_sharing.resources.get(
    share_resource_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    share_id="3fd85f74b32742f1bff64a85009dda07",
)
print(resource.id)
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
  resource, err := client.ResourceSharing.Resources.Get(
    context.TODO(),
    "3fd85f74b32742f1bff64a85009dda07",
    "023e105f4ecef8ad9ca31a8372d0c353",
    resource_sharing.ResourceGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", resource.ID)
}

```

### Terraform

```terraform
resource "cloudflare_share_resource" "example_share_resource" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  share_id = "3fd85f74b32742f1bff64a85009dda07"
  meta = jsonencode({})
  resource_account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  resource_id = "0a679032-bbb2-4b7e-9acc-dd5c5cb27a17"
  resource_type = "custom-ruleset"
}

# Import an existing cloudflare_share_resource:
# terraform import cloudflare_share_resource.example '<account_id>/<share_id>/<share_resource_id>'

data "cloudflare_share_resource" "example_share_resource" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  share_id = "3fd85f74b32742f1bff64a85009dda07"
  share_resource_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

Get account share resource response.

#### Example

```json
{
  "errors": [],
  "success": true,
  "result": {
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
}
```

- `errors` (`share-resources-get-by-id.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`share-resources-get-by-id.response.200.errors.code`; integer, required)
  - `message` (`share-resources-get-by-id.response.200.errors.message`; string, required)
- `success` (`share-resources-get-by-id.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`share-resources-get-by-id.response.200.result`; object, optional)
  - `created` (`share-resources-get-by-id.response.200.result.created`; string, required) — When the object was created.
    - format: `date-time` · example: `"2023-09-21T18:56:32.624632Z"`
  - `id` (`share-resources-get-by-id.response.200.result.id`; string, required) — Share Resource identifier.
    - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `meta` (`share-resources-get-by-id.response.200.result.meta`; object, required) — Resource Metadata.
  - `modified` (`share-resources-get-by-id.response.200.result.modified`; string, required) — When the object was last modified.
    - format: `date-time` · example: `"2023-09-21T18:56:32.624632Z"`
  - `resource_account_id` (`share-resources-get-by-id.response.200.result.resource_account_id`; string, required) — Account identifier.
    - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `resource_id` (`share-resources-get-by-id.response.200.result.resource_id`; string, required) — Identifier assigned by the service that owns the shared resource.
    - example: `"0a679032-bbb2-4b7e-9acc-dd5c5cb27a17"`
  - `resource_type` (`share-resources-get-by-id.response.200.result.resource_type`; string, required) — Resource Type.
    - one of `"custom-ruleset"`, `"gateway-policy"`, `"gateway-destination-ip"`, `"gateway-block-page-settings"`, `"gateway-extended-email-matching"`, `"idp-federation-grant"`, `"trust-grant"`
  - `resource_version` (`share-resources-get-by-id.response.200.result.resource_version`; integer, required) — Resource Version.
  - `status` (`share-resources-get-by-id.response.200.result.status`; string, required) — Resource Status.
    - one of `"active"`, `"deleting"`, `"deleted"`

### 4XX

Get account share resource response failure.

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

- `errors` (`share-resources-get-by-id.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `result` (`share-resources-get-by-id.response.4XX.result`; object, required, nullable)
- `success` (`share-resources-get-by-id.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`

### 5XX

Get account share resource response failure.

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

- `errors` (`share-resources-get-by-id.response.5XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `result` (`share-resources-get-by-id.response.5XX.result`; object, required, nullable)
- `success` (`share-resources-get-by-id.response.5XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/resource-sharing/resources/methods/get/index.md
