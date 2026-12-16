---
title: "Create User Group"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create User Group

Path: API Reference › IAM › User Groups

`POST /accounts/{account_id}/iam/user_groups`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/iam/user_groups`

Create a new user group under the specified account.

Accepted token permissions (at least one required): `SCIM Provisioning`, `Account Settings Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`account-user-group-create.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · minLength: `32`

## Request body

_Required._

- `name` (`account-user-group-create.name`; string, required) — Name of the User group.
  - example: `"My New User Group"`
- `policies` (`account-user-group-create.policies`; array of object, optional) — Policies attached to the User group
  - `access` (`account-user-group-create.policies.access`; string, required) — Allow or deny operations against the resources.
    - one of `"allow"`, `"deny"` · example: `"allow"`
  - `permission_groups` (`account-user-group-create.policies.permission_groups`; array of object, required) — A set of permission groups that are specified to the policy.
    - example: `[{"id":"c8fed203ed3043cba015a93ad1616f1f"},{"id":"82e64a83756745bbbb1c9c2701bf816b"}]`
    - `id` (`account-user-group-create.policies.permission_groups.id`; string, required) — Permission Group identifier tag.
      - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `resource_groups` (`account-user-group-create.policies.resource_groups`; array of object, required) — A set of resource groups that are specified to the policy.
    - example: `[{"id":"6d7f2f5f5b1d4a0e9081fdc98d432fd1"}]`
    - `id` (`account-user-group-create.policies.resource_groups.id`; string, required) — Resource Group identifier tag.
      - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Example request

```json
{
  "name": "My New User Group",
  "policies": [
    {
      "access": "allow",
      "permission_groups": [
        {
          "id": "c8fed203ed3043cba015a93ad1616f1f"
        },
        {
          "id": "82e64a83756745bbbb1c9c2701bf816b"
        }
      ],
      "resource_groups": [
        {
          "id": "6d7f2f5f5b1d4a0e9081fdc98d432fd1"
        }
      ]
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf iam user-groups create \
    --name <name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/iam/user_groups \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"My New User Group"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const userGroup = await client.iam.userGroups.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  name: 'My New User Group',
});

console.log(userGroup.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
user_group = client.iam.user_groups.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    name="My New User Group",
)
print(user_group.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/iam"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  userGroup, err := client.IAM.UserGroups.New(context.TODO(), iam.UserGroupNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Name: cloudflare.F("My New User Group"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", userGroup.ID)
}

```

### Terraform

```terraform
resource "cloudflare_user_group" "example_user_group" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  name = "My New User Group"
  policies = [{
    access = "allow"
    permission_groups = [{
      id = "c8fed203ed3043cba015a93ad1616f1f"
    }, {
      id = "82e64a83756745bbbb1c9c2701bf816b"
    }]
    resource_groups = [{
      id = "6d7f2f5f5b1d4a0e9081fdc98d432fd1"
    }]
  }]
}

# Import an existing cloudflare_user_group:
# terraform import cloudflare_user_group.example '<account_id>/<user_group_id>'
```

## Responses

### 200

Add User Group response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created_on": "2024-03-01T12:21:02.0000Z",
    "id": "023e105f4ecef8ad9ca31a8372d0c353",
    "modified_on": "2024-03-01T12:21:02.0000Z",
    "name": "My New User Group",
    "policies": [
      {
        "access": "allow",
        "id": "f267e341f3dd4697bd3b9f71dd96247f",
        "permission_groups": [
          {
            "id": "c8fed203ed3043cba015a93ad1616f1f",
            "meta": {
              "label": "load_balancer_admin",
              "scopes": "com.cloudflare.api.account"
            },
            "name": "Zone Read"
          },
          {
            "id": "82e64a83756745bbbb1c9c2701bf816b",
            "meta": {
              "label": "fbm_user",
              "scopes": "com.cloudflare.api.account"
            },
            "name": "Magic Network Monitoring"
          }
        ],
        "resource_groups": [
          {
            "id": "6d7f2f5f5b1d4a0e9081fdc98d432fd1",
            "meta": {
              "editable": "false"
            },
            "name": "com.cloudflare.api.account.eb78d65290b24279ba6f44721b3ea3c4",
            "scope": {
              "key": "com.cloudflare.api.account.eb78d65290b24279ba6f44721b3ea3c4",
              "objects": [
                {}
              ]
            }
          }
        ]
      }
    ]
  }
}
```

- `errors` (`account-user-group-create.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-user-group-create.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-user-group-create.response.200.errors.message`; string, required)
  - `documentation_url` (`account-user-group-create.response.200.errors.documentation_url`; string, optional)
  - `source` (`account-user-group-create.response.200.errors.source`; object, optional)
    - `pointer` (`account-user-group-create.response.200.errors.source.pointer`; string, optional)
- `messages` (`account-user-group-create.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-user-group-create.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-user-group-create.response.200.messages.message`; string, required)
  - `documentation_url` (`account-user-group-create.response.200.messages.documentation_url`; string, optional)
  - `source` (`account-user-group-create.response.200.messages.source`; object, optional)
    - `pointer` (`account-user-group-create.response.200.messages.source.pointer`; string, optional)
- `success` (`account-user-group-create.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`account-user-group-create.response.200.result`; object, optional) — A group of policies resources.
  - `created_on` (`account-user-group-create.response.200.result.created_on`; string, required) — Timestamp for the creation of the user group
    - format: `date-time` · example: `"2024-03-01T12:21:02.0000Z"`
  - `id` (`account-user-group-create.response.200.result.id`; string, required) — Identifier of the user group.
    - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `modified_on` (`account-user-group-create.response.200.result.modified_on`; string, required) — Last time the user group was modified.
    - format: `date-time` · example: `"2024-03-01T12:21:02.0000Z"`
  - `name` (`account-user-group-create.response.200.result.name`; string, required) — Name of the user group.
    - example: `"My New User Group"`
  - `policies` (`account-user-group-create.response.200.result.policies`; array of object, optional) — Policies attached to the User group
    - `access` (`account-user-group-create.response.200.result.policies.access`; string, optional) — Allow or deny operations against the resources.
      - one of `"allow"`, `"deny"` · example: `"allow"`
    - `id` (`account-user-group-create.response.200.result.policies.id`; string, optional) — Policy identifier.
      - example: `"f267e341f3dd4697bd3b9f71dd96247f"`
    - `permission_groups` (`account-user-group-create.response.200.result.policies.permission_groups`; array of object, optional) — A set of permission groups that are specified to the policy.
      - example: `[{"id":"c8fed203ed3043cba015a93ad1616f1f","meta":{"label":"load_balancer_admin","scopes":"com.cloudflare.api.account"},"name":"Zone Read"},{"id":"82e64a83756745bbbb1c9c2701bf816b","meta":{"label":"fbm_user","scopes":"com.cloudflare.api.account"},"name":"Magic Network Monitoring"}]`
      - `id` (`account-user-group-create.response.200.result.policies.permission_groups.id`; string, required) — Identifier of the permission group.
        - example: `"6d7f2f5f5b1d4a0e9081fdc98d432fd1"`
      - `meta` (`account-user-group-create.response.200.result.policies.permission_groups.meta`; object, optional) — Attributes associated to the permission group.
        - example: `{"label":"load_balancer_admin","scopes":"com.cloudflare.api.account"}`
        - `category` (`account-user-group-create.response.200.result.policies.permission_groups.meta.category`; string, optional) — A category used to group permission groups.
        - `deprecated` (`account-user-group-create.response.200.result.policies.permission_groups.meta.deprecated`; string, optional) — Indicates whether the permission group is deprecated.
        - `description` (`account-user-group-create.response.200.result.policies.permission_groups.meta.description`; string, optional) — Additional information about the permission group.
        - `editable` (`account-user-group-create.response.200.result.policies.permission_groups.meta.editable`; string, optional) — Indicates whether the permission group can be edited.
        - `eol_at` (`account-user-group-create.response.200.result.policies.permission_groups.meta.eol_at`; string, optional) — The planned end-of-life date and time, when provided.
          - format: `date-time`
        - `label` (`account-user-group-create.response.200.result.policies.permission_groups.meta.label`; string, optional) — A label identifying the permission group.
        - `scopes` (`account-user-group-create.response.200.result.policies.permission_groups.meta.scopes`; string, optional) — The scope associated with the permission group.
        - `visibility` (`account-user-group-create.response.200.result.policies.permission_groups.meta.visibility`; string, optional) — Indicates the permission group's availability or visibility.
      - `name` (`account-user-group-create.response.200.result.policies.permission_groups.name`; string, optional) — Name of the permission group.
        - example: `"Load Balancer"`
    - `resource_groups` (`account-user-group-create.response.200.result.policies.resource_groups`; array of object, optional) — A list of resource groups that the policy applies to.
      - `id` (`account-user-group-create.response.200.result.policies.resource_groups.id`; string, required) — Identifier of the resource group.
        - example: `"6d7f2f5f5b1d4a0e9081fdc98d432fd1"`
      - `scope` (`account-user-group-create.response.200.result.policies.resource_groups.scope`; object, required) — The scope associated to the resource group
        - `key` (`account-user-group-create.response.200.result.policies.resource_groups.scope.key`; unknown, required) — This is a combination of pre-defined resource name and identifier (like Account ID etc.)
          - example: `"com.cloudflare.api.account.eb78d65290b24279ba6f44721b3ea3c4"`
        - `objects` (`account-user-group-create.response.200.result.policies.resource_groups.scope.objects`; array of object, required) — A list of scope objects for additional context.
          - `key` (`account-user-group-create.response.200.result.policies.resource_groups.scope.objects.key`; unknown, required) — This is a combination of pre-defined resource name and identifier (like Zone ID etc.)
            - example: `"com.cloudflare.api.account.zone.23f8d65290b24279ba6f44721b3eaad5"`
      - `meta` (`account-user-group-create.response.200.result.policies.resource_groups.meta`; object, optional) — Attributes associated to the resource group.
        - example: `{"editable":"false"}`
        - `key` (`account-user-group-create.response.200.result.policies.resource_groups.meta.key`; string, optional)
        - `value` (`account-user-group-create.response.200.result.policies.resource_groups.meta.value`; string, optional)
      - `name` (`account-user-group-create.response.200.result.policies.resource_groups.name`; string, optional) — Name of the resource group.
        - example: `"com.cloudflare.api.account.eb78d65290b24279ba6f44721b3ea3c4"`

### 4XX

Add User Group response failure

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`account-user-group-create.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-user-group-create.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-user-group-create.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-user-group-create.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/iam/user-groups/methods/create/index.md
