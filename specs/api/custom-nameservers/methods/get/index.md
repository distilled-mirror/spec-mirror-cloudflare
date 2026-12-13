---
title: "List account or zone Custom Nameservers"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List account or zone Custom Nameservers

Path: API Reference › Custom Nameservers

`GET /{account_or_zone}/{account_or_zone_id}/custom_ns`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/custom_ns`

List an account or zone's custom nameservers.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_or_zone` (`account-level-custom-nameservers-list-account-custom-nameservers.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `account_or_zone_id` (`account-level-custom-nameservers-list-account-custom-nameservers.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - maxLength: `32` · example: `"372e67954025e0ba6aaa6d586b9e0b59"`

## Code samples

### cf CLI

```cf
cf custom-nameservers get
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/custom_ns \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript (account)

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const customNameserver of client.customNameservers.get({
  account_id: '372e67954025e0ba6aaa6d586b9e0b59',
})) {
  console.log(customNameserver.dns_records);
}
```

### TypeScript (zone)

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const customNameserver = await client.zones.customNameservers.get({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(customNameserver.errors);
```

### Python (account)

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.custom_nameservers.get(
    account_id="372e67954025e0ba6aaa6d586b9e0b59",
)
page = page.result[0]
print(page.dns_records)
```

### Python (zone)

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
custom_nameserver = client.zones.custom_nameservers.get(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(custom_nameserver.errors)
```

### Go (account)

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
  page, err := client.CustomNameservers.Get(context.TODO(), custom_nameservers.CustomNameserverGetParams{
    AccountID: cloudflare.F("372e67954025e0ba6aaa6d586b9e0b59"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Go (zone)

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zones"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  customNameserver, err := client.Zones.CustomNameservers.Get(context.TODO(), zones.CustomNameserverGetParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", customNameserver.Errors)
}

```

## Responses

### 200

List account or zone Custom Nameservers response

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
      "dns_records": [
        {
          "type": "A",
          "value": "1.1.1.1"
        }
      ],
      "ns_name": "ns1.example.com",
      "ns_set": 1,
      "status": "verified",
      "zone_tag": "023e105f4ecef8ad9ca31a8372d0c353"
    }
  ]
}
```

- `errors` (`account-level-custom-nameservers-list-account-custom-nameservers.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`account-level-custom-nameservers-list-account-custom-nameservers.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-level-custom-nameservers-list-account-custom-nameservers.response.200.errors.message`; string, required)
  - `documentation_url` (`account-level-custom-nameservers-list-account-custom-nameservers.response.200.errors.documentation_url`; string, optional)
  - `source` (`account-level-custom-nameservers-list-account-custom-nameservers.response.200.errors.source`; object, optional)
    - `pointer` (`account-level-custom-nameservers-list-account-custom-nameservers.response.200.errors.source.pointer`; string, optional)
- `messages` (`account-level-custom-nameservers-list-account-custom-nameservers.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`account-level-custom-nameservers-list-account-custom-nameservers.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`account-level-custom-nameservers-list-account-custom-nameservers.response.200.messages.message`; string, required)
  - `documentation_url` (`account-level-custom-nameservers-list-account-custom-nameservers.response.200.messages.documentation_url`; string, optional)
  - `source` (`account-level-custom-nameservers-list-account-custom-nameservers.response.200.messages.source`; object, optional)
    - `pointer` (`account-level-custom-nameservers-list-account-custom-nameservers.response.200.messages.source.pointer`; string, optional)
- `success` (`account-level-custom-nameservers-list-account-custom-nameservers.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`account-level-custom-nameservers-list-account-custom-nameservers.response.200.result_info`; object, optional)
  - `count` (`account-level-custom-nameservers-list-account-custom-nameservers.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`account-level-custom-nameservers-list-account-custom-nameservers.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`account-level-custom-nameservers-list-account-custom-nameservers.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`account-level-custom-nameservers-list-account-custom-nameservers.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`account-level-custom-nameservers-list-account-custom-nameservers.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`account-level-custom-nameservers-list-account-custom-nameservers.response.200.result`; array of object, optional)
  - `dns_records` (`account-level-custom-nameservers-list-account-custom-nameservers.response.200.result.dns_records`; array of object, required) — A and AAAA records associated with the nameserver.
    - `type` (`account-level-custom-nameservers-list-account-custom-nameservers.response.200.result.dns_records.type`; string, optional) — DNS record type.
      - one of `"A"`, `"AAAA"` · example: `"A"`
    - `value` (`account-level-custom-nameservers-list-account-custom-nameservers.response.200.result.dns_records.value`; string, optional) — DNS record contents (an IPv4 or IPv6 address).
      - example: `"1.1.1.1"`
  - `ns_name` (`account-level-custom-nameservers-list-account-custom-nameservers.response.200.result.ns_name`; string, required) — The FQDN of the name server.
    - format: `hostname` · example: `"ns1.example.com"`
  - `status` (`account-level-custom-nameservers-list-account-custom-nameservers.response.200.result.status`; string, required, deprecated) — Verification status of the nameserver.
    - one of `"moved"`, `"pending"`, `"verified"` · example: `"verified"`
  - `zone_tag` (`account-level-custom-nameservers-list-account-custom-nameservers.response.200.result.zone_tag`; string, required) — Identifier.
    - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
  - `ns_set` (`account-level-custom-nameservers-list-account-custom-nameservers.response.200.result.ns_set`; number, optional) — The number of the set that this name server belongs to.
    - maximum: `5` · minimum: `1` · default: `1` · example: `1`

### 4XX

List account or zone Custom Nameservers response failure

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

- `errors` (`account-level-custom-nameservers-list-account-custom-nameservers.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`account-level-custom-nameservers-list-account-custom-nameservers.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`account-level-custom-nameservers-list-account-custom-nameservers.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`account-level-custom-nameservers-list-account-custom-nameservers.response.4XX.result`; object, required, nullable)
  - one of `null`
- `result_info` (`account-level-custom-nameservers-list-account-custom-nameservers.response.4XX.result_info`; object, optional)
  - `count` (`account-level-custom-nameservers-list-account-custom-nameservers.response.4XX.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`account-level-custom-nameservers-list-account-custom-nameservers.response.4XX.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`account-level-custom-nameservers-list-account-custom-nameservers.response.4XX.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`account-level-custom-nameservers-list-account-custom-nameservers.response.4XX.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`account-level-custom-nameservers-list-account-custom-nameservers.response.4XX.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`


Source: https://docs.cf-api-docs.workers.dev/api/custom-nameservers/methods/get/index.md
