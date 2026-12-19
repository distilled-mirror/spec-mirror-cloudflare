---
title: "Create organization member"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create organization member

Path: API Reference › Organizations › Members

`POST /organizations/{organization_id}/members`

URL: `https://api.cloudflare.com/client/v4/organizations/{organization_id}/members`

Create a membership that grants access to a specific Organization.

On HTTP 400, an error with code `1425` can include an optional `errors[].reason` for programmatic handling:

- `EMAIL_REQUIRED`: supply an email.
- `EMAIL_INVALID`: correct the email address.
- `NO_ACTIVE_USER_FOR_EMAIL`: check the address or use one associated with an active Cloudflare user.
- `SELF_INVITE`: remove the inviter's own address.
- `RECIPIENT_NOT_ELIGIBLE`: remove the recipient, or contact Cloudflare Support for help with eligibility.

`EMAIL_DUPLICATED_IN_REQUEST` applies only to batch creation. When present,
`errors[].source.pointer` identifies the affected request field. For this operation, `/user/email`
is relative to the `member` object. Callers must tolerate absent and unfamiliar reasons and use the
human-readable `message` for guidance.

Example response for an invalid email:

```json
{
  "success": false,
  "errors": [{
    "code": 1425,
    "message": "Invalid member creation request: Email is not valid: not an email address",
    "reason": "EMAIL_INVALID",
    "source": {"pointer": "/user/email"}
  }],
  "messages": [],
  "result": null
}
```

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `organization_id` (`Members_create.path.organization_id`; string, required) — The ID of the organization to add a member to.
  - pattern: `^[a-f0-9]{32}$` · example: `"a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8"`

## Request body

_Required._

- `member` (`Members_create.member`; object, required)
  - `user` (`Members_create.member.user`; object, required)
    - `email` (`Members_create.member.user.email`; string, required)
  - `policies` (`Members_create.member.policies`; array of object, optional, nullable) — Custom policies can be supplied only for eligible users. Omitted or null policies use the default organization-scoped policy. Policies supplied for an already-active membership do not replace its existing policies. Use `PUT /organizations/{organization_id}/members/{member_id}` to update an existing member's policies.
    - `roles` (`Members_create.member.policies.roles`; array of object, required)
      - `id` (`Members_create.member.policies.roles.id`; string, required)
    - `scopes` (`Members_create.member.policies.scopes`; array of object, required)
      - `key` (`Members_create.member.policies.scopes.key`; string, required) — An Organization (`com.cloudflare.api.tenant.unit.<tag>`) or Account (`com.cloudflare.api.account.<tag>`) key.
      - `subset_of` (`Members_create.member.policies.scopes.subset_of`; array of object, optional) — The route Organization for Account scopes. Optional in requests and always returned for Account scopes.
        - `key` (`Members_create.member.policies.scopes.subset_of.key`; string, required) — An Organization (`com.cloudflare.api.tenant.unit.<tag>`) or Account (`com.cloudflare.api.account.<tag>`) key.
        - `subset_of` (`Members_create.member.policies.scopes.subset_of.subset_of`; array of organizations\_MemberPolicyScope, optional) — The route Organization for Account scopes. Optional in requests and always returned for Account scopes.
    - `id` (`Members_create.member.policies.id`; string, optional) — Omit to create a policy. An unchanged policy keeps its ID; a changed policy is replaced under a new ID.

## Example request

```json
{
  "member": {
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
    "user": {
      "email": "string"
    }
  }
}
```

## Code samples

### cf CLI

```cf
cf organizations members create <organization-id> \
    --member-user-email <member-user-email>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/organizations/$ORGANIZATION_ID/members \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"member":{"user":{"email":"<email>"}}}'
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
  organizationMember, err := client.Organizations.Members.New(
    context.TODO(),
    "a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8",
    organizations.MemberNewParams{
      Member: cloudflare.F(organizations.MemberNewParamsMember{
        User: cloudflare.F(organizations.MemberNewParamsMemberUser{
          Email: cloudflare.F("email"),
        }),
      }),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", organizationMember.ID)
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

- `errors` (`Members_create.response.200.errors`; array of object, required) — Errors returned by the API call. Always empty on success.
- `messages` (`Members_create.response.200.messages`; array of object, required) — Informational messages returned by the API call.
  - `code` (`Members_create.response.200.messages.code`; integer, required)
  - `message` (`Members_create.response.200.messages.message`; string, required)
- `success` (`Members_create.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true`
- `result` (`Members_create.response.200.result`; object, required) — The created organization membership.
  - `create_time` (`Members_create.response.200.result.create_time`; string, required)
    - format: `date-time`
  - `id` (`Members_create.response.200.result.id`; string, required) — Organization Member ID
    - pattern: `^[a-f0-9]{32}$` · example: `"a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8"`
  - `meta` (`Members_create.response.200.result.meta`; map of object, required)
  - `status` (`Members_create.response.200.result.status`; string, required)
    - one of `"active"`, `"pending"`, `"rejected"`, `"canceled"`
  - `update_time` (`Members_create.response.200.result.update_time`; string, required)
    - format: `date-time`
  - `user` (`Members_create.response.200.result.user`; object, required)
    - `email` (`Members_create.response.200.result.user.email`; string, required)
    - `id` (`Members_create.response.200.result.user.id`; string, required)
    - `name` (`Members_create.response.200.result.user.name`; string, required)
    - `two_factor_authentication_enabled` (`Members_create.response.200.result.user.two_factor_authentication_enabled`; boolean, required)
  - `policies` (`Members_create.response.200.result.policies`; array of object, optional) — Direct policies of the membership. Omitted when Organization Roles are unavailable for this member.
    - `roles` (`Members_create.response.200.result.policies.roles`; array of object, required)
      - `id` (`Members_create.response.200.result.policies.roles.id`; string, required)
    - `scopes` (`Members_create.response.200.result.policies.scopes`; array of object, required)
      - `key` (`Members_create.response.200.result.policies.scopes.key`; string, required) — An Organization (`com.cloudflare.api.tenant.unit.<tag>`) or Account (`com.cloudflare.api.account.<tag>`) key.
      - `subset_of` (`Members_create.response.200.result.policies.scopes.subset_of`; array of object, optional) — The route Organization for Account scopes. Optional in requests and always returned for Account scopes.
        - `key` (`Members_create.response.200.result.policies.scopes.subset_of.key`; string, required) — An Organization (`com.cloudflare.api.tenant.unit.<tag>`) or Account (`com.cloudflare.api.account.<tag>`) key.
        - `subset_of` (`Members_create.response.200.result.policies.scopes.subset_of.subset_of`; array of organizations\_MemberPolicyScope, optional) — The route Organization for Account scopes. Optional in requests and always returned for Account scopes.
    - `id` (`Members_create.response.200.result.policies.id`; string, optional) — Omit to create a policy. An unchanged policy keeps its ID; a changed policy is replaced under a new ID.

### 4XX

The request failed due to a client error.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string",
      "reason": "string",
      "source": {
        "pointer": "string"
      }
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

- `errors` (`Members_create.response.4XX.errors`; array of object, required) — Errors returned by the API call.
  - `code` (`Members_create.response.4XX.errors.code`; integer, required)
  - `message` (`Members_create.response.4XX.errors.message`; string, required)
  - `reason` (`Members_create.response.4XX.errors.reason`; string, optional)
  - `source` (`Members_create.response.4XX.errors.source`; object, optional)
    - `pointer` (`Members_create.response.4XX.errors.source.pointer`; string, required)
- `messages` (`Members_create.response.4XX.messages`; array of object, required) — Informational messages returned by the API call.
  - `code` (`Members_create.response.4XX.messages.code`; integer, required)
  - `message` (`Members_create.response.4XX.messages.message`; string, required)
- `success` (`Members_create.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false`
- `result` (`Members_create.response.4XX.result`; object, optional, nullable) — Response payload, null when the request fails.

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

- `errors` (`Members_create.response.5XX.errors`; array of object, required) — Errors returned by the API call.
  - `code` (`Members_create.response.5XX.errors.code`; integer, required)
  - `message` (`Members_create.response.5XX.errors.message`; string, required)
- `messages` (`Members_create.response.5XX.messages`; array of object, required) — Informational messages returned by the API call.
  - `code` (`Members_create.response.5XX.messages.code`; integer, required)
  - `message` (`Members_create.response.5XX.messages.message`; string, required)
- `success` (`Members_create.response.5XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false`
- `result` (`Members_create.response.5XX.result`; object, optional, nullable) — Response payload, null when the request fails.


Source: https://docs.cf-api-docs.workers.dev/api/organizations/members/methods/create/index.md
