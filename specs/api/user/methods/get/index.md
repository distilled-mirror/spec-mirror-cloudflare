---
title: "User Details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# User Details

Path: API Reference › User

`GET /user`

URL: `https://api.cloudflare.com/client/v4/user`

Retrieves detailed information about the currently authenticated user, including email, name, and account memberships.

Accepted token permissions (at least one required): `User Details Write`, `User Details Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Code samples

### cf CLI

```cf
cf user get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/user \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const user = await client.user.get();

console.log(user.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
user = client.user.get()
print(user.id)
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
  user, err := client.User.Get(context.TODO())
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", user.ID)
}

```

### Terraform

```terraform
resource "cloudflare_user" "example_user" {
  country = "US"
  first_name = "John"
  last_name = "Appleseed"
  telephone = "+1 123-123-1234"
  zipcode = "12345"
}

data "cloudflare_user" "example_user" {

}
```

## Responses

### 200

User Details response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "betas": [
      "zone_level_access_beta"
    ],
    "country": "US",
    "email": "alice@example.com",
    "first_name": "John",
    "has_business_zones": false,
    "has_enterprise_zones": false,
    "has_pro_zones": false,
    "id": "6d7f2f5f5b1d4a0e9081fdc98d432fd1",
    "last_name": "Appleseed",
    "organizations": [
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
    ],
    "suspended": false,
    "telephone": "+1 123-123-1234",
    "two_factor_authentication_enabled": false,
    "two_factor_authentication_locked": false,
    "zipcode": "12345"
  }
}
```

- `errors` (`user-user-details.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`user-user-details.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`user-user-details.response.200.errors.message`; string, required)
  - `documentation_url` (`user-user-details.response.200.errors.documentation_url`; string, optional)
  - `source` (`user-user-details.response.200.errors.source`; object, optional)
    - `pointer` (`user-user-details.response.200.errors.source.pointer`; string, optional)
- `messages` (`user-user-details.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`user-user-details.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`user-user-details.response.200.messages.message`; string, required)
  - `documentation_url` (`user-user-details.response.200.messages.documentation_url`; string, optional)
  - `source` (`user-user-details.response.200.messages.source`; object, optional)
    - `pointer` (`user-user-details.response.200.messages.source.pointer`; string, optional)
- `success` (`user-user-details.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`user-user-details.response.200.result`; object, optional)
  - `email` (`user-user-details.response.200.result.email`; string, required) — Current email address of the user.
    - format: `email` · example: `"alice@example.com"`
  - `id` (`user-user-details.response.200.result.id`; string, required) — Identifier of the user.
    - example: `"6d7f2f5f5b1d4a0e9081fdc98d432fd1"`
  - `betas` (`user-user-details.response.200.result.betas`; array of string, optional) — Lists the betas that the user is participating in.
  - `country` (`user-user-details.response.200.result.country`; string, optional, nullable) — The country in which the user lives.
    - maxLength: `30` · example: `"US"`
  - `first_name` (`user-user-details.response.200.result.first_name`; string, optional, nullable) — User's first name
    - maxLength: `60` · example: `"John"`
  - `has_business_zones` (`user-user-details.response.200.result.has_business_zones`; boolean, optional) — Indicates whether user has any business zones
    - default: `false`
  - `has_enterprise_zones` (`user-user-details.response.200.result.has_enterprise_zones`; boolean, optional) — Indicates whether user has any enterprise zones
    - default: `false`
  - `has_pro_zones` (`user-user-details.response.200.result.has_pro_zones`; boolean, optional) — Indicates whether user has any pro zones
    - default: `false`
  - `last_name` (`user-user-details.response.200.result.last_name`; string, optional, nullable) — User's last name
    - maxLength: `60` · example: `"Appleseed"`
  - `organizations` (`user-user-details.response.200.result.organizations`; array of object, optional)
    - `id` (`user-user-details.response.200.result.organizations.id`; string, optional) — Identifier
      - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `name` (`user-user-details.response.200.result.organizations.name`; string, optional) — Organization name.
      - maxLength: `100` · example: `"Cloudflare, Inc."`
    - `permissions` (`user-user-details.response.200.result.organizations.permissions`; array of string, optional) — Access permissions for this User.
      - maxLength: `160`
    - `roles` (`user-user-details.response.200.result.organizations.roles`; array of string, optional) — List of roles that a user has within an organization.
      - maxLength: `120`
    - `status` (`user-user-details.response.200.result.organizations.status`; string, optional) — Whether the user is a member of the organization or has an invitation pending.
      - one of `"member"`, `"invited"` · example: `"member"`
  - `suspended` (`user-user-details.response.200.result.suspended`; boolean, optional) — Indicates whether user has been suspended
    - default: `false`
  - `telephone` (`user-user-details.response.200.result.telephone`; string, optional, nullable) — User's telephone number
    - maxLength: `20` · example: `"+1 123-123-1234"`
  - `two_factor_authentication_enabled` (`user-user-details.response.200.result.two_factor_authentication_enabled`; boolean, optional) — Indicates whether two-factor authentication is enabled for the user account. Does not apply to API authentication.
    - default: `false`
  - `two_factor_authentication_locked` (`user-user-details.response.200.result.two_factor_authentication_locked`; boolean, optional) — Indicates whether two-factor authentication is required by one of the accounts that the user is a member of.
    - default: `false`
  - `zipcode` (`user-user-details.response.200.result.zipcode`; string, optional, nullable) — The zipcode or postal code where the user lives.
    - maxLength: `20` · example: `"12345"`

### 4XX

User Details response failure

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

- `errors` (`user-user-details.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`user-user-details.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`user-user-details.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`user-user-details.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/user/methods/get/index.md
