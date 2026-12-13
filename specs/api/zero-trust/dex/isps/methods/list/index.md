---
title: "List device ISPs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List device ISPs

Path: API Reference › Zero Trust › DEX › ISPs

`GET /accounts/{account_id}/dex/devices/{device_id}/isps`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dex/devices/{device_id}/isps`

List ISP information observed for a specific device during traceroute tests.

Accepted token permissions (at least one required): `Cloudflare DEX Write`, `Cloudflare DEX Read`, `Zero Trust Report`, `Zero Trust Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`dex-endpoints-list-device-isps.path.account_id`; string, required) — Unique Cloudflare account ID.
  - maxLength: `32` · example: `"01a7362d577a6c3019a474fd6f485823"`
- `device_id` (`dex-endpoints-list-device-isps.path.device_id`; string, required) — Device-specific ID, given as UUID.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Query parameters

- `per_page` (`dex-endpoints-list-device-isps.query.per_page`; integer, required) — Number of items per page
  - maximum: `50` · minimum: `1` · example: `10`
- `page` (`dex-endpoints-list-device-isps.query.page`; integer, optional) — Page number of paginated results. Mutually exclusive with cursor.
  - minimum: `1` · default: `1` · example: `1`
- `cursor` (`dex-endpoints-list-device-isps.query.cursor`; string, optional) — Cursor for cursor-based pagination. Mutually exclusive with page.
- `sort_by` (`dex-endpoints-list-device-isps.query.sort_by`; string, optional) — The field to sort results by.
  - one of `"time_start"` · default: `"time_start"`
- `sort_order` (`dex-endpoints-list-device-isps.query.sort_order`; string, optional) — The order to sort results.
  - one of `"ASC"`, `"DESC"` · default: `"DESC"`
- `from` (`dex-endpoints-list-device-isps.query.from`; string, optional) — Start time for the query in ISO 8601 format.
  - format: `date-time`
- `to` (`dex-endpoints-list-device-isps.query.to`; string, optional) — End time for the query in ISO 8601 format.
  - format: `date-time`

## Code samples

### cf CLI

```cf
cf zero-trust dex isps list \
    --device-id <device-id> \
    --per-page <per-page>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dex/devices/$DEVICE_ID/isps \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "per_page=$PER_PAGE"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const isps of client.zeroTrust.dex.devices.isps.list(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { account_id: '01a7362d577a6c3019a474fd6f485823', per_page: 10 },
)) {
  console.log(isps.isps);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.dex.devices.isps.list(
    device_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    account_id="01a7362d577a6c3019a474fd6f485823",
    per_page=10,
)
page = page.result.items[0]
print(page.isps)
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
  page, err := client.ZeroTrust.DEX.Devices.ISPs.List(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zero_trust.DEXDeviceISPListParams{
      AccountID: cloudflare.F("01a7362d577a6c3019a474fd6f485823"),
      PerPage: cloudflare.F(int64(10)),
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

List of ISPs observed for the device.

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
  "result": {
    "isps": [
      {
        "ip": {
          "address": "203.0.113.1",
          "asn": 13335,
          "aso": "CLOUDFLARENET",
          "location": {
            "city": "San Francisco",
            "country_iso": "US",
            "state_iso": "CA",
            "zip": "94107"
          },
          "name": "isp-gateway.example.com",
          "netmask": "255.255.255.0",
          "version": 1
        },
        "test_id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
        "test_result_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
        "time_start": "2024-06-01T12:00:00Z"
      }
    ]
  }
}
```

- `errors` (`dex-endpoints-list-device-isps.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dex-endpoints-list-device-isps.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dex-endpoints-list-device-isps.response.200.errors.message`; string, required)
  - `documentation_url` (`dex-endpoints-list-device-isps.response.200.errors.documentation_url`; string, optional)
  - `source` (`dex-endpoints-list-device-isps.response.200.errors.source`; object, optional)
    - `pointer` (`dex-endpoints-list-device-isps.response.200.errors.source.pointer`; string, optional)
- `messages` (`dex-endpoints-list-device-isps.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dex-endpoints-list-device-isps.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dex-endpoints-list-device-isps.response.200.messages.message`; string, required)
  - `documentation_url` (`dex-endpoints-list-device-isps.response.200.messages.documentation_url`; string, optional)
  - `source` (`dex-endpoints-list-device-isps.response.200.messages.source`; object, optional)
    - `pointer` (`dex-endpoints-list-device-isps.response.200.messages.source.pointer`; string, optional)
- `success` (`dex-endpoints-list-device-isps.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`dex-endpoints-list-device-isps.response.200.result_info`; object, optional)
  - `count` (`dex-endpoints-list-device-isps.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`dex-endpoints-list-device-isps.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`dex-endpoints-list-device-isps.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`dex-endpoints-list-device-isps.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`dex-endpoints-list-device-isps.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`dex-endpoints-list-device-isps.response.200.result`; object, optional)
  - `isps` (`dex-endpoints-list-device-isps.response.200.result.isps`; array of object, required)
    - `test_id` (`dex-endpoints-list-device-isps.response.200.result.isps.test_id`; string, required) — The test that generated this result.
      - example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
    - `test_result_id` (`dex-endpoints-list-device-isps.response.200.result.isps.test_result_id`; string, required) — The specific test result.
      - example: `"a1b2c3d4-e5f6-7890-abcd-ef1234567890"`
    - `time_start` (`dex-endpoints-list-device-isps.response.200.result.isps.time_start`; string, required) — Timestamp of when the ISP was observed.
      - format: `date-time` · example: `"2024-06-01T12:00:00Z"`
    - `ip` (`dex-endpoints-list-device-isps.response.200.result.isps.ip`; object, optional) — IP address information for the ISP hop. Fields marked as PII-gated (`name`, `address`, `netmask`, and all `location` sub-fields) will be returned as the literal string `"REDACTED"` for callers that do not have the PII permission. `asn`, `aso`, and `version` are always returned regardless of PII access.
      - `address` (`dex-endpoints-list-device-isps.response.200.result.isps.ip.address`; string, optional) — IP address. Returned as `"REDACTED"` without PII permission.
        - example: `"203.0.113.1"`
      - `asn` (`dex-endpoints-list-device-isps.response.200.result.isps.ip.asn`; integer, optional) — Autonomous System Number.
        - example: `13335`
      - `aso` (`dex-endpoints-list-device-isps.response.200.result.isps.ip.aso`; string, optional) — Autonomous System Organization name.
        - example: `"CLOUDFLARENET"`
      - `location` (`dex-endpoints-list-device-isps.response.200.result.isps.ip.location`; object, optional) — Geographic location information. All fields are returned as the literal string `"REDACTED"` for callers that do not have the PII permission.
        - `city` (`dex-endpoints-list-device-isps.response.200.result.isps.ip.location.city`; string, optional) — City name. Returned as `"REDACTED"` without PII permission.
          - example: `"San Francisco"`
        - `country_iso` (`dex-endpoints-list-device-isps.response.200.result.isps.ip.location.country_iso`; string, optional) — Country ISO code. Returned as `"REDACTED"` without PII permission.
          - example: `"US"`
        - `state_iso` (`dex-endpoints-list-device-isps.response.200.result.isps.ip.location.state_iso`; string, optional) — State/province ISO code. Returned as `"REDACTED"` without PII permission.
          - example: `"CA"`
        - `zip` (`dex-endpoints-list-device-isps.response.200.result.isps.ip.location.zip`; string, optional) — ZIP/postal code. Returned as `"REDACTED"` without PII permission.
          - example: `"94107"`
      - `name` (`dex-endpoints-list-device-isps.response.200.result.isps.ip.name`; string, optional) — Named IP address (reverse DNS hostname when available). Returned as `"REDACTED"` without PII permission.
        - example: `"isp-gateway.example.com"`
      - `netmask` (`dex-endpoints-list-device-isps.response.200.result.isps.ip.netmask`; string, optional) — Network mask. Returned as `"REDACTED"` without PII permission.
        - example: `"255.255.255.0"`
      - `version` (`dex-endpoints-list-device-isps.response.200.result.isps.ip.version`; integer, optional) — IP version (`1` for IPv4, `2` for IPv6, `0` if unknown).
        - example: `1`

### 4XX

List device ISPs failure response.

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

- `errors` (`dex-endpoints-list-device-isps.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dex-endpoints-list-device-isps.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dex-endpoints-list-device-isps.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dex-endpoints-list-device-isps.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dex/isps/methods/list/index.md
