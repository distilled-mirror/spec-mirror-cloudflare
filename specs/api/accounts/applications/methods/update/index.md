---
title: "Update application"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update application

Path: API Reference › Accounts › Applications

`PATCH /accounts/{account_id}/resource-library/applications/{id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/resource-library/applications/{id}`

Replace the supplied network matchers for a custom application and create a new version. Omitted matcher lists remain unchanged; send an empty list to clear a matcher type.

Accepted token permissions (at least one required): `Zero Trust Write`, `Resource Library Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`updateResourceLibraryApplication.path.account_id`; string, required) — Account ID.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `id` (`updateResourceLibraryApplication.path.id`; integer, required) — Application ID.
  - format: `int64` · maximum: `4294967295` · minimum: `0` · example: `498`

## Request body

_Required._

- `hostnames` (`updateResourceLibraryApplication.hostnames`; array of string, optional) — Hostnames matched by the application.
  - example: `["example.com","foo.com"]`
- `ip_subnets` (`updateResourceLibraryApplication.ip_subnets`; array of string, optional) — IP subnets for this application. Custom application create and update requests accept IPv4 prefix lengths /8 through /32 and IPv6 prefix lengths /32 through /128.
  - example: `["192.168.1.0/24","2001:db8::/48"]`
- `port_protocols` (`updateResourceLibraryApplication.port_protocols`; array of string, optional) — Ports matched by the application, in `protocol/port` or inclusive `protocol/start-end` format (for example, `tcp/443` or `udp/10000-20000`). TCP and UDP ports must be between 0 and 65535.
  - example: `["tcp/443","udp/10000-20000"]`
- `support_domains` (`updateResourceLibraryApplication.support_domains`; array of string, optional) — Support domains matched by the application.
  - example: `["example.com","foo.com"]`

## Example request

```json
{
  "hostnames": [
    "example.com",
    "foo.com"
  ],
  "ip_subnets": [
    "192.168.1.0/24",
    "2001:db8::/48"
  ],
  "port_protocols": [
    "tcp/443",
    "udp/10000-20000"
  ],
  "support_domains": [
    "example.com",
    "foo.com"
  ]
}
```

## Code samples

### cf CLI

```cf
cf accounts applications update <id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/resource-library/applications/$ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"hostnames":["example.com","foo.com"],"ip_subnets":["192.168.1.0/24","2001:db8::/48"],"port_protocols":["tcp/443","udp/10000-20000"],"support_domains":["example.com","foo.com"]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const application = await client.zeroTrust.resourceLibrary.applications.update(498, {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(application.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
application = client.zero_trust.resource_library.applications.update(
    id=498,
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(application.id)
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
  application, err := client.ZeroTrust.ResourceLibrary.Applications.Update(
    context.TODO(),
    int64(498),
    zero_trust.ResourceLibraryApplicationUpdateParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", application.ID)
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

Update application response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "application_confidence_score": 0.92,
    "application_score_composition": {
      "categories": [
        {
          "confidence": 0.95,
          "name": "Security"
        }
      ],
      "plan": "free"
    },
    "application_source": "cloudflare",
    "application_type": "Human Resources",
    "application_type_description": "Applications used to manage employees and workforce tools.",
    "category_id": 12,
    "created_at": "2025-01-01T00:00:00Z",
    "gen_ai_score": 1.5,
    "hostnames": [
      "example.com",
      "foo.com"
    ],
    "human_id": "HR",
    "id": 498,
    "ip_subnets": [
      "192.168.1.0/24",
      "2001:db8::/48"
    ],
    "name": "HR",
    "port_protocols": [
      "tcp/443",
      "udp/10000-20000"
    ],
    "support_domains": [
      "example.com",
      "foo.com"
    ],
    "supported": [
      "GATEWAY",
      "ACCESS"
    ],
    "updated_at": "2025-01-01T00:00:00Z",
    "version": "2025-01-01T00:00:00Z"
  }
}
```

- `errors` (`updateResourceLibraryApplication.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`updateResourceLibraryApplication.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`updateResourceLibraryApplication.response.200.errors.message`; string, required)
  - `documentation_url` (`updateResourceLibraryApplication.response.200.errors.documentation_url`; string, optional)
  - `source` (`updateResourceLibraryApplication.response.200.errors.source`; object, optional)
    - `pointer` (`updateResourceLibraryApplication.response.200.errors.source.pointer`; string, optional)
- `messages` (`updateResourceLibraryApplication.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`updateResourceLibraryApplication.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`updateResourceLibraryApplication.response.200.messages.message`; string, required)
  - `documentation_url` (`updateResourceLibraryApplication.response.200.messages.documentation_url`; string, optional)
  - `source` (`updateResourceLibraryApplication.response.200.messages.source`; object, optional)
    - `pointer` (`updateResourceLibraryApplication.response.200.messages.source.pointer`; string, optional)
- `success` (`updateResourceLibraryApplication.response.200.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`updateResourceLibraryApplication.response.200.result`; object, optional)
  - `application_confidence_score` (`updateResourceLibraryApplication.response.200.result.application_confidence_score`; number, required) — Confidence score for the application. Returns -1 when no score is available.
    - format: `float` · example: `0.92`
  - `application_source` (`updateResourceLibraryApplication.response.200.result.application_source`; string, required) — Returns the application source.
    - example: `"cloudflare"`
  - `application_type` (`updateResourceLibraryApplication.response.200.result.application_type`; string, required) — Returns the application type.
    - example: `"Human Resources"`
  - `application_type_description` (`updateResourceLibraryApplication.response.200.result.application_type_description`; string, required) — Returns the application type description.
    - example: `"Applications used to manage employees and workforce tools."`
  - `category_id` (`updateResourceLibraryApplication.response.200.result.category_id`; integer, required) — Numeric identifier for an application category.
    - format: `int64` · maximum: `4294967295` · minimum: `1` · example: `12`
  - `created_at` (`updateResourceLibraryApplication.response.200.result.created_at`; string, required) — Returns the application creation time.
    - example: `"2025-01-01T00:00:00Z"`
  - `gen_ai_score` (`updateResourceLibraryApplication.response.200.result.gen_ai_score`; number, required) — GenAI score for the application. Returns -1 when no score is available.
    - format: `float` · example: `1.5`
  - `hostnames` (`updateResourceLibraryApplication.response.200.result.hostnames`; array of string, required) — Hostnames matched by the application.
    - example: `["example.com","foo.com"]`
  - `human_id` (`updateResourceLibraryApplication.response.200.result.human_id`; string, required) — Human-readable identifier for the application.
    - example: `"HR"`
  - `id` (`updateResourceLibraryApplication.response.200.result.id`; integer, required) — Numeric identifier for the application.
    - format: `int64` · maximum: `4294967295` · minimum: `0` · example: `498`
  - `ip_subnets` (`updateResourceLibraryApplication.response.200.result.ip_subnets`; array of string, required) — IP subnets for this application. Custom application create and update requests accept IPv4 prefix lengths /8 through /32 and IPv6 prefix lengths /32 through /128.
    - example: `["192.168.1.0/24","2001:db8::/48"]`
  - `name` (`updateResourceLibraryApplication.response.200.result.name`; string, required) — Application name.
    - example: `"HR"`
  - `port_protocols` (`updateResourceLibraryApplication.response.200.result.port_protocols`; array of string, required) — Ports matched by the application, in `protocol/port` or inclusive `protocol/start-end` format (for example, `tcp/443` or `udp/10000-20000`). TCP and UDP ports must be between 0 and 65535.
    - example: `["tcp/443","udp/10000-20000"]`
  - `support_domains` (`updateResourceLibraryApplication.response.200.result.support_domains`; array of string, required) — Support domains matched by the application.
    - example: `["example.com","foo.com"]`
  - `supported` (`updateResourceLibraryApplication.response.200.result.supported`; array of string, required) — Cloudflare products that support this application.
    - one of `"GATEWAY"`, `"ACCESS"`, `"CASB"` · example: `["GATEWAY","ACCESS"]`
  - `updated_at` (`updateResourceLibraryApplication.response.200.result.updated_at`; string, required) — Returns the application update time.
    - example: `"2025-01-01T00:00:00Z"`
  - `version` (`updateResourceLibraryApplication.response.200.result.version`; string, required) — Returns the application version.
    - example: `"2025-01-01T00:00:00Z"`
  - `application_score_composition` (`updateResourceLibraryApplication.response.200.result.application_score_composition`; object, optional, nullable) — Returns the score composition breakdown for the application.
    - example: `{"categories":[{"confidence":0.95,"name":"Security"}],"plan":"free"}`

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

- `errors` (`updateResourceLibraryApplication.response.403.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`updateResourceLibraryApplication.response.403.messages`; array of object, required)
  - example: `[]`
- `result` (`updateResourceLibraryApplication.response.403.result`; object, required, nullable)
  - one of `null`
- `success` (`updateResourceLibraryApplication.response.403.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`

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

- `Retry-After` (`updateResourceLibraryApplication.response.429.header.Retry-After`; integer, optional) — Minimum number of seconds to wait before retrying the request.
  - minimum: `1` · example: `1`

Body:

- `errors` (`updateResourceLibraryApplication.response.429.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`updateResourceLibraryApplication.response.429.messages`; array of object, required)
  - example: `[]`
- `result` (`updateResourceLibraryApplication.response.429.result`; object, required, nullable)
  - one of `null`
- `success` (`updateResourceLibraryApplication.response.429.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`

### 4XX

Update application response failure.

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

- `errors` (`updateResourceLibraryApplication.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`updateResourceLibraryApplication.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`updateResourceLibraryApplication.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`updateResourceLibraryApplication.response.4XX.success`; boolean, required) — Indicates whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/accounts/applications/methods/update/index.md
