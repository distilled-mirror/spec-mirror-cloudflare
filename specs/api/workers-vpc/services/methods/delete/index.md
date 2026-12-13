---
title: "Delete Workers VPC connectivity service"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Workers VPC connectivity service

Path: API Reference › Workers VPC › Services

`DELETE /accounts/{account_id}/connectivity/directory/services/{service_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/connectivity/directory/services/{service_id}`

Removes a single Workers VPC connectivity service by its ID. Any Worker
bindings referencing this service will stop working.

Accepted token permissions (at least one required): `Connectivity Directory Admin`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`connectivity-services-delete.path.account_id`; string, required)
- `service_id` (`connectivity-services-delete.path.service_id`; string, required)
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf workers-vpc services delete <service-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/connectivity/directory/services/$SERVICE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

await client.connectivity.directory.services.delete('182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e', {
  account_id: 'account_id',
});
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
client.connectivity.directory.services.delete(
    service_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
)
```

### Go

```go
package main

import (
  "context"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/connectivity"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  err := client.Connectivity.Directory.Services.Delete(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    connectivity.DirectoryServiceDeleteParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
}

```

### Terraform

```terraform
resource "cloudflare_connectivity_directory_service" "example_connectivity_directory_service" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  host = {
    ipv4 = "10.0.0.1"
    network = {
      tunnel_id = "0191dce4-9ab4-7fce-b660-8e5dec5172da"
    }
  }
  name = "web-app"
  type = "http"
  http_port = 8080
  https_port = 8443
  tls_settings = {
    cert_verification_mode = "verify_full"
    certificate_authority = "705db030-8247-489b-80dd-0d6256e5950d"
    client_certificate = "a493fbb4-34bc-4218-a63c-61a9323ac725"
  }
}

# Import an existing cloudflare_connectivity_directory_service:
# terraform import cloudflare_connectivity_directory_service.example '<account_id>/<service_id>'
```

## Responses

### 200

Successfully deleted Workers VPC connectivity service.

### 4XX

Failed to delete Workers VPC connectivity service.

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

- `errors` (`connectivity-services-delete.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`connectivity-services-delete.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`connectivity-services-delete.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`connectivity-services-delete.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers-vpc/services/methods/delete/index.md
