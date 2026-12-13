---
title: "List Organizations"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Organizations

> **Deprecated.**

Path: API Reference › User › Organizations

`GET /user/organizations`

URL: `https://api.cloudflare.com/client/v4/user/organizations`

Lists organizations the user is associated with.

Accepted token permissions (at least one required): `Memberships Write`, `Memberships Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Query parameters

- `name` (`user'-s-organizations-list-organizations.query.name`; string, optional) — Organization name.
  - maxLength: `100` · example: `"Cloudflare, Inc."`
- `page` (`user'-s-organizations-list-organizations.query.page`; number, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `per_page` (`user'-s-organizations-list-organizations.query.per_page`; number, optional) — Number of organizations per page.
  - maximum: `50` · minimum: `5` · default: `20`
- `order` (`user'-s-organizations-list-organizations.query.order`; string, optional) — Field to order organizations by.
  - one of `"id"`, `"name"`, `"status"` · example: `"status"`
- `direction` (`user'-s-organizations-list-organizations.query.direction`; string, optional) — Direction to order organizations.
  - one of `"asc"`, `"desc"` · example: `"desc"`
- `match` (`user'-s-organizations-list-organizations.query.match`; string, optional) — Whether to match all search requirements or at least one (any).
  - one of `"any"`, `"all"` · default: `"all"`
- `status` (`user'-s-organizations-list-organizations.query.status`; string, optional) — Whether the user is a member of the organization or has an inivitation pending.
  - one of `"member"`, `"invited"` · example: `"member"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/user/organizations \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const organization of client.user.organizations.list()) {
  console.log(organization.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.user.organizations.list()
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
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/user"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.User.Organizations.List(context.TODO(), user.OrganizationListParams{

  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

List Organizations response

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
      "id": "023e105f4ecef8ad9ca31a8372d0c353",
      "name": "Cloudflare, Inc.",
      "permissions": [
        "#zones:read"
      ],
      "roles": [
        "All Privileges - Super Administrator"
      ],
      "status": "member"
    }
  ]
}
```

- `errors` (`user'-s-organizations-list-organizations.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`user'-s-organizations-list-organizations.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`user'-s-organizations-list-organizations.response.200.errors.message`; string, required)
  - `documentation_url` (`user'-s-organizations-list-organizations.response.200.errors.documentation_url`; string, optional)
  - `source` (`user'-s-organizations-list-organizations.response.200.errors.source`; object, optional)
    - `pointer` (`user'-s-organizations-list-organizations.response.200.errors.source.pointer`; string, optional)
- `messages` (`user'-s-organizations-list-organizations.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`user'-s-organizations-list-organizations.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`user'-s-organizations-list-organizations.response.200.messages.message`; string, required)
  - `documentation_url` (`user'-s-organizations-list-organizations.response.200.messages.documentation_url`; string, optional)
  - `source` (`user'-s-organizations-list-organizations.response.200.messages.source`; object, optional)
    - `pointer` (`user'-s-organizations-list-organizations.response.200.messages.source.pointer`; string, optional)
- `success` (`user'-s-organizations-list-organizations.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`user'-s-organizations-list-organizations.response.200.result_info`; object, optional)
  - `count` (`user'-s-organizations-list-organizations.response.200.result_info.count`; number, optional) — Total number of results for the requested service
    - example: `1`
  - `page` (`user'-s-organizations-list-organizations.response.200.result_info.page`; number, optional) — Current page within paginated list of results
    - example: `1`
  - `per_page` (`user'-s-organizations-list-organizations.response.200.result_info.per_page`; number, optional) — Number of results per page of results
    - example: `20`
  - `total_count` (`user'-s-organizations-list-organizations.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters
    - example: `2000`
- `result` (`user'-s-organizations-list-organizations.response.200.result`; array of object, optional)
  - `id` (`user'-s-organizations-list-organizations.response.200.result.id`; string, optional) — Identifier
    - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `name` (`user'-s-organizations-list-organizations.response.200.result.name`; string, optional) — Organization name.
    - maxLength: `100` · example: `"Cloudflare, Inc."`
  - `permissions` (`user'-s-organizations-list-organizations.response.200.result.permissions`; array of string, optional) — Access permissions for this User.
    - maxLength: `160`
  - `roles` (`user'-s-organizations-list-organizations.response.200.result.roles`; array of string, optional) — List of roles that a user has within an organization.
    - maxLength: `120`
  - `status` (`user'-s-organizations-list-organizations.response.200.result.status`; string, optional) — Whether the user is a member of the organization or has an invitation pending.
    - one of `"member"`, `"invited"` · example: `"member"`

### 4XX

List Organizations response failure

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

- `errors` (`user'-s-organizations-list-organizations.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`user'-s-organizations-list-organizations.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`user'-s-organizations-list-organizations.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`user'-s-organizations-list-organizations.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/user/organizations/methods/list/index.md
