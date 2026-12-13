---
title: "Create Workers VPC connectivity service"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create Workers VPC connectivity service

Path: API Reference › Workers VPC › Services

`POST /accounts/{account_id}/connectivity/directory/services`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/connectivity/directory/services`

Creates a new Workers VPC connectivity service in the account.

Accepted token permissions (at least one required): `Connectivity Directory Admin`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`connectivity-services-post.path.account_id`; string, required) — Account identifier
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

Every option has:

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

One of the following, each adding:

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

Discriminator: `type`

## Example requests

### HTTP service with defaults

```json
{
  "host": {
    "hostname": "api.example.com",
    "resolver_network": {
      "tunnel_id": "0191dce4-9ab4-7fce-b660-8e5dec5172da"
    }
  },
  "name": "web-server",
  "type": "http"
}
```

### HTTP service with hostname

```json
{
  "host": {
    "hostname": "api.example.com",
    "resolver_network": {
      "resolver_ips": [
        "10.0.0.1",
        "10.0.0.2"
      ],
      "tunnel_id": "0191dce4-9ab4-7fce-b660-8e5dec5172da"
    }
  },
  "https_port": 443,
  "name": "api-gateway",
  "type": "http"
}
```

### HTTP service with IPv4 host

```json
{
  "host": {
    "ipv4": "10.0.0.1",
    "network": {
      "tunnel_id": "0191dce4-9ab4-7fce-b660-8e5dec5172da"
    }
  },
  "http_port": 8080,
  "https_port": 8443,
  "name": "web-server",
  "type": "http"
}
```

### TCP service with explicit port

```json
{
  "host": {
    "ipv4": "10.0.0.1",
    "network": {
      "tunnel_id": "0191dce4-9ab4-7fce-b660-8e5dec5172da"
    }
  },
  "name": "postgres-db",
  "tcp_port": 5432,
  "type": "tcp"
}
```

### TCP service with app protocol

```json
{
  "app_protocol": "postgresql",
  "host": {
    "hostname": "db.example.com",
    "resolver_network": {
      "tunnel_id": "0191dce4-9ab4-7fce-b660-8e5dec5172da"
    }
  },
  "name": "postgres-db",
  "tcp_port": 5432,
  "type": "tcp"
}
```

## Code samples

### cf CLI

```cf
cf workers-vpc services create \
    --name <name> \
    --type <type>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/connectivity/directory/services \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"host":{"hostname":"api.example.com","resolver_network":{"tunnel_id":"0191dce4-9ab4-7fce-b660-8e5dec5172da"}},"name":"web-server","type":"http"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const service = await client.connectivity.directory.services.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  host: {
    hostname: 'api.example.com',
    resolver_network: { tunnel_id: '0191dce4-9ab4-7fce-b660-8e5dec5172da' },
  },
  name: 'web-server',
  type: 'http',
});

console.log(service);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
service = client.connectivity.directory.services.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    host={
        "hostname": "api.example.com",
        "resolver_network": {
            "tunnel_id": "0191dce4-9ab4-7fce-b660-8e5dec5172da"
        },
    },
    name="web-server",
    type="http",
)
print(service)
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
  service, err := client.Connectivity.Directory.Services.New(context.TODO(), connectivity.DirectoryServiceNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Body: connectivity.DirectoryServiceNewParamsBodyInfraHTTPServiceConfig{
      Host: cloudflare.F[connectivity.DirectoryServiceNewParamsBodyInfraHTTPServiceConfigHostUnion](connectivity.DirectoryServiceNewParamsBodyInfraHTTPServiceConfigHostInfraHostnameHost{
        Hostname: cloudflare.F("api.example.com"),
        ResolverNetwork: cloudflare.F(connectivity.DirectoryServiceNewParamsBodyInfraHTTPServiceConfigHostInfraHostnameHostResolverNetwork{
          TunnelID: cloudflare.F("0191dce4-9ab4-7fce-b660-8e5dec5172da"),
        }),
      }),
      Name: cloudflare.F("web-server"),
      Type: cloudflare.F(connectivity.DirectoryServiceNewParamsBodyInfraHTTPServiceConfigTypeHTTP),
    },
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", service)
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

Successfully created Workers VPC connectivity service.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "created_at": "2024-01-15T09:30:00Z",
    "host": {
      "hostname": "api.example.com",
      "resolver_network": {
        "tunnel_id": "0191dce4-9ab4-7fce-b660-8e5dec5172da"
      }
    },
    "name": "web-server",
    "service_id": "550e8400-e29b-41d4-a716-446655440000",
    "type": "http",
    "updated_at": "2024-01-15T09:30:00Z"
  },
  "success": true
}
```

- `errors` (`connectivity-services-post.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`connectivity-services-post.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`connectivity-services-post.response.200.errors.message`; string, required)
  - `documentation_url` (`connectivity-services-post.response.200.errors.documentation_url`; string, optional)
  - `source` (`connectivity-services-post.response.200.errors.source`; object, optional)
    - `pointer` (`connectivity-services-post.response.200.errors.source.pointer`; string, optional)
- `messages` (`connectivity-services-post.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`connectivity-services-post.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`connectivity-services-post.response.200.messages.message`; string, required)
  - `documentation_url` (`connectivity-services-post.response.200.messages.documentation_url`; string, optional)
  - `source` (`connectivity-services-post.response.200.messages.source`; object, optional)
    - `pointer` (`connectivity-services-post.response.200.messages.source.pointer`; string, optional)
- `success` (`connectivity-services-post.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`connectivity-services-post.response.200.result`; infra\_ServiceConfig, optional)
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

Failed to create Workers VPC connectivity service.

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

- `errors` (`connectivity-services-post.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`connectivity-services-post.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`connectivity-services-post.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`connectivity-services-post.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers-vpc/services/methods/create/index.md
