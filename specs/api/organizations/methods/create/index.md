---
title: "Create organization"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create organization

Path: API Reference › Organizations

`POST /organizations`

URL: `https://api.cloudflare.com/client/v4/organizations`

Create a new organization for a user. Sub-organization creation availability depends on
the organization's capabilities. The optional `profile` object accepts partial profile
details; its individual fields are not required. Organization names are limited to 65
UTF-8 bytes. Each profile field is limited to 1,000 UTF-8 bytes, and a non-empty business
email must be valid. At least one of business name, address, phone, or email must be
non-empty to persist a profile.

Accepted token permissions (at least one required): `User Details Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Request body

_Required._

- `name` (`Organizations_createUserOrganization.name`; string, required) — The Organization name, limited to 65 UTF-8 bytes.
  - minLength: `1`
- `parent` (`Organizations_createUserOrganization.parent`; object, optional)
  - `id` (`Organizations_createUserOrganization.parent.id`; string, required)
    - pattern: `^[a-f0-9]{32}$` · example: `"a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8"`
- `profile` (`Organizations_createUserOrganization.profile`; object, optional) — Optional profile fields, each limited to 1,000 UTF-8 bytes. An empty profile is ignored.
  - `business_address` (`Organizations_createUserOrganization.profile.business_address`; string, optional)
  - `business_email` (`Organizations_createUserOrganization.profile.business_email`; string, optional)
  - `business_name` (`Organizations_createUserOrganization.profile.business_name`; string, optional)
  - `business_phone` (`Organizations_createUserOrganization.profile.business_phone`; string, optional)
  - `external_metadata` (`Organizations_createUserOrganization.profile.external_metadata`; string, optional)

## Example request

```json
{
  "name": "string",
  "parent": {
    "id": "a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8"
  },
  "profile": {
    "business_address": "string",
    "business_email": "string",
    "business_name": "string",
    "business_phone": "string",
    "external_metadata": "string"
  }
}
```

## Code samples

### cf CLI

```cf
cf organizations create \
    --name <name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/organizations \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"<name>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const organization = await client.organizations.create({ name: 'x' });

console.log(organization.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
organization = client.organizations.create(
    name="x",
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
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  organization, err := client.Organizations.New(context.TODO(), organizations.OrganizationNewParams{
    Name: cloudflare.F("x"),
  })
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

- `errors` (`Organizations_createUserOrganization.response.200.errors`; array of object, required) — Errors returned by the API call. Always empty on success.
- `messages` (`Organizations_createUserOrganization.response.200.messages`; array of object, required) — Informational messages returned by the API call.
  - `code` (`Organizations_createUserOrganization.response.200.messages.code`; integer, required)
  - `message` (`Organizations_createUserOrganization.response.200.messages.message`; string, required)
- `success` (`Organizations_createUserOrganization.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true`
- `result` (`Organizations_createUserOrganization.response.200.result`; object, required) — The created organization.
  - `create_time` (`Organizations_createUserOrganization.response.200.result.create_time`; string, required)
    - format: `date-time`
  - `id` (`Organizations_createUserOrganization.response.200.result.id`; string, required)
    - pattern: `^[a-f0-9]{32}$` · example: `"a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8"`
  - `meta` (`Organizations_createUserOrganization.response.200.result.meta`; object, required)
    - `are_child_accounts_accessible_by_org_members` (`Organizations_createUserOrganization.response.200.result.meta.are_child_accounts_accessible_by_org_members`; boolean, optional)
    - `hierarchy_tags` (`Organizations_createUserOrganization.response.200.result.meta.hierarchy_tags`; array of string, optional) — Ordered chain of organization tags from the root organization down to (and including) this organization itself. Root organizations return a single-element array containing their own tag; sub-organizations return `[rootTag, ...intermediateTags, parentTag, selfTag]`. Useful for constructing authorization scopes that need to cover every ancestor in the hierarchy.
    - `managed_by` (`Organizations_createUserOrganization.response.200.result.meta.managed_by`; string, optional)
    - `tenant_flags` (`Organizations_createUserOrganization.response.200.result.meta.tenant_flags`; object, optional) — Enable features for Organizations.
      - `account_creation` (`Organizations_createUserOrganization.response.200.result.meta.tenant_flags.account_creation`; string, required)
      - `account_creation_applies_tenant_defaults` (`Organizations_createUserOrganization.response.200.result.meta.tenant_flags.account_creation_applies_tenant_defaults`; string, required)
      - `account_deletion` (`Organizations_createUserOrganization.response.200.result.meta.tenant_flags.account_deletion`; string, required)
      - `account_migration` (`Organizations_createUserOrganization.response.200.result.meta.tenant_flags.account_migration`; string, required)
      - `account_mobility` (`Organizations_createUserOrganization.response.200.result.meta.tenant_flags.account_mobility`; string, required)
      - `enterprise_account_creation` (`Organizations_createUserOrganization.response.200.result.meta.tenant_flags.enterprise_account_creation`; string, required)
      - `enterprise_capability` (`Organizations_createUserOrganization.response.200.result.meta.tenant_flags.enterprise_capability`; string, required)
      - `member_management` (`Organizations_createUserOrganization.response.200.result.meta.tenant_flags.member_management`; string, required)
      - `sub_org_creation` (`Organizations_createUserOrganization.response.200.result.meta.tenant_flags.sub_org_creation`; string, required)
    - `tenant_type` (`Organizations_createUserOrganization.response.200.result.meta.tenant_type`; string, optional)
  - `name` (`Organizations_createUserOrganization.response.200.result.name`; string, required)
  - `parent` (`Organizations_createUserOrganization.response.200.result.parent`; object, optional)
    - `id` (`Organizations_createUserOrganization.response.200.result.parent.id`; string, required)
      - pattern: `^[a-f0-9]{32}$` · example: `"a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8"`
    - `name` (`Organizations_createUserOrganization.response.200.result.parent.name`; string, required)
  - `profile` (`Organizations_createUserOrganization.response.200.result.profile`; object, optional)
    - `business_address` (`Organizations_createUserOrganization.response.200.result.profile.business_address`; string, required)
    - `business_email` (`Organizations_createUserOrganization.response.200.result.profile.business_email`; string, required)
    - `business_name` (`Organizations_createUserOrganization.response.200.result.profile.business_name`; string, required)
    - `business_phone` (`Organizations_createUserOrganization.response.200.result.profile.business_phone`; string, required)
    - `external_metadata` (`Organizations_createUserOrganization.response.200.result.profile.external_metadata`; string, required)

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

- `errors` (`Organizations_createUserOrganization.response.4XX.errors`; array of object, required) — Errors returned by the API call.
  - `code` (`Organizations_createUserOrganization.response.4XX.errors.code`; integer, required)
  - `message` (`Organizations_createUserOrganization.response.4XX.errors.message`; string, required)
- `messages` (`Organizations_createUserOrganization.response.4XX.messages`; array of object, required) — Informational messages returned by the API call.
  - `code` (`Organizations_createUserOrganization.response.4XX.messages.code`; integer, required)
  - `message` (`Organizations_createUserOrganization.response.4XX.messages.message`; string, required)
- `success` (`Organizations_createUserOrganization.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false`
- `result` (`Organizations_createUserOrganization.response.4XX.result`; object, optional, nullable) — Response payload, null when the request fails.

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

- `errors` (`Organizations_createUserOrganization.response.5XX.errors`; array of object, required) — Errors returned by the API call.
  - `code` (`Organizations_createUserOrganization.response.5XX.errors.code`; integer, required)
  - `message` (`Organizations_createUserOrganization.response.5XX.errors.message`; string, required)
- `messages` (`Organizations_createUserOrganization.response.5XX.messages`; array of object, required) — Informational messages returned by the API call.
  - `code` (`Organizations_createUserOrganization.response.5XX.messages.code`; integer, required)
  - `message` (`Organizations_createUserOrganization.response.5XX.messages.message`; string, required)
- `success` (`Organizations_createUserOrganization.response.5XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false`
- `result` (`Organizations_createUserOrganization.response.5XX.result`; object, optional, nullable) — Response payload, null when the request fails.


Source: https://docs.cf-api-docs.workers.dev/api/organizations/methods/create/index.md
