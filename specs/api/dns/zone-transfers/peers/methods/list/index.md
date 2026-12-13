---
title: "List Peers"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Peers

Path: API Reference › DNS › Zone Transfers › Peers

`GET /accounts/{account_id}/secondary_dns/peers`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/secondary_dns/peers`

List Peers.

Accepted token permissions (at least one required): `Account Settings Write`, `Account Settings Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`secondary-dns-(-peer)-list-peers.path.account_id`; string, required)
  - example: `"01a7362d577a6c3019a474fd6f485823"`

## Code samples

### cf CLI

```cf
cf dns zone-transfers peers list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/secondary_dns/peers \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const peer of client.dns.zoneTransfers.peers.list({
  account_id: '01a7362d577a6c3019a474fd6f485823',
})) {
  console.log(peer.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.dns.zone_transfers.peers.list(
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
  page, err := client.DNS.ZoneTransfers.Peers.List(context.TODO(), dns.ZoneTransferPeerListParams{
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
data "cloudflare_dns_zone_transfers_peers" "example_dns_zone_transfers_peers" {
  account_id = "01a7362d577a6c3019a474fd6f485823"
}
```

## Responses

### 200

List Peers response.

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
      "ip": "192.0.2.53",
      "ixfr_enable": false,
      "name": "my-peer-1",
      "port": 53,
      "tsig_id": "69cd1e104af3e6ed3cb344f263fd0d5a"
    }
  ]
}
```

- `errors` (`secondary-dns-(-peer)-list-peers.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`secondary-dns-(-peer)-list-peers.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`secondary-dns-(-peer)-list-peers.response.200.errors.message`; string, required)
  - `documentation_url` (`secondary-dns-(-peer)-list-peers.response.200.errors.documentation_url`; string, optional)
  - `source` (`secondary-dns-(-peer)-list-peers.response.200.errors.source`; object, optional)
    - `pointer` (`secondary-dns-(-peer)-list-peers.response.200.errors.source.pointer`; string, optional)
- `messages` (`secondary-dns-(-peer)-list-peers.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`secondary-dns-(-peer)-list-peers.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`secondary-dns-(-peer)-list-peers.response.200.messages.message`; string, required)
  - `documentation_url` (`secondary-dns-(-peer)-list-peers.response.200.messages.documentation_url`; string, optional)
  - `source` (`secondary-dns-(-peer)-list-peers.response.200.messages.source`; object, optional)
    - `pointer` (`secondary-dns-(-peer)-list-peers.response.200.messages.source.pointer`; string, optional)
- `success` (`secondary-dns-(-peer)-list-peers.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`secondary-dns-(-peer)-list-peers.response.200.result_info`; object, optional)
  - `count` (`secondary-dns-(-peer)-list-peers.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`secondary-dns-(-peer)-list-peers.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`secondary-dns-(-peer)-list-peers.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`secondary-dns-(-peer)-list-peers.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`secondary-dns-(-peer)-list-peers.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`secondary-dns-(-peer)-list-peers.response.200.result`; array of object, optional)
  - `id` (`secondary-dns-(-peer)-list-peers.response.200.result.id`; string, required)
    - example: `"23ff594956f20c2a721606e94745a8aa"`
  - `name` (`secondary-dns-(-peer)-list-peers.response.200.result.name`; string, required) — The name of the peer.
    - example: `"my-peer-1"`
  - `ip` (`secondary-dns-(-peer)-list-peers.response.200.result.ip`; string, optional) — IPv4/IPv6 address of primary or secondary nameserver, depending on what zone this peer is linked to. For primary zones this IP defines the IP of the secondary nameserver Cloudflare will NOTIFY upon zone changes. For secondary zones this IP defines the IP of the primary nameserver Cloudflare will send AXFR/IXFR requests to.
    - example: `"192.0.2.53"`
  - `ixfr_enable` (`secondary-dns-(-peer)-list-peers.response.200.result.ixfr_enable`; boolean, optional) — Enable IXFR transfer protocol, default is AXFR. Only applicable to secondary zones.
    - example: `false`
  - `port` (`secondary-dns-(-peer)-list-peers.response.200.result.port`; number, optional) — DNS port of primary or secondary nameserver, depending on what zone this peer is linked to.
    - example: `53`
  - `tsig_id` (`secondary-dns-(-peer)-list-peers.response.200.result.tsig_id`; string, optional) — TSIG authentication will be used for zone transfer if configured.
    - example: `"69cd1e104af3e6ed3cb344f263fd0d5a"`

### 4XX

List Peers response failure.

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

- `errors` (`secondary-dns-(-peer)-list-peers.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`secondary-dns-(-peer)-list-peers.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`secondary-dns-(-peer)-list-peers.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`secondary-dns-(-peer)-list-peers.response.4XX.result`; object, required, nullable)
  - one of `null`
- `result_info` (`secondary-dns-(-peer)-list-peers.response.4XX.result_info`; object, optional)
  - `count` (`secondary-dns-(-peer)-list-peers.response.4XX.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`secondary-dns-(-peer)-list-peers.response.4XX.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`secondary-dns-(-peer)-list-peers.response.4XX.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`secondary-dns-(-peer)-list-peers.response.4XX.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`secondary-dns-(-peer)-list-peers.response.4XX.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`


Source: https://docs.cf-api-docs.workers.dev/api/dns/zone-transfers/peers/methods/list/index.md
