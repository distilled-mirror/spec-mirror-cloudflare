---
title: "Update Prefix Dynamic Advertisement Status"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Prefix Dynamic Advertisement Status

> **Deprecated.**

Path: API Reference › Addressing › Prefixes › Advertisement Status

`PATCH /accounts/{account_id}/addressing/prefixes/{prefix_id}/bgp/status`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/addressing/prefixes/{prefix_id}/bgp/status`

Advertise or withdraw the BGP route for a prefix.

**Deprecated:** Prefer the BGP Prefixes endpoints, which additionally allow for advertising and withdrawing 
subnets of an IP prefix.

Accepted token permissions (at least one required): `Magic Transit Write`, `IP Prefixes: Write`, `IP Prefixes: BGP On Demand Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `prefix_id` (`ip-address-management-dynamic-advertisement-update-prefix-dynamic-advertisement-status.path.prefix_id`; string, required) — Identifier of an IP Prefix.
  - maxLength: `32` · example: `"2af39739cc4e3b5910c918468bb89828"`
- `account_id` (`ip-address-management-dynamic-advertisement-update-prefix-dynamic-advertisement-status.path.account_id`; string, required) — Identifier of a Cloudflare account.
  - maxLength: `32` · example: `"258def64c72dae45f3e4c8516e2111f2"`

## Request body

_Required._

- `advertised` (`ip-address-management-dynamic-advertisement-update-prefix-dynamic-advertisement-status.advertised`; boolean, required) — Advertisement status of the prefix. If `true`, the BGP route for the prefix is advertised to the Internet. If `false`, the BGP route is withdrawn.
  - example: `true`

## Example request

```json
{
  "advertised": true
}
```

## Code samples

### cf CLI

```cf
cf addressing prefixes advertisement-status edit <prefix-id> \
    --advertised
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/addressing/prefixes/$PREFIX_ID/bgp/status \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"advertised":true}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.addressing.prefixes.advertisementStatus.edit(
  '2af39739cc4e3b5910c918468bb89828',
  { account_id: '258def64c72dae45f3e4c8516e2111f2', advertised: true },
);

console.log(response.advertised);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.addressing.prefixes.advertisement_status.edit(
    prefix_id="2af39739cc4e3b5910c918468bb89828",
    account_id="258def64c72dae45f3e4c8516e2111f2",
    advertised=True,
)
print(response.advertised)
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
  response, err := client.Addressing.Prefixes.AdvertisementStatus.Edit(
    context.TODO(),
    "2af39739cc4e3b5910c918468bb89828",
    addressing.PrefixAdvertisementStatusEditParams{
      AccountID: cloudflare.F("258def64c72dae45f3e4c8516e2111f2"),
      Advertised: cloudflare.F(true),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Advertised)
}

```

## Responses

### 200

Update Prefix Dynamic Advertisement Status response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "advertised": true,
    "advertised_modified_at": "2014-01-01T05:20:00.12345Z"
  }
}
```

- `errors` (`ip-address-management-dynamic-advertisement-update-prefix-dynamic-advertisement-status.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`ip-address-management-dynamic-advertisement-update-prefix-dynamic-advertisement-status.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`ip-address-management-dynamic-advertisement-update-prefix-dynamic-advertisement-status.response.200.errors.message`; string, required)
  - `documentation_url` (`ip-address-management-dynamic-advertisement-update-prefix-dynamic-advertisement-status.response.200.errors.documentation_url`; string, optional)
  - `source` (`ip-address-management-dynamic-advertisement-update-prefix-dynamic-advertisement-status.response.200.errors.source`; object, optional)
    - `pointer` (`ip-address-management-dynamic-advertisement-update-prefix-dynamic-advertisement-status.response.200.errors.source.pointer`; string, optional)
- `messages` (`ip-address-management-dynamic-advertisement-update-prefix-dynamic-advertisement-status.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`ip-address-management-dynamic-advertisement-update-prefix-dynamic-advertisement-status.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ip-address-management-dynamic-advertisement-update-prefix-dynamic-advertisement-status.response.200.messages.message`; string, required)
  - `documentation_url` (`ip-address-management-dynamic-advertisement-update-prefix-dynamic-advertisement-status.response.200.messages.documentation_url`; string, optional)
  - `source` (`ip-address-management-dynamic-advertisement-update-prefix-dynamic-advertisement-status.response.200.messages.source`; object, optional)
    - `pointer` (`ip-address-management-dynamic-advertisement-update-prefix-dynamic-advertisement-status.response.200.messages.source.pointer`; string, optional)
- `success` (`ip-address-management-dynamic-advertisement-update-prefix-dynamic-advertisement-status.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`ip-address-management-dynamic-advertisement-update-prefix-dynamic-advertisement-status.response.200.result`; object, optional)
  - `advertised` (`ip-address-management-dynamic-advertisement-update-prefix-dynamic-advertisement-status.response.200.result.advertised`; boolean, optional) — Advertisement status of the prefix. If `true`, the BGP route for the prefix is advertised to the Internet. If `false`, the BGP route is withdrawn.
    - example: `true`
  - `advertised_modified_at` (`ip-address-management-dynamic-advertisement-update-prefix-dynamic-advertisement-status.response.200.result.advertised_modified_at`; string, optional, nullable) — Last time the advertisement status was changed. This field is only not 'null' if on demand is enabled.
    - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`

### 4XX

Update Prefix Dynamic Advertisement Status response failure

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

- `errors` (`ip-address-management-dynamic-advertisement-update-prefix-dynamic-advertisement-status.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`ip-address-management-dynamic-advertisement-update-prefix-dynamic-advertisement-status.response.4XX.messages`; array of object, required)
  - example: `[]`
- `success` (`ip-address-management-dynamic-advertisement-update-prefix-dynamic-advertisement-status.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`
- `result` (`ip-address-management-dynamic-advertisement-update-prefix-dynamic-advertisement-status.response.4XX.result`; object, required, nullable)
  - one of `null`


Source: https://docs.cf-api-docs.workers.dev/api/addressing/prefixes/advertisement-status/methods/edit/index.md
