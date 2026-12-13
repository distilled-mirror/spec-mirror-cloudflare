---
title: "Get lists"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get lists

Path: API Reference › Rules › Lists

`GET /accounts/{account_id}/rules/lists`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/rules/lists`

Fetches all lists in the account.

Accepted token permissions (at least one required): `Account Filter Lists Read`, `Account Filter Lists Edit`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`lists-get-lists.path.account_id`; string, required) — The Account ID for this resource.
  - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf rules lists list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/rules/lists \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const listsList of client.rules.lists.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(listsList.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.rules.lists.list(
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
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/rules"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Rules.Lists.List(context.TODO(), rules.ListListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_lists" "example_lists" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

Get lists response.

#### Example

```json
{
  "result": {
    "0": {
      "created_on": "2020-01-01T08:00:00Z",
      "description": "This is a note",
      "id": "2c0fc9fa937b11eaa1b71c4d701ab86e",
      "kind": "ip",
      "modified_on": "2020-01-10T14:00:00Z",
      "name": "list1",
      "num_items": 10,
      "num_referencing_filters": 0
    }
  },
  "errors": [],
  "messages": [],
  "success": true
}
```

- `result` (`lists-get-lists.response.200.result`; any of, required)
  - any of the following: `object`, `array<object>`
- `errors` (`lists-get-lists.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`lists-get-lists.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`lists-get-lists.response.200.errors.message`; string, required)
- `messages` (`lists-get-lists.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`lists-get-lists.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`lists-get-lists.response.200.messages.message`; string, required)
- `success` (`lists-get-lists.response.200.success`; boolean, required) — Defines whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Get lists response failure.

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

- `errors` (`lists-get-lists.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`lists-get-lists.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`lists-get-lists.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`lists-get-lists.response.4XX.success`; boolean, required) — Defines whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/rules/lists/methods/list/index.md
