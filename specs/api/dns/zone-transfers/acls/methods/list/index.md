---
title: "List ACLs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List ACLs

Path: API Reference › DNS › Zone Transfers › ACLs

`GET /accounts/{account_id}/secondary_dns/acls`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/secondary_dns/acls`

List ACLs.

Accepted token permissions (at least one required): `Account Settings Write`, `Account Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`secondary-dns-(-acl)-list-ac-ls.path.account_id`; string, required)
  - example: `"01a7362d577a6c3019a474fd6f485823"`

## Code samples

### cf CLI

```cf
cf dns zone-transfers acls list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/secondary_dns/acls \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const acl of client.dns.zoneTransfers.acls.list({
  account_id: '01a7362d577a6c3019a474fd6f485823',
})) {
  console.log(acl.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.dns.zone_transfers.acls.list(
    account_id="01a7362d577a6c3019a474fd6f485823",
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
  "github.com/cloudflare/cloudflare-go/dns"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.DNS.ZoneTransfers.ACLs.List(context.TODO(), dns.ZoneTransferACLListParams{
    AccountID: cloudflare.F("01a7362d577a6c3019a474fd6f485823"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_dns_zone_transfers_acls" "example_dns_zone_transfers_acls" {
  account_id = "01a7362d577a6c3019a474fd6f485823"
}
```

## Responses

### 200

List ACLs response.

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
  "result": [
    {
      "id": "23ff594956f20c2a721606e94745a8aa",
      "ip_range": "192.0.2.53/28",
      "name": "my-acl-1"
    }
  ]
}
```

- `errors` (`secondary-dns-(-acl)-list-ac-ls.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`secondary-dns-(-acl)-list-ac-ls.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`secondary-dns-(-acl)-list-ac-ls.response.200.errors.message`; string, required)
  - `documentation_url` (`secondary-dns-(-acl)-list-ac-ls.response.200.errors.documentation_url`; string, optional)
  - `source` (`secondary-dns-(-acl)-list-ac-ls.response.200.errors.source`; object, optional)
    - `pointer` (`secondary-dns-(-acl)-list-ac-ls.response.200.errors.source.pointer`; string, optional)
- `messages` (`secondary-dns-(-acl)-list-ac-ls.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`secondary-dns-(-acl)-list-ac-ls.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`secondary-dns-(-acl)-list-ac-ls.response.200.messages.message`; string, required)
  - `documentation_url` (`secondary-dns-(-acl)-list-ac-ls.response.200.messages.documentation_url`; string, optional)
  - `source` (`secondary-dns-(-acl)-list-ac-ls.response.200.messages.source`; object, optional)
    - `pointer` (`secondary-dns-(-acl)-list-ac-ls.response.200.messages.source.pointer`; string, optional)
- `success` (`secondary-dns-(-acl)-list-ac-ls.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`secondary-dns-(-acl)-list-ac-ls.response.200.result_info`; object, optional)
  - `count` (`secondary-dns-(-acl)-list-ac-ls.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`secondary-dns-(-acl)-list-ac-ls.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`secondary-dns-(-acl)-list-ac-ls.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`secondary-dns-(-acl)-list-ac-ls.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`secondary-dns-(-acl)-list-ac-ls.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`secondary-dns-(-acl)-list-ac-ls.response.200.result`; array of object, optional)
  - `id` (`secondary-dns-(-acl)-list-ac-ls.response.200.result.id`; string, required)
    - example: `"23ff594956f20c2a721606e94745a8aa"`
  - `ip_range` (`secondary-dns-(-acl)-list-ac-ls.response.200.result.ip_range`; string, required) — Allowed IPv4/IPv6 address range of primary or secondary nameservers. This will be applied for the entire account. The IP range is used to allow additional NOTIFY IPs for secondary zones and IPs Cloudflare allows AXFR/IXFR requests from for primary zones. CIDRs are limited to a maximum of /24 for IPv4 and /64 for IPv6 respectively.
    - example: `"192.0.2.53/28"`
  - `name` (`secondary-dns-(-acl)-list-ac-ls.response.200.result.name`; string, required) — The name of the acl.
    - example: `"my-acl-1"`

### 4XX

List ACLs response failure.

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

- `errors` (`secondary-dns-(-acl)-list-ac-ls.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`secondary-dns-(-acl)-list-ac-ls.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`secondary-dns-(-acl)-list-ac-ls.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`secondary-dns-(-acl)-list-ac-ls.response.4XX.result`; object, required, nullable)
  - one of `null`
- `result_info` (`secondary-dns-(-acl)-list-ac-ls.response.4XX.result_info`; object, optional)
  - `count` (`secondary-dns-(-acl)-list-ac-ls.response.4XX.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`secondary-dns-(-acl)-list-ac-ls.response.4XX.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`secondary-dns-(-acl)-list-ac-ls.response.4XX.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`secondary-dns-(-acl)-list-ac-ls.response.4XX.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`secondary-dns-(-acl)-list-ac-ls.response.4XX.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`


Source: https://docs.cf-api-docs.workers.dev/api/dns/zone-transfers/acls/methods/list/index.md
