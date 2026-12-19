---
title: "Update organization"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update organization

Path: API Reference › Organizations

`PUT /organizations/{organization_id}`

URL: `https://api.cloudflare.com/client/v4/organizations/{organization_id}`

Update an organization's name. Supplying `parent_id` verifies the current parent; this
endpoint cannot move an organization. Organization names are limited to 65 UTF-8 bytes.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `organization_id` (`Organizations_modify.path.organization_id`; string, required) — The ID of the organization to modify.
  - pattern: `^[a-f0-9]{32}$` · example: `"a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8"`

## Request body

_Required._

The Organization fields to update or verify.

- `name` (`Organizations_modify.name`; string, optional) — The Organization name, limited to 65 UTF-8 bytes. An omitted, empty, or unchanged value is a no-op.
- `parent_id` (`Organizations_modify.parent_id`; string, optional) — The current parent Organization ID. A different value is rejected; this endpoint cannot move an Organization.
  - pattern: `^[a-f0-9]{32}$` · example: `"a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8"`

## Example request

```json
{
  "name": "string",
  "parent_id": "a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8"
}
```

## Code samples

### cf CLI

```cf
cf organizations update <organization-id>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/organizations/$ORGANIZATION_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"parent_id":"a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiEmail: process.env['CLOUDFLARE_EMAIL'], // This is the default and can be omitted
  apiKey: process.env['CLOUDFLARE_API_KEY'], // This is the default and can be omitted
});

const organization = await client.organizations.update('a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8');

console.log(organization.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_email=os.environ.get("CLOUDFLARE_EMAIL"),  # This is the default and can be omitted
    api_key=os.environ.get("CLOUDFLARE_API_KEY"),  # This is the default and can be omitted
)
organization = client.organizations.update(
    organization_id="a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8",
)
print(organization.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/organizations"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIKey("144c9defac04969c7bfad8efaa8ea194"),
    option.WithAPIEmail("user@example.com"),
  )
  organization, err := client.Organizations.Update(
    context.TODO(),
    "a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8",
    organizations.OrganizationUpdateParams{

    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", organization.ID)
}

```

### Terraform

```terraform
resource "cloudflare_organization" "example_organization" {
  name = "x"
  parent = {
    id = "a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8"
  }
  profile = {
    business_address = "business_address"
    business_email = "business_email"
    business_name = "business_name"
    business_phone = "business_phone"
    external_metadata = "external_metadata"
  }
}

# Import an existing cloudflare_organization:
# terraform import cloudflare_organization.example '<organization_id>'
```

## Responses

### 200

The request has succeeded.

#### Example

```json
{
  "errors": [],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": true,
  "result": {
    "create_time": "2019-08-24T14:15:22Z",
    "id": "a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8",
    "meta": {
      "are_child_accounts_accessible_by_org_members": true,
      "hierarchy_tags": [
        "string"
      ],
      "managed_by": "string",
      "tenant_flags": {
        "account_creation": "string",
        "account_creation_applies_tenant_defaults": "string",
        "account_deletion": "string",
        "account_migration": "string",
        "account_mobility": "string",
        "enterprise_account_creation": "string",
        "enterprise_capability": "string",
        "member_management": "string",
        "sub_org_creation": "string"
      },
      "tenant_type": "string",
      "property1": {},
      "property2": {}
    },
    "name": "string",
    "parent": {
      "id": "a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8",
      "name": "string"
    },
    "profile": {
      "business_address": "string",
      "business_email": "string",
      "business_name": "string",
      "business_phone": "string",
      "external_metadata": "string"
    }
  }
}
```

- `errors` (`Organizations_modify.response.200.errors`; array of object, required) — Errors returned by the API call. Always empty on success.
- `messages` (`Organizations_modify.response.200.messages`; array of object, required) — Informational messages returned by the API call.
  - `code` (`Organizations_modify.response.200.messages.code`; integer, required)
  - `message` (`Organizations_modify.response.200.messages.message`; string, required)
- `success` (`Organizations_modify.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true`
- `result` (`Organizations_modify.response.200.result`; object, required) — The updated organization.
  - `create_time` (`Organizations_modify.response.200.result.create_time`; string, required)
    - format: `date-time`
  - `id` (`Organizations_modify.response.200.result.id`; string, required)
    - pattern: `^[a-f0-9]{32}$` · example: `"a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8"`
  - `meta` (`Organizations_modify.response.200.result.meta`; object, required)
    - `are_child_accounts_accessible_by_org_members` (`Organizations_modify.response.200.result.meta.are_child_accounts_accessible_by_org_members`; boolean, optional)
    - `hierarchy_tags` (`Organizations_modify.response.200.result.meta.hierarchy_tags`; array of string, optional) — Ordered chain of organization tags from the root organization down to (and including) this organization itself. Root organizations return a single-element array containing their own tag; sub-organizations return `[rootTag, ...intermediateTags, parentTag, selfTag]`. Useful for constructing authorization scopes that need to cover every ancestor in the hierarchy.
    - `managed_by` (`Organizations_modify.response.200.result.meta.managed_by`; string, optional)
    - `tenant_flags` (`Organizations_modify.response.200.result.meta.tenant_flags`; object, optional) — Enable features for Organizations.
      - `account_creation` (`Organizations_modify.response.200.result.meta.tenant_flags.account_creation`; string, required)
      - `account_creation_applies_tenant_defaults` (`Organizations_modify.response.200.result.meta.tenant_flags.account_creation_applies_tenant_defaults`; string, required)
      - `account_deletion` (`Organizations_modify.response.200.result.meta.tenant_flags.account_deletion`; string, required)
      - `account_migration` (`Organizations_modify.response.200.result.meta.tenant_flags.account_migration`; string, required)
      - `account_mobility` (`Organizations_modify.response.200.result.meta.tenant_flags.account_mobility`; string, required)
      - `enterprise_account_creation` (`Organizations_modify.response.200.result.meta.tenant_flags.enterprise_account_creation`; string, required)
      - `enterprise_capability` (`Organizations_modify.response.200.result.meta.tenant_flags.enterprise_capability`; string, required)
      - `member_management` (`Organizations_modify.response.200.result.meta.tenant_flags.member_management`; string, required)
      - `sub_org_creation` (`Organizations_modify.response.200.result.meta.tenant_flags.sub_org_creation`; string, required)
    - `tenant_type` (`Organizations_modify.response.200.result.meta.tenant_type`; string, optional)
  - `name` (`Organizations_modify.response.200.result.name`; string, required)
  - `parent` (`Organizations_modify.response.200.result.parent`; object, optional)
    - `id` (`Organizations_modify.response.200.result.parent.id`; string, required)
      - pattern: `^[a-f0-9]{32}$` · example: `"a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8"`
    - `name` (`Organizations_modify.response.200.result.parent.name`; string, required)
  - `profile` (`Organizations_modify.response.200.result.profile`; object, optional)
    - `business_address` (`Organizations_modify.response.200.result.profile.business_address`; string, required)
    - `business_email` (`Organizations_modify.response.200.result.profile.business_email`; string, required)
    - `business_name` (`Organizations_modify.response.200.result.profile.business_name`; string, required)
    - `business_phone` (`Organizations_modify.response.200.result.profile.business_phone`; string, required)
    - `external_metadata` (`Organizations_modify.response.200.result.profile.external_metadata`; string, required)

### 4XX

The request failed due to a client error.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`Organizations_modify.response.4XX.errors`; array of object, required) — Errors returned by the API call.
  - `code` (`Organizations_modify.response.4XX.errors.code`; integer, required)
  - `message` (`Organizations_modify.response.4XX.errors.message`; string, required)
- `messages` (`Organizations_modify.response.4XX.messages`; array of object, required) — Informational messages returned by the API call.
  - `code` (`Organizations_modify.response.4XX.messages.code`; integer, required)
  - `message` (`Organizations_modify.response.4XX.messages.message`; string, required)
- `success` (`Organizations_modify.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false`
- `result` (`Organizations_modify.response.4XX.result`; object, optional, nullable) — Response payload, null when the request fails.

### 5XX

The request failed due to a server error.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`Organizations_modify.response.5XX.errors`; array of object, required) — Errors returned by the API call.
  - `code` (`Organizations_modify.response.5XX.errors.code`; integer, required)
  - `message` (`Organizations_modify.response.5XX.errors.message`; string, required)
- `messages` (`Organizations_modify.response.5XX.messages`; array of object, required) — Informational messages returned by the API call.
  - `code` (`Organizations_modify.response.5XX.messages.code`; integer, required)
  - `message` (`Organizations_modify.response.5XX.messages.message`; string, required)
- `success` (`Organizations_modify.response.5XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false`
- `result` (`Organizations_modify.response.5XX.result`; object, optional, nullable) — Response payload, null when the request fails.


Source: https://docs.cf-api-docs.workers.dev/api/organizations/methods/update/index.md
