---
title: "List TSIGs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List TSIGs

Path: API Reference › DNS › Zone Transfers › TSIGs

`GET /accounts/{account_id}/secondary_dns/tsigs`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/secondary_dns/tsigs`

List TSIGs.

Accepted token permissions (at least one required): `Account Settings Write`, `Account Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`secondary-dns-(-tsig)-list-tsi-gs.path.account_id`; string, required)
  - example: `"01a7362d577a6c3019a474fd6f485823"`

## Code samples

### cf CLI

```cf
cf dns zone-transfers tsigs list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/secondary_dns/tsigs \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const tsig of client.dns.zoneTransfers.tsigs.list({
  account_id: '01a7362d577a6c3019a474fd6f485823',
})) {
  console.log(tsig.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.dns.zone_transfers.tsigs.list(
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
  page, err := client.DNS.ZoneTransfers.TSIGs.List(context.TODO(), dns.ZoneTransferTSIGListParams{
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
data "cloudflare_dns_zone_transfers_tsigs" "example_dns_zone_transfers_tsigs" {
  account_id = "01a7362d577a6c3019a474fd6f485823"
}
```

## Responses

### 200

List TSIGs response.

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
      "algo": "hmac-sha512.",
      "id": "69cd1e104af3e6ed3cb344f263fd0d5a",
      "name": "tsig.customer.cf.",
      "secret": "caf79a7804b04337c9c66ccd7bef9190a1e1679b5dd03d8aa10f7ad45e1a9dab92b417896c15d4d007c7c14194538d2a5d0feffdecc5a7f0e1c570cfa700837c"
    }
  ]
}
```

- `errors` (`secondary-dns-(-tsig)-list-tsi-gs.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`secondary-dns-(-tsig)-list-tsi-gs.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`secondary-dns-(-tsig)-list-tsi-gs.response.200.errors.message`; string, required)
  - `documentation_url` (`secondary-dns-(-tsig)-list-tsi-gs.response.200.errors.documentation_url`; string, optional)
  - `source` (`secondary-dns-(-tsig)-list-tsi-gs.response.200.errors.source`; object, optional)
    - `pointer` (`secondary-dns-(-tsig)-list-tsi-gs.response.200.errors.source.pointer`; string, optional)
- `messages` (`secondary-dns-(-tsig)-list-tsi-gs.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`secondary-dns-(-tsig)-list-tsi-gs.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`secondary-dns-(-tsig)-list-tsi-gs.response.200.messages.message`; string, required)
  - `documentation_url` (`secondary-dns-(-tsig)-list-tsi-gs.response.200.messages.documentation_url`; string, optional)
  - `source` (`secondary-dns-(-tsig)-list-tsi-gs.response.200.messages.source`; object, optional)
    - `pointer` (`secondary-dns-(-tsig)-list-tsi-gs.response.200.messages.source.pointer`; string, optional)
- `success` (`secondary-dns-(-tsig)-list-tsi-gs.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`secondary-dns-(-tsig)-list-tsi-gs.response.200.result_info`; object, optional)
  - `count` (`secondary-dns-(-tsig)-list-tsi-gs.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`secondary-dns-(-tsig)-list-tsi-gs.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`secondary-dns-(-tsig)-list-tsi-gs.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`secondary-dns-(-tsig)-list-tsi-gs.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`secondary-dns-(-tsig)-list-tsi-gs.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`secondary-dns-(-tsig)-list-tsi-gs.response.200.result`; array of object, optional)
  - `algo` (`secondary-dns-(-tsig)-list-tsi-gs.response.200.result.algo`; string, required) — TSIG algorithm.
    - example: `"hmac-sha512."`
  - `id` (`secondary-dns-(-tsig)-list-tsi-gs.response.200.result.id`; string, required)
    - example: `"69cd1e104af3e6ed3cb344f263fd0d5a"`
  - `name` (`secondary-dns-(-tsig)-list-tsi-gs.response.200.result.name`; string, required) — TSIG key name.
    - example: `"tsig.customer.cf."`
  - `secret` (`secondary-dns-(-tsig)-list-tsi-gs.response.200.result.secret`; string, required) — TSIG secret.
    - example: `"caf79a7804b04337c9c66ccd7bef9190a1e1679b5dd03d8aa10f7ad45e1a9dab92b417896c15d4d007c7c14194538d2a5d0feffdecc5a7f0e1c570cfa700837c"`

### 4XX

List TSIGs response failure.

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

- `errors` (`secondary-dns-(-tsig)-list-tsi-gs.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`secondary-dns-(-tsig)-list-tsi-gs.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`secondary-dns-(-tsig)-list-tsi-gs.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`secondary-dns-(-tsig)-list-tsi-gs.response.4XX.result`; object, required, nullable)
  - one of `null`
- `result_info` (`secondary-dns-(-tsig)-list-tsi-gs.response.4XX.result_info`; object, optional)
  - `count` (`secondary-dns-(-tsig)-list-tsi-gs.response.4XX.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`secondary-dns-(-tsig)-list-tsi-gs.response.4XX.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`secondary-dns-(-tsig)-list-tsi-gs.response.4XX.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`secondary-dns-(-tsig)-list-tsi-gs.response.4XX.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`secondary-dns-(-tsig)-list-tsi-gs.response.4XX.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`


Source: https://docs.cf-api-docs.workers.dev/api/dns/zone-transfers/tsigs/methods/list/index.md
