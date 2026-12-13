---
title: "Trigger a recipient addition to a share"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Trigger a recipient addition to a share

Path: API Reference › Resource Sharing › Recipients

`POST /accounts/{account_id}/shares/{share_id}/recipients`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/shares/{share_id}/recipients`

Adds a single recipient to an account-targeted resource share, granting
them access to the shared resources. The recipient account must belong
to the same organization as the share owner.

To replace the entire recipient list in one call, use
`PUT /accounts/{account_id}/shares/{share_id}/recipients` instead.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`share-recipient-create.path.account_id`; string, required) — Account identifier.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `share_id` (`share-recipient-create.path.share_id`; string, required) — Share identifier tag.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"3fd85f74b32742f1bff64a85009dda07"`

## Request body

_Required._

- `account_id` (`share-recipient-create.account_id`; string, optional, deprecated) — Deprecated alias for `recipient_account_id`. Use `recipient_account_id` instead. The body field collided with the URL path parameter of the same name, which prevented SDK generators from distinguishing the source account (in the URL) from the recipient account (in the body). Both names will continue to be accepted until 2027-05-26 (see `x-sunset`).
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `recipient_account_id` (`share-recipient-create.recipient_account_id`; string, optional) — The account that will receive the share.
  - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Example request

```json
{
  "account_id": "023e105f4ecef8ad9ca31a8372d0c353",
  "recipient_account_id": "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Code samples

### cf CLI

```cf
cf resource-sharing recipients create <share-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/shares/$SHARE_ID/recipients \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"account_id":"023e105f4ecef8ad9ca31a8372d0c353","recipient_account_id":"023e105f4ecef8ad9ca31a8372d0c353"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const recipient = await client.resourceSharing.recipients.create(
  '3fd85f74b32742f1bff64a85009dda07',
  { path_account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
);

console.log(recipient.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
recipient = client.resource_sharing.recipients.create(
    share_id="3fd85f74b32742f1bff64a85009dda07",
    path_account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(recipient.id)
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
  recipient, err := client.ResourceSharing.Recipients.New(
    context.TODO(),
    "3fd85f74b32742f1bff64a85009dda07",
    resource_sharing.RecipientNewParams{
      PathAccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", recipient.ID)
}

```

### Terraform

```terraform
resource "cloudflare_share_recipient" "example_share_recipient" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  share_id = "3fd85f74b32742f1bff64a85009dda07"
  recipient_account_id = "023e105f4ecef8ad9ca31a8372d0c353"
}

# Import an existing cloudflare_share_recipient:
# terraform import cloudflare_share_recipient.example '<account_id>/<share_id>/<recipient_id>'
```

## Responses

### 201

Share recipient created.

#### Example

```json
{
  "errors": [],
  "success": true,
  "result": {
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
}
```

- `errors` (`share-recipient-create.response.201.errors`; array of object, required)
  - example: `[]`
  - `code` (`share-recipient-create.response.201.errors.code`; integer, required)
  - `message` (`share-recipient-create.response.201.errors.message`; string, required)
- `success` (`share-recipient-create.response.201.success`; boolean, required) — Whether the API call was successful.
  - example: `true`
- `result` (`share-recipient-create.response.201.result`; object, optional) — A recipient of a share. The `association_status` field tracks the lifecycle of the shared resources in the recipient account. All recipients are returned by the list endpoint regardless of status; filter client-side if only active recipients are needed.
  - `account_id` (`share-recipient-create.response.201.result.account_id`; string, required) — Account identifier.
    - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `association_status` (`share-recipient-create.response.201.result.association_status`; string, required) — The current state of the recipient relative to the share. The `desired_association_status` (not exposed in the response) tracks the target state set by the API; the background reconciliation workflow drives `current_association_status` toward it. - `associating` — The recipient was recently added; the workflow is pushing shared resources into the recipient account. - `associated` — Shared resources have been successfully applied to the recipient account. - `disassociating` — The recipient was removed (via DELETE or PUT replacement); the workflow is removing shared resources from the recipient account. - `disassociated` — Shared resources have been removed from the recipient account. The recipient record remains in the database.
    - one of `"associating"`, `"associated"`, `"disassociating"`, `"disassociated"`
  - `created` (`share-recipient-create.response.201.result.created`; string, required) — When the object was created.
    - format: `date-time` · example: `"2023-09-21T18:56:32.624632Z"`
  - `id` (`share-recipient-create.response.201.result.id`; string, required) — Share Recipient identifier tag.
    - maxLength: `32` · minLength: `32` · pattern: `^[0-9a-fA-F]{32}$` · example: `"3fd85f74b32742f1bff64a85009dda07"`
  - `modified` (`share-recipient-create.response.201.result.modified`; string, required) — When the object was last modified.
    - format: `date-time` · example: `"2023-09-21T18:56:32.624632Z"`
  - `resources` (`share-recipient-create.response.201.result.resources`; array of object, optional)
    - `error` (`share-recipient-create.response.201.result.resources.error`; string, required) — Error from the most recent attempt to apply the resource to the recipient. Empty string when no error has been recorded.
      - example: `"Recipient is missing necessary entitlement"`
    - `resource_id` (`share-recipient-create.response.201.result.resources.resource_id`; string, required) — Identifier assigned by the service that owns the shared resource.
      - example: `"0a679032-bbb2-4b7e-9acc-dd5c5cb27a17"`
    - `resource_version` (`share-recipient-create.response.201.result.resources.resource_version`; integer, required, nullable) — Resource version applied to the recipient, if reconciliation has occurred.
    - `terminal` (`share-recipient-create.response.201.result.resources.terminal`; boolean, required, nullable) — Whether the error is terminal or will be continually retried.
      - example: `true`

### 4XX

Create share recipient failure.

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

- `errors` (`share-recipient-create.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `result` (`share-recipient-create.response.4XX.result`; object, required, nullable)
- `success` (`share-recipient-create.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`

### 5XX

Create share recipient failure.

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

- `errors` (`share-recipient-create.response.5XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `result` (`share-recipient-create.response.5XX.result`; object, required, nullable)
- `success` (`share-recipient-create.response.5XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/resource-sharing/recipients/methods/create/index.md
