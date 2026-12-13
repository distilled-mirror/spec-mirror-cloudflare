---
title: "Update Member"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Member

Path: API Reference › Accounts › Members

`PUT /accounts/{account_id}/members/{member_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/members/{member_id}`

Modify an account member.

Accepted token permissions (at least one required): `SCIM Provisioning`, `Account Settings Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `member_id` (`account-members-update-member.path.member_id`; string, required) — Membership identifier tag.
  - maxLength: `32` · example: `"4536bcfad5faccb111b47003c79917fa"`
- `account_id` (`account-members-update-member.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · minLength: `32`

## Request body

_Required._

One of the following:

- `iam_update-member-with-roles`
  - `id` (`iam_update-member-with-roles.id`; string, optional) — Membership identifier tag.
    - maxLength: `32` · example: `"4536bcfad5faccb111b47003c79917fa"`
  - `roles` (`iam_update-member-with-roles.roles`; array of object, optional) — Roles assigned to this member.
    - `description` (`iam_update-member-with-roles.roles.description`; string, required) — Description of role's permissions.
      - example: `"Administrative access to the entire Account"`
    - `id` (`iam_update-member-with-roles.roles.id`; string, required) — Role identifier tag.
      - maxLength: `32` · example: `"3536bcfad5faccb999b47003c79917fb"`
    - `name` (`iam_update-member-with-roles.roles.name`; string, required) — Role name.
      - maxLength: `120` · example: `"Account Administrator"`
    - `permissions` (`iam_update-member-with-roles.roles.permissions`; object, required)
      - example: `{"analytics":{"read":true,"write":false},"zones":{"read":true,"write":true}}`
      - `analytics` (`iam_update-member-with-roles.roles.permissions.analytics`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`iam_update-member-with-roles.roles.permissions.analytics.read`; boolean, optional)
          - example: `true`
        - `write` (`iam_update-member-with-roles.roles.permissions.analytics.write`; boolean, optional)
          - example: `true`
      - `billing` (`iam_update-member-with-roles.roles.permissions.billing`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`iam_update-member-with-roles.roles.permissions.billing.read`; boolean, optional)
          - example: `true`
        - `write` (`iam_update-member-with-roles.roles.permissions.billing.write`; boolean, optional)
          - example: `true`
      - `cache_purge` (`iam_update-member-with-roles.roles.permissions.cache_purge`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`iam_update-member-with-roles.roles.permissions.cache_purge.read`; boolean, optional)
          - example: `true`
        - `write` (`iam_update-member-with-roles.roles.permissions.cache_purge.write`; boolean, optional)
          - example: `true`
      - `dns` (`iam_update-member-with-roles.roles.permissions.dns`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`iam_update-member-with-roles.roles.permissions.dns.read`; boolean, optional)
          - example: `true`
        - `write` (`iam_update-member-with-roles.roles.permissions.dns.write`; boolean, optional)
          - example: `true`
      - `dns_records` (`iam_update-member-with-roles.roles.permissions.dns_records`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`iam_update-member-with-roles.roles.permissions.dns_records.read`; boolean, optional)
          - example: `true`
        - `write` (`iam_update-member-with-roles.roles.permissions.dns_records.write`; boolean, optional)
          - example: `true`
      - `lb` (`iam_update-member-with-roles.roles.permissions.lb`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`iam_update-member-with-roles.roles.permissions.lb.read`; boolean, optional)
          - example: `true`
        - `write` (`iam_update-member-with-roles.roles.permissions.lb.write`; boolean, optional)
          - example: `true`
      - `logs` (`iam_update-member-with-roles.roles.permissions.logs`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`iam_update-member-with-roles.roles.permissions.logs.read`; boolean, optional)
          - example: `true`
        - `write` (`iam_update-member-with-roles.roles.permissions.logs.write`; boolean, optional)
          - example: `true`
      - `organization` (`iam_update-member-with-roles.roles.permissions.organization`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`iam_update-member-with-roles.roles.permissions.organization.read`; boolean, optional)
          - example: `true`
        - `write` (`iam_update-member-with-roles.roles.permissions.organization.write`; boolean, optional)
          - example: `true`
      - `ssl` (`iam_update-member-with-roles.roles.permissions.ssl`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`iam_update-member-with-roles.roles.permissions.ssl.read`; boolean, optional)
          - example: `true`
        - `write` (`iam_update-member-with-roles.roles.permissions.ssl.write`; boolean, optional)
          - example: `true`
      - `waf` (`iam_update-member-with-roles.roles.permissions.waf`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`iam_update-member-with-roles.roles.permissions.waf.read`; boolean, optional)
          - example: `true`
        - `write` (`iam_update-member-with-roles.roles.permissions.waf.write`; boolean, optional)
          - example: `true`
      - `zone_settings` (`iam_update-member-with-roles.roles.permissions.zone_settings`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`iam_update-member-with-roles.roles.permissions.zone_settings.read`; boolean, optional)
          - example: `true`
        - `write` (`iam_update-member-with-roles.roles.permissions.zone_settings.write`; boolean, optional)
          - example: `true`
      - `zones` (`iam_update-member-with-roles.roles.permissions.zones`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`iam_update-member-with-roles.roles.permissions.zones.read`; boolean, optional)
          - example: `true`
        - `write` (`iam_update-member-with-roles.roles.permissions.zones.write`; boolean, optional)
          - example: `true`
  - `status` (`iam_update-member-with-roles.status`; string, optional) — A member's status in the account.
    - one of `"accepted"`, `"pending"` · example: `"accepted"`
  - `user` (`iam_update-member-with-roles.user`; object, optional) — Details of the user associated to the membership.
    - `email` (`iam_update-member-with-roles.user.email`; string, required) — The contact email address of the user.
      - maxLength: `90` · example: `"user@example.com"`
    - `first_name` (`iam_update-member-with-roles.user.first_name`; string, optional, nullable) — User's first name
      - maxLength: `60` · example: `"John"`
    - `id` (`iam_update-member-with-roles.user.id`; string, optional) — Identifier
      - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `last_name` (`iam_update-member-with-roles.user.last_name`; string, optional, nullable) — User's last name
      - maxLength: `60` · example: `"Appleseed"`
    - `two_factor_authentication_enabled` (`iam_update-member-with-roles.user.two_factor_authentication_enabled`; boolean, optional) — Indicates whether two-factor authentication is enabled for the user account. Does not apply to API authentication.
      - default: `false`
- `iam_update-member-with-policies`
  - `policies` (`iam_update-member-with-policies.policies`; array of object, required) — Array of policies associated with this member.
    - `access` (`iam_update-member-with-policies.policies.access`; string, required) — Allow or deny operations against the resources.
      - one of `"allow"`, `"deny"` · example: `"allow"`
    - `id` (`iam_update-member-with-policies.policies.id`; string, required) — Policy identifier.
      - example: `"f267e341f3dd4697bd3b9f71dd96247f"`
    - `permission_groups` (`iam_update-member-with-policies.policies.permission_groups`; array of object, required) — A set of permission groups that are specified to the policy.
      - example: `[{"id":"c8fed203ed3043cba015a93ad1616f1f"},{"id":"82e64a83756745bbbb1c9c2701bf816b"}]`
      - `id` (`iam_update-member-with-policies.policies.permission_groups.id`; string, required) — Identifier of the group.
        - example: `"c8fed203ed3043cba015a93ad1616f1f"`
    - `resource_groups` (`iam_update-member-with-policies.policies.resource_groups`; array of object, required) — A list of resource groups that the policy applies to.
      - `id` (`iam_update-member-with-policies.policies.resource_groups.id`; string, required) — Identifier of the group.
        - example: `"6d7f2f5f5b1d4a0e9081fdc98d432fd1"`

## Example request

```json
{
  "roles": [
    {
      "id": "3536bcfad5faccb999b47003c79917fb"
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf accounts members update <member-id>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/members/$MEMBER_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"id":"4536bcfad5faccb111b47003c79917fa","status":"accepted"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const member = await client.accounts.members.update('4536bcfad5faccb111b47003c79917fa', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(member.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
member = client.accounts.members.update(
    member_id="4536bcfad5faccb111b47003c79917fa",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(member.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/accounts"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  member, err := client.Accounts.Members.Update(
    context.TODO(),
    "4536bcfad5faccb111b47003c79917fa",
    accounts.MemberUpdateParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Body: accounts.MemberUpdateParamsBodyIAMUpdateMemberWithRoles{

      },
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", member.ID)
}

```

### Terraform

```terraform
resource "cloudflare_account_member" "example_account_member" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  email = "user@example.com"
  roles = ["3536bcfad5faccb999b47003c79917fb"]
  status = "accepted"
}

# Import an existing cloudflare_account_member:
# terraform import cloudflare_account_member.example '<account_id>/<member_id>'
```

## Responses

### 200

Update Member response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "email": "user@example.com",
    "id": "4536bcfad5faccb111b47003c79917fa",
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
    ],
    "roles": [
      {
        "description": "Administrative access to the entire Account",
        "id": "3536bcfad5faccb999b47003c79917fb",
        "name": "Account Administrator",
        "permissions": {
          "analytics": {
            "read": true,
            "write": false
          },
          "zones": {
            "read": true,
            "write": true
          }
        }
      }
    ],
    "status": "accepted",
    "user": {
      "email": "user@example.com",
      "first_name": "John",
      "id": "023e105f4ecef8ad9ca31a8372d0c353",
      "last_name": "Appleseed",
      "two_factor_authentication_enabled": false
    }
  }
}
```

- `errors` (`account-members-update-member.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-members-update-member.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-members-update-member.response.200.errors.message`; string, required)
  - `documentation_url` (`account-members-update-member.response.200.errors.documentation_url`; string, optional)
  - `source` (`account-members-update-member.response.200.errors.source`; object, optional)
    - `pointer` (`account-members-update-member.response.200.errors.source.pointer`; string, optional)
- `messages` (`account-members-update-member.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-members-update-member.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-members-update-member.response.200.messages.message`; string, required)
  - `documentation_url` (`account-members-update-member.response.200.messages.documentation_url`; string, optional)
  - `source` (`account-members-update-member.response.200.messages.source`; object, optional)
    - `pointer` (`account-members-update-member.response.200.messages.source.pointer`; string, optional)
- `success` (`account-members-update-member.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`account-members-update-member.response.200.result`; object, optional)
  - `email` (`account-members-update-member.response.200.result.email`; string, optional) — The contact email address of the user.
    - maxLength: `90` · example: `"user@example.com"`
  - `id` (`account-members-update-member.response.200.result.id`; string, optional) — Membership identifier tag.
    - maxLength: `32` · example: `"4536bcfad5faccb111b47003c79917fa"`
  - `policies` (`account-members-update-member.response.200.result.policies`; array of object, optional) — Access policy for the membership
    - `access` (`account-members-update-member.response.200.result.policies.access`; string, optional) — Allow or deny operations against the resources.
      - one of `"allow"`, `"deny"` · example: `"allow"`
    - `id` (`account-members-update-member.response.200.result.policies.id`; string, optional) — Policy identifier.
      - example: `"f267e341f3dd4697bd3b9f71dd96247f"`
    - `permission_groups` (`account-members-update-member.response.200.result.policies.permission_groups`; array of object, optional) — A set of permission groups that are specified to the policy.
      - example: `[{"id":"c8fed203ed3043cba015a93ad1616f1f","meta":{"label":"load_balancer_admin","scopes":"com.cloudflare.api.account"},"name":"Zone Read"},{"id":"82e64a83756745bbbb1c9c2701bf816b","meta":{"label":"fbm_user","scopes":"com.cloudflare.api.account"},"name":"Magic Network Monitoring"}]`
      - `id` (`account-members-update-member.response.200.result.policies.permission_groups.id`; string, required) — Identifier of the permission group.
        - example: `"6d7f2f5f5b1d4a0e9081fdc98d432fd1"`
      - `meta` (`account-members-update-member.response.200.result.policies.permission_groups.meta`; object, optional) — Attributes associated to the permission group.
        - example: `{"label":"load_balancer_admin","scopes":"com.cloudflare.api.account"}`
        - `category` (`account-members-update-member.response.200.result.policies.permission_groups.meta.category`; string, optional) — A category used to group permission groups.
        - `deprecated` (`account-members-update-member.response.200.result.policies.permission_groups.meta.deprecated`; string, optional) — Indicates whether the permission group is deprecated.
        - `description` (`account-members-update-member.response.200.result.policies.permission_groups.meta.description`; string, optional) — Additional information about the permission group.
        - `editable` (`account-members-update-member.response.200.result.policies.permission_groups.meta.editable`; string, optional) — Indicates whether the permission group can be edited.
        - `eol_at` (`account-members-update-member.response.200.result.policies.permission_groups.meta.eol_at`; string, optional) — The planned end-of-life date and time, when provided.
          - format: `date-time`
        - `label` (`account-members-update-member.response.200.result.policies.permission_groups.meta.label`; string, optional) — A label identifying the permission group.
        - `scopes` (`account-members-update-member.response.200.result.policies.permission_groups.meta.scopes`; string, optional) — The scope associated with the permission group.
        - `visibility` (`account-members-update-member.response.200.result.policies.permission_groups.meta.visibility`; string, optional) — Indicates the permission group's availability or visibility.
      - `name` (`account-members-update-member.response.200.result.policies.permission_groups.name`; string, optional) — Name of the permission group.
        - example: `"Load Balancer"`
    - `resource_groups` (`account-members-update-member.response.200.result.policies.resource_groups`; array of object, optional) — A list of resource groups that the policy applies to.
      - `id` (`account-members-update-member.response.200.result.policies.resource_groups.id`; string, required) — Identifier of the resource group.
        - example: `"6d7f2f5f5b1d4a0e9081fdc98d432fd1"`
      - `scope` (`account-members-update-member.response.200.result.policies.resource_groups.scope`; object, required) — The scope associated to the resource group
        - `key` (`account-members-update-member.response.200.result.policies.resource_groups.scope.key`; unknown, required) — This is a combination of pre-defined resource name and identifier (like Account ID etc.)
          - example: `"com.cloudflare.api.account.eb78d65290b24279ba6f44721b3ea3c4"`
        - `objects` (`account-members-update-member.response.200.result.policies.resource_groups.scope.objects`; array of object, required) — A list of scope objects for additional context.
          - `key` (`account-members-update-member.response.200.result.policies.resource_groups.scope.objects.key`; unknown, required) — This is a combination of pre-defined resource name and identifier (like Zone ID etc.)
            - example: `"com.cloudflare.api.account.zone.23f8d65290b24279ba6f44721b3eaad5"`
      - `meta` (`account-members-update-member.response.200.result.policies.resource_groups.meta`; object, optional) — Attributes associated to the resource group.
        - example: `{"editable":"false"}`
        - `key` (`account-members-update-member.response.200.result.policies.resource_groups.meta.key`; string, optional)
        - `value` (`account-members-update-member.response.200.result.policies.resource_groups.meta.value`; string, optional)
      - `name` (`account-members-update-member.response.200.result.policies.resource_groups.name`; string, optional) — Name of the resource group.
        - example: `"com.cloudflare.api.account.eb78d65290b24279ba6f44721b3ea3c4"`
  - `roles` (`account-members-update-member.response.200.result.roles`; array of object, optional) — Roles assigned to this Member.
    - `description` (`account-members-update-member.response.200.result.roles.description`; string, required) — Description of role's permissions.
      - example: `"Administrative access to the entire Account"`
    - `id` (`account-members-update-member.response.200.result.roles.id`; string, required) — Role identifier tag.
      - maxLength: `32` · example: `"3536bcfad5faccb999b47003c79917fb"`
    - `name` (`account-members-update-member.response.200.result.roles.name`; string, required) — Role name.
      - maxLength: `120` · example: `"Account Administrator"`
    - `permissions` (`account-members-update-member.response.200.result.roles.permissions`; object, required)
      - example: `{"analytics":{"read":true,"write":false},"zones":{"read":true,"write":true}}`
      - `analytics` (`account-members-update-member.response.200.result.roles.permissions.analytics`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`account-members-update-member.response.200.result.roles.permissions.analytics.read`; boolean, optional)
          - example: `true`
        - `write` (`account-members-update-member.response.200.result.roles.permissions.analytics.write`; boolean, optional)
          - example: `true`
      - `billing` (`account-members-update-member.response.200.result.roles.permissions.billing`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`account-members-update-member.response.200.result.roles.permissions.billing.read`; boolean, optional)
          - example: `true`
        - `write` (`account-members-update-member.response.200.result.roles.permissions.billing.write`; boolean, optional)
          - example: `true`
      - `cache_purge` (`account-members-update-member.response.200.result.roles.permissions.cache_purge`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`account-members-update-member.response.200.result.roles.permissions.cache_purge.read`; boolean, optional)
          - example: `true`
        - `write` (`account-members-update-member.response.200.result.roles.permissions.cache_purge.write`; boolean, optional)
          - example: `true`
      - `dns` (`account-members-update-member.response.200.result.roles.permissions.dns`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`account-members-update-member.response.200.result.roles.permissions.dns.read`; boolean, optional)
          - example: `true`
        - `write` (`account-members-update-member.response.200.result.roles.permissions.dns.write`; boolean, optional)
          - example: `true`
      - `dns_records` (`account-members-update-member.response.200.result.roles.permissions.dns_records`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`account-members-update-member.response.200.result.roles.permissions.dns_records.read`; boolean, optional)
          - example: `true`
        - `write` (`account-members-update-member.response.200.result.roles.permissions.dns_records.write`; boolean, optional)
          - example: `true`
      - `lb` (`account-members-update-member.response.200.result.roles.permissions.lb`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`account-members-update-member.response.200.result.roles.permissions.lb.read`; boolean, optional)
          - example: `true`
        - `write` (`account-members-update-member.response.200.result.roles.permissions.lb.write`; boolean, optional)
          - example: `true`
      - `logs` (`account-members-update-member.response.200.result.roles.permissions.logs`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`account-members-update-member.response.200.result.roles.permissions.logs.read`; boolean, optional)
          - example: `true`
        - `write` (`account-members-update-member.response.200.result.roles.permissions.logs.write`; boolean, optional)
          - example: `true`
      - `organization` (`account-members-update-member.response.200.result.roles.permissions.organization`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`account-members-update-member.response.200.result.roles.permissions.organization.read`; boolean, optional)
          - example: `true`
        - `write` (`account-members-update-member.response.200.result.roles.permissions.organization.write`; boolean, optional)
          - example: `true`
      - `ssl` (`account-members-update-member.response.200.result.roles.permissions.ssl`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`account-members-update-member.response.200.result.roles.permissions.ssl.read`; boolean, optional)
          - example: `true`
        - `write` (`account-members-update-member.response.200.result.roles.permissions.ssl.write`; boolean, optional)
          - example: `true`
      - `waf` (`account-members-update-member.response.200.result.roles.permissions.waf`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`account-members-update-member.response.200.result.roles.permissions.waf.read`; boolean, optional)
          - example: `true`
        - `write` (`account-members-update-member.response.200.result.roles.permissions.waf.write`; boolean, optional)
          - example: `true`
      - `zone_settings` (`account-members-update-member.response.200.result.roles.permissions.zone_settings`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`account-members-update-member.response.200.result.roles.permissions.zone_settings.read`; boolean, optional)
          - example: `true`
        - `write` (`account-members-update-member.response.200.result.roles.permissions.zone_settings.write`; boolean, optional)
          - example: `true`
      - `zones` (`account-members-update-member.response.200.result.roles.permissions.zones`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`account-members-update-member.response.200.result.roles.permissions.zones.read`; boolean, optional)
          - example: `true`
        - `write` (`account-members-update-member.response.200.result.roles.permissions.zones.write`; boolean, optional)
          - example: `true`
  - `status` (`account-members-update-member.response.200.result.status`; string, optional) — A member's status in the account.
    - one of `"accepted"`, `"pending"` · example: `"accepted"`
  - `user` (`account-members-update-member.response.200.result.user`; object, optional) — Details of the user associated to the membership.
    - `email` (`account-members-update-member.response.200.result.user.email`; string, required) — The contact email address of the user.
      - maxLength: `90` · example: `"user@example.com"`
    - `first_name` (`account-members-update-member.response.200.result.user.first_name`; string, optional, nullable) — User's first name
      - maxLength: `60` · example: `"John"`
    - `id` (`account-members-update-member.response.200.result.user.id`; string, optional) — Identifier
      - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `last_name` (`account-members-update-member.response.200.result.user.last_name`; string, optional, nullable) — User's last name
      - maxLength: `60` · example: `"Appleseed"`
    - `two_factor_authentication_enabled` (`account-members-update-member.response.200.result.user.two_factor_authentication_enabled`; boolean, optional) — Indicates whether two-factor authentication is enabled for the user account. Does not apply to API authentication.
      - default: `false`

### 4XX

Update Member response failure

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

- `errors` (`account-members-update-member.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-members-update-member.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-members-update-member.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-members-update-member.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/accounts/members/methods/update/index.md
