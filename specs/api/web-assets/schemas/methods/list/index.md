---
title: "Export web and API operations as OpenAPI schemas"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Export web and API operations as OpenAPI schemas

Path: API Reference › Web Assets › Schemas

`GET /zones/{zone_id}/api_gateway/schemas`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/api_gateway/schemas`

Returns tracked web and API operations and their feature configuration rendered as OpenAPI schemas.

Accepted token permissions (at least one required): `Account API Gateway`, `Account API Gateway Read`, `Domain API Gateway`, `Domain API Gateway Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `zone_id` (`api-shield-endpoint-management-retrieve-operations-and-features-as-open-api-schemas.path.zone_id`; string, required) — Identifier.
  - maxLength: `32`

## Query parameters

- `host` (`api-shield-endpoint-management-retrieve-operations-and-features-as-open-api-schemas.query.host`; array of string, optional) — Receive schema only for the given host(s).
- `feature` (`api-shield-endpoint-management-retrieve-operations-and-features-as-open-api-schemas.query.feature`; array of string, optional) — Add feature(s) to the results. The feature name that is given here corresponds to the resulting feature object. Have a look at the top-level object description for more details on the specific meaning.
  - example: `["thresholds"]`
- `include_schema_kind` (`api-shield-endpoint-management-retrieve-operations-and-features-as-open-api-schemas.query.include_schema_kind`; array of string, optional) — Schema kinds to include in exported OpenAPI schemas.

## Code samples

### cf CLI

```cf
cf web-assets schemas list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/api_gateway/schemas \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const schemas = await client.apiGateway.schemas.list({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(schemas.schemas);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
schemas = client.api_gateway.schemas.list(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(schemas.schemas)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/api_gateway"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  schemas, err := client.APIGateway.Schemas.List(context.TODO(), api_gateway.SchemaListParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", schemas.Schemas)
}

```

## Responses

### 200

Retrieve operations and features as OpenAPI schemas response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "schemas": [
      {
        "info": {
          "title": "OpenAPI JSON schema for www.example.com",
          "version": "1.0"
        },
        "openapi": "3.0.0",
        "paths": {
          "... Further paths ...": {},
          "/api/v1/users/{var1}": {
            "get": {
              "parameters": [
                {
                  "name": "var1",
                  "in": "path",
                  "required": true,
                  "schema": {
                    "type": "string"
                  }
                }
              ]
            }
          }
        },
        "servers": [
          {
            "url": "www.example.com"
          }
        ]
      }
    ],
    "timestamp": "string"
  }
}
```

- `errors` (`api-shield-endpoint-management-retrieve-operations-and-features-as-open-api-schemas.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`api-shield-endpoint-management-retrieve-operations-and-features-as-open-api-schemas.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`api-shield-endpoint-management-retrieve-operations-and-features-as-open-api-schemas.response.200.errors.message`; string, required)
  - `documentation_url` (`api-shield-endpoint-management-retrieve-operations-and-features-as-open-api-schemas.response.200.errors.documentation_url`; string, optional)
  - `source` (`api-shield-endpoint-management-retrieve-operations-and-features-as-open-api-schemas.response.200.errors.source`; object, optional)
    - `pointer` (`api-shield-endpoint-management-retrieve-operations-and-features-as-open-api-schemas.response.200.errors.source.pointer`; string, optional)
- `messages` (`api-shield-endpoint-management-retrieve-operations-and-features-as-open-api-schemas.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`api-shield-endpoint-management-retrieve-operations-and-features-as-open-api-schemas.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`api-shield-endpoint-management-retrieve-operations-and-features-as-open-api-schemas.response.200.messages.message`; string, required)
  - `documentation_url` (`api-shield-endpoint-management-retrieve-operations-and-features-as-open-api-schemas.response.200.messages.documentation_url`; string, optional)
  - `source` (`api-shield-endpoint-management-retrieve-operations-and-features-as-open-api-schemas.response.200.messages.source`; object, optional)
    - `pointer` (`api-shield-endpoint-management-retrieve-operations-and-features-as-open-api-schemas.response.200.messages.source.pointer`; string, optional)
- `success` (`api-shield-endpoint-management-retrieve-operations-and-features-as-open-api-schemas.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`api-shield-endpoint-management-retrieve-operations-and-features-as-open-api-schemas.response.200.result`; object, required)
  - `schemas` (`api-shield-endpoint-management-retrieve-operations-and-features-as-open-api-schemas.response.200.result.schemas`; array of object, optional)
  - `timestamp` (`api-shield-endpoint-management-retrieve-operations-and-features-as-open-api-schemas.response.200.result.timestamp`; string, optional)

### 4XX

Retrieve operations and features as OpenAPI schemas response failure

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

- `errors` (`api-shield-endpoint-management-retrieve-operations-and-features-as-open-api-schemas.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`api-shield-endpoint-management-retrieve-operations-and-features-as-open-api-schemas.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`api-shield-endpoint-management-retrieve-operations-and-features-as-open-api-schemas.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`api-shield-endpoint-management-retrieve-operations-and-features-as-open-api-schemas.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/web-assets/schemas/methods/list/index.md
