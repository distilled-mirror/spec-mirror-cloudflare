---
title: "Delete application"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete application

Path: API Reference › Accounts › Applications

`DELETE /accounts/{account_id}/resource-library/applications/{id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/resource-library/applications/{id}`

Delete a custom application and all of its versions. Deletion is rejected when other resources reference the application.

Accepted token permissions (at least one required): `Zero Trust Write`, `Resource Library Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`deleteResourceLibraryApplication.path.account_id`; string, required) — Account ID.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `id` (`deleteResourceLibraryApplication.path.id`; integer, required) — Application ID.
  - format: `int64` · maximum: `4294967295` · minimum: `0` · example: `498`

## Code samples

### cf CLI

```cf
cf accounts applications delete <id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/resource-library/applications/$ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const application = await client.zeroTrust.resourceLibrary.applications.delete(498, {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(application);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
application = client.zero_trust.resource_library.applications.delete(
    id=498,
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(application)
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
  application, err := client.ZeroTrust.ResourceLibrary.Applications.Delete(
    context.TODO(),
    int64(498),
    zero_trust.ResourceLibraryApplicationDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", application)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_resource_library_application" "example_zero_trust_resource_library_application" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  hostnames = ["example.com", "foo.com"]
  category_id = 12
  human_id = "HR"
  ip_subnets = ["192.168.1.0/24", "2001:db8::/48"]
  name = "HR"
  port_protocols = ["tcp/443", "udp/10000-20000"]
  support_domains = ["example.com", "foo.com"]
}

# Import an existing cloudflare_zero_trust_resource_library_application:
# terraform import cloudflare_zero_trust_resource_library_application.example '<account_id>/<id>'
```

## Responses

### 200

Delete application response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": null
}
```

- `errors` (`deleteResourceLibraryApplication.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`deleteResourceLibraryApplication.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`deleteResourceLibraryApplication.response.200.errors.message`; string, required)
  - `documentation_url` (`deleteResourceLibraryApplication.response.200.errors.documentation_url`; string, optional)
  - `source` (`deleteResourceLibraryApplication.response.200.errors.source`; object, optional)
    - `pointer` (`deleteResourceLibraryApplication.response.200.errors.source.pointer`; string, optional)
- `messages` (`deleteResourceLibraryApplication.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`deleteResourceLibraryApplication.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`deleteResourceLibraryApplication.response.200.messages.message`; string, required)
  - `documentation_url` (`deleteResourceLibraryApplication.response.200.messages.documentation_url`; string, optional)
  - `source` (`deleteResourceLibraryApplication.response.200.messages.source`; object, optional)
    - `pointer` (`deleteResourceLibraryApplication.response.200.messages.source.pointer`; string, optional)
- `success` (`deleteResourceLibraryApplication.response.200.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`deleteResourceLibraryApplication.response.200.result`; object, required, nullable)
  - one of `null`

### 403

The authenticated principal does not have access to the requested account.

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

- `errors` (`deleteResourceLibraryApplication.response.403.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`deleteResourceLibraryApplication.response.403.messages`; array of object, required)
  - example: `[]`
- `result` (`deleteResourceLibraryApplication.response.403.result`; object, required, nullable)
  - one of `null`
- `success` (`deleteResourceLibraryApplication.response.403.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`

### 409

The application is referenced by other resources and cannot be deleted.

#### Example

```json
{
  "errors": [
    {
      "code": 1000,
      "message": "Application is referenced by other resources",
      "meta": {
        "references": [
          {
            "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
            "name": "Allow Spotify",
            "type": "Rule"
          }
        ]
      }
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`deleteResourceLibraryApplication.response.409.errors`; array of object, required)
  - `code` (`deleteResourceLibraryApplication.response.409.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`deleteResourceLibraryApplication.response.409.errors.message`; string, required)
    - example: `"Application is referenced by other resources"`
  - `meta` (`deleteResourceLibraryApplication.response.409.errors.meta`; object, required)
    - `references` (`deleteResourceLibraryApplication.response.409.errors.meta.references`; array of object, required) — The complete list of resources in the account that reference the application.
      - `id` (`deleteResourceLibraryApplication.response.409.errors.meta.references.id`; string, required) — The public identifier of the referencing resource.
        - example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
      - `name` (`deleteResourceLibraryApplication.response.409.errors.meta.references.name`; string, required) — The name of the referencing resource.
        - example: `"Allow Spotify"`
      - `type` (`deleteResourceLibraryApplication.response.409.errors.meta.references.type`; string, required) — The resource type, such as Rule or Profile. Additional types may be returned.
        - example: `"Rule"`
- `messages` (`deleteResourceLibraryApplication.response.409.messages`; array of object, required)
  - example: `[]`
  - `code` (`deleteResourceLibraryApplication.response.409.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`deleteResourceLibraryApplication.response.409.messages.message`; string, required)
  - `documentation_url` (`deleteResourceLibraryApplication.response.409.messages.documentation_url`; string, optional)
  - `source` (`deleteResourceLibraryApplication.response.409.messages.source`; object, optional)
    - `pointer` (`deleteResourceLibraryApplication.response.409.messages.source.pointer`; string, optional)
- `result` (`deleteResourceLibraryApplication.response.409.result`; object, required, nullable)
  - one of `null`
- `success` (`deleteResourceLibraryApplication.response.409.success`; boolean, required)
  - one of `false`

### 429

Too many concurrent application writes for this account. This request made no
changes. Wait for the delay in Retry-After before retrying.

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

Headers:

- `Retry-After` (`deleteResourceLibraryApplication.response.429.header.Retry-After`; integer, optional) — Minimum number of seconds to wait before retrying the request.
  - minimum: `1` · example: `1`

Body:

- `errors` (`deleteResourceLibraryApplication.response.429.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`deleteResourceLibraryApplication.response.429.messages`; array of object, required)
  - example: `[]`
- `result` (`deleteResourceLibraryApplication.response.429.result`; object, required, nullable)
  - one of `null`
- `success` (`deleteResourceLibraryApplication.response.429.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`

### 502

Application deletion could not be safely completed because a required validation was unavailable.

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

- `errors` (`deleteResourceLibraryApplication.response.502.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`deleteResourceLibraryApplication.response.502.messages`; array of object, required)
  - example: `[]`
- `result` (`deleteResourceLibraryApplication.response.502.result`; object, required, nullable)
  - one of `null`
- `success` (`deleteResourceLibraryApplication.response.502.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`

### 4XX

Delete application response failure.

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

- `errors` (`deleteResourceLibraryApplication.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`deleteResourceLibraryApplication.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`deleteResourceLibraryApplication.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`deleteResourceLibraryApplication.response.4XX.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/accounts/applications/methods/delete/index.md
