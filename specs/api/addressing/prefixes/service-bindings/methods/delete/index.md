---
title: "Delete Service Binding"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Service Binding

Path: API Reference › Addressing › Prefixes › Service Bindings

`DELETE /accounts/{account_id}/addressing/prefixes/{prefix_id}/bindings/{binding_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/addressing/prefixes/{prefix_id}/bindings/{binding_id}`

Delete an eligible CDN or Spectrum service binding. Some legacy bindings cannot be deleted through
this endpoint. Contact Cloudflare Support to request manual deletion.

Accepted token permissions (at least one required): `IP Prefixes: Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`ip-address-management-service-bindings-delete-service-binding.path.account_id`; string, required) — Identifier of a Cloudflare account.
  - maxLength: `32` · example: `"258def64c72dae45f3e4c8516e2111f2"`
- `prefix_id` (`ip-address-management-service-bindings-delete-service-binding.path.prefix_id`; string, required) — Identifier of an IP Prefix.
  - maxLength: `32` · example: `"2af39739cc4e3b5910c918468bb89828"`
- `binding_id` (`ip-address-management-service-bindings-delete-service-binding.path.binding_id`; string, required) — Identifier of a Service Binding.
  - maxLength: `32` · example: `"0429b49b6a5155297b78e75a44b09e14"`

## Code samples

### cf CLI

```cf
cf addressing prefixes service-bindings delete <binding-id> \
    --prefix-id <prefix-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/addressing/prefixes/$PREFIX_ID/bindings/$BINDING_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const serviceBinding = await client.addressing.prefixes.serviceBindings.delete(
  '0429b49b6a5155297b78e75a44b09e14',
  { account_id: '258def64c72dae45f3e4c8516e2111f2', prefix_id: '2af39739cc4e3b5910c918468bb89828' },
);

console.log(serviceBinding.errors);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
service_binding = client.addressing.prefixes.service_bindings.delete(
    binding_id="0429b49b6a5155297b78e75a44b09e14",
    account_id="258def64c72dae45f3e4c8516e2111f2",
    prefix_id="2af39739cc4e3b5910c918468bb89828",
)
print(service_binding.errors)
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
  serviceBinding, err := client.Addressing.Prefixes.ServiceBindings.Delete(
    context.TODO(),
    "2af39739cc4e3b5910c918468bb89828",
    "0429b49b6a5155297b78e75a44b09e14",
    addressing.PrefixServiceBindingDeleteParams{
      AccountID: cloudflare.F("258def64c72dae45f3e4c8516e2111f2"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", serviceBinding.Errors)
}

```

## Responses

### 200

Service Binding deleted

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true
}
```

- `errors` (`ip-address-management-service-bindings-delete-service-binding.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`ip-address-management-service-bindings-delete-service-binding.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`ip-address-management-service-bindings-delete-service-binding.response.200.errors.message`; string, required)
  - `documentation_url` (`ip-address-management-service-bindings-delete-service-binding.response.200.errors.documentation_url`; string, optional)
  - `source` (`ip-address-management-service-bindings-delete-service-binding.response.200.errors.source`; object, optional)
    - `pointer` (`ip-address-management-service-bindings-delete-service-binding.response.200.errors.source.pointer`; string, optional)
- `messages` (`ip-address-management-service-bindings-delete-service-binding.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`ip-address-management-service-bindings-delete-service-binding.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ip-address-management-service-bindings-delete-service-binding.response.200.messages.message`; string, required)
  - `documentation_url` (`ip-address-management-service-bindings-delete-service-binding.response.200.messages.documentation_url`; string, optional)
  - `source` (`ip-address-management-service-bindings-delete-service-binding.response.200.messages.source`; object, optional)
    - `pointer` (`ip-address-management-service-bindings-delete-service-binding.response.200.messages.source.pointer`; string, optional)
- `success` (`ip-address-management-service-bindings-delete-service-binding.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

If a CDN or Spectrum binding requires manual deletion, this endpoint returns HTTP 400 with error
code 1003 and message
`binding_requires_manual_deletion`.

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

- `errors` (`ip-address-management-service-bindings-delete-service-binding.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`ip-address-management-service-bindings-delete-service-binding.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`ip-address-management-service-bindings-delete-service-binding.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`ip-address-management-service-bindings-delete-service-binding.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/addressing/prefixes/service-bindings/methods/delete/index.md
