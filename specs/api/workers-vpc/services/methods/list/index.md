---
title: "List Workers VPC connectivity services"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Workers VPC connectivity services

Path: API Reference › Workers VPC › Services

`GET /accounts/{account_id}/connectivity/directory/services`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/connectivity/directory/services`

Lists the Workers VPC connectivity services in the account.

Accepted token permissions (at least one required): `Connectivity Directory Read`, `Connectivity Directory Bind`, `Connectivity Directory Admin`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`connectivity-services-list.path.account_id`; string, required) — Account identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `type` (`connectivity-services-list.query.type`; one of, optional)
  - one of the following: `infra_ServiceType`
- `page` (`connectivity-services-list.query.page`; integer, optional) — Current page in the response
  - format: `int32` · minimum: `1` · default: `1`
- `per_page` (`connectivity-services-list.query.per_page`; integer, optional) — Max amount of entries returned per page
  - format: `int32` · maximum: `1000` · minimum: `1` · default: `1000`

## Code samples

### cf CLI

```cf
cf workers-vpc services list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/connectivity/directory/services \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const serviceListResponse of client.connectivity.directory.services.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(serviceListResponse);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.connectivity.directory.services.list(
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
  "github.com/cloudflare/cloudflare-go/connectivity"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Connectivity.Directory.Services.List(context.TODO(), connectivity.DirectoryServiceListParams{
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
data "cloudflare_connectivity_directory_service" "example_connectivity_directory_service" {
  account_id = "account_id"
  service_id = "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
}

data "cloudflare_connectivity_directory_services" "example_connectivity_directory_services" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  type = "tcp"
}
```

## Responses

### 200

Successfully retrieved Workers VPC connectivity services.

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
    "total_count": 2000,
    "total_pages": 100
  },
  "result": [
    {
      "host": {
        "ipv4": "10.0.0.1",
        "network": {
          "tunnel_id": "0191dce4-9ab4-7fce-b660-8e5dec5172da"
        }
      },
      "http_port": 8080,
      "https_port": 8443,
      "name": "web-app",
      "type": "http"
    }
  ]
}
```

- `errors` (`connectivity-services-list.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`connectivity-services-list.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`connectivity-services-list.response.200.errors.message`; string, required)
  - `documentation_url` (`connectivity-services-list.response.200.errors.documentation_url`; string, optional)
  - `source` (`connectivity-services-list.response.200.errors.source`; object, optional)
    - `pointer` (`connectivity-services-list.response.200.errors.source.pointer`; string, optional)
- `messages` (`connectivity-services-list.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`connectivity-services-list.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`connectivity-services-list.response.200.messages.message`; string, required)
  - `documentation_url` (`connectivity-services-list.response.200.messages.documentation_url`; string, optional)
  - `source` (`connectivity-services-list.response.200.messages.source`; object, optional)
    - `pointer` (`connectivity-services-list.response.200.messages.source.pointer`; string, optional)
- `success` (`connectivity-services-list.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result_info` (`connectivity-services-list.response.200.result_info`; object, optional)
  - `count` (`connectivity-services-list.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`connectivity-services-list.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`connectivity-services-list.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`connectivity-services-list.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`connectivity-services-list.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`
- `result` (`connectivity-services-list.response.200.result`; infra\_ConnectivityServiceArray (array), optional)
  - every option has:
    - `host` (`<option>.host`; infra\_ServiceHost, required)
      - one of the following: `infra_IPv4Host`, `infra_IPv6Host`, `infra_DualStackHost`, `infra_HostnameHost`
    - `name` (`<option>.name`; string, required)
      - example: `"web-server"`
    - `type` (`<option>.type`; string, required)
      - one of `"tcp"`, `"http"`
    - `created_at` (`<option>.created_at`; string, optional)
      - format: `date-time` · example: `"2024-01-15T09:30:00Z"`
    - `service_id` (`<option>.service_id`; string, optional)
      - format: `uuid` · example: `"550e8400-e29b-41d4-a716-446655440000"`
    - `tls_settings` (`<option>.tls_settings`; object, optional, nullable) — TLS settings for a connectivity service.
      - `cert_verification_mode` (`<option>.tls_settings.cert_verification_mode`; string, required) — TLS certificate verification mode for the connection to the origin. - `"verify_full"` — verify certificate chain and hostname (default) - `"verify_ca"` — verify certificate chain only, skip hostname check - `"disabled"` — do not verify the server certificate at all `disabled` cannot be combined with `certificate_authority`: a custom CA is only used to verify the server certificate.
        - example: `"verify_full"`
      - `certificate_authority` (`<option>.tls_settings.certificate_authority`; string, optional, nullable) — UUID of the custom CA certificate or chain.
        - example: `"705db030-8247-489b-80dd-0d6256e5950d"`
      - `client_certificate` (`<option>.tls_settings.client_certificate`; string, optional, nullable) — UUID of the mTLS client certificate and private key.
        - example: `"a493fbb4-34bc-4218-a63c-61a9323ac725"`
    - `updated_at` (`<option>.updated_at`; string, optional)
      - format: `date-time` · example: `"2024-01-15T10:45:00Z"`
  - one of the following, each adding:
    - `infra_HttpServiceConfig` (`http`)
      - `http_port` (`infra_HttpServiceConfig.http_port`; integer, optional, nullable)
        - format: `int32` · minimum: `1` · example: `8080`
      - `https_port` (`infra_HttpServiceConfig.https_port`; integer, optional, nullable)
        - format: `int32` · minimum: `1` · example: `8443`
    - `infra_TcpServiceConfig` (`tcp`)
      - `app_protocol` (`infra_TcpServiceConfig.app_protocol`; string, optional, nullable)
        - one of `"postgresql"`, `"mysql"` · example: `"postgresql"`
      - `tcp_port` (`infra_TcpServiceConfig.tcp_port`; integer, optional, nullable)
        - format: `int32` · minimum: `1` · example: `5432`
  - discriminator: `type`

### 4XX

Failed to retrieve Workers VPC connectivity services.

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

- `errors` (`connectivity-services-list.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`connectivity-services-list.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`connectivity-services-list.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`connectivity-services-list.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers-vpc/services/methods/list/index.md
