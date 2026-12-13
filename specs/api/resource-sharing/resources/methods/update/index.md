---
title: "Trigger a resource metadata update in a share"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Trigger a resource metadata update in a share

Path: API Reference › Resource Sharing › Resources

`PUT /accounts/{account_id}/shares/{share_id}/resources/{share_resource_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/shares/{share_id}/resources/{share_resource_id}`

Updates the resource's `meta`. Only resources with `status=active` can be updated.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`share-resource-update.path.account_id`; string, required) — Account identifier.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `share_id` (`share-resource-update.path.share_id`; string, required) — Share identifier tag.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"3fd85f74b32742f1bff64a85009dda07"`
- `share_resource_id` (`share-resource-update.path.share_resource_id`; string, required) — Share Resource identifier.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `meta` (`share-resource-update.meta`; object, required) — Resource Metadata.

## Example request

```json
{
  "meta": {}
}
```

## Code samples

### cf CLI

```cf
cf resource-sharing resources update <share-resource-id> \
    --share-id <share-id> \
    --meta <meta>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/shares/$SHARE_ID/resources/$SHARE_RESOURCE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"meta":"<meta>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const resource = await client.resourceSharing.resources.update('023e105f4ecef8ad9ca31a8372d0c353', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  share_id: '3fd85f74b32742f1bff64a85009dda07',
  meta: {},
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
resource = client.resource_sharing.resources.update(
    share_resource_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    share_id="3fd85f74b32742f1bff64a85009dda07",
    meta={},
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
  resource, err := client.ResourceSharing.Resources.Update(
    context.TODO(),
    "3fd85f74b32742f1bff64a85009dda07",
    "023e105f4ecef8ad9ca31a8372d0c353",
    resource_sharing.ResourceUpdateParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Meta: cloudflare.F[any](map[string]interface{}{
      }),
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
```

## Responses

### 200

Share resource updated.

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

- `errors` (`share-resource-update.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`share-resource-update.response.200.errors.code`; integer, required)
  - `message` (`share-resource-update.response.200.errors.message`; string, required)
- `success` (`share-resource-update.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`share-resource-update.response.200.result`; object, optional)
  - `created` (`share-resource-update.response.200.result.created`; string, required) — When the object was created.
    - format: `date-time` · example: `"2023-09-21T18:56:32.624632Z"`
  - `id` (`share-resource-update.response.200.result.id`; string, required) — Share Resource identifier.
    - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `meta` (`share-resource-update.response.200.result.meta`; object, required) — Resource Metadata.
  - `modified` (`share-resource-update.response.200.result.modified`; string, required) — When the object was last modified.
    - format: `date-time` · example: `"2023-09-21T18:56:32.624632Z"`
  - `resource_account_id` (`share-resource-update.response.200.result.resource_account_id`; string, required) — Account identifier.
    - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `resource_id` (`share-resource-update.response.200.result.resource_id`; string, required) — Identifier assigned by the service that owns the shared resource.
    - example: `"0a679032-bbb2-4b7e-9acc-dd5c5cb27a17"`
  - `resource_type` (`share-resource-update.response.200.result.resource_type`; string, required) — Resource Type.
    - one of `"custom-ruleset"`, `"gateway-policy"`, `"gateway-destination-ip"`, `"gateway-block-page-settings"`, `"gateway-extended-email-matching"`, `"idp-federation-grant"`, `"trust-grant"`
  - `resource_version` (`share-resource-update.response.200.result.resource_version`; integer, required) — Resource Version.
  - `status` (`share-resource-update.response.200.result.status`; string, required) — Resource Status.
    - one of `"active"`, `"deleting"`, `"deleted"`

### 4XX

Update share resource failure.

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

- `errors` (`share-resource-update.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `result` (`share-resource-update.response.4XX.result`; object, required, nullable)
- `success` (`share-resource-update.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`

### 5XX

Update share resource failure.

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

- `errors` (`share-resource-update.response.5XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `result` (`share-resource-update.response.5XX.result`; object, required, nullable)
- `success` (`share-resource-update.response.5XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/resource-sharing/resources/methods/update/index.md
