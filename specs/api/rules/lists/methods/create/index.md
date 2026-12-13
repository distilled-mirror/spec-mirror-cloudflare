---
title: "Create a list"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a list

Path: API Reference › Rules › Lists

`POST /accounts/{account_id}/rules/lists`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/rules/lists`

Creates a new list of the specified kind.

Accepted token permissions (at least one required): `Account Filter Lists Edit`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`lists-create-a-list.path.account_id`; string, required) — The Account ID for this resource.
  - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `kind` (`lists-create-a-list.kind`; unknown, required) — The type of the list. Each type supports specific list items (IP addresses, ASNs, hostnames or redirects).
  - one of `"ip"`, `"redirect"`, `"hostname"`, `"asn"` · example: `"ip"`
- `name` (`lists-create-a-list.name`; string, required) — An informative name for the list. Use this name in filter and rule expressions.
  - maxLength: `50` · pattern: `^[a-zA-Z0-9_]+$` · example: `"list1"`
- `description` (`lists-create-a-list.description`; string, optional) — An informative summary of the list.
  - maxLength: `500` · example: `"This is a note"`

## Example request

```json
{
  "description": "This is a note",
  "kind": "ip",
  "name": "list1"
}
```

## Code samples

### cf CLI

```cf
cf rules lists create \
    --kind <kind> \
    --name <name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/rules/lists \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"kind":"ip","name":"list1"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const list = await client.rules.lists.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  kind: 'ip',
  name: 'list1',
});

console.log(list.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
list = client.rules.lists.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    kind="ip",
    name="list1",
)
print(list.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/rules"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  list, err := client.Rules.Lists.New(context.TODO(), rules.ListNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Kind: cloudflare.F(rules.ListNewParamsKindIP),
    Name: cloudflare.F("list1"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", list.ID)
}

```

### Terraform

```terraform
resource "cloudflare_list" "example_list" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  kind = "ip"
  name = "list1"
  description = "This is a note"

  items = [
    {
      ip = "1.1.1.1"
    },
    {
      ip = "1.1.1.2"
    },
    {
      ip = "1.1.1.3"
    }
  ]
}

# Import an existing cloudflare_list:
# terraform import cloudflare_list.example '<account_id>/<list_id>'
```

## Responses

### 200

Create a list response.

#### Example

```json
{
  "result": {
    "created_on": "2020-01-01T08:00:00Z",
    "description": "This is a note",
    "id": "2c0fc9fa937b11eaa1b71c4d701ab86e",
    "kind": "ip",
    "modified_on": "2020-01-10T14:00:00Z",
    "name": "list1",
    "num_items": 10,
    "num_referencing_filters": 0
  },
  "errors": [],
  "messages": [],
  "success": true
}
```

- `result` (`lists-create-a-list.response.200.result`; any of, required)
  - any of the following: `object`, `array<object>`
- `errors` (`lists-create-a-list.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`lists-create-a-list.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`lists-create-a-list.response.200.errors.message`; string, required)
- `messages` (`lists-create-a-list.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`lists-create-a-list.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`lists-create-a-list.response.200.messages.message`; string, required)
- `success` (`lists-create-a-list.response.200.success`; boolean, required) — Defines whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Create a list response failure.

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

- `errors` (`lists-create-a-list.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`lists-create-a-list.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`lists-create-a-list.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`lists-create-a-list.response.4XX.success`; boolean, required) — Defines whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/rules/lists/methods/create/index.md
