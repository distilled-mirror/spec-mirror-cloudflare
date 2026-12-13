---
title: "Get User Group Member"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get User Group Member

Path: API Reference › IAM › User Groups › Members

`GET /accounts/{account_id}/iam/user_groups/{user_group_id}/members/{member_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/iam/user_groups/{user_group_id}/members/{member_id}`

Get details of a specific member in a user group.

Accepted token permissions (at least one required): `SCIM Provisioning`, `Account Settings Write`, `Account Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`account-user-group-member-get.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · minLength: `32`
- `user_group_id` (`account-user-group-member-get.path.user_group_id`; string, required) — User Group identifier tag.
  - maxLength: `32` · minLength: `32`
- `member_id` (`account-user-group-member-get.path.member_id`; string, required) — The identifier of an existing account Member.
  - maxLength: `32` · minLength: `32`

## Code samples

### cf CLI

```cf
cf iam user-groups members get <member-id> \
    --user-group-id <user-group-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/iam/user_groups/$USER_GROUP_ID/members/$MEMBER_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const member = await client.iam.userGroups.members.get('023e105f4ecef8ad9ca31a8372d0c353', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  user_group_id: '023e105f4ecef8ad9ca31a8372d0c353',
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
member = client.iam.user_groups.members.get(
    member_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    user_group_id="023e105f4ecef8ad9ca31a8372d0c353",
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
  "github.com/cloudflare/cloudflare-go/iam"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  member, err := client.IAM.UserGroups.Members.Get(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    "023e105f4ecef8ad9ca31a8372d0c353",
    iam.UserGroupMemberGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", member.ID)
}

```

## Responses

### 200

Get User Group Member response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created_at": "2026-01-15T10:30:00Z",
    "email": "user@example.com",
    "id": "4f5f0c14a2a41d5063dd301b2f829f04",
    "status": "accepted",
    "user": {
      "email": "user@example.com",
      "first_name": "Alice",
      "id": "7c5dae5552338874e5053f2534d2767a",
      "last_name": "Smith"
    }
  }
}
```

- `errors` (`account-user-group-member-get.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-user-group-member-get.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-user-group-member-get.response.200.errors.message`; string, required)
  - `documentation_url` (`account-user-group-member-get.response.200.errors.documentation_url`; string, optional)
  - `source` (`account-user-group-member-get.response.200.errors.source`; object, optional)
    - `pointer` (`account-user-group-member-get.response.200.errors.source.pointer`; string, optional)
- `messages` (`account-user-group-member-get.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-user-group-member-get.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-user-group-member-get.response.200.messages.message`; string, required)
  - `documentation_url` (`account-user-group-member-get.response.200.messages.documentation_url`; string, optional)
  - `source` (`account-user-group-member-get.response.200.messages.source`; object, optional)
    - `pointer` (`account-user-group-member-get.response.200.messages.source.pointer`; string, optional)
- `success` (`account-user-group-member-get.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`account-user-group-member-get.response.200.result`; object, optional) — Detailed member information for a User Group member.
  - `id` (`account-user-group-member-get.response.200.result.id`; string, required) — Account member identifier.
    - example: `"4f5f0c14a2a41d5063dd301b2f829f04"`
  - `created_at` (`account-user-group-member-get.response.200.result.created_at`; string, optional) — When the member was added to the user group.
    - format: `date-time` · example: `"2026-01-15T10:30:00Z"`
  - `email` (`account-user-group-member-get.response.200.result.email`; string, optional) — The contact email address of the user.
    - maxLength: `90` · example: `"user@example.com"`
  - `status` (`account-user-group-member-get.response.200.result.status`; string, optional) — The member's status in the account.
    - one of `"accepted"`, `"pending"` · example: `"accepted"`
  - `user` (`account-user-group-member-get.response.200.result.user`; object, optional) — Details of the user associated with this membership.
    - `email` (`account-user-group-member-get.response.200.result.user.email`; string, optional) — The contact email address of the user.
      - maxLength: `90` · example: `"user@example.com"`
    - `first_name` (`account-user-group-member-get.response.200.result.user.first_name`; string, optional) — User's first name.
      - example: `"Alice"`
    - `id` (`account-user-group-member-get.response.200.result.user.id`; string, optional) — User identifier tag.
      - example: `"7c5dae5552338874e5053f2534d2767a"`
    - `last_name` (`account-user-group-member-get.response.200.result.user.last_name`; string, optional) — User's last name.
      - example: `"Smith"`

### 4XX

Get User Group Member response failure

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

- `errors` (`account-user-group-member-get.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-user-group-member-get.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-user-group-member-get.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-user-group-member-get.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/iam/user-groups/members/methods/get/index.md
