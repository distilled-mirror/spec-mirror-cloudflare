---
title: "Get account share by ID"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get account share by ID

Path: API Reference › Resource Sharing

`GET /accounts/{account_id}/shares/{share_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/shares/{share_id}`

Fetches share by ID.

Accepted token permissions (at least one required): `Resource Sharing Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`shares-get-by-id.path.account_id`; string, required) — Account identifier.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `share_id` (`shares-get-by-id.path.share_id`; string, required) — Share identifier tag.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"3fd85f74b32742f1bff64a85009dda07"`

## Query parameters

- `include_resources` (`shares-get-by-id.query.include_resources`; boolean, optional) — Include resources in the response.
  - example: `true`
- `include_recipient_counts` (`shares-get-by-id.query.include_recipient_counts`; boolean, optional) — Include recipient counts in the response.
  - example: `true`
- `include_tags_from` (`shares-get-by-id.query.include_tags_from`; string, optional) — Include share tags in the response. `api` reads tags from the tag service; `mirror` reads a local, eventually consistent replica. If the tag lookup fails, the response omits `tags`.
  - one of `"api"`, `"mirror"`

## Code samples

### cf CLI

```cf
cf resource-sharing get <share-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/shares/$SHARE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const resourceSharing = await client.resourceSharing.get('3fd85f74b32742f1bff64a85009dda07', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(resourceSharing.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
resource_sharing = client.resource_sharing.get(
    share_id="3fd85f74b32742f1bff64a85009dda07",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(resource_sharing.id)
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
  resourceSharing, err := client.ResourceSharing.Get(
    context.TODO(),
    "3fd85f74b32742f1bff64a85009dda07",
    resource_sharing.ResourceSharingGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", resourceSharing.ID)
}

```

### Terraform

```terraform
resource "cloudflare_share" "example_share" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  name = "My Shared WAF Managed Rule"
  excluded_recipients = [{
    account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  }]
  recipients = [{
    organization_id = "023e105f4ecef8ad9ca31a8372d0c353"
    recipient_account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  }]
  resources = [{
    meta = jsonencode({})
    resource_account_id = "023e105f4ecef8ad9ca31a8372d0c353"
    resource_id = "0a679032-bbb2-4b7e-9acc-dd5c5cb27a17"
    resource_type = "custom-ruleset"
  }]
  tags = {
    foo = "string"
  }
}

# Import an existing cloudflare_share:
# terraform import cloudflare_share.example '<account_id>/<share_id>'

data "cloudflare_share" "example_share" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  share_id = "3fd85f74b32742f1bff64a85009dda07"
  include_recipient_counts = true
  include_resources = true
  include_tags_from = "api"
}
```

## Responses

### 200

Get account share response.

#### Example

```json
{
  "errors": [],
  "success": true,
  "result": {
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
}
```

- `errors` (`shares-get-by-id.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`shares-get-by-id.response.200.errors.code`; integer, required)
  - `message` (`shares-get-by-id.response.200.errors.message`; string, required)
- `success` (`shares-get-by-id.response.200.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`shares-get-by-id.response.200.result`; object, optional)
  - `account_id` (`shares-get-by-id.response.200.result.account_id`; string, required) — Account identifier.
    - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `account_name` (`shares-get-by-id.response.200.result.account_name`; string, required) — The display name of an account.
    - example: `"Account A"`
  - `created` (`shares-get-by-id.response.200.result.created`; string, required) — When the object was created.
    - format: `date-time` · example: `"2023-09-21T18:56:32.624632Z"`
  - `id` (`shares-get-by-id.response.200.result.id`; string, required) — Share identifier tag.
    - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"3fd85f74b32742f1bff64a85009dda07"`
  - `modified` (`shares-get-by-id.response.200.result.modified`; string, required) — When the object was last modified.
    - format: `date-time` · example: `"2023-09-21T18:56:32.624632Z"`
  - `name` (`shares-get-by-id.response.200.result.name`; string, required) — The name of the share.
    - example: `"My Shared WAF Managed Rule"`
  - `organization_id` (`shares-get-by-id.response.200.result.organization_id`; string, required) — Organization identifier.
    - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `status` (`shares-get-by-id.response.200.result.status`; string, required)
    - one of `"active"`, `"deleting"`, `"deleted"`
  - `target_type` (`shares-get-by-id.response.200.result.target_type`; string, required)
    - one of `"account"`, `"organization"`
  - `associated_recipient_count` (`shares-get-by-id.response.200.result.associated_recipient_count`; integer, optional) — The number of recipients in the 'associated' state. This field is only included when requested via the 'include_recipient_counts' parameter.
    - example: `10`
  - `associating_recipient_count` (`shares-get-by-id.response.200.result.associating_recipient_count`; integer, optional) — The number of recipients in the 'associating' state. This field is only included when requested via the 'include_recipient_counts' parameter.
    - example: `1`
  - `disassociated_recipient_count` (`shares-get-by-id.response.200.result.disassociated_recipient_count`; integer, optional) — The number of recipients in the 'disassociated' state. This field is only included when requested via the 'include_recipient_counts' parameter.
    - example: `0`
  - `disassociating_recipient_count` (`shares-get-by-id.response.200.result.disassociating_recipient_count`; integer, optional) — The number of recipients in the 'disassociating' state. This field is only included when requested via the 'include_recipient_counts' parameter.
    - example: `0`
  - `kind` (`shares-get-by-id.response.200.result.kind`; string, optional)
    - one of `"sent"`, `"received"`
  - `resources` (`shares-get-by-id.response.200.result.resources`; array of object, optional) — A list of resources that are part of the share. This field is only included when requested via the 'include_resources' parameter.
    - `created` (`shares-get-by-id.response.200.result.resources.created`; string, required) — When the object was created.
      - format: `date-time` · example: `"2023-09-21T18:56:32.624632Z"`
    - `id` (`shares-get-by-id.response.200.result.resources.id`; string, required) — Share Resource identifier.
      - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `meta` (`shares-get-by-id.response.200.result.resources.meta`; object, required) — Resource Metadata.
    - `modified` (`shares-get-by-id.response.200.result.resources.modified`; string, required) — When the object was last modified.
      - format: `date-time` · example: `"2023-09-21T18:56:32.624632Z"`
    - `resource_account_id` (`shares-get-by-id.response.200.result.resources.resource_account_id`; string, required) — Account identifier.
      - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `resource_id` (`shares-get-by-id.response.200.result.resources.resource_id`; string, required) — Identifier assigned by the service that owns the shared resource.
      - example: `"0a679032-bbb2-4b7e-9acc-dd5c5cb27a17"`
    - `resource_type` (`shares-get-by-id.response.200.result.resources.resource_type`; string, required) — Resource Type.
      - one of `"custom-ruleset"`, `"gateway-policy"`, `"gateway-destination-ip"`, `"gateway-block-page-settings"`, `"gateway-extended-email-matching"`, `"idp-federation-grant"`, `"trust-grant"`
    - `resource_version` (`shares-get-by-id.response.200.result.resources.resource_version`; integer, required) — Resource Version.
    - `status` (`shares-get-by-id.response.200.result.resources.status`; string, required) — Resource Status.
      - one of `"active"`, `"deleting"`, `"deleted"`
  - `tags` (`shares-get-by-id.response.200.result.tags`; map of string, optional) — Tags associated with the share. Included in create and update responses when tags are supplied, and in read responses when the `include_tags_from` parameter is set.

### 4XX

Get account share response failure.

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

- `errors` (`shares-get-by-id.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `result` (`shares-get-by-id.response.4XX.result`; object, required, nullable)
- `success` (`shares-get-by-id.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`

### 5XX

Get account share response failure.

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

- `errors` (`shares-get-by-id.response.5XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `result` (`shares-get-by-id.response.5XX.result`; object, required, nullable)
- `success` (`shares-get-by-id.response.5XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/resource-sharing/methods/get/index.md
