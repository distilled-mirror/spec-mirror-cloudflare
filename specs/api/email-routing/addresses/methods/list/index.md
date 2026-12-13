---
title: "List destination addresses"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List destination addresses

Path: API Reference › Email Routing › Addresses

`GET /accounts/{account_id}/email/routing/addresses`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email/routing/addresses`

Lists destination addresses configured for Email Routing in an account.

Accepted token permissions (at least one required): `Email Routing Addresses Write`, `Email Routing Addresses Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email-routing-destination-addresses-list-destination-addresses.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `page` (`email-routing-destination-addresses-list-destination-addresses.query.page`; number, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `per_page` (`email-routing-destination-addresses-list-destination-addresses.query.per_page`; number, optional) — Maximum number of results per page.
  - maximum: `50` · minimum: `5` · default: `20`
- `direction` (`email-routing-destination-addresses-list-destination-addresses.query.direction`; string, optional) — Sorts results in an ascending or descending order.
  - one of `"asc"`, `"desc"` · default: `"asc"` · example: `"asc"`
- `verified` (`email-routing-destination-addresses-list-destination-addresses.query.verified`; boolean, optional) — Filter by verified destination addresses.
  - one of `true`, `false` · default: `true` · example: `true`

## Code samples

### cf CLI

```cf
cf email-routing addresses list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email/routing/addresses \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const address of client.emailRouting.addresses.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(address.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.email_routing.addresses.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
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
  "github.com/cloudflare/cloudflare-go/email_routing"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.EmailRouting.Addresses.List(context.TODO(), email_routing.AddressListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_email_routing_address" "example_email_routing_address" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  destination_address_identifier = "ea95132c15732412d22c1476fa83f27a"
}

data "cloudflare_email_routing_addresses" "example_email_routing_addresses" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

List destination addresses response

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
    "total_count": 1,
    "total_pages": 100
  },
  "result": [
    {
      "created": "2014-01-02T02:20:00Z",
      "email": "user@example.com",
      "id": "ea95132c15732412d22c1476fa83f27a",
      "modified": "2014-01-02T02:20:00Z",
      "tag": "ea95132c15732412d22c1476fa83f27a",
      "verified": "2014-01-02T02:20:00Z"
    }
  ]
}
```

- `errors` (`email-routing-destination-addresses-list-destination-addresses.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email-routing-destination-addresses-list-destination-addresses.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email-routing-destination-addresses-list-destination-addresses.response.200.errors.message`; string, required)
  - `documentation_url` (`email-routing-destination-addresses-list-destination-addresses.response.200.errors.documentation_url`; string, optional)
  - `source` (`email-routing-destination-addresses-list-destination-addresses.response.200.errors.source`; object, optional)
    - `pointer` (`email-routing-destination-addresses-list-destination-addresses.response.200.errors.source.pointer`; string, optional)
- `messages` (`email-routing-destination-addresses-list-destination-addresses.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email-routing-destination-addresses-list-destination-addresses.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email-routing-destination-addresses-list-destination-addresses.response.200.messages.message`; string, required)
  - `documentation_url` (`email-routing-destination-addresses-list-destination-addresses.response.200.messages.documentation_url`; string, optional)
  - `source` (`email-routing-destination-addresses-list-destination-addresses.response.200.messages.source`; object, optional)
    - `pointer` (`email-routing-destination-addresses-list-destination-addresses.response.200.messages.source.pointer`; string, optional)
- `success` (`email-routing-destination-addresses-list-destination-addresses.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`email-routing-destination-addresses-list-destination-addresses.response.200.result_info`; object, optional)
  - `count` (`email-routing-destination-addresses-list-destination-addresses.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`email-routing-destination-addresses-list-destination-addresses.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`email-routing-destination-addresses-list-destination-addresses.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`email-routing-destination-addresses-list-destination-addresses.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `1`
- `result` (`email-routing-destination-addresses-list-destination-addresses.response.200.result`; array of object, optional)
  - `created` (`email-routing-destination-addresses-list-destination-addresses.response.200.result.created`; string, optional) — The date and time the destination address has been created.
    - format: `date-time` · example: `"2014-01-02T02:20:00Z"`
  - `email` (`email-routing-destination-addresses-list-destination-addresses.response.200.result.email`; string, optional) — The contact email address of the user.
    - maxLength: `90` · example: `"user@example.com"`
  - `id` (`email-routing-destination-addresses-list-destination-addresses.response.200.result.id`; string, optional) — Destination address identifier.
    - maxLength: `32` · example: `"ea95132c15732412d22c1476fa83f27a"`
  - `modified` (`email-routing-destination-addresses-list-destination-addresses.response.200.result.modified`; string, optional) — The date and time the destination address was last modified.
    - format: `date-time` · example: `"2014-01-02T02:20:00Z"`
  - `tag` (`email-routing-destination-addresses-list-destination-addresses.response.200.result.tag`; string, optional, deprecated) — Destination address tag. (Deprecated, replaced by destination address identifier)
    - maxLength: `32` · example: `"ea95132c15732412d22c1476fa83f27a"`
  - `verified` (`email-routing-destination-addresses-list-destination-addresses.response.200.result.verified`; string, optional) — The date and time the destination address has been verified. Null means not verified yet.
    - format: `date-time` · example: `"2014-01-02T02:20:00Z"`

### 403

Authentication error or missing email routing address list permission.


Source: https://docs.cf-api-docs.workers.dev/api/email-routing/addresses/methods/list/index.md
