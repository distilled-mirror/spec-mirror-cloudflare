---
title: "Delete an Access group"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete an Access group

Path: API Reference › Zero Trust › Access › Rule Groups

`DELETE /{account_or_zone}/{account_or_zone_id}/access/groups/{group_id}`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/access/groups/{group_id}`

Deletes an Access group.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_or_zone` (`access-groups-delete-an-access-group.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `group_id` (`access-groups-delete-an-access-group.path.group_id`; string, required) — UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `account_or_zone_id` (`access-groups-delete-an-access-group.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf zero-trust access rule-groups delete <group-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/access/groups/$GROUP_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const group = await client.zeroTrust.access.groups.delete('f174e90a-fafe-4643-bbbc-4a0ed4fc8415', {
  account_id: 'account_id',
});

console.log(group.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
group = client.zero_trust.access.groups.delete(
    group_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="account_id",
)
print(group.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  group, err := client.ZeroTrust.Access.Groups.Delete(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.AccessGroupDeleteParams{

    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", group.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_access_group" "example_zero_trust_access_group" {
  include = [{
    certificate = {

    }
  }]
  name = "Allow devs"
  zone_id = "zone_id"
  exclude = [{
    certificate = {

    }
  }]
  is_default = true
  require = [{
    certificate = {

    }
  }]
}

# Import an existing cloudflare_zero_trust_access_group:
# terraform import cloudflare_zero_trust_access_group.example '<{accounts|zones}/{account_id|zone_id}>/<group_id>'
```

## Responses

### 202

Delete an Access group response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
  }
}
```

- `errors` (`access-groups-delete-an-access-group.response.202.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-groups-delete-an-access-group.response.202.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-groups-delete-an-access-group.response.202.errors.message`; string, required)
  - `documentation_url` (`access-groups-delete-an-access-group.response.202.errors.documentation_url`; string, optional)
  - `source` (`access-groups-delete-an-access-group.response.202.errors.source`; object, optional)
    - `pointer` (`access-groups-delete-an-access-group.response.202.errors.source.pointer`; string, optional)
- `messages` (`access-groups-delete-an-access-group.response.202.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-groups-delete-an-access-group.response.202.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-groups-delete-an-access-group.response.202.messages.message`; string, required)
  - `documentation_url` (`access-groups-delete-an-access-group.response.202.messages.documentation_url`; string, optional)
  - `source` (`access-groups-delete-an-access-group.response.202.messages.source`; object, optional)
    - `pointer` (`access-groups-delete-an-access-group.response.202.messages.source.pointer`; string, optional)
- `success` (`access-groups-delete-an-access-group.response.202.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`access-groups-delete-an-access-group.response.202.result`; object, optional)
  - `id` (`access-groups-delete-an-access-group.response.202.result.id`; string, optional) — UUID.
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

### 4XX

Delete an Access group response failure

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

- `errors` (`access-groups-delete-an-access-group.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-groups-delete-an-access-group.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-groups-delete-an-access-group.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-groups-delete-an-access-group.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/rule-groups/methods/delete/index.md
