---
title: "Update User Group Members"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update User Group Members

Path: API Reference › IAM › User Groups › Members

`PUT /accounts/{account_id}/iam/user_groups/{user_group_id}/members`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/iam/user_groups/{user_group_id}/members`

Replace the set of members attached to a User Group.

Accepted token permissions (at least one required): `SCIM Provisioning`, `Account Settings Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`account-user-group-members-update.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · minLength: `32`
- `user_group_id` (`account-user-group-members-update.path.user_group_id`; string, required) — User Group identifier tag.
  - maxLength: `32` · minLength: `32`

## Request body

_Required._

- `id` (`account-user-group-members-update.id`; string, required) — The identifier of an existing account Member.
  - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Example request

```json
[
  {
    "id": "023e105f4ecef8ad9ca31a8372d0c353"
  }
]
```

## Code samples

### cf CLI

```cf
cf iam user-groups members update <user-group-id>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/iam/user_groups/$USER_GROUP_ID/members \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '[{"id":"023e105f4ecef8ad9ca31a8372d0c353"}]'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const memberUpdateResponse of client.iam.userGroups.members.update(
  '023e105f4ecef8ad9ca31a8372d0c353',
  {
    account_id: '023e105f4ecef8ad9ca31a8372d0c353',
    members: [{ id: '023e105f4ecef8ad9ca31a8372d0c353' }],
  },
)) {
  console.log(memberUpdateResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.iam.user_groups.members.update(
    user_group_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    members=[{
        "id": "023e105f4ecef8ad9ca31a8372d0c353"
    }],
)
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
  "github.com/cloudflare/cloudflare-go/iam"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.IAM.UserGroups.Members.Update(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    iam.UserGroupMemberUpdateParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Members: []iam.UserGroupMemberUpdateParamsMember{iam.UserGroupMemberUpdateParamsMember{
        ID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      }},
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
resource "cloudflare_user_group_members" "example_user_group_members" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  user_group_id = "023e105f4ecef8ad9ca31a8372d0c353"
  members = [{
    id = "023e105f4ecef8ad9ca31a8372d0c353"
  }]
}

# Import an existing cloudflare_user_group_members:
# terraform import cloudflare_user_group_members.example '<account_id>/<user_group_id>'
```

## Responses

### 200

Update User Group Members response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "email": "user@example.com",
      "id": "4f5f0c14a2a41d5063dd301b2f829f04",
      "status": "accepted"
    }
  ]
}
```

- `errors` (`account-user-group-members-update.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-user-group-members-update.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-user-group-members-update.response.200.errors.message`; string, required)
  - `documentation_url` (`account-user-group-members-update.response.200.errors.documentation_url`; string, optional)
  - `source` (`account-user-group-members-update.response.200.errors.source`; object, optional)
    - `pointer` (`account-user-group-members-update.response.200.errors.source.pointer`; string, optional)
- `messages` (`account-user-group-members-update.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-user-group-members-update.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-user-group-members-update.response.200.messages.message`; string, required)
  - `documentation_url` (`account-user-group-members-update.response.200.messages.documentation_url`; string, optional)
  - `source` (`account-user-group-members-update.response.200.messages.source`; object, optional)
    - `pointer` (`account-user-group-members-update.response.200.messages.source.pointer`; string, optional)
- `success` (`account-user-group-members-update.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`account-user-group-members-update.response.200.result`; array of object, optional)
  - `id` (`account-user-group-members-update.response.200.result.id`; string, required) — Account member identifier.
    - example: `"4f5f0c14a2a41d5063dd301b2f829f04"`
  - `email` (`account-user-group-members-update.response.200.result.email`; string, optional) — The contact email address of the user.
    - maxLength: `90` · example: `"user@example.com"`
  - `status` (`account-user-group-members-update.response.200.result.status`; string, optional) — The member's status in the account.
    - one of `"accepted"`, `"pending"` · example: `"accepted"`

### 4XX

Update User Group response failure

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

- `errors` (`account-user-group-members-update.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-user-group-members-update.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-user-group-members-update.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-user-group-members-update.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/iam/user-groups/members/methods/update/index.md
