---
title: "Update destination address"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update destination address

Path: API Reference › Email Routing › Addresses

`PATCH /accounts/{account_id}/email/routing/addresses/{destination_address_identifier}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email/routing/addresses/{destination_address_identifier}`

Updates the status of a specific destination address.

Accepted token permissions (at least one required): `Email Routing Addresses Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `destination_address_identifier` (`email-routing-destination-addresses-update-destination-address.path.destination_address_identifier`; string, required) — Destination address identifier.
  - maxLength: `32` · example: `"ea95132c15732412d22c1476fa83f27a"`
- `account_id` (`email-routing-destination-addresses-update-destination-address.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `status` (`email-routing-destination-addresses-update-destination-address.status`; string, required) — Destination address status. Non-admin callers may only set verified addresses back to unverified; setting to verified requires admin privileges.
  - one of `"unverified"`, `"verified"` · example: `"verified"`

## Example request

```json
{
  "status": "verified"
}
```

## Code samples

### cf CLI

```cf
cf email-routing addresses edit <destination-address-identifier> \
    --status <status>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email/routing/addresses/$DESTINATION_ADDRESS_IDENTIFIER \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"status":"verified"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const address = await client.emailRouting.addresses.edit('ea95132c15732412d22c1476fa83f27a', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  status: 'verified',
});

console.log(address.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
address = client.email_routing.addresses.edit(
    destination_address_identifier="ea95132c15732412d22c1476fa83f27a",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    status="verified",
)
print(address.id)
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
  address, err := client.EmailRouting.Addresses.Edit(
    context.TODO(),
    "ea95132c15732412d22c1476fa83f27a",
    email_routing.AddressEditParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Status: cloudflare.F(email_routing.AddressEditParamsStatusVerified),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", address.ID)
}

```

### Terraform

```terraform
resource "cloudflare_email_routing_address" "example_email_routing_address" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  email = "user@example.com"
}

# Import an existing cloudflare_email_routing_address:
# terraform import cloudflare_email_routing_address.example '<account_id>/<destination_address_identifier>'
```

## Responses

### 200

Update destination address response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created": "2014-01-02T02:20:00Z",
    "email": "user@example.com",
    "id": "ea95132c15732412d22c1476fa83f27a",
    "modified": "2014-01-02T02:20:00Z",
    "tag": "ea95132c15732412d22c1476fa83f27a",
    "verified": "2014-01-02T02:20:00Z"
  }
}
```

- `errors` (`email-routing-destination-addresses-update-destination-address.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email-routing-destination-addresses-update-destination-address.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email-routing-destination-addresses-update-destination-address.response.200.errors.message`; string, required)
  - `documentation_url` (`email-routing-destination-addresses-update-destination-address.response.200.errors.documentation_url`; string, optional)
  - `source` (`email-routing-destination-addresses-update-destination-address.response.200.errors.source`; object, optional)
    - `pointer` (`email-routing-destination-addresses-update-destination-address.response.200.errors.source.pointer`; string, optional)
- `messages` (`email-routing-destination-addresses-update-destination-address.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email-routing-destination-addresses-update-destination-address.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email-routing-destination-addresses-update-destination-address.response.200.messages.message`; string, required)
  - `documentation_url` (`email-routing-destination-addresses-update-destination-address.response.200.messages.documentation_url`; string, optional)
  - `source` (`email-routing-destination-addresses-update-destination-address.response.200.messages.source`; object, optional)
    - `pointer` (`email-routing-destination-addresses-update-destination-address.response.200.messages.source.pointer`; string, optional)
- `success` (`email-routing-destination-addresses-update-destination-address.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email-routing-destination-addresses-update-destination-address.response.200.result`; object, optional)
  - `created` (`email-routing-destination-addresses-update-destination-address.response.200.result.created`; string, optional) — The date and time the destination address has been created.
    - format: `date-time` · example: `"2014-01-02T02:20:00Z"`
  - `email` (`email-routing-destination-addresses-update-destination-address.response.200.result.email`; string, optional) — The contact email address of the user.
    - maxLength: `90` · example: `"user@example.com"`
  - `id` (`email-routing-destination-addresses-update-destination-address.response.200.result.id`; string, optional) — Destination address identifier.
    - maxLength: `32` · example: `"ea95132c15732412d22c1476fa83f27a"`
  - `modified` (`email-routing-destination-addresses-update-destination-address.response.200.result.modified`; string, optional) — The date and time the destination address was last modified.
    - format: `date-time` · example: `"2014-01-02T02:20:00Z"`
  - `tag` (`email-routing-destination-addresses-update-destination-address.response.200.result.tag`; string, optional, deprecated) — Destination address tag. (Deprecated, replaced by destination address identifier)
    - maxLength: `32` · example: `"ea95132c15732412d22c1476fa83f27a"`
  - `verified` (`email-routing-destination-addresses-update-destination-address.response.200.result.verified`; string, optional) — The date and time the destination address has been verified. Null means not verified yet.
    - format: `date-time` · example: `"2014-01-02T02:20:00Z"`

### 404

Error 2015: Address not found.


Source: https://docs.cf-api-docs.workers.dev/api/email-routing/addresses/methods/edit/index.md
