---
title: "List organizations the user has access to"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List organizations the user has access to

Path: API Reference › Organizations

`GET /organizations`

URL: `https://api.cloudflare.com/client/v4/organizations`

Retrieve a list of organizations a particular user has access to. At most one of
`containing.account`, `containing.user`, or `containing.organization` may be provided.

Accepted token permissions (at least one required): `User Details Read`, `User Details Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `id` (`Organization_listOrganizations.query.id`; array of string, optional) — Only return organizations with the specified IDs (ex. id=foo&id=bar). Send multiple elements by repeating the query value.
- `name` (`Organization_listOrganizations.query.name`; string, optional) — (case-sensitive) Filter the list of organizations to where the name is equal to a particular string.
- `name.startsWith` (`Organization_listOrganizations.query.name.startsWith`; string, optional) — (case-insensitive) Filter the list of organizations to where the name starts with a particular string.
- `name.endsWith` (`Organization_listOrganizations.query.name.endsWith`; string, optional) — (case-insensitive) Filter the list of organizations to where the name ends with a particular string.
- `name.contains` (`Organization_listOrganizations.query.name.contains`; string, optional) — (case-insensitive) Filter the list of organizations to where the name contains a particular string.
- `containing.account` (`Organization_listOrganizations.query.containing.account`; string, optional) — Filter the list of organizations to the ones that contain this particular account.
- `containing.user` (`Organization_listOrganizations.query.containing.user`; string, optional) — Filter the list of organizations to the ones that contain this particular user. IMPORTANT: Just because an organization "contains" a user is not a representation of any authorization or privilege to manage any resources therein. An organization "containing" a user simply means the user is managed by that organization.
- `containing.organization` (`Organization_listOrganizations.query.containing.organization`; string, optional) — Filter the list of organizations to the ones that contain this particular organization.
- `parent.id` (`Organization_listOrganizations.query.parent.id`; any of, optional) — Filter the list of organizations to the ones that are a sub-organization of the specified organization. "null" is a valid value to provide for this parameter. It means "where an organization has no parent (i.e. it is a 'root' organization)."
  - any of the following:
    - `organizations_OrganizationID`
    - `string`: one of `"null"`
- `member.email` (`Organization_listOrganizations.query.member.email`; string, optional) — Filter organizations to those where the given user, by email, is an active member of that exact organization. This does not include hierarchy-derived access.
- `order_by` (`Organization_listOrganizations.query.order_by`; string, optional) — Field to order results by. Currently supported values: `name`. When not specified, results are ordered by hierarchy.
  - one of `"name"`
- `direction` (`Organization_listOrganizations.query.direction`; string, optional) — Sort direction for the `order_by` field. Defaults to `asc` when `order_by` is specified.
  - one of `"asc"`, `"desc"`
- `page_token` (`Organization_listOrganizations.query.page_token`; string, optional) — An opaque token returned from the last list response that when provided will retrieve the next page. Parameters used to filter the retrieved list must remain in subsequent requests with a page token.
- `page_size` (`Organization_listOrganizations.query.page_size`; integer, optional) — The amount of items to return. Defaults to 10.
  - maximum: `1000` · minimum: `0`

## Code samples

### cf CLI

```cf
cf organizations list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/organizations \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const organization of client.organizations.list()) {
  console.log(organization.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.organizations.list()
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
  "github.com/cloudflare/cloudflare-go/organizations"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Organizations.List(context.TODO(), organizations.OrganizationListParams{

  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_organization" "example_organization" {
  organization_id = "a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8"
}

data "cloudflare_organizations" "example_organizations" {
  id = ["a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8"]
  containing = {
    account = "account"
    organization = "organization"
    user = "user"
  }
  direction = "asc"
  member = {
    email = "email"
  }
  name = {
    contains = "contains"
    ends_with = "endsWith"
    starts_with = "startsWith"
  }
  order_by = "name"
  page_size = 0
  page_token = "page_token"
  parent = {
    id = "a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8"
  }
}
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
  "result": [
    {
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
  ],
  "result_info": {
    "next_page_token": "string",
    "total_size": 0
  }
}
```

- `errors` (`Organization_listOrganizations.response.200.errors`; array of object, required) — Errors returned by the API call. Always empty on success.
- `messages` (`Organization_listOrganizations.response.200.messages`; array of object, required) — Informational messages returned by the API call.
  - `code` (`Organization_listOrganizations.response.200.messages.code`; integer, required)
  - `message` (`Organization_listOrganizations.response.200.messages.message`; string, required)
- `success` (`Organization_listOrganizations.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true`
- `result` (`Organization_listOrganizations.response.200.result`; array of object, required) — Organizations matching the query.
  - `create_time` (`Organization_listOrganizations.response.200.result.create_time`; string, required)
    - format: `date-time`
  - `id` (`Organization_listOrganizations.response.200.result.id`; string, required)
    - pattern: `^[a-f0-9]{32}$` · example: `"a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8"`
  - `meta` (`Organization_listOrganizations.response.200.result.meta`; object, required)
    - `are_child_accounts_accessible_by_org_members` (`Organization_listOrganizations.response.200.result.meta.are_child_accounts_accessible_by_org_members`; boolean, optional)
    - `hierarchy_tags` (`Organization_listOrganizations.response.200.result.meta.hierarchy_tags`; array of string, optional) — Ordered chain of organization tags from the root organization down to (and including) this organization itself. Root organizations return a single-element array containing their own tag; sub-organizations return `[rootTag, ...intermediateTags, parentTag, selfTag]`. Useful for constructing authorization scopes that need to cover every ancestor in the hierarchy.
    - `managed_by` (`Organization_listOrganizations.response.200.result.meta.managed_by`; string, optional)
    - `tenant_flags` (`Organization_listOrganizations.response.200.result.meta.tenant_flags`; object, optional) — Enable features for Organizations.
      - `account_creation` (`Organization_listOrganizations.response.200.result.meta.tenant_flags.account_creation`; string, required)
      - `account_creation_applies_tenant_defaults` (`Organization_listOrganizations.response.200.result.meta.tenant_flags.account_creation_applies_tenant_defaults`; string, required)
      - `account_deletion` (`Organization_listOrganizations.response.200.result.meta.tenant_flags.account_deletion`; string, required)
      - `account_migration` (`Organization_listOrganizations.response.200.result.meta.tenant_flags.account_migration`; string, required)
      - `account_mobility` (`Organization_listOrganizations.response.200.result.meta.tenant_flags.account_mobility`; string, required)
      - `enterprise_account_creation` (`Organization_listOrganizations.response.200.result.meta.tenant_flags.enterprise_account_creation`; string, required)
      - `enterprise_capability` (`Organization_listOrganizations.response.200.result.meta.tenant_flags.enterprise_capability`; string, required)
      - `member_management` (`Organization_listOrganizations.response.200.result.meta.tenant_flags.member_management`; string, required)
      - `sub_org_creation` (`Organization_listOrganizations.response.200.result.meta.tenant_flags.sub_org_creation`; string, required)
    - `tenant_type` (`Organization_listOrganizations.response.200.result.meta.tenant_type`; string, optional)
  - `name` (`Organization_listOrganizations.response.200.result.name`; string, required)
  - `parent` (`Organization_listOrganizations.response.200.result.parent`; object, optional)
    - `id` (`Organization_listOrganizations.response.200.result.parent.id`; string, required)
      - pattern: `^[a-f0-9]{32}$` · example: `"a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8"`
    - `name` (`Organization_listOrganizations.response.200.result.parent.name`; string, required)
  - `profile` (`Organization_listOrganizations.response.200.result.profile`; object, optional)
    - `business_address` (`Organization_listOrganizations.response.200.result.profile.business_address`; string, required)
    - `business_email` (`Organization_listOrganizations.response.200.result.profile.business_email`; string, required)
    - `business_name` (`Organization_listOrganizations.response.200.result.profile.business_name`; string, required)
    - `business_phone` (`Organization_listOrganizations.response.200.result.profile.business_phone`; string, required)
    - `external_metadata` (`Organization_listOrganizations.response.200.result.profile.external_metadata`; string, required)
- `result_info` (`Organization_listOrganizations.response.200.result_info`; object, required) — Pagination metadata for the returned list.
  - `next_page_token` (`Organization_listOrganizations.response.200.result_info.next_page_token`; string, optional) — Use this opaque token in the next request to retrieve the next page. Parameters used to filter the retrieved list must remain in subsequent requests with a page token.
  - `total_size` (`Organization_listOrganizations.response.200.result_info.total_size`; integer, optional) — Counts the total amount of items in a list with the applied filters. The API omits next_page_token to indicate no more items in a particular list.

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

- `errors` (`Organization_listOrganizations.response.4XX.errors`; array of object, required) — Errors returned by the API call.
  - `code` (`Organization_listOrganizations.response.4XX.errors.code`; integer, required)
  - `message` (`Organization_listOrganizations.response.4XX.errors.message`; string, required)
- `messages` (`Organization_listOrganizations.response.4XX.messages`; array of object, required) — Informational messages returned by the API call.
  - `code` (`Organization_listOrganizations.response.4XX.messages.code`; integer, required)
  - `message` (`Organization_listOrganizations.response.4XX.messages.message`; string, required)
- `success` (`Organization_listOrganizations.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false`
- `result` (`Organization_listOrganizations.response.4XX.result`; object, optional, nullable) — Response payload, null when the request fails.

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

- `errors` (`Organization_listOrganizations.response.5XX.errors`; array of object, required) — Errors returned by the API call.
  - `code` (`Organization_listOrganizations.response.5XX.errors.code`; integer, required)
  - `message` (`Organization_listOrganizations.response.5XX.errors.message`; string, required)
- `messages` (`Organization_listOrganizations.response.5XX.messages`; array of object, required) — Informational messages returned by the API call.
  - `code` (`Organization_listOrganizations.response.5XX.messages.code`; integer, required)
  - `message` (`Organization_listOrganizations.response.5XX.messages.message`; string, required)
- `success` (`Organization_listOrganizations.response.5XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false`
- `result` (`Organization_listOrganizations.response.5XX.result`; object, optional, nullable) — Response payload, null when the request fails.


Source: https://docs.cf-api-docs.workers.dev/api/organizations/methods/list/index.md
