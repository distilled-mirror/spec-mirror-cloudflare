---
title: "Retrieve all operations from a schema"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Retrieve all operations from a schema

> **Deprecated.**

Path: API Reference › API Security › Schema Validation › Legacy › Schemas › Operations

`GET /zones/{zone_id}/api_gateway/user_schemas/{schema_id}/operations`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/api_gateway/user_schemas/{schema_id}/operations`

Retrieves all operations from the schema. Operations that already exist in API Shield Endpoint Management will be returned as full operations. Deprecated; use `/zones/{zone_id}/schema_validation/schemas/{schema_id}/operations` instead.

Accepted token permissions (at least one required): `Account API Gateway`, `Account API Gateway Read`, `Domain API Gateway`, `Domain API Gateway Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `schema_id` (`api-shield-schema-validation-extract-operations-from-schema.path.schema_id`; string, required) — Identifier for the schema-ID
  - format: `uuid` · maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `zone_id` (`api-shield-schema-validation-extract-operations-from-schema.path.zone_id`; string, required) — Identifier.
  - maxLength: `32`

## Query parameters

- `feature` (`api-shield-schema-validation-extract-operations-from-schema.query.feature`; array of string, optional) — Add feature(s) to the results. The feature name that is given here corresponds to the resulting feature object. Have a look at the top-level object description for more details on the specific meaning.
  - example: `["thresholds"]`
- `host` (`api-shield-schema-validation-extract-operations-from-schema.query.host`; array of string, optional) — Filter results to only include the specified hosts.
- `method` (`api-shield-schema-validation-extract-operations-from-schema.query.method`; array of string, optional) — Filter results to only include the specified HTTP methods.
- `endpoint` (`api-shield-schema-validation-extract-operations-from-schema.query.endpoint`; string, optional) — Filter results to only include endpoints containing this pattern.
  - example: `"/api/v1"`
- `page` (`api-shield-schema-validation-extract-operations-from-schema.query.page`; integer, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `per_page` (`api-shield-schema-validation-extract-operations-from-schema.query.per_page`; integer, optional) — Maximum number of results per page.
  - maximum: `50` · minimum: `5` · default: `20`
- `operation_status` (`api-shield-schema-validation-extract-operations-from-schema.query.operation_status`; string, optional) — Filter results by whether operations exist in API Shield Endpoint Management or not. `new` will just return operations from the schema that do not exist in API Shield Endpoint Management. `existing` will just return operations from the schema that already exist in API Shield Endpoint Management.
  - one of `"new"`, `"existing"` · example: `"new"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/api_gateway/user_schemas/$SCHEMA_ID/operations \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const operationListResponse of client.apiGateway.userSchemas.operations.list(
  'f174e90a-fafe-4643-bbbc-4a0ed4fc8415',
  { zone_id: '023e105f4ecef8ad9ca31a8372d0c353' },
)) {
  console.log(operationListResponse);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.api_gateway.user_schemas.operations.list(
    schema_id="f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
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
  "github.com/cloudflare/cloudflare-go/api_gateway"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.APIGateway.UserSchemas.Operations.List(
    context.TODO(),
    "f174e90a-fafe-4643-bbbc-4a0ed4fc8415",
    api_gateway.UserSchemaOperationListParams{
      ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Retrieve all operations from a schema response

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
      "endpoint": "/api/v1/users/{var1}",
      "host": "www.example.com",
      "method": "GET",
      "last_updated": "string",
      "operation_id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
    }
  ]
}
```

- `errors` (`api-shield-schema-validation-extract-operations-from-schema.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`api-shield-schema-validation-extract-operations-from-schema.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`api-shield-schema-validation-extract-operations-from-schema.response.200.errors.message`; string, required)
  - `documentation_url` (`api-shield-schema-validation-extract-operations-from-schema.response.200.errors.documentation_url`; string, optional)
  - `source` (`api-shield-schema-validation-extract-operations-from-schema.response.200.errors.source`; object, optional)
    - `pointer` (`api-shield-schema-validation-extract-operations-from-schema.response.200.errors.source.pointer`; string, optional)
- `messages` (`api-shield-schema-validation-extract-operations-from-schema.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`api-shield-schema-validation-extract-operations-from-schema.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`api-shield-schema-validation-extract-operations-from-schema.response.200.messages.message`; string, required)
  - `documentation_url` (`api-shield-schema-validation-extract-operations-from-schema.response.200.messages.documentation_url`; string, optional)
  - `source` (`api-shield-schema-validation-extract-operations-from-schema.response.200.messages.source`; object, optional)
    - `pointer` (`api-shield-schema-validation-extract-operations-from-schema.response.200.messages.source.pointer`; string, optional)
- `success` (`api-shield-schema-validation-extract-operations-from-schema.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`api-shield-schema-validation-extract-operations-from-schema.response.200.result`; array\<any of\>, required)
  - every option has:
    - `endpoint` (`<option>.endpoint`; string, required) — The endpoint which can contain path parameter templates in curly braces, each will be replaced from left to right with {varN}, starting with {var1}, during insertion. This will further be Cloudflare-normalized upon insertion. See: https://developers.cloudflare.com/rules/normalization/how-it-works/.
      - format: `uri-template` · maxLength: `4096` · pattern: `^/.*$` · example: `"/api/v1/users/{var1}"`
    - `host` (`<option>.host`; string, required) — RFC3986-compliant host.
      - format: `hostname` · maxLength: `255` · example: `"www.example.com"`
    - `method` (`<option>.method`; string, required) — The HTTP method used to access the endpoint.
      - one of `"GET"`, `"POST"`, `"HEAD"`, `"OPTIONS"`, `"PUT"`, `"DELETE"`, `"CONNECT"`, `"PATCH"`, `"TRACE"` · example: `"GET"`
  - any of the following, each adding:
    - `api-shield_operation`
      - `last_updated` (`api-shield_operation.last_updated`; string, required)
        - format: `date-time` · example: `"2014-01-01T05:20:00.12345Z"`
      - `operation_id` (`api-shield_operation.operation_id`; string, required) — UUID.
        - maxLength: `36` · minLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
      - `features` (`api-shield_operation.features`; api-shield\_operation\_features, optional)
        - any of the following: `api-shield_operation_feature_thresholds`, `api-shield_operation_feature_parameter_schemas`, `api-shield_operation_feature_api_routing`, `api-shield_operation_feature_confidence_intervals`, `api-shield_operation_feature_schema_info`
    - `api-shield_basic_operation`
- `result_info` (`api-shield-schema-validation-extract-operations-from-schema.response.200.result_info`; object, optional)
  - `count` (`api-shield-schema-validation-extract-operations-from-schema.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`api-shield-schema-validation-extract-operations-from-schema.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`api-shield-schema-validation-extract-operations-from-schema.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`api-shield-schema-validation-extract-operations-from-schema.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`api-shield-schema-validation-extract-operations-from-schema.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`

### 4XX

Retrieve all operations from a schema response failure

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

- `errors` (`api-shield-schema-validation-extract-operations-from-schema.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`api-shield-schema-validation-extract-operations-from-schema.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`api-shield-schema-validation-extract-operations-from-schema.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`api-shield-schema-validation-extract-operations-from-schema.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/api-security/schema-validation/legacy/schemas/operations/methods/list/index.md
