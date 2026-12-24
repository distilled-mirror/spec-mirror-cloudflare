---
title: "Replace organization member policies"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Replace organization member policies

Path: API Reference › Organizations › Members

`PUT /organizations/{organization_id}/members/{member_id}`

URL: `https://api.cloudflare.com/client/v4/organizations/{organization_id}/members/{member_id}`

Replace an active organization member's policies.

**Access Control:** Availability depends on the organization's capabilities.
Organization Roles must be available for the member, and actors cannot update their own membership.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `organization_id` (`Members_update.path.organization_id`; string, required) — The ID of the organization containing the membership.
  - pattern: `^[a-f0-9]{32}$` · example: `"a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8"`
- `member_id` (`Members_update.path.member_id`; string, required) — The ID of the organization membership to update.
  - pattern: `^[a-f0-9]{32}$` · example: `"a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8"`

## Request body

_Required._

- `policies` (`Members_update.policies`; array of object, required) — The complete desired policy assignment. An empty array removes every policy.
  - `roles` (`Members_update.policies.roles`; array of object, required)
    - `id` (`Members_update.policies.roles.id`; string, required)
  - `scopes` (`Members_update.policies.scopes`; array of object, required)
    - `key` (`Members_update.policies.scopes.key`; string, required) — An Organization (`com.cloudflare.api.tenant.unit.<tag>`) or Account (`com.cloudflare.api.account.<tag>`) key.
    - `subset_of` (`Members_update.policies.scopes.subset_of`; array of object, optional) — The route Organization for Account scopes. Optional in requests and always returned for Account scopes.
      - `key` (`Members_update.policies.scopes.subset_of.key`; string, required) — An Organization (`com.cloudflare.api.tenant.unit.<tag>`) or Account (`com.cloudflare.api.account.<tag>`) key.
      - `subset_of` (`Members_update.policies.scopes.subset_of.subset_of`; array of organizations\_MemberPolicyScope, optional) — The route Organization for Account scopes. Optional in requests and always returned for Account scopes.
  - `id` (`Members_update.policies.id`; string, optional) — Omit to create a policy. An unchanged policy keeps its ID; a changed policy is replaced under a new ID.

## Example request

```json
{
  "policies": [
    {
      "id": "string",
      "roles": [
        {
          "id": "string"
        }
      ],
      "scopes": [
        {
          "key": "string",
          "subset_of": [
            {
              "key": "string",
              "subset_of": []
            }
          ]
        }
      ]
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf organizations members replace <member-id> \
    --organization-id <organization-id> \
    --policies <policies>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/organizations/$ORGANIZATION_ID/members/$MEMBER_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"policies":[{"roles":[{"id":"<id>"}],"scopes":[{"key":"<key>"}]}]}'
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
      "property1": {},
      "property2": {}
    },
    "policies": [
      {
        "id": "string",
        "roles": [
          {
            "id": "string"
          }
        ],
        "scopes": [
          {
            "key": "string",
            "subset_of": [
              {
                "subset_of": []
              }
            ]
          }
        ]
      }
    ],
    "status": "active",
    "update_time": "2019-08-24T14:15:22Z",
    "user": {
      "email": "string",
      "id": "string",
      "name": "string",
      "two_factor_authentication_enabled": true
    }
  }
}
```

- `errors` (`Members_update.response.200.errors`; array of object, required) — Errors returned by the API call. Always empty on success.
- `messages` (`Members_update.response.200.messages`; array of object, required) — Informational messages returned by the API call.
  - `code` (`Members_update.response.200.messages.code`; integer, required)
  - `message` (`Members_update.response.200.messages.message`; string, required)
- `success` (`Members_update.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true`
- `result` (`Members_update.response.200.result`; object, required) — The updated organization membership.
  - `create_time` (`Members_update.response.200.result.create_time`; string, required)
    - format: `date-time`
  - `id` (`Members_update.response.200.result.id`; string, required) — Organization Member ID
    - pattern: `^[a-f0-9]{32}$` · example: `"a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8"`
  - `meta` (`Members_update.response.200.result.meta`; map of object, required)
  - `status` (`Members_update.response.200.result.status`; string, required)
    - one of `"active"`, `"pending"`, `"rejected"`, `"canceled"`
  - `update_time` (`Members_update.response.200.result.update_time`; string, required)
    - format: `date-time`
  - `user` (`Members_update.response.200.result.user`; object, required)
    - `email` (`Members_update.response.200.result.user.email`; string, required)
    - `id` (`Members_update.response.200.result.user.id`; string, required)
    - `name` (`Members_update.response.200.result.user.name`; string, required)
    - `two_factor_authentication_enabled` (`Members_update.response.200.result.user.two_factor_authentication_enabled`; boolean, required)
  - `policies` (`Members_update.response.200.result.policies`; array of object, optional) — Direct policies of the membership. Omitted when Organization Roles are unavailable for this member.
    - `roles` (`Members_update.response.200.result.policies.roles`; array of object, required)
      - `id` (`Members_update.response.200.result.policies.roles.id`; string, required)
    - `scopes` (`Members_update.response.200.result.policies.scopes`; array of object, required)
      - `key` (`Members_update.response.200.result.policies.scopes.key`; string, required) — An Organization (`com.cloudflare.api.tenant.unit.<tag>`) or Account (`com.cloudflare.api.account.<tag>`) key.
      - `subset_of` (`Members_update.response.200.result.policies.scopes.subset_of`; array of object, optional) — The route Organization for Account scopes. Optional in requests and always returned for Account scopes.
        - `key` (`Members_update.response.200.result.policies.scopes.subset_of.key`; string, required) — An Organization (`com.cloudflare.api.tenant.unit.<tag>`) or Account (`com.cloudflare.api.account.<tag>`) key.
        - `subset_of` (`Members_update.response.200.result.policies.scopes.subset_of.subset_of`; array of organizations\_MemberPolicyScope, optional) — The route Organization for Account scopes. Optional in requests and always returned for Account scopes.
    - `id` (`Members_update.response.200.result.policies.id`; string, optional) — Omit to create a policy. An unchanged policy keeps its ID; a changed policy is replaced under a new ID.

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

- `errors` (`Members_update.response.4XX.errors`; array of object, required) — Errors returned by the API call.
  - `code` (`Members_update.response.4XX.errors.code`; integer, required)
  - `message` (`Members_update.response.4XX.errors.message`; string, required)
- `messages` (`Members_update.response.4XX.messages`; array of object, required) — Informational messages returned by the API call.
  - `code` (`Members_update.response.4XX.messages.code`; integer, required)
  - `message` (`Members_update.response.4XX.messages.message`; string, required)
- `success` (`Members_update.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false`
- `result` (`Members_update.response.4XX.result`; object, optional, nullable) — Response payload, null when the request fails.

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

- `errors` (`Members_update.response.5XX.errors`; array of object, required) — Errors returned by the API call.
  - `code` (`Members_update.response.5XX.errors.code`; integer, required)
  - `message` (`Members_update.response.5XX.errors.message`; string, required)
- `messages` (`Members_update.response.5XX.messages`; array of object, required) — Informational messages returned by the API call.
  - `code` (`Members_update.response.5XX.messages.code`; integer, required)
  - `message` (`Members_update.response.5XX.messages.message`; string, required)
- `success` (`Members_update.response.5XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false`
- `result` (`Members_update.response.5XX.result`; object, optional, nullable) — Response payload, null when the request fails.


Source: https://docs.cf-api-docs.workers.dev/api/organizations/members/methods/replace/index.md
