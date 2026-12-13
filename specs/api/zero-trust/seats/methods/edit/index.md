---
title: "Update a user seat"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a user seat

Path: API Reference › Zero Trust › Seats

`PATCH /accounts/{account_id}/access/seats`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/access/seats`

Removes a user from a Zero Trust seat when both `access_seat` and `gateway_seat` are set to false.

Accepted token permissions (at least one required): `Access: Users Write`, `Zero Trust: Seats Write`, `Zero Trust Write`, `Access: Organizations, Identity Providers, and Groups Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`zero-trust-seats-update-a-user-seat.path.account_id`; string, required) — Identifier.
  - maxLength: `32`

## Request body

_Required._

- `access_seat` (`zero-trust-seats-update-a-user-seat.access_seat`; boolean, required) — True if the seat is part of Access.
  - example: `false`
- `gateway_seat` (`zero-trust-seats-update-a-user-seat.gateway_seat`; boolean, required) — True if the seat is part of Gateway.
  - example: `false`
- `seat_uid` (`zero-trust-seats-update-a-user-seat.seat_uid`; string, required) — The unique API identifier for the Zero Trust seat.
  - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`

## Example request

```json
[
  {
    "access_seat": false,
    "gateway_seat": false,
    "seat_uid": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
  }
]
```

## Code samples

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/access/seats \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '[{"access_seat":false,"gateway_seat":false,"seat_uid":"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"}]'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const seat of client.zeroTrust.seats.edit({
  account_id: '699d98642c564d2e855e9661899b7252',
  body: [
    {
      access_seat: false,
      gateway_seat: false,
      seat_uid: 'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
    },
  ],
})) {
  console.log(seat.seat_uid);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.seats.edit(
    account_id="699d98642c564d2e855e9661899b7252",
    body=[{
        "access_seat": False,
        "gateway_seat": False,
        "seat_uid": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    }],
)
page = page.result[0]
print(page.seat_uid)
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
  page, err := client.ZeroTrust.Seats.Edit(context.TODO(), zero_trust.SeatEditParams{
    AccountID: cloudflare.F("699d98642c564d2e855e9661899b7252"),
    Body: []zero_trust.SeatEditParamsBody{zero_trust.SeatEditParamsBody{
      AccessSeat: cloudflare.F(false),
      GatewaySeat: cloudflare.F(false),
      SeatUID: cloudflare.F("f174e90a-fafe-4643-bbbc-4a0ed4fc8415"),
    }},
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Update a user seat response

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
      "access_seat": false,
      "created_at": "2014-01-01T05:20:00.12345Z",
      "gateway_seat": false,
      "seat_uid": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
      "updated_at": "2014-01-01T05:20:00.12345Z"
    }
  ]
}
```

- `errors` (`zero-trust-seats-update-a-user-seat.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-seats-update-a-user-seat.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-seats-update-a-user-seat.response.200.errors.message`; string, required)
  - `documentation_url` (`zero-trust-seats-update-a-user-seat.response.200.errors.documentation_url`; string, optional)
  - `source` (`zero-trust-seats-update-a-user-seat.response.200.errors.source`; object, optional)
    - `pointer` (`zero-trust-seats-update-a-user-seat.response.200.errors.source.pointer`; string, optional)
- `messages` (`zero-trust-seats-update-a-user-seat.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-seats-update-a-user-seat.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-seats-update-a-user-seat.response.200.messages.message`; string, required)
  - `documentation_url` (`zero-trust-seats-update-a-user-seat.response.200.messages.documentation_url`; string, optional)
  - `source` (`zero-trust-seats-update-a-user-seat.response.200.messages.source`; object, optional)
    - `pointer` (`zero-trust-seats-update-a-user-seat.response.200.messages.source.pointer`; string, optional)
- `success` (`zero-trust-seats-update-a-user-seat.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`zero-trust-seats-update-a-user-seat.response.200.result_info`; object, optional)
  - `count` (`zero-trust-seats-update-a-user-seat.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`zero-trust-seats-update-a-user-seat.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`zero-trust-seats-update-a-user-seat.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`zero-trust-seats-update-a-user-seat.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`zero-trust-seats-update-a-user-seat.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`zero-trust-seats-update-a-user-seat.response.200.result`; array of object, optional)
  - `access_seat` (`zero-trust-seats-update-a-user-seat.response.200.result.access_seat`; boolean, optional) — True if the seat is part of Access.
    - example: `false`
  - `created_at` (`zero-trust-seats-update-a-user-seat.response.200.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `gateway_seat` (`zero-trust-seats-update-a-user-seat.response.200.result.gateway_seat`; boolean, optional) — True if the seat is part of Gateway.
    - example: `false`
  - `seat_uid` (`zero-trust-seats-update-a-user-seat.response.200.result.seat_uid`; string, optional) — The unique API identifier for the Zero Trust seat.
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
  - `updated_at` (`zero-trust-seats-update-a-user-seat.response.200.result.updated_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`

### 4XX

Update a user seat response failure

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

- `errors` (`zero-trust-seats-update-a-user-seat.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-seats-update-a-user-seat.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`zero-trust-seats-update-a-user-seat.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-seats-update-a-user-seat.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/seats/methods/edit/index.md
