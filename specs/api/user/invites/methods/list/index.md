---
title: "List Invitations"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Invitations

Path: API Reference › User › Invites

`GET /user/invites`

URL: `https://api.cloudflare.com/client/v4/user/invites`

Lists all invitations associated with my user.

Accepted token permissions (at least one required): `Memberships Write`, `Memberships Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Code samples

### cf CLI

```cf
cf user invites list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/user/invites \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const invite of client.user.invites.list()) {
  console.log(invite.invited_member_id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.user.invites.list()
page = page.result[0]
print(page.invited_member_id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.User.Invites.List(context.TODO())
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

List Invitations response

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
  ]
}
```

- `errors` (`user'-s-invites-list-invitations.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`user'-s-invites-list-invitations.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`user'-s-invites-list-invitations.response.200.errors.message`; string, required)
  - `documentation_url` (`user'-s-invites-list-invitations.response.200.errors.documentation_url`; string, optional)
  - `source` (`user'-s-invites-list-invitations.response.200.errors.source`; object, optional)
    - `pointer` (`user'-s-invites-list-invitations.response.200.errors.source.pointer`; string, optional)
- `messages` (`user'-s-invites-list-invitations.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`user'-s-invites-list-invitations.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`user'-s-invites-list-invitations.response.200.messages.message`; string, required)
  - `documentation_url` (`user'-s-invites-list-invitations.response.200.messages.documentation_url`; string, optional)
  - `source` (`user'-s-invites-list-invitations.response.200.messages.source`; object, optional)
    - `pointer` (`user'-s-invites-list-invitations.response.200.messages.source.pointer`; string, optional)
- `success` (`user'-s-invites-list-invitations.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`user'-s-invites-list-invitations.response.200.result_info`; object, optional)
  - `count` (`user'-s-invites-list-invitations.response.200.result_info.count`; number, optional) — Total number of results for the requested service
    - example: `1`
  - `page` (`user'-s-invites-list-invitations.response.200.result_info.page`; number, optional) — Current page within paginated list of results
    - example: `1`
  - `per_page` (`user'-s-invites-list-invitations.response.200.result_info.per_page`; number, optional) — Number of results per page of results
    - example: `20`
  - `total_count` (`user'-s-invites-list-invitations.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters
    - example: `2000`
- `result` (`user'-s-invites-list-invitations.response.200.result`; array of object, optional)
  - `invited_member_id` (`user'-s-invites-list-invitations.response.200.result.invited_member_id`; string, required, nullable) — ID of the user to add to the organization.
    - maxLength: `32` · example: `"5a7805061c76ada191ed06f989cc3dac"`
  - `organization_id` (`user'-s-invites-list-invitations.response.200.result.organization_id`; string, required) — ID of the organization the user will be added to.
    - maxLength: `32` · example: `"5a7805061c76ada191ed06f989cc3dac"`
  - `expires_on` (`user'-s-invites-list-invitations.response.200.result.expires_on`; string, optional) — When the invite is no longer active.
    - format: `date-time` · example: `"2014-01-01T05:20:00Z"`
  - `id` (`user'-s-invites-list-invitations.response.200.result.id`; string, optional) — Invite identifier tag.
    - maxLength: `32` · example: `"4f5f0c14a2a41d5063dd301b2f829f04"`
  - `invited_by` (`user'-s-invites-list-invitations.response.200.result.invited_by`; string, optional) — The email address of the user who created the invite.
    - maxLength: `90` · example: `"user@example.com"`
  - `invited_member_email` (`user'-s-invites-list-invitations.response.200.result.invited_member_email`; string, optional) — Email address of the user to add to the organization.
    - maxLength: `90` · example: `"user@example.com"`
  - `invited_on` (`user'-s-invites-list-invitations.response.200.result.invited_on`; string, optional) — When the invite was sent.
    - format: `date-time` · example: `"2014-01-01T05:20:00Z"`
  - `organization_is_enforcing_twofactor` (`user'-s-invites-list-invitations.response.200.result.organization_is_enforcing_twofactor`; boolean, optional)
    - example: `true`
  - `organization_name` (`user'-s-invites-list-invitations.response.200.result.organization_name`; string, optional) — Organization name.
    - maxLength: `100` · example: `"Cloudflare, Inc."`
  - `roles` (`user'-s-invites-list-invitations.response.200.result.roles`; array of string, optional) — List of role names the membership has for this account.
    - maxLength: `120`
  - `status` (`user'-s-invites-list-invitations.response.200.result.status`; string, optional) — Current status of the invitation.
    - one of `"pending"`, `"accepted"`, `"rejected"`, `"expired"` · example: `"accepted"`

### 4XX

List Invitations response failure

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

- `errors` (`user'-s-invites-list-invitations.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`user'-s-invites-list-invitations.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`user'-s-invites-list-invitations.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`user'-s-invites-list-invitations.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/user/invites/methods/list/index.md
