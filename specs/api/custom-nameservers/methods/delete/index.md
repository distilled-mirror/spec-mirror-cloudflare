---
title: "Delete Account Custom Nameserver"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Account Custom Nameserver

Path: API Reference › Custom Nameservers

`DELETE /accounts/{account_id}/custom_ns/{custom_ns_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/custom_ns/{custom_ns_id}`

Removes a custom nameserver from the account.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `custom_ns_id` (`account-level-custom-nameservers-delete-account-custom-nameserver.path.custom_ns_id`; string, required) — The FQDN of the name server.
  - format: `hostname` · example: `"ns1.example.com"`
- `account_id` (`account-level-custom-nameservers-delete-account-custom-nameserver.path.account_id`; string, required) — Account identifier tag.
  - maxLength: `32` · example: `"372e67954025e0ba6aaa6d586b9e0b59"`

## Code samples

### cf CLI

```cf
cf custom-nameservers delete <custom-ns-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/custom_ns/$CUSTOM_NS_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const customNameserverDeleteResponse of client.customNameservers.delete(
  'ns1.example.com',
  { account_id: '372e67954025e0ba6aaa6d586b9e0b59' },
)) {
  console.log(customNameserverDeleteResponse);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.custom_nameservers.delete(
    custom_ns_id="ns1.example.com",
    account_id="372e67954025e0ba6aaa6d586b9e0b59",
)
page = page.result[0]
print(page)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/custom_nameservers"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.CustomNameservers.Delete(
    context.TODO(),
    "ns1.example.com",
    custom_nameservers.CustomNameserverDeleteParams{
      AccountID: cloudflare.F("372e67954025e0ba6aaa6d586b9e0b59"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Delete Account Custom Nameserver response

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
    "total_count": 2000,
    "total_pages": 100
  },
  "result": []
}
```

- `errors` (`account-level-custom-nameservers-delete-account-custom-nameserver.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-level-custom-nameservers-delete-account-custom-nameserver.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-level-custom-nameservers-delete-account-custom-nameserver.response.200.errors.message`; string, required)
  - `documentation_url` (`account-level-custom-nameservers-delete-account-custom-nameserver.response.200.errors.documentation_url`; string, optional)
  - `source` (`account-level-custom-nameservers-delete-account-custom-nameserver.response.200.errors.source`; object, optional)
    - `pointer` (`account-level-custom-nameservers-delete-account-custom-nameserver.response.200.errors.source.pointer`; string, optional)
- `messages` (`account-level-custom-nameservers-delete-account-custom-nameserver.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-level-custom-nameservers-delete-account-custom-nameserver.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-level-custom-nameservers-delete-account-custom-nameserver.response.200.messages.message`; string, required)
  - `documentation_url` (`account-level-custom-nameservers-delete-account-custom-nameserver.response.200.messages.documentation_url`; string, optional)
  - `source` (`account-level-custom-nameservers-delete-account-custom-nameserver.response.200.messages.source`; object, optional)
    - `pointer` (`account-level-custom-nameservers-delete-account-custom-nameserver.response.200.messages.source.pointer`; string, optional)
- `success` (`account-level-custom-nameservers-delete-account-custom-nameserver.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`account-level-custom-nameservers-delete-account-custom-nameserver.response.200.result_info`; object, optional)
  - `count` (`account-level-custom-nameservers-delete-account-custom-nameserver.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`account-level-custom-nameservers-delete-account-custom-nameserver.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`account-level-custom-nameservers-delete-account-custom-nameserver.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`account-level-custom-nameservers-delete-account-custom-nameserver.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`account-level-custom-nameservers-delete-account-custom-nameserver.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`account-level-custom-nameservers-delete-account-custom-nameserver.response.200.result`; array of string, optional)

### 4XX

Delete Account Custom Nameserver response failure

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
  "success": false,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000,
    "total_pages": 100
  },
  "result": null
}
```

- `errors` (`account-level-custom-nameservers-delete-account-custom-nameserver.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-level-custom-nameservers-delete-account-custom-nameserver.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`account-level-custom-nameservers-delete-account-custom-nameserver.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`account-level-custom-nameservers-delete-account-custom-nameserver.response.4XX.result`; object, required, nullable)
  - one of `null`
- `result_info` (`account-level-custom-nameservers-delete-account-custom-nameserver.response.4XX.result_info`; object, optional)
  - `count` (`account-level-custom-nameservers-delete-account-custom-nameserver.response.4XX.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`account-level-custom-nameservers-delete-account-custom-nameserver.response.4XX.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`account-level-custom-nameservers-delete-account-custom-nameserver.response.4XX.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`account-level-custom-nameservers-delete-account-custom-nameserver.response.4XX.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`account-level-custom-nameservers-delete-account-custom-nameserver.response.4XX.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`


Source: https://docs.cf-api-docs.workers.dev/api/custom-nameservers/methods/delete/index.md
