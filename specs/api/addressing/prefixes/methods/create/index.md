---
title: "Add Prefix"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Add Prefix

Path: API Reference › Addressing › Prefixes

`POST /accounts/{account_id}/addressing/prefixes`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/addressing/prefixes`

Add a new prefix under the account.

Accepted token permissions (at least one required): `Magic Transit Write`, `IP Prefixes: Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`ip-address-management-prefixes-add-prefix.path.account_id`; string, required) — Identifier of a Cloudflare account.
  - maxLength: `32` · example: `"258def64c72dae45f3e4c8516e2111f2"`

## Request body

_Required._

- `asn` (`ip-address-management-prefixes-add-prefix.asn`; integer, required) — Autonomous System Number (ASN) the prefix will be advertised under. Use 13335 for Cloudflare's ASN, or your own ASN as an integer without the AS prefix. The IRR route and RPKI ROA must authorize this ASN.
  - example: `13335`
- `cidr` (`ip-address-management-prefixes-add-prefix.cidr`; string, required) — IP Prefix in Classless Inter-Domain Routing format.
  - example: `"192.0.2.0/24"`
- `delegate_loa_creation` (`ip-address-management-prefixes-add-prefix.delegate_loa_creation`; boolean, optional) — Whether Cloudflare is allowed to generate the LOA document on behalf of the prefix owner.
  - default: `false` · example: `true`
- `description` (`ip-address-management-prefixes-add-prefix.description`; string, optional) — Description of the prefix.
  - maxLength: `1000` · example: `"Internal test prefix"`
- `loa_document_id` (`ip-address-management-prefixes-add-prefix.loa_document_id`; string, optional, nullable) — Identifier for the uploaded LOA document.
  - maxLength: `32` · example: `"d933b1530bc56c9953cf8ce166da8004"`

## Example request

```json
{
  "asn": 13335,
  "cidr": "192.0.2.0/24",
  "delegate_loa_creation": true,
  "description": "Internal test prefix",
  "loa_document_id": "d933b1530bc56c9953cf8ce166da8004"
}
```

## Code samples

### cf CLI

```cf
cf addressing prefixes create \
    --asn <asn> \
    --cidr <cidr>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/addressing/prefixes \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"asn":13335,"cidr":"192.0.2.0/24"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const prefix = await client.addressing.prefixes.create({
  account_id: '258def64c72dae45f3e4c8516e2111f2',
  asn: 13335,
  cidr: '192.0.2.0/24',
});

console.log(prefix.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
prefix = client.addressing.prefixes.create(
    account_id="258def64c72dae45f3e4c8516e2111f2",
    asn=13335,
    cidr="192.0.2.0/24",
)
print(prefix.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/addressing"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  prefix, err := client.Addressing.Prefixes.New(context.TODO(), addressing.PrefixNewParams{
    AccountID: cloudflare.F("258def64c72dae45f3e4c8516e2111f2"),
    ASN: cloudflare.F(int64(13335)),
    CIDR: cloudflare.F("192.0.2.0/24"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", prefix.ID)
}

```

### Terraform

```terraform
resource "cloudflare_byo_ip_prefix" "example_byo_ip_prefix" {
  account_id = "258def64c72dae45f3e4c8516e2111f2"
  asn = 13335
  cidr = "192.0.2.0/24"
  delegate_loa_creation = true
  description = "Internal test prefix"
  loa_document_id = "d933b1530bc56c9953cf8ce166da8004"
}

# Import an existing cloudflare_byo_ip_prefix:
# terraform import cloudflare_byo_ip_prefix.example '<account_id>/<prefix_id>'
```

## Responses

### 201

Add Prefix response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "account_id": "258def64c72dae45f3e4c8516e2111f2",
    "advertised": true,
    "advertised_modified_at": "2014-01-01T05:20:00.12345Z",
    "approved": "P",
    "asn": 13335,
    "asn_ownership_validation_state": "pending",
    "aspa_validation_state": "pending",
    "cidr": "192.0.2.0/24",
    "created_at": "2014-01-01T05:20:00.12345Z",
    "delegate_loa_creation": true,
    "description": "Internal test prefix",
    "id": "2af39739cc4e3b5910c918468bb89828",
    "irr_validation_state": "pending",
    "loa_document_id": "d933b1530bc56c9953cf8ce166da8004",
    "modified_at": "2014-01-01T05:20:00.12345Z",
    "on_demand_enabled": true,
    "on_demand_locked": false,
    "ownership_validation_state": "pending",
    "ownership_validation_token": "1234a5b6-1234-1abc-12a3-1234a5b6789c",
    "rpki_validation_state": "pending"
  }
}
```

- `errors` (`ip-address-management-prefixes-add-prefix.response.201.errors`; array of object, required)
  - example: `[]`
  - `code` (`ip-address-management-prefixes-add-prefix.response.201.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`ip-address-management-prefixes-add-prefix.response.201.errors.message`; string, required)
  - `documentation_url` (`ip-address-management-prefixes-add-prefix.response.201.errors.documentation_url`; string, optional)
  - `source` (`ip-address-management-prefixes-add-prefix.response.201.errors.source`; object, optional)
    - `pointer` (`ip-address-management-prefixes-add-prefix.response.201.errors.source.pointer`; string, optional)
- `messages` (`ip-address-management-prefixes-add-prefix.response.201.messages`; array of object, required)
  - example: `[]`
  - `code` (`ip-address-management-prefixes-add-prefix.response.201.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ip-address-management-prefixes-add-prefix.response.201.messages.message`; string, required)
  - `documentation_url` (`ip-address-management-prefixes-add-prefix.response.201.messages.documentation_url`; string, optional)
  - `source` (`ip-address-management-prefixes-add-prefix.response.201.messages.source`; object, optional)
    - `pointer` (`ip-address-management-prefixes-add-prefix.response.201.messages.source.pointer`; string, optional)
- `success` (`ip-address-management-prefixes-add-prefix.response.201.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`ip-address-management-prefixes-add-prefix.response.201.result`; object, optional)
  - `account_id` (`ip-address-management-prefixes-add-prefix.response.201.result.account_id`; string, optional) — Identifier of a Cloudflare account.
    - maxLength: `32` · example: `"258def64c72dae45f3e4c8516e2111f2"`
  - `advertised` (`ip-address-management-prefixes-add-prefix.response.201.result.advertised`; boolean, optional, nullable, deprecated) — Prefix advertisement status to the Internet. This field is only not 'null' if on demand is enabled.
    - example: `true`
  - `advertised_modified_at` (`ip-address-management-prefixes-add-prefix.response.201.result.advertised_modified_at`; string, optional, nullable, deprecated) — Last time the advertisement status was changed. This field is only not 'null' if on demand is enabled.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `approved` (`ip-address-management-prefixes-add-prefix.response.201.result.approved`; string, optional) — Approval state of the prefix (P = pending, V = approved). Approval does not advertise the prefix or activate traffic.
    - example: `"P"`
  - `asn` (`ip-address-management-prefixes-add-prefix.response.201.result.asn`; integer, optional) — Autonomous System Number (ASN) the prefix will be advertised under. Use 13335 for Cloudflare's ASN, or your own ASN as an integer without the AS prefix. The IRR route and RPKI ROA must authorize this ASN.
    - example: `13335`
  - `asn_ownership_validation_state` (`ip-address-management-prefixes-add-prefix.response.201.result.asn_ownership_validation_state`; string, optional) — State of ASN ownership validation for a customer-owned Autonomous System Number (ASN). Returned when an ASN ownership validation result exists. Omitted when validation does not apply, such as for Cloudflare-owned ASNs. Verification is reused for prefixes with the same account and ASN. Refer to [ASN ownership validation states](https://developers.cloudflare.com/byoip/troubleshooting/prefix-validation/#asn-ownership-validation) for state meanings and resolutions.
    - one of `"pending"`, `"valid"`, `"missing"`, `"invalid"` · example: `"pending"`
  - `aspa_validation_state` (`ip-address-management-prefixes-add-prefix.response.201.result.aspa_validation_state`; string, optional) — State of Autonomous System Provider Authorization (ASPA) validation for a customer-owned ASN. Returned when an ASPA validation result exists. Publishing an ASPA is optional. A published ASPA must authorize AS13335 as a provider. An invalid result blocks approval. If omitted, no ASPA validation result is available. Omission does not indicate successful validation or confirm that no ASPA exists. Refer to [ASPA validation states](https://developers.cloudflare.com/byoip/troubleshooting/prefix-validation/#aspa-validation) for state meanings and resolutions, and [ASPA authorization](https://developers.cloudflare.com/byoip/concepts/route-filtering-rpki/#aspa-authorization) for publication guidance.
    - one of `"pending"`, `"valid"`, `"invalid"` · example: `"pending"`
  - `cidr` (`ip-address-management-prefixes-add-prefix.response.201.result.cidr`; string, optional) — IP Prefix in Classless Inter-Domain Routing format.
    - example: `"192.0.2.0/24"`
  - `created_at` (`ip-address-management-prefixes-add-prefix.response.201.result.created_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `delegate_loa_creation` (`ip-address-management-prefixes-add-prefix.response.201.result.delegate_loa_creation`; boolean, optional) — Whether Cloudflare is allowed to generate the LOA document on behalf of the prefix owner.
    - default: `false` · example: `true`
  - `description` (`ip-address-management-prefixes-add-prefix.response.201.result.description`; string, optional) — Description of the prefix.
    - maxLength: `1000` · example: `"Internal test prefix"`
  - `id` (`ip-address-management-prefixes-add-prefix.response.201.result.id`; string, optional) — Identifier of an IP Prefix.
    - maxLength: `32` · example: `"2af39739cc4e3b5910c918468bb89828"`
  - `irr_validation_state` (`ip-address-management-prefixes-add-prefix.response.201.result.irr_validation_state`; string, optional) — State of one kind of validation for an IP prefix.
    - example: `"pending"`
  - `loa_document_id` (`ip-address-management-prefixes-add-prefix.response.201.result.loa_document_id`; string, optional, nullable) — Identifier for the uploaded LOA document.
    - maxLength: `32` · example: `"d933b1530bc56c9953cf8ce166da8004"`
  - `modified_at` (`ip-address-management-prefixes-add-prefix.response.201.result.modified_at`; string, optional)
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
  - `on_demand_enabled` (`ip-address-management-prefixes-add-prefix.response.201.result.on_demand_enabled`; boolean, optional, deprecated) — Whether advertisement of the prefix to the Internet may be dynamically enabled or disabled.
    - example: `true`
  - `on_demand_locked` (`ip-address-management-prefixes-add-prefix.response.201.result.on_demand_locked`; boolean, optional, deprecated) — Whether advertisement status of the prefix is locked, meaning it cannot be changed.
    - example: `false`
  - `ownership_validation_state` (`ip-address-management-prefixes-add-prefix.response.201.result.ownership_validation_state`; string, optional) — State of one kind of validation for an IP prefix.
    - example: `"pending"`
  - `ownership_validation_token` (`ip-address-management-prefixes-add-prefix.response.201.result.ownership_validation_token`; string, optional) — Token used to verify ownership of the prefix and, when applicable, its ASN. Use the same token for both checks. Refer to the [BYOIP onboarding guide](https://developers.cloudflare.com/byoip/get-started/) for verification instructions.
    - example: `"1234a5b6-1234-1abc-12a3-1234a5b6789c"`
  - `rpki_validation_state` (`ip-address-management-prefixes-add-prefix.response.201.result.rpki_validation_state`; string, optional) — State of one kind of validation for an IP prefix.
    - example: `"pending"`

### 4XX

Add Prefix response failure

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
  "result": null
}
```

- `errors` (`ip-address-management-prefixes-add-prefix.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`ip-address-management-prefixes-add-prefix.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`ip-address-management-prefixes-add-prefix.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`ip-address-management-prefixes-add-prefix.response.4XX.result`; object, required, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/addressing/prefixes/methods/create/index.md
