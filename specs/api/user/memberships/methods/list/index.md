---
title: "List Memberships"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Memberships

Path: API Reference › User › Memberships

`GET /memberships`

URL: `https://api.cloudflare.com/client/v4/memberships`

List memberships of accounts the user can access.

Accepted token permissions (at least one required): `Memberships Write`, `Memberships Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `account.name` (`user'-s-account-memberships-list-memberships.query.account.name`; string, optional) — Account name
  - maxLength: `100` · example: `"Demo Account"`
- `page` (`user'-s-account-memberships-list-memberships.query.page`; number, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `per_page` (`user'-s-account-memberships-list-memberships.query.per_page`; number, optional) — Number of memberships per page.
  - maximum: `50` · minimum: `5` · default: `20`
- `order` (`user'-s-account-memberships-list-memberships.query.order`; string, optional) — Field to order memberships by.
  - one of `"id"`, `"account.name"`, `"status"` · example: `"status"`
- `direction` (`user'-s-account-memberships-list-memberships.query.direction`; string, optional) — Direction to order memberships.
  - one of `"asc"`, `"desc"` · example: `"desc"`
- `name` (`user'-s-account-memberships-list-memberships.query.name`; string, optional) — Account name
  - maxLength: `100` · example: `"Demo Account"`
- `status` (`user'-s-account-memberships-list-memberships.query.status`; string, optional) — Status of this membership.
  - one of `"accepted"`, `"pending"`, `"rejected"` · example: `"accepted"`

## Code samples

### cf CLI

```cf
cf user memberships list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/memberships \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const membership of client.memberships.list()) {
  console.log(membership.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.memberships.list()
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
  "github.com/cloudflare/cloudflare-go/memberships"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Memberships.List(context.TODO(), memberships.MembershipListParams{

  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

List Memberships response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000
  },
  "result": [
    {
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
      "roles": [
        "Account Administrator"
      ],
      "status": "accepted"
    }
  ]
}
```

Every option has:

- `errors` (`<option>.errors`; array of object, required)
  - example: `[]`
  - `code` (`<option>.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`<option>.errors.message`; string, required)
  - `documentation_url` (`<option>.errors.documentation_url`; string, optional)
  - `source` (`<option>.errors.source`; object, optional)
    - `pointer` (`<option>.errors.source.pointer`; string, optional)
- `messages` (`<option>.messages`; array of object, required)
  - example: `[]`
  - `code` (`<option>.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`<option>.messages.message`; string, required)
  - `documentation_url` (`<option>.messages.documentation_url`; string, optional)
  - `source` (`<option>.messages.source`; object, optional)
    - `pointer` (`<option>.messages.source.pointer`; string, optional)
- `success` (`<option>.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`<option>.result_info`; object, optional)
  - `count` (`<option>.result_info.count`; number, optional) — Total number of results for the requested service
    - example: `1`
  - `page` (`<option>.result_info.page`; number, optional) — Current page within paginated list of results
    - example: `1`
  - `per_page` (`<option>.result_info.per_page`; number, optional) — Number of results per page of results
    - example: `20`
  - `total_count` (`<option>.result_info.total_count`; number, optional) — Total results available without any search parameters
    - example: `2000`

One of the following, each adding:

- `iam_collection_membership_response`
  - `result` (`iam_collection_membership_response.result`; array of object, optional)
    - `account` (`iam_collection_membership_response.result.account`; object, optional)
      - `id` (`iam_collection_membership_response.result.account.id`; string, required) — Identifier
        - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
      - `name` (`iam_collection_membership_response.result.account.name`; string, required) — Account name. When creating or updating an account, the name is limited to 65 UTF-8 bytes.
        - example: `"Demo Account"`
      - `type` (`iam_collection_membership_response.result.account.type`; unknown, required)
        - one of `"standard"`, `"enterprise"`
      - `created_on` (`iam_collection_membership_response.result.account.created_on`; string, optional) — Timestamp for the creation of the account
        - format: `date-time` · example: `"2014-03-01T12:21:02.0000Z"`
      - `legacy_flags` (`iam_collection_membership_response.result.account.legacy_flags`; object, optional) — Legacy account flags.
        - `enterprise_zone_quota` (`iam_collection_membership_response.result.account.legacy_flags.enterprise_zone_quota`; object, optional) — Enterprise zone quota for standard and enterprise accounts. Accounts without a quota have a maximum of 0.
          - `available` (`iam_collection_membership_response.result.account.legacy_flags.enterprise_zone_quota.available`; integer, optional) — Number of additional Enterprise zones available. Returns 0 if the quota is not allocated or is exhausted.
            - example: `168`
          - `current` (`iam_collection_membership_response.result.account.legacy_flags.enterprise_zone_quota.current`; integer, optional) — Current number of Enterprise zones.
            - example: `82`
          - `maximum` (`iam_collection_membership_response.result.account.legacy_flags.enterprise_zone_quota.maximum`; integer, optional) — Maximum number of Enterprise zones allowed.
            - example: `250`
      - `managed_by` (`iam_collection_membership_response.result.account.managed_by`; object, optional) — Parent container details
        - `parent_org_id` (`iam_collection_membership_response.result.account.managed_by.parent_org_id`; string, optional) — ID of the parent Organization, if one exists
          - maxLength: `32` · example: `"4536bcfad5faccb111b47003c79917fa"`
        - `parent_org_name` (`iam_collection_membership_response.result.account.managed_by.parent_org_name`; string, optional) — Name of the parent Organization, if one exists
          - example: `"Demo Parent Organization"`
        - `root_org_id` (`iam_collection_membership_response.result.account.managed_by.root_org_id`; string, optional) — ID of the root Organization, if one exists
          - maxLength: `32` · example: `"46f0a1ce86ec3d91fae00db3b8b48cee"`
        - `should_display_parent_orgs` (`iam_collection_membership_response.result.account.managed_by.should_display_parent_orgs`; boolean, optional) — Indicates whether the parent Organization hierarchy should be displayed
          - example: `true`
      - `settings` (`iam_collection_membership_response.result.account.settings`; object, optional) — Account settings
        - `abuse_contact_email` (`iam_collection_membership_response.result.account.settings.abuse_contact_email`; string, optional) — Sets an abuse contact email to notify for abuse reports.
        - `enforce_twofactor` (`iam_collection_membership_response.result.account.settings.enforce_twofactor`; boolean, optional) — Indicates whether membership in this account requires that Two-Factor Authentication is enabled
          - default: `false`
    - `api_access_enabled` (`iam_collection_membership_response.result.api_access_enabled`; boolean, optional, nullable) — Enterprise only. Indicates whether or not API access is enabled specifically for this user on a given account.
      - example: `true`
    - `id` (`iam_collection_membership_response.result.id`; string, optional) — Membership identifier tag.
      - maxLength: `32` · example: `"4536bcfad5faccb111b47003c79917fa"`
    - `permissions` (`iam_collection_membership_response.result.permissions`; object, optional) — All access permissions for the user at the account.
      - example: `{"analytics":{"read":true,"write":false},"zones":{"read":true,"write":true}}`
      - `analytics` (`iam_collection_membership_response.result.permissions.analytics`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`iam_collection_membership_response.result.permissions.analytics.read`; boolean, optional)
          - example: `true`
        - `write` (`iam_collection_membership_response.result.permissions.analytics.write`; boolean, optional)
          - example: `true`
      - `billing` (`iam_collection_membership_response.result.permissions.billing`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`iam_collection_membership_response.result.permissions.billing.read`; boolean, optional)
          - example: `true`
        - `write` (`iam_collection_membership_response.result.permissions.billing.write`; boolean, optional)
          - example: `true`
      - `cache_purge` (`iam_collection_membership_response.result.permissions.cache_purge`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`iam_collection_membership_response.result.permissions.cache_purge.read`; boolean, optional)
          - example: `true`
        - `write` (`iam_collection_membership_response.result.permissions.cache_purge.write`; boolean, optional)
          - example: `true`
      - `dns` (`iam_collection_membership_response.result.permissions.dns`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`iam_collection_membership_response.result.permissions.dns.read`; boolean, optional)
          - example: `true`
        - `write` (`iam_collection_membership_response.result.permissions.dns.write`; boolean, optional)
          - example: `true`
      - `dns_records` (`iam_collection_membership_response.result.permissions.dns_records`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`iam_collection_membership_response.result.permissions.dns_records.read`; boolean, optional)
          - example: `true`
        - `write` (`iam_collection_membership_response.result.permissions.dns_records.write`; boolean, optional)
          - example: `true`
      - `lb` (`iam_collection_membership_response.result.permissions.lb`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`iam_collection_membership_response.result.permissions.lb.read`; boolean, optional)
          - example: `true`
        - `write` (`iam_collection_membership_response.result.permissions.lb.write`; boolean, optional)
          - example: `true`
      - `logs` (`iam_collection_membership_response.result.permissions.logs`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`iam_collection_membership_response.result.permissions.logs.read`; boolean, optional)
          - example: `true`
        - `write` (`iam_collection_membership_response.result.permissions.logs.write`; boolean, optional)
          - example: `true`
      - `organization` (`iam_collection_membership_response.result.permissions.organization`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`iam_collection_membership_response.result.permissions.organization.read`; boolean, optional)
          - example: `true`
        - `write` (`iam_collection_membership_response.result.permissions.organization.write`; boolean, optional)
          - example: `true`
      - `ssl` (`iam_collection_membership_response.result.permissions.ssl`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`iam_collection_membership_response.result.permissions.ssl.read`; boolean, optional)
          - example: `true`
        - `write` (`iam_collection_membership_response.result.permissions.ssl.write`; boolean, optional)
          - example: `true`
      - `waf` (`iam_collection_membership_response.result.permissions.waf`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`iam_collection_membership_response.result.permissions.waf.read`; boolean, optional)
          - example: `true`
        - `write` (`iam_collection_membership_response.result.permissions.waf.write`; boolean, optional)
          - example: `true`
      - `zone_settings` (`iam_collection_membership_response.result.permissions.zone_settings`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`iam_collection_membership_response.result.permissions.zone_settings.read`; boolean, optional)
          - example: `true`
        - `write` (`iam_collection_membership_response.result.permissions.zone_settings.write`; boolean, optional)
          - example: `true`
      - `zones` (`iam_collection_membership_response.result.permissions.zones`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`iam_collection_membership_response.result.permissions.zones.read`; boolean, optional)
          - example: `true`
        - `write` (`iam_collection_membership_response.result.permissions.zones.write`; boolean, optional)
          - example: `true`
    - `roles` (`iam_collection_membership_response.result.roles`; array of string, optional) — List of role names the membership has for this account.
      - maxLength: `120`
    - `status` (`iam_collection_membership_response.result.status`; string, optional) — Status of this membership.
      - one of `"accepted"`, `"pending"`, `"rejected"` · example: `"accepted"`
- `iam_collection_membership_response_with_policies`
  - `result` (`iam_collection_membership_response_with_policies.result`; array of object, optional)
    - `account` (`iam_collection_membership_response_with_policies.result.account`; object, optional)
      - `id` (`iam_collection_membership_response_with_policies.result.account.id`; string, required) — Identifier
        - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
      - `name` (`iam_collection_membership_response_with_policies.result.account.name`; string, required) — Account name. When creating or updating an account, the name is limited to 65 UTF-8 bytes.
        - example: `"Demo Account"`
      - `type` (`iam_collection_membership_response_with_policies.result.account.type`; unknown, required)
        - one of `"standard"`, `"enterprise"`
      - `created_on` (`iam_collection_membership_response_with_policies.result.account.created_on`; string, optional) — Timestamp for the creation of the account
        - format: `date-time` · example: `"2014-03-01T12:21:02.0000Z"`
      - `legacy_flags` (`iam_collection_membership_response_with_policies.result.account.legacy_flags`; object, optional) — Legacy account flags.
        - `enterprise_zone_quota` (`iam_collection_membership_response_with_policies.result.account.legacy_flags.enterprise_zone_quota`; object, optional) — Enterprise zone quota for standard and enterprise accounts. Accounts without a quota have a maximum of 0.
          - `available` (`iam_collection_membership_response_with_policies.result.account.legacy_flags.enterprise_zone_quota.available`; integer, optional) — Number of additional Enterprise zones available. Returns 0 if the quota is not allocated or is exhausted.
            - example: `168`
          - `current` (`iam_collection_membership_response_with_policies.result.account.legacy_flags.enterprise_zone_quota.current`; integer, optional) — Current number of Enterprise zones.
            - example: `82`
          - `maximum` (`iam_collection_membership_response_with_policies.result.account.legacy_flags.enterprise_zone_quota.maximum`; integer, optional) — Maximum number of Enterprise zones allowed.
            - example: `250`
      - `managed_by` (`iam_collection_membership_response_with_policies.result.account.managed_by`; object, optional) — Parent container details
        - `parent_org_id` (`iam_collection_membership_response_with_policies.result.account.managed_by.parent_org_id`; string, optional) — ID of the parent Organization, if one exists
          - maxLength: `32` · example: `"4536bcfad5faccb111b47003c79917fa"`
        - `parent_org_name` (`iam_collection_membership_response_with_policies.result.account.managed_by.parent_org_name`; string, optional) — Name of the parent Organization, if one exists
          - example: `"Demo Parent Organization"`
        - `root_org_id` (`iam_collection_membership_response_with_policies.result.account.managed_by.root_org_id`; string, optional) — ID of the root Organization, if one exists
          - maxLength: `32` · example: `"46f0a1ce86ec3d91fae00db3b8b48cee"`
        - `should_display_parent_orgs` (`iam_collection_membership_response_with_policies.result.account.managed_by.should_display_parent_orgs`; boolean, optional) — Indicates whether the parent Organization hierarchy should be displayed
          - example: `true`
      - `settings` (`iam_collection_membership_response_with_policies.result.account.settings`; object, optional) — Account settings
        - `abuse_contact_email` (`iam_collection_membership_response_with_policies.result.account.settings.abuse_contact_email`; string, optional) — Sets an abuse contact email to notify for abuse reports.
        - `enforce_twofactor` (`iam_collection_membership_response_with_policies.result.account.settings.enforce_twofactor`; boolean, optional) — Indicates whether membership in this account requires that Two-Factor Authentication is enabled
          - default: `false`
    - `api_access_enabled` (`iam_collection_membership_response_with_policies.result.api_access_enabled`; boolean, optional, nullable) — Enterprise only. Indicates whether or not API access is enabled specifically for this user on a given account.
      - example: `true`
    - `id` (`iam_collection_membership_response_with_policies.result.id`; string, optional) — Membership identifier tag.
      - maxLength: `32` · example: `"4536bcfad5faccb111b47003c79917fa"`
    - `permissions` (`iam_collection_membership_response_with_policies.result.permissions`; object, optional) — All access permissions for the user at the account.
      - example: `{"analytics":{"read":true,"write":false},"zones":{"read":true,"write":true}}`
      - `analytics` (`iam_collection_membership_response_with_policies.result.permissions.analytics`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`iam_collection_membership_response_with_policies.result.permissions.analytics.read`; boolean, optional)
          - example: `true`
        - `write` (`iam_collection_membership_response_with_policies.result.permissions.analytics.write`; boolean, optional)
          - example: `true`
      - `billing` (`iam_collection_membership_response_with_policies.result.permissions.billing`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`iam_collection_membership_response_with_policies.result.permissions.billing.read`; boolean, optional)
          - example: `true`
        - `write` (`iam_collection_membership_response_with_policies.result.permissions.billing.write`; boolean, optional)
          - example: `true`
      - `cache_purge` (`iam_collection_membership_response_with_policies.result.permissions.cache_purge`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`iam_collection_membership_response_with_policies.result.permissions.cache_purge.read`; boolean, optional)
          - example: `true`
        - `write` (`iam_collection_membership_response_with_policies.result.permissions.cache_purge.write`; boolean, optional)
          - example: `true`
      - `dns` (`iam_collection_membership_response_with_policies.result.permissions.dns`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`iam_collection_membership_response_with_policies.result.permissions.dns.read`; boolean, optional)
          - example: `true`
        - `write` (`iam_collection_membership_response_with_policies.result.permissions.dns.write`; boolean, optional)
          - example: `true`
      - `dns_records` (`iam_collection_membership_response_with_policies.result.permissions.dns_records`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`iam_collection_membership_response_with_policies.result.permissions.dns_records.read`; boolean, optional)
          - example: `true`
        - `write` (`iam_collection_membership_response_with_policies.result.permissions.dns_records.write`; boolean, optional)
          - example: `true`
      - `lb` (`iam_collection_membership_response_with_policies.result.permissions.lb`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`iam_collection_membership_response_with_policies.result.permissions.lb.read`; boolean, optional)
          - example: `true`
        - `write` (`iam_collection_membership_response_with_policies.result.permissions.lb.write`; boolean, optional)
          - example: `true`
      - `logs` (`iam_collection_membership_response_with_policies.result.permissions.logs`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`iam_collection_membership_response_with_policies.result.permissions.logs.read`; boolean, optional)
          - example: `true`
        - `write` (`iam_collection_membership_response_with_policies.result.permissions.logs.write`; boolean, optional)
          - example: `true`
      - `organization` (`iam_collection_membership_response_with_policies.result.permissions.organization`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`iam_collection_membership_response_with_policies.result.permissions.organization.read`; boolean, optional)
          - example: `true`
        - `write` (`iam_collection_membership_response_with_policies.result.permissions.organization.write`; boolean, optional)
          - example: `true`
      - `ssl` (`iam_collection_membership_response_with_policies.result.permissions.ssl`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`iam_collection_membership_response_with_policies.result.permissions.ssl.read`; boolean, optional)
          - example: `true`
        - `write` (`iam_collection_membership_response_with_policies.result.permissions.ssl.write`; boolean, optional)
          - example: `true`
      - `waf` (`iam_collection_membership_response_with_policies.result.permissions.waf`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`iam_collection_membership_response_with_policies.result.permissions.waf.read`; boolean, optional)
          - example: `true`
        - `write` (`iam_collection_membership_response_with_policies.result.permissions.waf.write`; boolean, optional)
          - example: `true`
      - `zone_settings` (`iam_collection_membership_response_with_policies.result.permissions.zone_settings`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`iam_collection_membership_response_with_policies.result.permissions.zone_settings.read`; boolean, optional)
          - example: `true`
        - `write` (`iam_collection_membership_response_with_policies.result.permissions.zone_settings.write`; boolean, optional)
          - example: `true`
      - `zones` (`iam_collection_membership_response_with_policies.result.permissions.zones`; object, optional)
        - example: `{"read":true,"write":false}`
        - `read` (`iam_collection_membership_response_with_policies.result.permissions.zones.read`; boolean, optional)
          - example: `true`
        - `write` (`iam_collection_membership_response_with_policies.result.permissions.zones.write`; boolean, optional)
          - example: `true`
    - `policies` (`iam_collection_membership_response_with_policies.result.policies`; array of object, optional) — Access policy for the membership
      - `access` (`iam_collection_membership_response_with_policies.result.policies.access`; string, optional) — Allow or deny operations against the resources.
        - one of `"allow"`, `"deny"` · example: `"allow"`
      - `id` (`iam_collection_membership_response_with_policies.result.policies.id`; string, optional) — Policy identifier.
        - example: `"f267e341f3dd4697bd3b9f71dd96247f"`
      - `permission_groups` (`iam_collection_membership_response_with_policies.result.policies.permission_groups`; array of object, optional) — A set of permission groups that are specified to the policy.
        - example: `[{"id":"c8fed203ed3043cba015a93ad1616f1f","meta":{"label":"load_balancer_admin","scopes":"com.cloudflare.api.account"},"name":"Zone Read"},{"id":"82e64a83756745bbbb1c9c2701bf816b","meta":{"label":"fbm_user","scopes":"com.cloudflare.api.account"},"name":"Magic Network Monitoring"}]`
        - `id` (`iam_collection_membership_response_with_policies.result.policies.permission_groups.id`; string, required) — Identifier of the permission group.
          - example: `"6d7f2f5f5b1d4a0e9081fdc98d432fd1"`
        - `meta` (`iam_collection_membership_response_with_policies.result.policies.permission_groups.meta`; object, optional) — Attributes associated to the permission group.
          - example: `{"label":"load_balancer_admin","scopes":"com.cloudflare.api.account"}`
          - `category` (`iam_collection_membership_response_with_policies.result.policies.permission_groups.meta.category`; string, optional) — A category used to group permission groups.
          - `deprecated` (`iam_collection_membership_response_with_policies.result.policies.permission_groups.meta.deprecated`; string, optional) — Indicates whether the permission group is deprecated.
          - `description` (`iam_collection_membership_response_with_policies.result.policies.permission_groups.meta.description`; string, optional) — Additional information about the permission group.
          - `editable` (`iam_collection_membership_response_with_policies.result.policies.permission_groups.meta.editable`; string, optional) — Indicates whether the permission group can be edited.
          - `eol_at` (`iam_collection_membership_response_with_policies.result.policies.permission_groups.meta.eol_at`; string, optional) — The planned end-of-life date and time, when provided.
            - format: `date-time`
          - `label` (`iam_collection_membership_response_with_policies.result.policies.permission_groups.meta.label`; string, optional) — A label identifying the permission group.
          - `scopes` (`iam_collection_membership_response_with_policies.result.policies.permission_groups.meta.scopes`; string, optional) — The scope associated with the permission group.
          - `visibility` (`iam_collection_membership_response_with_policies.result.policies.permission_groups.meta.visibility`; string, optional) — Indicates the permission group's availability or visibility.
        - `name` (`iam_collection_membership_response_with_policies.result.policies.permission_groups.name`; string, optional) — Name of the permission group.
          - example: `"Load Balancer"`
      - `resource_groups` (`iam_collection_membership_response_with_policies.result.policies.resource_groups`; array of object, optional) — A list of resource groups that the policy applies to.
        - `id` (`iam_collection_membership_response_with_policies.result.policies.resource_groups.id`; string, required) — Identifier of the resource group.
          - example: `"6d7f2f5f5b1d4a0e9081fdc98d432fd1"`
        - `scope` (`iam_collection_membership_response_with_policies.result.policies.resource_groups.scope`; object, required) — The scope associated to the resource group
          - `key` (`iam_collection_membership_response_with_policies.result.policies.resource_groups.scope.key`; unknown, required) — This is a combination of pre-defined resource name and identifier (like Account ID etc.)
            - example: `"com.cloudflare.api.account.eb78d65290b24279ba6f44721b3ea3c4"`
          - `objects` (`iam_collection_membership_response_with_policies.result.policies.resource_groups.scope.objects`; array of object, required) — A list of scope objects for additional context.
            - `key` (`iam_collection_membership_response_with_policies.result.policies.resource_groups.scope.objects.key`; unknown, required) — This is a combination of pre-defined resource name and identifier (like Zone ID etc.)
              - example: `"com.cloudflare.api.account.zone.23f8d65290b24279ba6f44721b3eaad5"`
        - `meta` (`iam_collection_membership_response_with_policies.result.policies.resource_groups.meta`; object, optional) — Attributes associated to the resource group.
          - example: `{"editable":"false"}`
          - `key` (`iam_collection_membership_response_with_policies.result.policies.resource_groups.meta.key`; string, optional)
          - `value` (`iam_collection_membership_response_with_policies.result.policies.resource_groups.meta.value`; string, optional)
        - `name` (`iam_collection_membership_response_with_policies.result.policies.resource_groups.name`; string, optional) — Name of the resource group.
          - example: `"com.cloudflare.api.account.eb78d65290b24279ba6f44721b3ea3c4"`
    - `roles` (`iam_collection_membership_response_with_policies.result.roles`; array of string, optional) — List of role names the membership has for this account.
      - maxLength: `120`
    - `status` (`iam_collection_membership_response_with_policies.result.status`; string, optional) — Status of this membership.
      - one of `"accepted"`, `"pending"`, `"rejected"` · example: `"accepted"`

### 4XX

List Memberships response failure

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

- `errors` (`user'-s-account-memberships-list-memberships.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`user'-s-account-memberships-list-memberships.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`user'-s-account-memberships-list-memberships.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`user'-s-account-memberships-list-memberships.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/user/memberships/methods/list/index.md
