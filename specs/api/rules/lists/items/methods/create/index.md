---
title: "Create list items"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create list items

Path: API Reference › Rules › Lists › Items

`POST /accounts/{account_id}/rules/lists/{list_id}/items`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/rules/lists/{list_id}/items`

Appends new items to the list.

This operation is asynchronous. To get the current operation status, invoke the `Get bulk operation status` endpoint with the returned `operation_id`.

There is a limit of 1 pending bulk operation per account. If an outstanding bulk operation is in progress, the request will be rejected.

Accepted token permissions (at least one required): `Account Filter Lists Edit`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `list_id` (`lists-create-list-items.path.list_id`; string, required) — The unique ID of the list.
  - maxLength: `32` · minLength: `32` · example: `"2c0fc9fa937b11eaa1b71c4d701ab86e"`
- `account_id` (`lists-create-list-items.path.account_id`; string, required) — The Account ID for this resource.
  - maxLength: `32` · minLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

Every option has:

- `comment` (`<option>.comment`; string, optional) — Defines an informative summary of the list item.
  - example: `"Private IP address"`

One of the following, each adding:

- `lists_list_item_ip_comment`
  - `ip` (`lists_list_item_ip_comment.ip`; string, required) — An IPv4 address, an IPv4 CIDR, an IPv6 address, or an IPv6 CIDR.
    - example: `"10.0.0.1"`
- `lists_list_item_redirect_comment`
  - `redirect` (`lists_list_item_redirect_comment.redirect`; object, required) — The definition of the redirect.
    - `source_url` (`lists_list_item_redirect_comment.redirect.source_url`; string, required)
      - example: `"example.com/arch"`
    - `target_url` (`lists_list_item_redirect_comment.redirect.target_url`; string, required)
      - example: `"https://archlinux.org/"`
    - `include_subdomains` (`lists_list_item_redirect_comment.redirect.include_subdomains`; boolean, optional)
      - default: `false`
    - `preserve_path_suffix` (`lists_list_item_redirect_comment.redirect.preserve_path_suffix`; boolean, optional)
      - default: `true`
    - `preserve_query_string` (`lists_list_item_redirect_comment.redirect.preserve_query_string`; boolean, optional)
      - default: `false`
    - `status_code` (`lists_list_item_redirect_comment.redirect.status_code`; integer, optional)
      - one of `301`, `302`, `307`, `308` · default: `301`
    - `subpath_matching` (`lists_list_item_redirect_comment.redirect.subpath_matching`; boolean, optional)
      - default: `false`
- `lists_list_item_hostname_comment`
  - `hostname` (`lists_list_item_hostname_comment.hostname`; object, required) — Hostnames support ASCII(7) letters from a to z, the digits from 0 to 9, wildcards (*), and the hyphen (-).
    - `url_hostname` (`lists_list_item_hostname_comment.hostname.url_hostname`; string, required)
      - example: `"example.com"`
    - `exclude_exact_hostname` (`lists_list_item_hostname_comment.hostname.exclude_exact_hostname`; boolean, optional) — Only applies to wildcard hostnames (e.g., *.example.com). When true (default), the rule blocks only subdomains. When false, the rule blocks both the root domain and subdomains.
      - example: `true`
- `lists_list_item_asn_comment`
  - `asn` (`lists_list_item_asn_comment.asn`; integer, required) — Defines a non-negative 32 bit integer.
    - example: `5567`

## Example request

```json
[
  {
    "ip": "10.0.0.1",
    "comment": "Private IP address"
  }
]
```

## Code samples

### cf CLI

```cf
cf rules lists items create <list-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/rules/lists/$LIST_ID/items \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '[{"ip":"10.0.0.1"}]'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const item = await client.rules.lists.items.create('2c0fc9fa937b11eaa1b71c4d701ab86e', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  body: [{ ip: '10.0.0.1' }],
});

console.log(item.operation_id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
item = client.rules.lists.items.create(
    list_id="2c0fc9fa937b11eaa1b71c4d701ab86e",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    body=[{
        "ip": "10.0.0.1"
    }],
)
print(item.operation_id)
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
  item, err := client.Rules.Lists.Items.New(
    context.TODO(),
    "2c0fc9fa937b11eaa1b71c4d701ab86e",
    rules.ListItemNewParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Body: []rules.ListItemNewParamsBodyUnion{rules.ListItemNewParamsBodyListsListItemIPComment{
        IP: cloudflare.F("10.0.0.1"),
      }},
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", item.OperationID)
}

```

### Terraform

```terraform
resource "cloudflare_list_item" "example_list_item" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  list_id = "2c0fc9fa937b11eaa1b71c4d701ab86e"
  ip = "10.0.0.1"
}

# Import an existing cloudflare_list_item:
# terraform import cloudflare_list_item.example '<account_id>/<list_id>/<item_id>'
```

## Responses

### 200

Create list items response.

#### Example

```json
{
  "result": {
    "operation_id": "4da8780eeb215e6cb7f48dd981c4ea02"
  },
  "errors": [],
  "messages": [],
  "success": true
}
```

- `result` (`lists-create-list-items.response.200.result`; any of, required)
  - any of the following: `object`, `array<object>`
- `errors` (`lists-create-list-items.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`lists-create-list-items.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`lists-create-list-items.response.200.errors.message`; string, required)
- `messages` (`lists-create-list-items.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`lists-create-list-items.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`lists-create-list-items.response.200.messages.message`; string, required)
- `success` (`lists-create-list-items.response.200.success`; boolean, required) — Defines whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Create list items response failure.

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

- `errors` (`lists-create-list-items.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`lists-create-list-items.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`lists-create-list-items.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`lists-create-list-items.response.4XX.success`; boolean, required) — Defines whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/rules/lists/items/methods/create/index.md
