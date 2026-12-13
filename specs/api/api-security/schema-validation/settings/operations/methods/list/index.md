---
title: "List per-operation schema validation settings"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List per-operation schema validation settings

Path: API Reference › API Security › Schema Validation › Settings › Operations

`GET /zones/{zone_id}/schema_validation/settings/operations`

URL: `https://api.cloudflare.com/client/v4/zones/{zone_id}/schema_validation/settings/operations`

Lists per-operation schema validation settings configured for the zone.

Accepted token permissions (at least one required): `Account API Gateway`, `Account API Gateway Read`, `Domain API Gateway`, `Domain API Gateway Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `zone_id` (`schema-validation-list-per-operation-settings.path.zone_id`; string, required) — Identifier.
  - maxLength: `32`

## Query parameters

- `page` (`schema-validation-list-per-operation-settings.query.page`; integer, optional) — Page number of paginated results.
  - minimum: `1` · default: `1`
- `per_page` (`schema-validation-list-per-operation-settings.query.per_page`; integer, optional) — Maximum number of results per page.
  - maximum: `50` · minimum: `5` · default: `20`

## Code samples

### cf CLI

```cf
cf api-security schema-validation settings operations list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/zones/$ZONE_ID/schema_validation/settings/operations \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const operationListResponse of client.schemaValidation.settings.operations.list({
  zone_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(operationListResponse.operation_id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.schema_validation.settings.operations.list(
    zone_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.operation_id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/schema_validation"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.SchemaValidation.Settings.Operations.List(context.TODO(), schema_validation.SettingOperationListParams{
    ZoneID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_schema_validation_operation_settings_list" "example_schema_validation_operation_settings_list" {
  zone_id = "023e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

Success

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
      "mitigation_action": "block",
      "operation_id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
    }
  ]
}
```

- `errors` (`schema-validation-list-per-operation-settings.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`schema-validation-list-per-operation-settings.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`schema-validation-list-per-operation-settings.response.200.errors.message`; string, required)
  - `documentation_url` (`schema-validation-list-per-operation-settings.response.200.errors.documentation_url`; string, optional)
  - `source` (`schema-validation-list-per-operation-settings.response.200.errors.source`; object, optional)
    - `pointer` (`schema-validation-list-per-operation-settings.response.200.errors.source.pointer`; string, optional)
- `messages` (`schema-validation-list-per-operation-settings.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`schema-validation-list-per-operation-settings.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`schema-validation-list-per-operation-settings.response.200.messages.message`; string, required)
  - `documentation_url` (`schema-validation-list-per-operation-settings.response.200.messages.documentation_url`; string, optional)
  - `source` (`schema-validation-list-per-operation-settings.response.200.messages.source`; object, optional)
    - `pointer` (`schema-validation-list-per-operation-settings.response.200.messages.source.pointer`; string, optional)
- `success` (`schema-validation-list-per-operation-settings.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`schema-validation-list-per-operation-settings.response.200.result`; array of object, required)
  - `mitigation_action` (`schema-validation-list-per-operation-settings.response.200.result.mitigation_action`; string, required) — When set, this applies a mitigation action to this operation which supersedes a global schema validation setting just for this operation - `"log"` - log request when request does not conform to schema for this operation - `"block"` - deny access to the site when request does not conform to schema for this operation - `"none"` - will skip mitigation for this operation
    - one of `"log"`, `"block"`, `"none"` · example: `"block"`
  - `operation_id` (`schema-validation-list-per-operation-settings.response.200.result.operation_id`; string, required) — UUID.
    - maxLength: `36` · minLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `result_info` (`schema-validation-list-per-operation-settings.response.200.result_info`; object, optional)
  - `count` (`schema-validation-list-per-operation-settings.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`schema-validation-list-per-operation-settings.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`schema-validation-list-per-operation-settings.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`schema-validation-list-per-operation-settings.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`schema-validation-list-per-operation-settings.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`

### 4XX

Failure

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

- `errors` (`schema-validation-list-per-operation-settings.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`schema-validation-list-per-operation-settings.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`schema-validation-list-per-operation-settings.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`schema-validation-list-per-operation-settings.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/api-security/schema-validation/settings/operations/methods/list/index.md
