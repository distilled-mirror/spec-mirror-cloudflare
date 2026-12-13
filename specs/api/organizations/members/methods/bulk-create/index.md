---
title: "Batch create organization members"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Batch create organization members

Path: API Reference › Organizations › Members

`POST /organizations/{organization_id}/members:batchCreate`

URL: `https://api.cloudflare.com/client/v4/organizations/{organization_id}/members:batchCreate`

Create multiple memberships in one organization.

On HTTP 400, an error with code `1425` can include an optional `errors[].reason` for programmatic handling:

- `EMAIL_REQUIRED`: supply an email.
- `EMAIL_INVALID`: correct the email address.
- `EMAIL_DUPLICATED_IN_REQUEST`: the same email string appears more than once (case-sensitive); remove the repeated entry.
- `NO_ACTIVE_USER_FOR_EMAIL`: check the address or use one associated with an active Cloudflare user.
- `SELF_INVITE`: remove the inviter's own address.
- `RECIPIENT_NOT_ELIGIBLE`: remove the recipient, or contact Cloudflare Support for help with eligibility.

When present, `errors[].source.pointer` identifies the affected request field.
`/members/1/user/email`, for example, identifies the second submitted email address. Indices are
zero-based. Callers must tolerate absent and unfamiliar reasons and use the human-readable `message`
for guidance.

If any entry fails validation, no invitations are sent. Correct or remove the indicated entries, then
resubmit the batch to invite the remaining users. One rejection can report multiple validation errors:

```json
{
  "success": false,
  "errors": [
    {
      "code": 1425,
      "message": "Invalid member creation request: Cannot invite self to organizations",
      "reason": "SELF_INVITE",
      "source": {"pointer": "/members/0/user/email"}
    },
    {
      "code": 1425,
      "message": "Invalid member creation request: No active user with email address of \"nobody@example.com\"",
      "reason": "NO_ACTIVE_USER_FOR_EMAIL",
      "source": {"pointer": "/members/1/user/email"}
    }
  ],
  "messages": [],
  "result": null
}
```

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `organization_id` (`Members_batchCreate.path.organization_id`; string, required)
  - pattern: `^[a-f0-9]{32}$` · example: `"a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8"`

## Request body

_Required._

- `members` (`Members_batchCreate.members`; array of object, optional, nullable) — Omitted or null members are treated as an empty batch.
  - `user` (`Members_batchCreate.members.user`; object, required)
    - `email` (`Members_batchCreate.members.user.email`; string, required)

## Example request

```json
{
  "members": [
    {
      "user": {
        "email": "string"
      }
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf organizations members bulk-create \
    --organization-id <organization-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/organizations/$ORGANIZATION_ID/members:batchCreate \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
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
  "result": [
    {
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
                {}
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
  ],
  "success": true
}
```

- `errors` (`Members_batchCreate.response.200.errors`; array of object, required)
- `messages` (`Members_batchCreate.response.200.messages`; array of object, required)
  - `code` (`Members_batchCreate.response.200.messages.code`; integer, required)
  - `message` (`Members_batchCreate.response.200.messages.message`; string, required)
- `result` (`Members_batchCreate.response.200.result`; array of object, required)
  - `create_time` (`Members_batchCreate.response.200.result.create_time`; string, required)
    - format: `date-time`
  - `id` (`Members_batchCreate.response.200.result.id`; string, required) — Organization Member ID
    - pattern: `^[a-f0-9]{32}$` · example: `"a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8"`
  - `meta` (`Members_batchCreate.response.200.result.meta`; map of object, required)
  - `status` (`Members_batchCreate.response.200.result.status`; string, required)
    - one of `"active"`, `"pending"`, `"rejected"`, `"canceled"`
  - `update_time` (`Members_batchCreate.response.200.result.update_time`; string, required)
    - format: `date-time`
  - `user` (`Members_batchCreate.response.200.result.user`; object, required)
    - `email` (`Members_batchCreate.response.200.result.user.email`; string, required)
    - `id` (`Members_batchCreate.response.200.result.user.id`; string, required)
    - `name` (`Members_batchCreate.response.200.result.user.name`; string, required)
    - `two_factor_authentication_enabled` (`Members_batchCreate.response.200.result.user.two_factor_authentication_enabled`; boolean, required)
  - `policies` (`Members_batchCreate.response.200.result.policies`; array of object, optional) — Direct policies of the membership. Omitted when Organization Roles are unavailable for this member.
    - `roles` (`Members_batchCreate.response.200.result.policies.roles`; array of object, required)
      - `id` (`Members_batchCreate.response.200.result.policies.roles.id`; string, required)
    - `scopes` (`Members_batchCreate.response.200.result.policies.scopes`; array of object, required)
      - `key` (`Members_batchCreate.response.200.result.policies.scopes.key`; string, required) — An Organization (`com.cloudflare.api.tenant.unit.<tag>`) or Account (`com.cloudflare.api.account.<tag>`) key.
      - `subset_of` (`Members_batchCreate.response.200.result.policies.scopes.subset_of`; array of object, optional) — The route Organization for Account scopes. Optional in requests and always returned for Account scopes.
        - `key` (`Members_batchCreate.response.200.result.policies.scopes.subset_of.key`; string, required) — An Organization (`com.cloudflare.api.tenant.unit.<tag>`) or Account (`com.cloudflare.api.account.<tag>`) key.
        - `subset_of` (`Members_batchCreate.response.200.result.policies.scopes.subset_of.subset_of`; array of organizations\_MemberPolicyScope, optional) — The route Organization for Account scopes. Optional in requests and always returned for Account scopes.
    - `id` (`Members_batchCreate.response.200.result.policies.id`; string, optional) — Omit to create a policy. An unchanged policy keeps its ID; a changed policy is replaced under a new ID.
- `success` (`Members_batchCreate.response.200.success`; boolean, required)
  - one of `true`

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

- `errors` (`Members_batchCreate.response.4XX.errors`; array of object, required)
  - `code` (`Members_batchCreate.response.4XX.errors.code`; integer, required)
  - `message` (`Members_batchCreate.response.4XX.errors.message`; string, required)
  - `reason` (`Members_batchCreate.response.4XX.errors.reason`; string, optional)
  - `source` (`Members_batchCreate.response.4XX.errors.source`; object, optional)
    - `pointer` (`Members_batchCreate.response.4XX.errors.source.pointer`; string, required)
- `messages` (`Members_batchCreate.response.4XX.messages`; array of object, required)
  - `code` (`Members_batchCreate.response.4XX.messages.code`; integer, required)
  - `message` (`Members_batchCreate.response.4XX.messages.message`; string, required)
- `success` (`Members_batchCreate.response.4XX.success`; boolean, required)
  - one of `false`
- `result` (`Members_batchCreate.response.4XX.result`; object, optional, nullable)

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

- `errors` (`Members_batchCreate.response.5XX.errors`; array of object, required)
  - `code` (`Members_batchCreate.response.5XX.errors.code`; integer, required)
  - `message` (`Members_batchCreate.response.5XX.errors.message`; string, required)
- `messages` (`Members_batchCreate.response.5XX.messages`; array of object, required)
  - `code` (`Members_batchCreate.response.5XX.messages.code`; integer, required)
  - `message` (`Members_batchCreate.response.5XX.messages.message`; string, required)
- `success` (`Members_batchCreate.response.5XX.success`; boolean, required)
  - one of `false`
- `result` (`Members_batchCreate.response.5XX.result`; object, optional, nullable)


Source: https://docs.cf-api-docs.workers.dev/api/organizations/members/methods/bulk-create/index.md
