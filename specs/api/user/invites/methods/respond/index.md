---
title: "Respond to Invitation"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Respond to Invitation

Path: API Reference › User › Invites

`PATCH /user/invites/{invite_id}`

URL: `https://api.cloudflare.com/client/v4/user/invites/{invite_id}`

Responds to an invitation.

Accepted token permissions (at least one required): `Memberships Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `invite_id` (`user'-s-invites-respond-to-invitation.path.invite_id`; string, required) — Invite identifier tag.
  - maxLength: `32` · example: `"4f5f0c14a2a41d5063dd301b2f829f04"`

## Request body

_Required._

- `status` (`user'-s-invites-respond-to-invitation.status`; string, required) — Status of your response to the invitation (rejected or accepted).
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
cf user invites respond <invite-id> \
    --status <status>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/user/invites/$INVITE_ID \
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

const invite = await client.user.invites.edit('4f5f0c14a2a41d5063dd301b2f829f04', {
  status: 'accepted',
});

console.log(invite.invited_member_id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
invite = client.user.invites.edit(
    invite_id="4f5f0c14a2a41d5063dd301b2f829f04",
    status="accepted",
)
print(invite.invited_member_id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/user"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  invite, err := client.User.Invites.Edit(
    context.TODO(),
    "4f5f0c14a2a41d5063dd301b2f829f04",
    user.InviteEditParams{
      Status: cloudflare.F(user.InviteEditParamsStatusAccepted),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", invite.InvitedMemberID)
}

```

## Responses

### 200

Respond to Invitation response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "expires_on": "2014-01-01T05:20:00Z",
    "id": "4f5f0c14a2a41d5063dd301b2f829f04",
    "invited_by": "user@example.com",
    "invited_member_email": "user@example.com",
    "invited_member_id": "5a7805061c76ada191ed06f989cc3dac",
    "invited_on": "2014-01-01T05:20:00Z",
    "organization_id": "5a7805061c76ada191ed06f989cc3dac",
    "organization_is_enforcing_twofactor": true,
    "organization_name": "Cloudflare, Inc.",
    "roles": [
      "Account Administrator"
    ],
    "status": "accepted"
  }
}
```

- `errors` (`user'-s-invites-respond-to-invitation.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`user'-s-invites-respond-to-invitation.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`user'-s-invites-respond-to-invitation.response.200.errors.message`; string, required)
  - `documentation_url` (`user'-s-invites-respond-to-invitation.response.200.errors.documentation_url`; string, optional)
  - `source` (`user'-s-invites-respond-to-invitation.response.200.errors.source`; object, optional)
    - `pointer` (`user'-s-invites-respond-to-invitation.response.200.errors.source.pointer`; string, optional)
- `messages` (`user'-s-invites-respond-to-invitation.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`user'-s-invites-respond-to-invitation.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`user'-s-invites-respond-to-invitation.response.200.messages.message`; string, required)
  - `documentation_url` (`user'-s-invites-respond-to-invitation.response.200.messages.documentation_url`; string, optional)
  - `source` (`user'-s-invites-respond-to-invitation.response.200.messages.source`; object, optional)
    - `pointer` (`user'-s-invites-respond-to-invitation.response.200.messages.source.pointer`; string, optional)
- `success` (`user'-s-invites-respond-to-invitation.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`user'-s-invites-respond-to-invitation.response.200.result`; object, optional)
  - `invited_member_id` (`user'-s-invites-respond-to-invitation.response.200.result.invited_member_id`; string, required, nullable) — ID of the user to add to the organization.
    - maxLength: `32` · example: `"5a7805061c76ada191ed06f989cc3dac"`
  - `organization_id` (`user'-s-invites-respond-to-invitation.response.200.result.organization_id`; string, required) — ID of the organization the user will be added to.
    - maxLength: `32` · example: `"5a7805061c76ada191ed06f989cc3dac"`
  - `expires_on` (`user'-s-invites-respond-to-invitation.response.200.result.expires_on`; string, optional) — When the invite is no longer active.
    - format: `date-time` · example: `"2014-01-01T05:20:00Z"`
  - `id` (`user'-s-invites-respond-to-invitation.response.200.result.id`; string, optional) — Invite identifier tag.
    - maxLength: `32` · example: `"4f5f0c14a2a41d5063dd301b2f829f04"`
  - `invited_by` (`user'-s-invites-respond-to-invitation.response.200.result.invited_by`; string, optional) — The email address of the user who created the invite.
    - maxLength: `90` · example: `"user@example.com"`
  - `invited_member_email` (`user'-s-invites-respond-to-invitation.response.200.result.invited_member_email`; string, optional) — Email address of the user to add to the organization.
    - maxLength: `90` · example: `"user@example.com"`
  - `invited_on` (`user'-s-invites-respond-to-invitation.response.200.result.invited_on`; string, optional) — When the invite was sent.
    - format: `date-time` · example: `"2014-01-01T05:20:00Z"`
  - `organization_is_enforcing_twofactor` (`user'-s-invites-respond-to-invitation.response.200.result.organization_is_enforcing_twofactor`; boolean, optional)
    - example: `true`
  - `organization_name` (`user'-s-invites-respond-to-invitation.response.200.result.organization_name`; string, optional) — Organization name.
    - maxLength: `100` · example: `"Cloudflare, Inc."`
  - `roles` (`user'-s-invites-respond-to-invitation.response.200.result.roles`; array of string, optional) — List of role names the membership has for this account.
    - maxLength: `120`
  - `status` (`user'-s-invites-respond-to-invitation.response.200.result.status`; string, optional) — Current status of the invitation.
    - one of `"pending"`, `"accepted"`, `"rejected"`, `"expired"` · example: `"accepted"`

### 4XX

Respond to Invitation response failure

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

- `errors` (`user'-s-invites-respond-to-invitation.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`user'-s-invites-respond-to-invitation.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`user'-s-invites-respond-to-invitation.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`user'-s-invites-respond-to-invitation.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/user/invites/methods/respond/index.md
