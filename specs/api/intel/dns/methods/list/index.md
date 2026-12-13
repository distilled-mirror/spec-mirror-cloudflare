---
title: "Get Passive DNS by IP"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Passive DNS by IP

Path: API Reference › Intel › DNS

`GET /accounts/{account_id}/intel/dns`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/intel/dns`

Gets a list of all the domains that have resolved to a specific IP address.

Accepted token permissions (at least one required): `Intel Write`, `Intel Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`passive-dns-by-ip-get-passive-dns-by-ip.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `start_end_params` (`passive-dns-by-ip-get-passive-dns-by-ip.query.start_end_params`; object, optional)
  - `end` (`passive-dns-by-ip-get-passive-dns-by-ip.query.start_end_params.end`; string, optional) — Defaults to the current date.
    - format: `date` · example: `"2021-04-30"`
  - `start` (`passive-dns-by-ip-get-passive-dns-by-ip.query.start_end_params.start`; string, optional) — Defaults to 30 days before the end parameter value.
    - format: `date` · example: `"2021-04-01"`
- `ipv4` (`passive-dns-by-ip-get-passive-dns-by-ip.query.ipv4`; string, optional)
- `page` (`passive-dns-by-ip-get-passive-dns-by-ip.query.page`; number, optional) — Requested page within paginated list of results.
  - example: `1`
- `per_page` (`passive-dns-by-ip-get-passive-dns-by-ip.query.per_page`; number, optional) — Maximum number of results requested.
  - example: `20`

## Code samples

### cf CLI

```cf
cf intel dns list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/intel/dns \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const dns of client.intel.dns.list({ account_id: '023e105f4ecef8ad9ca31a8372d0c353' })) {
  console.log(dns.count);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.intel.dns.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result.items[0]
print(page.count)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/intel"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Intel.DNS.List(context.TODO(), intel.DNSListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Get Passive DNS by IP response.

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
  "result": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "reverse_records": [
      {
        "first_seen": "2021-04-01",
        "hostname": "string",
        "last_seen": "2021-04-30"
      }
    ]
  }
}
```

- `errors` (`passive-dns-by-ip-get-passive-dns-by-ip.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`passive-dns-by-ip-get-passive-dns-by-ip.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`passive-dns-by-ip-get-passive-dns-by-ip.response.200.errors.message`; string, required)
  - `documentation_url` (`passive-dns-by-ip-get-passive-dns-by-ip.response.200.errors.documentation_url`; string, optional)
  - `source` (`passive-dns-by-ip-get-passive-dns-by-ip.response.200.errors.source`; object, optional)
    - `pointer` (`passive-dns-by-ip-get-passive-dns-by-ip.response.200.errors.source.pointer`; string, optional)
- `messages` (`passive-dns-by-ip-get-passive-dns-by-ip.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`passive-dns-by-ip-get-passive-dns-by-ip.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`passive-dns-by-ip-get-passive-dns-by-ip.response.200.messages.message`; string, required)
  - `documentation_url` (`passive-dns-by-ip-get-passive-dns-by-ip.response.200.messages.documentation_url`; string, optional)
  - `source` (`passive-dns-by-ip-get-passive-dns-by-ip.response.200.messages.source`; object, optional)
    - `pointer` (`passive-dns-by-ip-get-passive-dns-by-ip.response.200.messages.source.pointer`; string, optional)
- `success` (`passive-dns-by-ip-get-passive-dns-by-ip.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`passive-dns-by-ip-get-passive-dns-by-ip.response.200.result_info`; object, optional)
  - `count` (`passive-dns-by-ip-get-passive-dns-by-ip.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`passive-dns-by-ip-get-passive-dns-by-ip.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`passive-dns-by-ip-get-passive-dns-by-ip.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`passive-dns-by-ip-get-passive-dns-by-ip.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
- `result` (`passive-dns-by-ip-get-passive-dns-by-ip.response.200.result`; object, optional)
  - `count` (`passive-dns-by-ip-get-passive-dns-by-ip.response.200.result.count`; number, optional) — Total results returned based on your search parameters.
    - example: `1`
  - `page` (`passive-dns-by-ip-get-passive-dns-by-ip.response.200.result.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`passive-dns-by-ip-get-passive-dns-by-ip.response.200.result.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `reverse_records` (`passive-dns-by-ip-get-passive-dns-by-ip.response.200.result.reverse_records`; array of object, optional) — Reverse DNS look-ups observed during the time period.
    - `first_seen` (`passive-dns-by-ip-get-passive-dns-by-ip.response.200.result.reverse_records.first_seen`; string, optional) — First seen date of the DNS record during the time period.
      - format: `date` · example: `"2021-04-01"`
    - `hostname` (`passive-dns-by-ip-get-passive-dns-by-ip.response.200.result.reverse_records.hostname`; string, optional) — Hostname that the IP was observed resolving to.
    - `last_seen` (`passive-dns-by-ip-get-passive-dns-by-ip.response.200.result.reverse_records.last_seen`; string, optional) — Last seen date of the DNS record during the time period.
      - format: `date` · example: `"2021-04-30"`

### 4XX

Get Passive DNS by IP response failure.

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
    "total_count": 2000
  },
  "result": null
}
```

- `errors` (`passive-dns-by-ip-get-passive-dns-by-ip.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`passive-dns-by-ip-get-passive-dns-by-ip.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`passive-dns-by-ip-get-passive-dns-by-ip.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - example: `false`
- `result` (`passive-dns-by-ip-get-passive-dns-by-ip.response.4XX.result`; object, required, nullable)
  - one of `null`
- `result_info` (`passive-dns-by-ip-get-passive-dns-by-ip.response.4XX.result_info`; object, optional)
  - `count` (`passive-dns-by-ip-get-passive-dns-by-ip.response.4XX.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`passive-dns-by-ip-get-passive-dns-by-ip.response.4XX.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`passive-dns-by-ip-get-passive-dns-by-ip.response.4XX.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`passive-dns-by-ip-get-passive-dns-by-ip.response.4XX.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`


Source: https://docs.cf-api-docs.workers.dev/api/intel/dns/methods/list/index.md
