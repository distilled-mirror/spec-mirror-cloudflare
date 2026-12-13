---
title: "List User Group Members"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List User Group Members

Path: API Reference › IAM › User Groups › Members

`GET /accounts/{account_id}/iam/user_groups/{user_group_id}/members`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/iam/user_groups/{user_group_id}/members`

List all the members attached to a user group.

Accepted token permissions (at least one required): `SCIM Provisioning`, `Account Settings Write`, `Account Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`account-user-group-member-list.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · minLength: `32`
- `user_group_id` (`account-user-group-member-list.path.user_group_id`; string, required) — User Group identifier tag.
  - maxLength: `32` · minLength: `32`

## Query parameters

- `page` (`account-user-group-member-list.query.page`; number, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `per_page` (`account-user-group-member-list.query.per_page`; number, optional) — Maximum number of results per page.
  - maximum: `500` · minimum: `1` · default: `100`
- `fuzzyEmail` (`account-user-group-member-list.query.fuzzyEmail`; string, optional) — A string used for filtering members by partial email match.
  - example: `"user@"`
- `direction` (`account-user-group-member-list.query.direction`; string, optional) — The sort order of returned user group members by email.
  - one of `"asc"`, `"desc"` · default: `"asc"`

## Code samples

### cf CLI

```cf
cf iam user-groups members list \
    --user-group-id <user-group-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/iam/user_groups/$USER_GROUP_ID/members \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const memberListResponse of client.iam.userGroups.members.list(
  '023e105f4ecef8ad9ca31a8372d0c353',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
)) {
  console.log(memberListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.iam.user_groups.members.list(
    user_group_id="023e105f4ecef8ad9ca31a8372d0c353",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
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
  page, err := client.IAM.UserGroups.Members.List(
    context.TODO(),
    "023e105f4ecef8ad9ca31a8372d0c353",
    iam.UserGroupMemberListParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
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

data "cloudflare_user_group_members" "example_user_group_members" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  user_group_id = "023e105f4ecef8ad9ca31a8372d0c353"
  direction = "asc"
  fuzzy_email = "user@"
}
```

## Responses

### 200

List User Group Members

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
      "email": "user@example.com",
      "id": "4f5f0c14a2a41d5063dd301b2f829f04",
      "status": "accepted"
    }
  ]
}
```

- `errors` (`account-user-group-member-list.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-user-group-member-list.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-user-group-member-list.response.200.errors.message`; string, required)
  - `documentation_url` (`account-user-group-member-list.response.200.errors.documentation_url`; string, optional)
  - `source` (`account-user-group-member-list.response.200.errors.source`; object, optional)
    - `pointer` (`account-user-group-member-list.response.200.errors.source.pointer`; string, optional)
- `messages` (`account-user-group-member-list.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-user-group-member-list.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-user-group-member-list.response.200.messages.message`; string, required)
  - `documentation_url` (`account-user-group-member-list.response.200.messages.documentation_url`; string, optional)
  - `source` (`account-user-group-member-list.response.200.messages.source`; object, optional)
    - `pointer` (`account-user-group-member-list.response.200.messages.source.pointer`; string, optional)
- `success` (`account-user-group-member-list.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`account-user-group-member-list.response.200.result_info`; object, optional)
  - `count` (`account-user-group-member-list.response.200.result_info.count`; number, optional) — Total number of results for the requested service
    - example: `1`
  - `page` (`account-user-group-member-list.response.200.result_info.page`; number, optional) — Current page within paginated list of results
    - example: `1`
  - `per_page` (`account-user-group-member-list.response.200.result_info.per_page`; number, optional) — Number of results per page of results
    - example: `20`
  - `total_count` (`account-user-group-member-list.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters
    - example: `2000`
- `result` (`account-user-group-member-list.response.200.result`; array of object, optional)
  - `id` (`account-user-group-member-list.response.200.result.id`; string, required) — Account member identifier.
    - example: `"4f5f0c14a2a41d5063dd301b2f829f04"`
  - `email` (`account-user-group-member-list.response.200.result.email`; string, optional) — The contact email address of the user.
    - maxLength: `90` · example: `"user@example.com"`
  - `status` (`account-user-group-member-list.response.200.result.status`; string, optional) — The member's status in the account.
    - one of `"accepted"`, `"pending"` · example: `"accepted"`

### 4XX

User Group Details response failure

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

- `errors` (`account-user-group-member-list.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-user-group-member-list.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`account-user-group-member-list.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`account-user-group-member-list.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/iam/user-groups/members/methods/list/index.md
