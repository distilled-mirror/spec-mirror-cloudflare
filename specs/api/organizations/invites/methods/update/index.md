---
title: "Handle organization invite"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Handle organization invite

Path: API Reference › Organizations › Invites

`PUT /organizations/{organization_id}/invites/{member_code}`

URL: `https://api.cloudflare.com/client/v4/organizations/{organization_id}/invites/{member_code}`

Accept or reject an invitation to a specific organization.

The credential must belong to the invited user. No additional API token permission is
required.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `organization_id` (`Organizations_handleOrganizationInvite.path.organization_id`; string, required) — The ID of the organization associated with the invitation.
  - pattern: `^[a-f0-9]{32}$` · example: `"a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8"`
- `member_code` (`Organizations_handleOrganizationInvite.path.member_code`; string, required) — The invitation code to accept or reject.

## Request body

_Required._

The invitation action. Use `accept` to join the organization or `reject` to decline the invitation.

- `status` (`Organizations_handleOrganizationInvite.status`; string, required)
  - one of `"accept"`, `"reject"`

## Example request

```json
{
  "status": "accept"
}
```

## Code samples

### cf CLI

```cf
cf organizations invites update <member-code> \
    --organization-id <organization-id> \
    --status <status>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/organizations/$ORGANIZATION_ID/invites/$MEMBER_CODE \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"status":"accept"}'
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

- `errors` (`Organizations_handleOrganizationInvite.response.200.errors`; array of object, required) — Errors returned by the API call. Always empty on success.
- `messages` (`Organizations_handleOrganizationInvite.response.200.messages`; array of object, required) — Informational messages returned by the API call.
  - `code` (`Organizations_handleOrganizationInvite.response.200.messages.code`; integer, required)
  - `message` (`Organizations_handleOrganizationInvite.response.200.messages.message`; string, required)
- `success` (`Organizations_handleOrganizationInvite.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true`
- `result` (`Organizations_handleOrganizationInvite.response.200.result`; object, required) — Membership resulting from handling the invitation.
  - `create_time` (`Organizations_handleOrganizationInvite.response.200.result.create_time`; string, required)
    - format: `date-time`
  - `id` (`Organizations_handleOrganizationInvite.response.200.result.id`; string, required) — Organization Member ID
    - pattern: `^[a-f0-9]{32}$` · example: `"a7b9c3d2e8f4a1b5c6d0e9f2a3b7c4d8"`
  - `meta` (`Organizations_handleOrganizationInvite.response.200.result.meta`; map of object, required, nullable)
  - `status` (`Organizations_handleOrganizationInvite.response.200.result.status`; string, required)
    - one of `"active"`, `"pending"`, `"rejected"`, `"canceled"`
  - `update_time` (`Organizations_handleOrganizationInvite.response.200.result.update_time`; string, required)
    - format: `date-time`
  - `user` (`Organizations_handleOrganizationInvite.response.200.result.user`; object, required)
    - `email` (`Organizations_handleOrganizationInvite.response.200.result.user.email`; string, required)
    - `id` (`Organizations_handleOrganizationInvite.response.200.result.user.id`; string, required)
    - `name` (`Organizations_handleOrganizationInvite.response.200.result.user.name`; string, required)
    - `two_factor_authentication_enabled` (`Organizations_handleOrganizationInvite.response.200.result.user.two_factor_authentication_enabled`; boolean, required)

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

- `errors` (`Organizations_handleOrganizationInvite.response.4XX.errors`; array of object, required) — Errors returned by the API call.
  - `code` (`Organizations_handleOrganizationInvite.response.4XX.errors.code`; integer, required)
  - `message` (`Organizations_handleOrganizationInvite.response.4XX.errors.message`; string, required)
- `messages` (`Organizations_handleOrganizationInvite.response.4XX.messages`; array of object, required) — Informational messages returned by the API call.
  - `code` (`Organizations_handleOrganizationInvite.response.4XX.messages.code`; integer, required)
  - `message` (`Organizations_handleOrganizationInvite.response.4XX.messages.message`; string, required)
- `success` (`Organizations_handleOrganizationInvite.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false`
- `result` (`Organizations_handleOrganizationInvite.response.4XX.result`; object, optional, nullable) — Response payload, null when the request fails.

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

- `errors` (`Organizations_handleOrganizationInvite.response.5XX.errors`; array of object, required) — Errors returned by the API call.
  - `code` (`Organizations_handleOrganizationInvite.response.5XX.errors.code`; integer, required)
  - `message` (`Organizations_handleOrganizationInvite.response.5XX.errors.message`; string, required)
- `messages` (`Organizations_handleOrganizationInvite.response.5XX.messages`; array of object, required) — Informational messages returned by the API call.
  - `code` (`Organizations_handleOrganizationInvite.response.5XX.messages.code`; integer, required)
  - `message` (`Organizations_handleOrganizationInvite.response.5XX.messages.message`; string, required)
- `success` (`Organizations_handleOrganizationInvite.response.5XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false`
- `result` (`Organizations_handleOrganizationInvite.response.5XX.result`; object, optional, nullable) — Response payload, null when the request fails.


Source: https://docs.cf-api-docs.workers.dev/api/organizations/invites/methods/update/index.md
