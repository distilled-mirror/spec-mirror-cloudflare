---
title: "Delete a tag"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete a tag

Path: API Reference › Zero Trust › Access › Tags

`DELETE /accounts/{account_id}/access/tags/{tag_name}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/tags/{tag_name}`

Delete a tag

Accepted token permissions (at least one required): `Access: Tags Write`, `Zero Trust Write`, `Access: Apps and Policies Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`access-tags-delete-a-tag.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `tag_name` (`access-tags-delete-a-tag.path.tag_name`; string, required) — The name of the tag
  - example: `"engineers"`

## Code samples

### cf CLI

```cf
cf zero-trust access tags delete <tag-name>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/tags/$TAG_NAME \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const tag = await client.zeroTrust.access.tags.delete('engineers', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(tag.name);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
tag = client.zero_trust.access.tags.delete(
    tag_name="engineers",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(tag.name)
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
  tag, err := client.ZeroTrust.Access.Tags.Delete(
    context.TODO(),
    "engineers",
    zero_trust.AccessTagDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", tag.Name)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_access_tag" "example_zero_trust_access_tag" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  name = "engineers"
}

# Import an existing cloudflare_zero_trust_access_tag:
# terraform import cloudflare_zero_trust_access_tag.example '<account_id>/<tag_name>'
```

## Responses

### 202

Delete a tag response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "name": "engineers"
  }
}
```

- `errors` (`access-tags-delete-a-tag.response.202.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-tags-delete-a-tag.response.202.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-tags-delete-a-tag.response.202.errors.message`; string, required)
  - `documentation_url` (`access-tags-delete-a-tag.response.202.errors.documentation_url`; string, optional)
  - `source` (`access-tags-delete-a-tag.response.202.errors.source`; object, optional)
    - `pointer` (`access-tags-delete-a-tag.response.202.errors.source.pointer`; string, optional)
- `messages` (`access-tags-delete-a-tag.response.202.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-tags-delete-a-tag.response.202.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-tags-delete-a-tag.response.202.messages.message`; string, required)
  - `documentation_url` (`access-tags-delete-a-tag.response.202.messages.documentation_url`; string, optional)
  - `source` (`access-tags-delete-a-tag.response.202.messages.source`; object, optional)
    - `pointer` (`access-tags-delete-a-tag.response.202.messages.source.pointer`; string, optional)
- `success` (`access-tags-delete-a-tag.response.202.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`access-tags-delete-a-tag.response.202.result`; object, optional)
  - `name` (`access-tags-delete-a-tag.response.202.result.name`; string, optional) — The name of the tag
    - example: `"engineers"`

### 4XX

Delete a tag response failure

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

- `errors` (`access-tags-delete-a-tag.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-tags-delete-a-tag.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-tags-delete-a-tag.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-tags-delete-a-tag.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/tags/methods/delete/index.md
