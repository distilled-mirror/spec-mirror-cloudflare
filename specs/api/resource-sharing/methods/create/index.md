---
title: "Trigger a share creation"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Trigger a share creation

Path: API Reference › Resource Sharing

`POST /accounts/{account_id}/shares`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/shares`

Creates a share that makes a resource available to specific accounts in the caller's organization, or to the whole organization.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`share-create.path.account_id`; string, required) — Account identifier.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `name` (`share-create.name`; string, required) — The name of the share.
  - example: `"My Shared WAF Managed Rule"`
- `excluded_recipients` (`share-create.excluded_recipients`; array of object, optional) — Accounts to exclude from an organization-targeted share. Only allowed when `recipients` contains no account entries. The share owner cannot be excluded. Duplicate entries are ignored.
  - `account_id` (`share-create.excluded_recipients.account_id`; string, required) — The account to exclude from the organization-targeted share.
    - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `recipients` (`share-create.recipients`; array of object, optional)
  - `account_id` (`share-create.recipients.account_id`; string, optional, deprecated) — Deprecated alias for `recipient_account_id`. Use `recipient_account_id` instead. The body field collided with the URL path parameter of the same name, which prevented SDK generators from distinguishing the source account (in the URL) from the recipient account (in the body). Both names will continue to be accepted until 2027-05-26 (see `x-sunset`).
    - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `organization_id` (`share-create.recipients.organization_id`; string, optional) — Organization identifier.
    - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `recipient_account_id` (`share-create.recipients.recipient_account_id`; string, optional) — The account that will receive the share.
    - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `resources` (`share-create.resources`; array of object, optional)
  - `meta` (`share-create.resources.meta`; object, required) — Resource Metadata.
  - `resource_account_id` (`share-create.resources.resource_account_id`; string, required) — The account that owns the resource. Must match the `account_id` in the path.
    - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `resource_id` (`share-create.resources.resource_id`; string, required) — Identifier assigned by the service that owns the shared resource.
    - example: `"0a679032-bbb2-4b7e-9acc-dd5c5cb27a17"`
  - `resource_type` (`share-create.resources.resource_type`; string, required) — Resource Type.
    - one of `"custom-ruleset"`, `"gateway-policy"`, `"gateway-destination-ip"`, `"gateway-block-page-settings"`, `"gateway-extended-email-matching"`, `"idp-federation-grant"`, `"trust-grant"`
- `tags` (`share-create.tags`; map of string, optional) — Tags associated with the share.

## Example request

```json
{
  "excluded_recipients": [
    {
      "account_id": "023e105f4ecef8ad9ca31a8372d0c353"
    }
  ],
  "name": "My Shared WAF Managed Rule",
  "recipients": [
    {
      "account_id": "023e105f4ecef8ad9ca31a8372d0c353",
      "organization_id": "023e105f4ecef8ad9ca31a8372d0c353",
      "recipient_account_id": "023e105f4ecef8ad9ca31a8372d0c353"
    }
  ],
  "resources": [
    {
      "meta": {},
      "resource_account_id": "023e105f4ecef8ad9ca31a8372d0c353",
      "resource_id": "0a679032-bbb2-4b7e-9acc-dd5c5cb27a17",
      "resource_type": "custom-ruleset"
    }
  ],
  "tags": {
    "property1": "string",
    "property2": "string"
  }
}
```

## Code samples

### cf CLI

```cf
cf resource-sharing create \
    --name <name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/shares \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"My Shared WAF Managed Rule"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const resourceSharing = await client.resourceSharing.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  name: 'My Shared WAF Managed Rule',
});

console.log(resourceSharing.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
resource_sharing = client.resource_sharing.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    name="My Shared WAF Managed Rule",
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
    option.WithAPIKey("144c9defac04969c7bfad8efaa8ea194"),
    option.WithAPIEmail("user@example.com"),
  )
  resourceSharing, err := client.ResourceSharing.New(context.TODO(), resource_sharing.ResourceSharingNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Name: cloudflare.F("My Shared WAF Managed Rule"),
  })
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
```

## Responses

### 201

Share created.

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

- `errors` (`share-create.response.201.errors`; array of object, required)
  - example: `[]`
  - `code` (`share-create.response.201.errors.code`; integer, required)
  - `message` (`share-create.response.201.errors.message`; string, required)
- `success` (`share-create.response.201.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`share-create.response.201.result`; object, optional)
  - `account_id` (`share-create.response.201.result.account_id`; string, required) — Account identifier.
    - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `account_name` (`share-create.response.201.result.account_name`; string, required) — The display name of an account.
    - example: `"Account A"`
  - `created` (`share-create.response.201.result.created`; string, required) — When the object was created.
    - format: `date-time` · example: `"2023-09-21T18:56:32.624632Z"`
  - `id` (`share-create.response.201.result.id`; string, required) — Share identifier tag.
    - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"3fd85f74b32742f1bff64a85009dda07"`
  - `modified` (`share-create.response.201.result.modified`; string, required) — When the object was last modified.
    - format: `date-time` · example: `"2023-09-21T18:56:32.624632Z"`
  - `name` (`share-create.response.201.result.name`; string, required) — The name of the share.
    - example: `"My Shared WAF Managed Rule"`
  - `organization_id` (`share-create.response.201.result.organization_id`; string, required) — Organization identifier.
    - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `status` (`share-create.response.201.result.status`; string, required)
    - one of `"active"`, `"deleting"`, `"deleted"`
  - `target_type` (`share-create.response.201.result.target_type`; string, required)
    - one of `"account"`, `"organization"`
  - `associated_recipient_count` (`share-create.response.201.result.associated_recipient_count`; integer, optional) — The number of recipients in the 'associated' state. This field is only included when requested via the 'include_recipient_counts' parameter.
    - example: `10`
  - `associating_recipient_count` (`share-create.response.201.result.associating_recipient_count`; integer, optional) — The number of recipients in the 'associating' state. This field is only included when requested via the 'include_recipient_counts' parameter.
    - example: `1`
  - `disassociated_recipient_count` (`share-create.response.201.result.disassociated_recipient_count`; integer, optional) — The number of recipients in the 'disassociated' state. This field is only included when requested via the 'include_recipient_counts' parameter.
    - example: `0`
  - `disassociating_recipient_count` (`share-create.response.201.result.disassociating_recipient_count`; integer, optional) — The number of recipients in the 'disassociating' state. This field is only included when requested via the 'include_recipient_counts' parameter.
    - example: `0`
  - `kind` (`share-create.response.201.result.kind`; string, optional)
    - one of `"sent"`, `"received"`
  - `resources` (`share-create.response.201.result.resources`; array of object, optional) — A list of resources that are part of the share. This field is only included when requested via the 'include_resources' parameter.
    - `created` (`share-create.response.201.result.resources.created`; string, required) — When the object was created.
      - format: `date-time` · example: `"2023-09-21T18:56:32.624632Z"`
    - `id` (`share-create.response.201.result.resources.id`; string, required) — Share Resource identifier.
      - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `meta` (`share-create.response.201.result.resources.meta`; object, required) — Resource Metadata.
    - `modified` (`share-create.response.201.result.resources.modified`; string, required) — When the object was last modified.
      - format: `date-time` · example: `"2023-09-21T18:56:32.624632Z"`
    - `resource_account_id` (`share-create.response.201.result.resources.resource_account_id`; string, required) — Account identifier.
      - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `resource_id` (`share-create.response.201.result.resources.resource_id`; string, required) — Identifier assigned by the service that owns the shared resource.
      - example: `"0a679032-bbb2-4b7e-9acc-dd5c5cb27a17"`
    - `resource_type` (`share-create.response.201.result.resources.resource_type`; string, required) — Resource Type.
      - one of `"custom-ruleset"`, `"gateway-policy"`, `"gateway-destination-ip"`, `"gateway-block-page-settings"`, `"gateway-extended-email-matching"`, `"idp-federation-grant"`, `"trust-grant"`
    - `resource_version` (`share-create.response.201.result.resources.resource_version`; integer, required) — Resource Version.
    - `status` (`share-create.response.201.result.resources.status`; string, required) — Resource Status.
      - one of `"active"`, `"deleting"`, `"deleted"`
  - `tags` (`share-create.response.201.result.tags`; map of string, optional) — Tags associated with the share. Included in create and update responses when tags are supplied, and in read responses when the `include_tags_from` parameter is set.

### 4XX

Create share failure.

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

- `errors` (`share-create.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `result` (`share-create.response.4XX.result`; object, required, nullable)
- `success` (`share-create.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`

### 5XX

Create share failure.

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

- `errors` (`share-create.response.5XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `result` (`share-create.response.5XX.result`; object, required, nullable)
- `success` (`share-create.response.5XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/resource-sharing/methods/create/index.md
