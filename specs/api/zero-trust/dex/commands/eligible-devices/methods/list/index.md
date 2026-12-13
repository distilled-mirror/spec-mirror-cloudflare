---
title: "List devices eligible for remote captures"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List devices eligible for remote captures

Path: API Reference › Zero Trust › DEX › Commands › Eligible Devices

`GET /accounts/{account_id}/dex/commands/devices`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dex/commands/devices`

List devices with WARP client support for remote captures which have been connected in the last 1 hour.

Accepted token permissions (at least one required): `Cloudflare DEX Write`, `Cloudflare DEX Read`, `Zero Trust Report`, `Zero Trust Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`get-commands-eligible-devices.path.account_id`; string, required) — Unique Cloudflare account ID.
  - maxLength: `32` · example: `"01a7362d577a6c3019a474fd6f485823"`

## Query parameters

- `page` (`get-commands-eligible-devices.query.page`; number, required) — Page number of paginated results.
  - minimum: `1` · default: `1` · example: `1`
- `per_page` (`get-commands-eligible-devices.query.per_page`; number, required) — Number of results per page.
  - maximum: `50` · minimum: `1` · example: `10`
- `search` (`get-commands-eligible-devices.query.search`; string, optional) — Filter devices by name or email.

## Code samples

### cf CLI

```cf
cf zero-trust dex commands eligible-devices list \
    --page <page> \
    --per-page <per-page>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dex/commands/devices \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "page=$PAGE" \
    --url-query "per_page=$PER_PAGE"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const deviceListResponse of client.zeroTrust.dex.commands.devices.list({
  account_id: '01a7362d577a6c3019a474fd6f485823',
  page: 1,
  per_page: 10,
})) {
  console.log(deviceListResponse.devices);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.dex.commands.devices.list(
    account_id="01a7362d577a6c3019a474fd6f485823",
    page=1,
    per_page=10,
)
page = page.result.items[0]
print(page.devices)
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
  page, err := client.ZeroTrust.DEX.Commands.Devices.List(context.TODO(), zero_trust.DEXCommandDeviceListParams{
    AccountID: cloudflare.F("01a7362d577a6c3019a474fd6f485823"),
    Page: cloudflare.F(1.000000),
    PerPage: cloudflare.F(10.000000),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

List of eligible devices.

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
    "devices": [
      {
        "deviceId": "string",
        "deviceName": "string",
        "eligible": true,
        "ineligibleReason": "string",
        "personEmail": "string",
        "platform": "windows",
        "registrationId": "string",
        "status": "connected",
        "timestamp": "2023-10-11 00:00:00+00",
        "version": "1.0.0"
      }
    ]
  }
}
```

- `errors` (`get-commands-eligible-devices.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`get-commands-eligible-devices.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-commands-eligible-devices.response.200.errors.message`; string, required)
  - `documentation_url` (`get-commands-eligible-devices.response.200.errors.documentation_url`; string, optional)
  - `source` (`get-commands-eligible-devices.response.200.errors.source`; object, optional)
    - `pointer` (`get-commands-eligible-devices.response.200.errors.source.pointer`; string, optional)
- `messages` (`get-commands-eligible-devices.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`get-commands-eligible-devices.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-commands-eligible-devices.response.200.messages.message`; string, required)
  - `documentation_url` (`get-commands-eligible-devices.response.200.messages.documentation_url`; string, optional)
  - `source` (`get-commands-eligible-devices.response.200.messages.source`; object, optional)
    - `pointer` (`get-commands-eligible-devices.response.200.messages.source.pointer`; string, optional)
- `success` (`get-commands-eligible-devices.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`get-commands-eligible-devices.response.200.result_info`; object, optional)
  - `count` (`get-commands-eligible-devices.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`get-commands-eligible-devices.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`get-commands-eligible-devices.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`get-commands-eligible-devices.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`get-commands-eligible-devices.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`get-commands-eligible-devices.response.200.result`; object, optional)
  - `devices` (`get-commands-eligible-devices.response.200.result.devices`; array of object, optional) — List of eligible devices
    - `deviceId` (`get-commands-eligible-devices.response.200.result.devices.deviceId`; string, optional) — Device identifier (UUID v4)
    - `deviceName` (`get-commands-eligible-devices.response.200.result.devices.deviceName`; string, optional) — Device identifier (human readable)
    - `eligible` (`get-commands-eligible-devices.response.200.result.devices.eligible`; boolean, optional) — Whether the device is eligible for remote captures
    - `ineligibleReason` (`get-commands-eligible-devices.response.200.result.devices.ineligibleReason`; string, optional) — If the device is not eligible, the reason why.
    - `personEmail` (`get-commands-eligible-devices.response.200.result.devices.personEmail`; string, optional) — User contact email address
    - `platform` (`get-commands-eligible-devices.response.200.result.devices.platform`; string, optional) — Operating system.
      - example: `"windows"`
    - `registrationId` (`get-commands-eligible-devices.response.200.result.devices.registrationId`; string, optional) — Device registration identifier (UUID v4). On multi-user devices, this uniquely identifies a user's registration on the device.
    - `status` (`get-commands-eligible-devices.response.200.result.devices.status`; string, optional) — Network status.
      - example: `"connected"`
    - `timestamp` (`get-commands-eligible-devices.response.200.result.devices.timestamp`; string, optional)
      - example: `"2023-10-11 00:00:00+00"`
    - `version` (`get-commands-eligible-devices.response.200.result.devices.version`; string, optional) — WARP client version.
      - example: `"1.0.0"`

### 4XX

List eligible devices failure response.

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

- `errors` (`get-commands-eligible-devices.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`get-commands-eligible-devices.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`get-commands-eligible-devices.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`get-commands-eligible-devices.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dex/commands/eligible-devices/methods/list/index.md
