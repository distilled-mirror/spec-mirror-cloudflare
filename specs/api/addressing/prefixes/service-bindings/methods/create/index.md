---
title: "Create Service Binding"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create Service Binding

Path: API Reference › Addressing › Prefixes › Service Bindings

`POST /accounts/{account_id}/addressing/prefixes/{prefix_id}/bindings`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/addressing/prefixes/{prefix_id}/bindings`

Creates a new Service Binding, routing traffic to IPs within the given CIDR to a service running on Cloudflare's network.
**NOTE:** The first Service Binding created for an IP Prefix must exactly match the IP Prefix's CIDR. Subsequent Service Bindings may be created with a more-specific CIDR. Refer to the  [Service Bindings Documentation](https://developers.cloudflare.com/byoip/service-bindings/) for compatibility details.

Accepted token permissions (at least one required): `IP Prefixes: Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`ip-address-management-service-bindings-create-service-binding.path.account_id`; string, required) — Identifier of a Cloudflare account.
  - maxLength: `32` · example: `"258def64c72dae45f3e4c8516e2111f2"`
- `prefix_id` (`ip-address-management-service-bindings-create-service-binding.path.prefix_id`; string, required) — Identifier of an IP Prefix.
  - maxLength: `32` · example: `"2af39739cc4e3b5910c918468bb89828"`

## Request body

- `cidr` (`ip-address-management-service-bindings-create-service-binding.cidr`; string, required) — IP Prefix in Classless Inter-Domain Routing format.
  - example: `"192.0.2.0/24"`
- `service_id` (`ip-address-management-service-bindings-create-service-binding.service_id`; string, required) — Identifier of a Service on the Cloudflare network. Available services and their IDs may be found in the **List Services** endpoint.
  - maxLength: `32` · example: `"2db684ee7ca04e159946fd05b99e1bcd"`

## Example request

```json
{
  "cidr": "192.0.2.0/24",
  "service_id": "2db684ee7ca04e159946fd05b99e1bcd"
}
```

## Code samples

### cf CLI

```cf
cf addressing prefixes service-bindings create <prefix-id> \
    --cidr <cidr> \
    --service-id <service-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/addressing/prefixes/$PREFIX_ID/bindings \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"cidr":"192.0.2.0/24","service_id":"2db684ee7ca04e159946fd05b99e1bcd"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const serviceBinding = await client.addressing.prefixes.serviceBindings.create(
  '2af39739cc4e3b5910c918468bb89828',
  {
    account_id: '258def64c72dae45f3e4c8516e2111f2',
    cidr: '192.0.2.0/24',
    service_id: '2db684ee7ca04e159946fd05b99e1bcd',
  },
);

console.log(serviceBinding.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
service_binding = client.addressing.prefixes.service_bindings.create(
    prefix_id="2af39739cc4e3b5910c918468bb89828",
    account_id="258def64c72dae45f3e4c8516e2111f2",
    cidr="192.0.2.0/24",
    service_id="2db684ee7ca04e159946fd05b99e1bcd",
)
print(service_binding.id)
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
  serviceBinding, err := client.Addressing.Prefixes.ServiceBindings.New(
    context.TODO(),
    "2af39739cc4e3b5910c918468bb89828",
    addressing.PrefixServiceBindingNewParams{
      AccountID: cloudflare.F("258def64c72dae45f3e4c8516e2111f2"),
      CIDR: cloudflare.F("192.0.2.0/24"),
      ServiceID: cloudflare.F("2db684ee7ca04e159946fd05b99e1bcd"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", serviceBinding.ID)
}

```

## Responses

### 201

The created Service Binding

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "cidr": "192.0.2.0/24",
    "id": "0429b49b6a5155297b78e75a44b09e14",
    "provisioning": {
      "state": "provisioning"
    },
    "service_id": "2db684ee7ca04e159946fd05b99e1bcd",
    "service_name": "Magic Transit"
  }
}
```

- `errors` (`ip-address-management-service-bindings-create-service-binding.response.201.errors`; array of object, required)
  - example: `[]`
  - `code` (`ip-address-management-service-bindings-create-service-binding.response.201.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`ip-address-management-service-bindings-create-service-binding.response.201.errors.message`; string, required)
  - `documentation_url` (`ip-address-management-service-bindings-create-service-binding.response.201.errors.documentation_url`; string, optional)
  - `source` (`ip-address-management-service-bindings-create-service-binding.response.201.errors.source`; object, optional)
    - `pointer` (`ip-address-management-service-bindings-create-service-binding.response.201.errors.source.pointer`; string, optional)
- `messages` (`ip-address-management-service-bindings-create-service-binding.response.201.messages`; array of object, required)
  - example: `[]`
  - `code` (`ip-address-management-service-bindings-create-service-binding.response.201.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ip-address-management-service-bindings-create-service-binding.response.201.messages.message`; string, required)
  - `documentation_url` (`ip-address-management-service-bindings-create-service-binding.response.201.messages.documentation_url`; string, optional)
  - `source` (`ip-address-management-service-bindings-create-service-binding.response.201.messages.source`; object, optional)
    - `pointer` (`ip-address-management-service-bindings-create-service-binding.response.201.messages.source.pointer`; string, optional)
- `success` (`ip-address-management-service-bindings-create-service-binding.response.201.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`ip-address-management-service-bindings-create-service-binding.response.201.result`; object, optional)
  - `cidr` (`ip-address-management-service-bindings-create-service-binding.response.201.result.cidr`; string, optional) — IP Prefix in Classless Inter-Domain Routing format.
    - example: `"192.0.2.0/24"`
  - `id` (`ip-address-management-service-bindings-create-service-binding.response.201.result.id`; string, optional) — Identifier of a Service Binding.
    - maxLength: `32` · example: `"0429b49b6a5155297b78e75a44b09e14"`
  - `provisioning` (`ip-address-management-service-bindings-create-service-binding.response.201.result.provisioning`; object, optional) — Status of a Service Binding's deployment to the Cloudflare network
    - `state` (`ip-address-management-service-bindings-create-service-binding.response.201.result.provisioning.state`; string, optional) — When a binding has been deployed to a majority of Cloudflare datacenters, the binding will become active and can be used with its associated service.
      - one of `"provisioning"`, `"active"`, `"magic_transit_route_missing"` · example: `"provisioning"`
  - `service_id` (`ip-address-management-service-bindings-create-service-binding.response.201.result.service_id`; string, optional) — Identifier of a Service on the Cloudflare network. Available services and their IDs may be found in the **List Services** endpoint.
    - maxLength: `32` · example: `"2db684ee7ca04e159946fd05b99e1bcd"`
  - `service_name` (`ip-address-management-service-bindings-create-service-binding.response.201.result.service_name`; string, optional) — Name of a service running on the Cloudflare network
    - example: `"Magic Transit"`

### 4XX

Create Service Binding response failure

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

- `errors` (`ip-address-management-service-bindings-create-service-binding.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`ip-address-management-service-bindings-create-service-binding.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`ip-address-management-service-bindings-create-service-binding.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`ip-address-management-service-bindings-create-service-binding.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/addressing/prefixes/service-bindings/methods/create/index.md
