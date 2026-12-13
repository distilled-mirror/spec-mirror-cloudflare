---
title: "List application and application type mappings"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List application and application type mappings

Path: API Reference › Zero Trust › Gateway › App Types

`GET /accounts/{account_id}/gateway/app_types`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/gateway/app_types`

List all application and application type mappings.

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`zero-trust-gateway-application-and-application-type-mappings-list-application-and-application-type-mappings.path.account_id`; string, required) — Provide the identifier string.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf zero-trust gateway app-types list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/gateway/app_types \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const appType of client.zeroTrust.gateway.appTypes.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(appType);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.gateway.app_types.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page)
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
  page, err := client.ZeroTrust.Gateway.AppTypes.List(context.TODO(), zero_trust.GatewayAppTypeListParams{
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
data "cloudflare_zero_trust_gateway_app_types_list" "example_zero_trust_gateway_app_types_list" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

List application and application type mappings response.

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
    "total_count": 2000
  },
  "result": [
    {
      "application_type_id": 0,
      "created_at": "2014-01-01T05:20:00.12345Z",
      "id": 0,
      "name": "Facebook"
    }
  ]
}
```

- `errors` (`zero-trust-gateway-application-and-application-type-mappings-list-application-and-application-type-mappings.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-application-and-application-type-mappings-list-application-and-application-type-mappings.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-application-and-application-type-mappings-list-application-and-application-type-mappings.response.200.errors.message`; string, required)
- `messages` (`zero-trust-gateway-application-and-application-type-mappings-list-application-and-application-type-mappings.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-application-and-application-type-mappings-list-application-and-application-type-mappings.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-application-and-application-type-mappings-list-application-and-application-type-mappings.response.200.messages.message`; string, required)
- `success` (`zero-trust-gateway-application-and-application-type-mappings-list-application-and-application-type-mappings.response.200.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`zero-trust-gateway-application-and-application-type-mappings-list-application-and-application-type-mappings.response.200.result_info`; object, optional)
  - `count` (`zero-trust-gateway-application-and-application-type-mappings-list-application-and-application-type-mappings.response.200.result_info.count`; number, optional) — Indicate the total number of results for the requested service.
    - example: `1`
  - `page` (`zero-trust-gateway-application-and-application-type-mappings-list-application-and-application-type-mappings.response.200.result_info.page`; number, optional) — Indicate the current page within a paginated list of results.
    - example: `1`
  - `per_page` (`zero-trust-gateway-application-and-application-type-mappings-list-application-and-application-type-mappings.response.200.result_info.per_page`; number, optional) — Indicate the number of results per page.
    - example: `20`
  - `total_count` (`zero-trust-gateway-application-and-application-type-mappings-list-application-and-application-type-mappings.response.200.result_info.total_count`; number, optional) — Indicate the total results available without any search parameters.
    - example: `2000`
- `result` (`zero-trust-gateway-application-and-application-type-mappings-list-application-and-application-type-mappings.response.200.result`; array of zero-trust-gateway\_app-types, optional)
  - every option has:
    - `created_at` (`<option>.created_at`; string, optional)
      - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
    - `name` (`<option>.name`; string, optional) — Specify the name of the application or application type.
      - example: `"Facebook"`
  - one of the following, each adding:
    - `zero-trust-gateway_application`
      - `application_type_id` (`zero-trust-gateway_application.application_type_id`; integer, optional) — Identify the type of this application. Multiple applications can share the same type. Refers to the `id` of a returned application type.
      - `id` (`zero-trust-gateway_application.id`; integer, optional) — Identify this application. Only one application per ID.
    - `zero-trust-gateway_application_type`
      - `description` (`zero-trust-gateway_application_type.description`; string, optional) — Provide a short summary of applications with this type.
        - example: `"Applications used to communicate or collaborate in a business setting."`
      - `id` (`zero-trust-gateway_application_type.id`; integer, optional) — Identify the type of this application. Multiple applications can share the same type. Refers to the `id` of a returned application type.

### 4XX

List application and application type mappings response failure.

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

- `errors` (`zero-trust-gateway-application-and-application-type-mappings-list-application-and-application-type-mappings.response.4XX.errors`; array of object, required)
  - example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`zero-trust-gateway-application-and-application-type-mappings-list-application-and-application-type-mappings.response.4XX.messages`; array of object, required)
  - example: `[]`
  - `code` (`zero-trust-gateway-application-and-application-type-mappings-list-application-and-application-type-mappings.response.4XX.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`zero-trust-gateway-application-and-application-type-mappings-list-application-and-application-type-mappings.response.4XX.messages.message`; string, required)
- `result` (`zero-trust-gateway-application-and-application-type-mappings-list-application-and-application-type-mappings.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`zero-trust-gateway-application-and-application-type-mappings-list-application-and-application-type-mappings.response.4XX.success`; boolean, required) — Indicate whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/gateway/app-types/methods/list/index.md
