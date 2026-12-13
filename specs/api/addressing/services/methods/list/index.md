---
title: "List Services"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Services

Path: API Reference › Addressing › Services

`GET /accounts/{account_id}/addressing/services`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/addressing/services`

Bring-Your-Own IP (BYOIP) prefixes onboarded to Cloudflare must be bound to a service running on the Cloudflare network to enable a Cloudflare product on the IP addresses. This endpoint can be used as a reference of available services on the Cloudflare network, and their service IDs.

Accepted token permissions (at least one required): `IP Prefixes: Write`, `IP Prefixes: Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`ip-address-management-service-bindings-list-services.path.account_id`; string, required) — Identifier of a Cloudflare account.
  - maxLength: `32` · example: `"258def64c72dae45f3e4c8516e2111f2"`

## Code samples

### cf CLI

```cf
cf addressing services list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/addressing/services \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const serviceListResponse of client.addressing.services.list({
  account_id: '258def64c72dae45f3e4c8516e2111f2',
})) {
  console.log(serviceListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.addressing.services.list(
    account_id="258def64c72dae45f3e4c8516e2111f2",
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
  "github.com/cloudflare/cloudflare-go/addressing"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Addressing.Services.List(context.TODO(), addressing.ServiceListParams{
    AccountID: cloudflare.F("258def64c72dae45f3e4c8516e2111f2"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Service names and IDs

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "id": "2db684ee7ca04e159946fd05b99e1bcd",
      "name": "Magic Transit"
    }
  ]
}
```

- `errors` (`ip-address-management-service-bindings-list-services.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`ip-address-management-service-bindings-list-services.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`ip-address-management-service-bindings-list-services.response.200.errors.message`; string, required)
  - `documentation_url` (`ip-address-management-service-bindings-list-services.response.200.errors.documentation_url`; string, optional)
  - `source` (`ip-address-management-service-bindings-list-services.response.200.errors.source`; object, optional)
    - `pointer` (`ip-address-management-service-bindings-list-services.response.200.errors.source.pointer`; string, optional)
- `messages` (`ip-address-management-service-bindings-list-services.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`ip-address-management-service-bindings-list-services.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`ip-address-management-service-bindings-list-services.response.200.messages.message`; string, required)
  - `documentation_url` (`ip-address-management-service-bindings-list-services.response.200.messages.documentation_url`; string, optional)
  - `source` (`ip-address-management-service-bindings-list-services.response.200.messages.source`; object, optional)
    - `pointer` (`ip-address-management-service-bindings-list-services.response.200.messages.source.pointer`; string, optional)
- `success` (`ip-address-management-service-bindings-list-services.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`ip-address-management-service-bindings-list-services.response.200.result`; array of object, optional)
  - `id` (`ip-address-management-service-bindings-list-services.response.200.result.id`; string, optional) — Identifier of a Service on the Cloudflare network. Available services and their IDs may be found in the **List Services** endpoint.
    - maxLength: `32` · example: `"2db684ee7ca04e159946fd05b99e1bcd"`
  - `name` (`ip-address-management-service-bindings-list-services.response.200.result.name`; string, optional) — Name of a service running on the Cloudflare network
    - example: `"Magic Transit"`

### 4XX

List Services response failure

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

- `errors` (`ip-address-management-service-bindings-list-services.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`ip-address-management-service-bindings-list-services.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`ip-address-management-service-bindings-list-services.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`ip-address-management-service-bindings-list-services.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/addressing/services/methods/list/index.md
