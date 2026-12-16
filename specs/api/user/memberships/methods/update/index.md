---
title: "Update Membership"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Membership

Path: API Reference › User › Memberships

`PUT /memberships/{membership_id}`

URL: `https://api.cloudflare.com/client/v4/memberships/{membership_id}`

Accept or reject this account invitation.

Accepted token permissions (at least one required): `Memberships Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `membership_id` (`user'-s-account-memberships-update-membership.path.membership_id`; string, required) — Membership identifier tag.
  - maxLength: `32` · example: `"4536bcfad5faccb111b47003c79917fa"`

## Request body

_Required._

- `status` (`user'-s-account-memberships-update-membership.status`; string, required) — Whether to accept or reject this account invitation.
  - one of `"accepted"`, `"rejected"` · example: `"accepted"`

## Example request

```json
{
  "status": "accepted"
}
```

## Code samples

### cf CLI

```cf
cf user memberships update <membership-id> \
    --status <status>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/memberships/$MEMBERSHIP_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"status":"accepted"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const membership = await client.memberships.update('4536bcfad5faccb111b47003c79917fa', {
  status: 'accepted',
});

console.log(membership.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
membership = client.memberships.update(
    membership_id="4536bcfad5faccb111b47003c79917fa",
    status="accepted",
)
print(membership.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/memberships"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  membership, err := client.Memberships.Update(
    context.TODO(),
    "4536bcfad5faccb111b47003c79917fa",
    memberships.MembershipUpdateParams{
      Status: cloudflare.F(memberships.MembershipUpdateParamsStatusAccepted),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", membership.ID)
}

```

## Responses

### 200

Update Membership response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "account": {
      "created_on": "2014-03-01T12:21:02.0000Z",
      "id": "023e105f4ecef8ad9ca31a8372d0c353",
      "legacy_flags": {
        "enterprise_zone_quota": {
          "available": 168,
          "current": 82,
          "maximum": 250
        }
      },
      "managed_by": {
        "parent_org_id": "4536bcfad5faccb111b47003c79917fa",
        "parent_org_name": "Demo Parent Organization",
        "root_org_id": "46f0a1ce86ec3d91fae00db3b8b48cee",
        "should_display_parent_orgs": true
      },
      "name": "Demo Account",
      "settings": {
        "abuse_contact_email": "string",
        "enforce_twofactor": false
      },
      "type": "standard"
    },
    "api_access_enabled": true,
    "id": "4536bcfad5faccb111b47003c79917fa",
    "permissions": {
      "analytics": {
        "read": true,
        "write": false
      },
      "zones": {
        "read": true,
        "write": true
      }
    },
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
      "Account Administrator"
    ],
    "status": "accepted"
  }
}
```

- `errors` (`user'-s-account-memberships-update-membership.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`user'-s-account-memberships-update-membership.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`user'-s-account-memberships-update-membership.response.200.errors.message`; string, required)
  - `documentation_url` (`user'-s-account-memberships-update-membership.response.200.errors.documentation_url`; string, optional)
  - `source` (`user'-s-account-memberships-update-membership.response.200.errors.source`; object, optional)
    - `pointer` (`user'-s-account-memberships-update-membership.response.200.errors.source.pointer`; string, optional)
- `messages` (`user'-s-account-memberships-update-membership.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`user'-s-account-memberships-update-membership.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`user'-s-account-memberships-update-membership.response.200.messages.message`; string, required)
  - `documentation_url` (`user'-s-account-memberships-update-membership.response.200.messages.documentation_url`; string, optional)
  - `source` (`user'-s-account-memberships-update-membership.response.200.messages.source`; object, optional)
    - `pointer` (`user'-s-account-memberships-update-membership.response.200.messages.source.pointer`; string, optional)
- `success` (`user'-s-account-memberships-update-membership.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`user'-s-account-memberships-update-membership.response.200.result`; object, optional)
  - `account` (`user'-s-account-memberships-update-membership.response.200.result.account`; object, optional)
    - `id` (`user'-s-account-memberships-update-membership.response.200.result.account.id`; string, required) — Identifier
      - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `name` (`user'-s-account-memberships-update-membership.response.200.result.account.name`; string, required) — Account name. When creating or updating an account, the name is limited to 65 UTF-8 bytes.
      - example: `"Demo Account"`
    - `type` (`user'-s-account-memberships-update-membership.response.200.result.account.type`; unknown, required)
      - one of `"standard"`, `"enterprise"`
    - `created_on` (`user'-s-account-memberships-update-membership.response.200.result.account.created_on`; string, optional) — Timestamp for the creation of the account
      - format: `date-time` · example: `"2014-03-01T12:21:02.0000Z"`
    - `legacy_flags` (`user'-s-account-memberships-update-membership.response.200.result.account.legacy_flags`; object, optional) — Legacy account flags.
      - `enterprise_zone_quota` (`user'-s-account-memberships-update-membership.response.200.result.account.legacy_flags.enterprise_zone_quota`; object, optional) — Enterprise zone quota for standard and enterprise accounts. Accounts without a quota have a maximum of 0.
        - `available` (`user'-s-account-memberships-update-membership.response.200.result.account.legacy_flags.enterprise_zone_quota.available`; integer, optional) — Number of additional Enterprise zones available. Returns 0 if the quota is not allocated or is exhausted.
          - example: `168`
        - `current` (`user'-s-account-memberships-update-membership.response.200.result.account.legacy_flags.enterprise_zone_quota.current`; integer, optional) — Current number of Enterprise zones.
          - example: `82`
        - `maximum` (`user'-s-account-memberships-update-membership.response.200.result.account.legacy_flags.enterprise_zone_quota.maximum`; integer, optional) — Maximum number of Enterprise zones allowed.
          - example: `250`
    - `managed_by` (`user'-s-account-memberships-update-membership.response.200.result.account.managed_by`; object, optional) — Parent container details
      - `parent_org_id` (`user'-s-account-memberships-update-membership.response.200.result.account.managed_by.parent_org_id`; string, optional) — ID of the parent Organization, if one exists
        - maxLength: `32` · example: `"4536bcfad5faccb111b47003c79917fa"`
      - `parent_org_name` (`user'-s-account-memberships-update-membership.response.200.result.account.managed_by.parent_org_name`; string, optional) — Name of the parent Organization, if one exists
        - example: `"Demo Parent Organization"`
      - `root_org_id` (`user'-s-account-memberships-update-membership.response.200.result.account.managed_by.root_org_id`; string, optional) — ID of the root Organization, if one exists
        - maxLength: `32` · example: `"46f0a1ce86ec3d91fae00db3b8b48cee"`
      - `should_display_parent_orgs` (`user'-s-account-memberships-update-membership.response.200.result.account.managed_by.should_display_parent_orgs`; boolean, optional) — Indicates whether the parent Organization hierarchy should be displayed
        - example: `true`
    - `settings` (`user'-s-account-memberships-update-membership.response.200.result.account.settings`; object, optional) — Account settings
      - `abuse_contact_email` (`user'-s-account-memberships-update-membership.response.200.result.account.settings.abuse_contact_email`; string, optional) — Sets an abuse contact email to notify for abuse reports.
      - `enforce_twofactor` (`user'-s-account-memberships-update-membership.response.200.result.account.settings.enforce_twofactor`; boolean, optional) — Indicates whether membership in this account requires that Two-Factor Authentication is enabled
        - default: `false`
  - `api_access_enabled` (`user'-s-account-memberships-update-membership.response.200.result.api_access_enabled`; boolean, optional, nullable) — Enterprise only. Indicates whether or not API access is enabled specifically for this user on a given account.
    - example: `true`
  - `id` (`user'-s-account-memberships-update-membership.response.200.result.id`; string, optional) — Membership identifier tag.
    - maxLength: `32` · example: `"4536bcfad5faccb111b47003c79917fa"`
  - `permissions` (`user'-s-account-memberships-update-membership.response.200.result.permissions`; object, optional) — All access permissions for the user at the account.
    - example: `{"analytics":{"read":true,"write":false},"zones":{"read":true,"write":true}}`
    - `analytics` (`user'-s-account-memberships-update-membership.response.200.result.permissions.analytics`; object, optional)
      - example: `{"read":true,"write":false}`
      - `read` (`user'-s-account-memberships-update-membership.response.200.result.permissions.analytics.read`; boolean, optional)
        - example: `true`
      - `write` (`user'-s-account-memberships-update-membership.response.200.result.permissions.analytics.write`; boolean, optional)
        - example: `true`
    - `billing` (`user'-s-account-memberships-update-membership.response.200.result.permissions.billing`; object, optional)
      - example: `{"read":true,"write":false}`
      - `read` (`user'-s-account-memberships-update-membership.response.200.result.permissions.billing.read`; boolean, optional)
        - example: `true`
      - `write` (`user'-s-account-memberships-update-membership.response.200.result.permissions.billing.write`; boolean, optional)
        - example: `true`
    - `cache_purge` (`user'-s-account-memberships-update-membership.response.200.result.permissions.cache_purge`; object, optional)
      - example: `{"read":true,"write":false}`
      - `read` (`user'-s-account-memberships-update-membership.response.200.result.permissions.cache_purge.read`; boolean, optional)
        - example: `true`
      - `write` (`user'-s-account-memberships-update-membership.response.200.result.permissions.cache_purge.write`; boolean, optional)
        - example: `true`
    - `dns` (`user'-s-account-memberships-update-membership.response.200.result.permissions.dns`; object, optional)
      - example: `{"read":true,"write":false}`
      - `read` (`user'-s-account-memberships-update-membership.response.200.result.permissions.dns.read`; boolean, optional)
        - example: `true`
      - `write` (`user'-s-account-memberships-update-membership.response.200.result.permissions.dns.write`; boolean, optional)
        - example: `true`
    - `dns_records` (`user'-s-account-memberships-update-membership.response.200.result.permissions.dns_records`; object, optional)
      - example: `{"read":true,"write":false}`
      - `read` (`user'-s-account-memberships-update-membership.response.200.result.permissions.dns_records.read`; boolean, optional)
        - example: `true`
      - `write` (`user'-s-account-memberships-update-membership.response.200.result.permissions.dns_records.write`; boolean, optional)
        - example: `true`
    - `lb` (`user'-s-account-memberships-update-membership.response.200.result.permissions.lb`; object, optional)
      - example: `{"read":true,"write":false}`
      - `read` (`user'-s-account-memberships-update-membership.response.200.result.permissions.lb.read`; boolean, optional)
        - example: `true`
      - `write` (`user'-s-account-memberships-update-membership.response.200.result.permissions.lb.write`; boolean, optional)
        - example: `true`
    - `logs` (`user'-s-account-memberships-update-membership.response.200.result.permissions.logs`; object, optional)
      - example: `{"read":true,"write":false}`
      - `read` (`user'-s-account-memberships-update-membership.response.200.result.permissions.logs.read`; boolean, optional)
        - example: `true`
      - `write` (`user'-s-account-memberships-update-membership.response.200.result.permissions.logs.write`; boolean, optional)
        - example: `true`
    - `organization` (`user'-s-account-memberships-update-membership.response.200.result.permissions.organization`; object, optional)
      - example: `{"read":true,"write":false}`
      - `read` (`user'-s-account-memberships-update-membership.response.200.result.permissions.organization.read`; boolean, optional)
        - example: `true`
      - `write` (`user'-s-account-memberships-update-membership.response.200.result.permissions.organization.write`; boolean, optional)
        - example: `true`
    - `ssl` (`user'-s-account-memberships-update-membership.response.200.result.permissions.ssl`; object, optional)
      - example: `{"read":true,"write":false}`
      - `read` (`user'-s-account-memberships-update-membership.response.200.result.permissions.ssl.read`; boolean, optional)
        - example: `true`
      - `write` (`user'-s-account-memberships-update-membership.response.200.result.permissions.ssl.write`; boolean, optional)
        - example: `true`
    - `waf` (`user'-s-account-memberships-update-membership.response.200.result.permissions.waf`; object, optional)
      - example: `{"read":true,"write":false}`
      - `read` (`user'-s-account-memberships-update-membership.response.200.result.permissions.waf.read`; boolean, optional)
        - example: `true`
      - `write` (`user'-s-account-memberships-update-membership.response.200.result.permissions.waf.write`; boolean, optional)
        - example: `true`
    - `zone_settings` (`user'-s-account-memberships-update-membership.response.200.result.permissions.zone_settings`; object, optional)
      - example: `{"read":true,"write":false}`
      - `read` (`user'-s-account-memberships-update-membership.response.200.result.permissions.zone_settings.read`; boolean, optional)
        - example: `true`
      - `write` (`user'-s-account-memberships-update-membership.response.200.result.permissions.zone_settings.write`; boolean, optional)
        - example: `true`
    - `zones` (`user'-s-account-memberships-update-membership.response.200.result.permissions.zones`; object, optional)
      - example: `{"read":true,"write":false}`
      - `read` (`user'-s-account-memberships-update-membership.response.200.result.permissions.zones.read`; boolean, optional)
        - example: `true`
      - `write` (`user'-s-account-memberships-update-membership.response.200.result.permissions.zones.write`; boolean, optional)
        - example: `true`
  - `policies` (`user'-s-account-memberships-update-membership.response.200.result.policies`; array of object, optional) — Access policy for the membership
    - `access` (`user'-s-account-memberships-update-membership.response.200.result.policies.access`; string, optional) — Allow or deny operations against the resources.
      - one of `"allow"`, `"deny"` · example: `"allow"`
    - `id` (`user'-s-account-memberships-update-membership.response.200.result.policies.id`; string, optional) — Policy identifier.
      - example: `"f267e341f3dd4697bd3b9f71dd96247f"`
    - `permission_groups` (`user'-s-account-memberships-update-membership.response.200.result.policies.permission_groups`; array of object, optional) — A set of permission groups that are specified to the policy.
      - example: `[{"id":"c8fed203ed3043cba015a93ad1616f1f","meta":{"label":"load_balancer_admin","scopes":"com.cloudflare.api.account"},"name":"Zone Read"},{"id":"82e64a83756745bbbb1c9c2701bf816b","meta":{"label":"fbm_user","scopes":"com.cloudflare.api.account"},"name":"Magic Network Monitoring"}]`
      - `id` (`user'-s-account-memberships-update-membership.response.200.result.policies.permission_groups.id`; string, required) — Identifier of the permission group.
        - example: `"6d7f2f5f5b1d4a0e9081fdc98d432fd1"`
      - `meta` (`user'-s-account-memberships-update-membership.response.200.result.policies.permission_groups.meta`; object, optional) — Attributes associated to the permission group.
        - example: `{"label":"load_balancer_admin","scopes":"com.cloudflare.api.account"}`
        - `category` (`user'-s-account-memberships-update-membership.response.200.result.policies.permission_groups.meta.category`; string, optional) — A category used to group permission groups.
        - `deprecated` (`user'-s-account-memberships-update-membership.response.200.result.policies.permission_groups.meta.deprecated`; string, optional) — Indicates whether the permission group is deprecated.
        - `description` (`user'-s-account-memberships-update-membership.response.200.result.policies.permission_groups.meta.description`; string, optional) — Additional information about the permission group.
        - `editable` (`user'-s-account-memberships-update-membership.response.200.result.policies.permission_groups.meta.editable`; string, optional) — Indicates whether the permission group can be edited.
        - `eol_at` (`user'-s-account-memberships-update-membership.response.200.result.policies.permission_groups.meta.eol_at`; string, optional) — The planned end-of-life date and time, when provided.
          - format: `date-time`
        - `label` (`user'-s-account-memberships-update-membership.response.200.result.policies.permission_groups.meta.label`; string, optional) — A label identifying the permission group.
        - `scopes` (`user'-s-account-memberships-update-membership.response.200.result.policies.permission_groups.meta.scopes`; string, optional) — The scope associated with the permission group.
        - `visibility` (`user'-s-account-memberships-update-membership.response.200.result.policies.permission_groups.meta.visibility`; string, optional) — Indicates the permission group's availability or visibility.
      - `name` (`user'-s-account-memberships-update-membership.response.200.result.policies.permission_groups.name`; string, optional) — Name of the permission group.
        - example: `"Load Balancer"`
    - `resource_groups` (`user'-s-account-memberships-update-membership.response.200.result.policies.resource_groups`; array of object, optional) — A list of resource groups that the policy applies to.
      - `id` (`user'-s-account-memberships-update-membership.response.200.result.policies.resource_groups.id`; string, required) — Identifier of the resource group.
        - example: `"6d7f2f5f5b1d4a0e9081fdc98d432fd1"`
      - `scope` (`user'-s-account-memberships-update-membership.response.200.result.policies.resource_groups.scope`; object, required) — The scope associated to the resource group
        - `key` (`user'-s-account-memberships-update-membership.response.200.result.policies.resource_groups.scope.key`; unknown, required) — This is a combination of pre-defined resource name and identifier (like Account ID etc.)
          - example: `"com.cloudflare.api.account.eb78d65290b24279ba6f44721b3ea3c4"`
        - `objects` (`user'-s-account-memberships-update-membership.response.200.result.policies.resource_groups.scope.objects`; array of object, required) — A list of scope objects for additional context.
          - `key` (`user'-s-account-memberships-update-membership.response.200.result.policies.resource_groups.scope.objects.key`; unknown, required) — This is a combination of pre-defined resource name and identifier (like Zone ID etc.)
            - example: `"com.cloudflare.api.account.zone.23f8d65290b24279ba6f44721b3eaad5"`
      - `meta` (`user'-s-account-memberships-update-membership.response.200.result.policies.resource_groups.meta`; object, optional) — Attributes associated to the resource group.
        - example: `{"editable":"false"}`
        - `key` (`user'-s-account-memberships-update-membership.response.200.result.policies.resource_groups.meta.key`; string, optional)
        - `value` (`user'-s-account-memberships-update-membership.response.200.result.policies.resource_groups.meta.value`; string, optional)
      - `name` (`user'-s-account-memberships-update-membership.response.200.result.policies.resource_groups.name`; string, optional) — Name of the resource group.
        - example: `"com.cloudflare.api.account.eb78d65290b24279ba6f44721b3ea3c4"`
  - `roles` (`user'-s-account-memberships-update-membership.response.200.result.roles`; array of string, optional) — List of role names the membership has for this account.
    - maxLength: `120`
  - `status` (`user'-s-account-memberships-update-membership.response.200.result.status`; string, optional) — Status of this membership.
    - one of `"accepted"`, `"pending"`, `"rejected"` · example: `"accepted"`

### 4XX

Update Membership response failure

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

- `errors` (`user'-s-account-memberships-update-membership.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`user'-s-account-memberships-update-membership.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`user'-s-account-memberships-update-membership.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`user'-s-account-memberships-update-membership.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/user/memberships/methods/update/index.md
