---
title: "Create a tag"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a tag

Path: API Reference › Zero Trust › Access › Tags

`POST /accounts/{account_id}/access/tags`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/tags`

Create a tag

Accepted token permissions (at least one required): `Access: Tags Write`, `Zero Trust Write`, `Access: Apps and Policies Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`access-tags-create-tag.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

- `name` (`access-tags-create-tag.name`; string, optional) — The name of the tag
  - example: `"engineers"`

## Example request

```json
{
  "name": "engineers"
}
```

## Code samples

### cf CLI

```cf
cf zero-trust access tags create
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/tags \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"engineers"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const tag = await client.zeroTrust.access.tags.create({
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
tag = client.zero_trust.access.tags.create(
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
  tag, err := client.ZeroTrust.Access.Tags.New(context.TODO(), zero_trust.AccessTagNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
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

### 201

Create a tag response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "app_count": 1,
    "created_at": "2014-01-01T05:20:00.12345Z",
    "name": "engineers",
    "updated_at": "2014-01-01T05:20:00.12345Z"
  }
}
```

- `errors` (`access-tags-create-tag.response.201.errors`; array of object, required)
  - example: `[]`
  - `code` (`access-tags-create-tag.response.201.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-tags-create-tag.response.201.errors.message`; string, required)
  - `documentation_url` (`access-tags-create-tag.response.201.errors.documentation_url`; string, optional)
  - `source` (`access-tags-create-tag.response.201.errors.source`; object, optional)
    - `pointer` (`access-tags-create-tag.response.201.errors.source.pointer`; string, optional)
- `messages` (`access-tags-create-tag.response.201.messages`; array of object, required)
  - example: `[]`
  - `code` (`access-tags-create-tag.response.201.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`access-tags-create-tag.response.201.messages.message`; string, required)
  - `documentation_url` (`access-tags-create-tag.response.201.messages.documentation_url`; string, optional)
  - `source` (`access-tags-create-tag.response.201.messages.source`; object, optional)
    - `pointer` (`access-tags-create-tag.response.201.messages.source.pointer`; string, optional)
- `success` (`access-tags-create-tag.response.201.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`access-tags-create-tag.response.201.result`; object, optional) — A tag
  - `name` (`access-tags-create-tag.response.201.result.name`; string, required) — The name of the tag
    - example: `"engineers"`
  - `app_count` (`access-tags-create-tag.response.201.result.app_count`; integer, optional) — The number of applications that have this tag
    - example: `1`
  - `created_at` (`access-tags-create-tag.response.201.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `updated_at` (`access-tags-create-tag.response.201.result.updated_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`

### 4XX

Create a tag response failure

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

- `errors` (`access-tags-create-tag.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`access-tags-create-tag.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`access-tags-create-tag.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`access-tags-create-tag.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/access/tags/methods/create/index.md
