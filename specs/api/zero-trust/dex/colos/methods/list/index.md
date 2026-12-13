---
title: "List Cloudflare colos"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Cloudflare colos

Path: API Reference › Zero Trust › DEX › Colos

`GET /accounts/{account_id}/dex/colos`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dex/colos`

List Cloudflare colos that account's devices were connected to during a time period, sorted by usage starting from the most used colo. Colos without traffic are also returned and sorted alphabetically.

Accepted token permissions (at least one required): `Cloudflare DEX Write`, `Cloudflare DEX Read`, `Zero Trust Report`, `Zero Trust Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`
- `user_service_key`, apiKey, in header, header `X-Auth-User-Service-Key`

## Path parameters

- `account_id` (`dex-endpoints-list-colos.path.account_id`; string, required) — Unique Cloudflare account ID.
  - maxLength: `32` · example: `"01a7362d577a6c3019a474fd6f485823"`

## Query parameters

- `from` (`dex-endpoints-list-colos.query.from`; string, required) — Start time for connection period in ISO (RFC3339 - ISO 8601) format.
  - example: `"2023-08-20T20:45:00Z"`
- `to` (`dex-endpoints-list-colos.query.to`; string, required) — End time for connection period in ISO (RFC3339 - ISO 8601) format.
  - example: `"2023-08-24T20:45:00Z"`
- `sortBy` (`dex-endpoints-list-colos.query.sortBy`; string, optional) — Type of usage that colos should be sorted by. If unspecified, returns all Cloudflare colos sorted alphabetically.
  - one of `"fleet-status-usage"`, `"application-tests-usage"`

## Code samples

### cf CLI

```cf
cf zero-trust dex colos list \
    --from <from> \
    --to <to>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dex/colos \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "from=$FROM" \
    --url-query "to=$TO"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const coloListResponse of client.zeroTrust.dex.colos.list({
  account_id: '01a7362d577a6c3019a474fd6f485823',
  from: '2023-08-20T20:45:00Z',
  to: '2023-08-24T20:45:00Z',
})) {
  console.log(coloListResponse.airportCode);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.dex.colos.list(
    account_id="01a7362d577a6c3019a474fd6f485823",
    from_="2023-08-20T20:45:00Z",
    to="2023-08-24T20:45:00Z",
)
page = page.result[0]
print(page.airport_code)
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
  page, err := client.ZeroTrust.DEX.Colos.List(context.TODO(), zero_trust.DEXColoListParams{
    AccountID: cloudflare.F("01a7362d577a6c3019a474fd6f485823"),
    From: cloudflare.F("2023-08-20T20:45:00Z"),
    To: cloudflare.F("2023-08-24T20:45:00Z"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

List colos response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "airportCode": "SFO",
      "city": "San Francisco",
      "countryCode": "US"
    }
  ]
}
```

- `errors` (`dex-endpoints-list-colos.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dex-endpoints-list-colos.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dex-endpoints-list-colos.response.200.errors.message`; string, required)
  - `documentation_url` (`dex-endpoints-list-colos.response.200.errors.documentation_url`; string, optional)
  - `source` (`dex-endpoints-list-colos.response.200.errors.source`; object, optional)
    - `pointer` (`dex-endpoints-list-colos.response.200.errors.source.pointer`; string, optional)
- `messages` (`dex-endpoints-list-colos.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dex-endpoints-list-colos.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dex-endpoints-list-colos.response.200.messages.message`; string, required)
  - `documentation_url` (`dex-endpoints-list-colos.response.200.messages.documentation_url`; string, optional)
  - `source` (`dex-endpoints-list-colos.response.200.messages.source`; object, optional)
    - `pointer` (`dex-endpoints-list-colos.response.200.messages.source.pointer`; string, optional)
- `success` (`dex-endpoints-list-colos.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dex-endpoints-list-colos.response.200.result`; array of object, optional) — array of colos.
  - `airportCode` (`dex-endpoints-list-colos.response.200.result.airportCode`; string, required) — Airport code
    - example: `"SFO"`
  - `city` (`dex-endpoints-list-colos.response.200.result.city`; string, required) — City
    - example: `"San Francisco"`
  - `countryCode` (`dex-endpoints-list-colos.response.200.result.countryCode`; string, required) — Country code
    - example: `"US"`

### 4XX

List colos failure response.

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

- `errors` (`dex-endpoints-list-colos.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dex-endpoints-list-colos.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dex-endpoints-list-colos.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dex-endpoints-list-colos.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dex/colos/methods/list/index.md
