---
title: "List account commands"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List account commands

Path: API Reference › Zero Trust › DEX › Commands

`GET /accounts/{account_id}/dex/commands`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dex/commands`

Retrieves a paginated list of commands issued to devices under the specified account, optionally filtered by time range, device, or other parameters

Accepted token permissions (at least one required): `Cloudflare DEX Write`, `Cloudflare DEX Read`, `Zero Trust Report`, `Zero Trust Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`get-commands.path.account_id`; string, required) — Unique Cloudflare account ID.
  - maxLength: `32` · example: `"01a7362d577a6c3019a474fd6f485823"`

## Query parameters

- `page` (`get-commands.query.page`; number, required) — Page number of paginated results.
  - minimum: `1` · default: `1` · example: `1`
- `per_page` (`get-commands.query.per_page`; number, required) — Number of results per page.
  - maximum: `50` · minimum: `1` · example: `10`
- `from` (`get-commands.query.from`; string, optional) — Start time for the query in ISO (RFC3339 - ISO 8601) format.
  - format: `date-time` · example: `"2023-08-20T20:45:00Z"`
- `to` (`get-commands.query.to`; string, optional) — End time for the query in ISO (RFC3339 - ISO 8601) format.
  - format: `date-time` · example: `"2023-08-24T20:45:00Z"`
- `device_id` (`get-commands.query.device_id`; string, optional) — Unique identifier for a device.
- `user_email` (`get-commands.query.user_email`; string, optional) — Email tied to the device.
- `command_type` (`get-commands.query.command_type`; string, optional) — Optionally filter executed commands by command type.
  - one of `"pcap"`, `"speed-test"`, `"warp-diag"`
- `status` (`get-commands.query.status`; string, optional) — Optionally filter executed commands by status.
  - one of `"PENDING_EXEC"`, `"PENDING_UPLOAD"`, `"SUCCESS"`, `"FAILED"`

## Code samples

### cf CLI

```cf
cf zero-trust dex commands list \
    --page <page> \
    --per-page <per-page>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dex/commands \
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
for await (const commandListResponse of client.zeroTrust.dex.commands.list({
  account_id: '01a7362d577a6c3019a474fd6f485823',
  page: 1,
  per_page: 10,
})) {
  console.log(commandListResponse.commands);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.dex.commands.list(
    account_id="01a7362d577a6c3019a474fd6f485823",
    page=1,
    per_page=10,
)
page = page.result.items[0]
print(page.commands)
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
  page, err := client.ZeroTrust.DEX.Commands.List(context.TODO(), zero_trust.DEXCommandListParams{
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

Get commands response.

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
    "commands": [
      {
        "completed_date": "2019-08-24T14:15:22Z",
        "created_date": "2019-08-24T14:15:22Z",
        "device_id": "string",
        "filename": "string",
        "id": "string",
        "registration_id": "string",
        "status": "string",
        "type": "string",
        "user_email": "string"
      }
    ]
  }
}
```

- `errors` (`get-commands.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`get-commands.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-commands.response.200.errors.message`; string, required)
  - `documentation_url` (`get-commands.response.200.errors.documentation_url`; string, optional)
  - `source` (`get-commands.response.200.errors.source`; object, optional)
    - `pointer` (`get-commands.response.200.errors.source.pointer`; string, optional)
- `messages` (`get-commands.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`get-commands.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`get-commands.response.200.messages.message`; string, required)
  - `documentation_url` (`get-commands.response.200.messages.documentation_url`; string, optional)
  - `source` (`get-commands.response.200.messages.source`; object, optional)
    - `pointer` (`get-commands.response.200.messages.source.pointer`; string, optional)
- `success` (`get-commands.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`get-commands.response.200.result_info`; object, optional)
  - `count` (`get-commands.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`get-commands.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`get-commands.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`get-commands.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`get-commands.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`get-commands.response.200.result`; object, optional)
  - `commands` (`get-commands.response.200.result.commands`; array of object, optional)
    - `completed_date` (`get-commands.response.200.result.commands.completed_date`; string, optional, nullable)
      - format: `date-time`
    - `created_date` (`get-commands.response.200.result.commands.created_date`; string, optional)
      - format: `date-time`
    - `device_id` (`get-commands.response.200.result.commands.device_id`; string, optional)
    - `filename` (`get-commands.response.200.result.commands.filename`; string, optional, nullable)
    - `id` (`get-commands.response.200.result.commands.id`; string, optional)
    - `registration_id` (`get-commands.response.200.result.commands.registration_id`; string, optional) — Unique identifier for the device registration
    - `status` (`get-commands.response.200.result.commands.status`; string, optional)
    - `type` (`get-commands.response.200.result.commands.type`; string, optional)
    - `user_email` (`get-commands.response.200.result.commands.user_email`; string, optional)

### 4XX

Get commands failure response.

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

- `errors` (`get-commands.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`get-commands.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`get-commands.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`get-commands.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dex/commands/methods/list/index.md
