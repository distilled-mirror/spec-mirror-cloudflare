---
title: "List tables in namespace"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List tables in namespace

Path: API Reference › Basin Catalog › Namespaces › Tables

`GET /accounts/{account_id}/basin-catalog/{bucket_name}/namespaces/{namespace}/tables`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/basin-catalog/{bucket_name}/namespaces/{namespace}/tables`

Returns a list of tables in the specified namespace within a Basin Catalog.
Supports pagination for efficient traversal of large table collections.

Accepted token permissions (at least one required): `Workers R2 SQL Read`, `Workers R2 Data Catalog Write`, `Workers R2 Data Catalog Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`basin-list-tables.path.account_id`; string, required) — Identifies the account.
  - pattern: `^[a-fA-F0-9]{32}$` · example: `"0123456789abcdef0123456789abcdef"`
- `bucket_name` (`basin-list-tables.path.bucket_name`; string, required) — Specifies the R2 bucket name.
  - maxLength: `63` · minLength: `3` · pattern: `^[a-z0-9]([a-z0-9\-]*[a-z0-9])?$` · example: `"my-data-bucket"`
- `namespace` (`basin-list-tables.path.namespace`; string, required) — The namespace identifier. For nested namespaces, use %1F as separator (e.g., "bronze%1Fanalytics").
  - example: `"bronze"`

## Query parameters

- `page_token` (`basin-list-tables.query.page_token`; string, optional) — Opaque pagination token from a previous response. Use this to fetch the next page of results.
  - example: `"MSYxNzU5NzU2MTI4NTU2Njk2JjAxOTliOWEzLTkxMmUtN2ZhMS05YzllLTg5MTAxMGQzYTg0MQ"`
- `page_size` (`basin-list-tables.query.page_size`; integer, optional) — Maximum number of tables to return per page. Defaults to 100, maximum 1000.
  - maximum: `1000` · minimum: `1` · default: `100` · example: `100`
- `return_uuids` (`basin-list-tables.query.return_uuids`; boolean, optional) — Whether to include table UUIDs in the response. Set to true to receive the table_uuids array.
  - default: `false` · example: `true`
- `return_details` (`basin-list-tables.query.return_details`; boolean, optional) — Whether to include additional metadata (timestamps, locations). When true, response includes created_at, updated_at, metadata_locations, and locations arrays.
  - default: `false` · example: `true`

## Code samples

### cf CLI

```cf
cf basin-catalog namespaces tables list \
    --bucket-name <bucket-name> \
    --namespace <namespace>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/basin-catalog/$BUCKET_NAME/namespaces/$NAMESPACE/tables \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const tables = await client.basinCatalog.namespaces.tables.list('bronze', {
  account_id: '0123456789abcdef0123456789abcdef',
  bucket_name: 'my-data-bucket',
});

console.log(tables.identifiers);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
tables = client.basin_catalog.namespaces.tables.list(
    namespace="bronze",
    account_id="0123456789abcdef0123456789abcdef",
    bucket_name="my-data-bucket",
)
print(tables.identifiers)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/basin_catalog"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  tables, err := client.BasinCatalog.Namespaces.Tables.List(
    context.TODO(),
    "my-data-bucket",
    "bronze",
    basin_catalog.NamespaceTableListParams{
      AccountID: cloudflare.F("0123456789abcdef0123456789abcdef"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", tables.Identifiers)
}

```

## Responses

### 200

List of tables retrieved successfully.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "details": [
      {
        "created_at": "2025-10-07T10:00:00Z",
        "identifier": {
          "name": "events",
          "namespace": [
            "bronze"
          ]
        },
        "location": "s3://my-bucket/__r2_data_catalog/wh-id/table-id/",
        "metadata_location": "s3://my-bucket/__r2_data_catalog/wh-id/table-id/metadata/v1.metadata.json",
        "table_uuid": "0199b9a1-28a0-71e0-a73e-b0fc32c8468e",
        "updated_at": "2025-10-07T15:00:00Z"
      },
      {
        "created_at": "2025-10-07T10:30:00Z",
        "identifier": {
          "name": "users",
          "namespace": [
            "bronze"
          ]
        },
        "location": "s3://my-bucket/__r2_data_catalog/wh-id/table-id-2/",
        "metadata_location": "s3://my-bucket/__r2_data_catalog/wh-id/table-id-2/metadata/v2.metadata.json",
        "table_uuid": "0199b9a1-3c74-7731-bf53-d8c67ead079d",
        "updated_at": "2025-10-07T16:00:00Z"
      }
    ],
    "identifiers": [
      {
        "name": "events",
        "namespace": [
          "bronze"
        ]
      },
      {
        "name": "users",
        "namespace": [
          "bronze"
        ]
      }
    ],
    "next_page_token": null,
    "table_uuids": [
      "0199b9a1-28a0-71e0-a73e-b0fc32c8468e",
      "0199b9a1-3c74-7731-bf53-d8c67ead079d"
    ]
  },
  "success": true
}
```

- `errors` (`basin-list-tables.response.200.errors`; array of object, required) — Contains errors if the API call was unsuccessful.
  - `code` (`basin-list-tables.response.200.errors.code`; integer, required) — Specifies the error code.
  - `message` (`basin-list-tables.response.200.errors.message`; string, required) — Describes the error.
- `messages` (`basin-list-tables.response.200.messages`; array of object, required) — Contains informational messages.
  - `code` (`basin-list-tables.response.200.messages.code`; integer, required) — Specifies the message code.
  - `message` (`basin-list-tables.response.200.messages.message`; string, required) — Contains the message text.
- `success` (`basin-list-tables.response.200.success`; boolean, required) — Indicates whether the API call was successful.
  - example: `true`
- `result` (`basin-list-tables.response.200.result`; object, optional) — Contains the list of tables with optional pagination.
  - `identifiers` (`basin-list-tables.response.200.result.identifiers`; array of object, required) — Lists tables in the namespace.
    - `name` (`basin-list-tables.response.200.result.identifiers.name`; string, required) — Specifies the table name.
      - example: `"events"`
    - `namespace` (`basin-list-tables.response.200.result.identifiers.namespace`; array of string, required) — Specifies the hierarchical namespace parts as an array of strings. For example, ["bronze", "analytics"] represents the namespace "bronze.analytics".
      - example: `["bronze","analytics"]`
  - `details` (`basin-list-tables.response.200.result.details`; array of object, optional, nullable) — Contains detailed metadata for each table when return_details is true. Each object includes identifier, UUID, timestamps, and locations.
    - `identifier` (`basin-list-tables.response.200.result.details.identifier`; object, required) — Specifies a unique table identifier within a catalog.
      - `name` (`basin-list-tables.response.200.result.details.identifier.name`; string, required) — Specifies the table name.
        - example: `"events"`
      - `namespace` (`basin-list-tables.response.200.result.details.identifier.namespace`; array of string, required) — Specifies the hierarchical namespace parts as an array of strings. For example, ["bronze", "analytics"] represents the namespace "bronze.analytics".
        - example: `["bronze","analytics"]`
    - `table_uuid` (`basin-list-tables.response.200.result.details.table_uuid`; string, required) — Contains the UUID that persists across renames.
      - format: `uuid`
    - `created_at` (`basin-list-tables.response.200.result.details.created_at`; string, optional, nullable) — Indicates the creation timestamp in ISO 8601 format.
      - format: `date-time`
    - `location` (`basin-list-tables.response.200.result.details.location`; string, optional, nullable) — Specifies the base S3 URI for table storage location.
    - `metadata_location` (`basin-list-tables.response.200.result.details.metadata_location`; string, optional, nullable) — Contains the S3 URI to table metadata file. Null for staged tables.
    - `updated_at` (`basin-list-tables.response.200.result.details.updated_at`; string, optional, nullable) — Shows the last update timestamp in ISO 8601 format. Null if never updated.
      - format: `date-time`
  - `next_page_token` (`basin-list-tables.response.200.result.next_page_token`; string, optional, nullable) — Use this opaque token to fetch the next page of results. A null or absent value indicates the last page.
    - example: `"MSYxNzU5NzU2MTI4NTU2Njk2JjAxOTliOWEzLTkxMmUtN2ZhMS05YzllLTg5MTAxMGQzYTg0MQ"`
  - `table_uuids` (`basin-list-tables.response.200.result.table_uuids`; array of string, optional, nullable) — Contains UUIDs for each table when return_uuids is true. The order corresponds to the identifiers array.
    - format: `uuid` · example: `["0199b9a1-28a0-71e0-a73e-b0fc32c8468e","0199b9a1-3c74-7731-bf53-d8c67ead079d"]`

### 400

Bad request (e.g., invalid page_size, malformed namespace).

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {}
  ],
  "success": false
}
```

- `errors` (`basin-list-tables.response.400.errors`; array of object, optional)
  - `code` (`basin-list-tables.response.400.errors.code`; integer, optional)
  - `message` (`basin-list-tables.response.400.errors.message`; string, optional)
- `messages` (`basin-list-tables.response.400.messages`; array of object, optional)
- `success` (`basin-list-tables.response.400.success`; boolean, optional)
  - one of `false`

### 401

Authentication failed.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {}
  ],
  "success": false
}
```

- `errors` (`basin-list-tables.response.401.errors`; array of object, optional)
  - `code` (`basin-list-tables.response.401.errors.code`; integer, optional)
  - `message` (`basin-list-tables.response.401.errors.message`; string, optional)
- `messages` (`basin-list-tables.response.401.messages`; array of object, optional)
- `success` (`basin-list-tables.response.401.success`; boolean, optional)
  - one of `false`

### 403

Forbidden.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {}
  ],
  "success": false
}
```

- `errors` (`basin-list-tables.response.403.errors`; array of object, optional)
  - `code` (`basin-list-tables.response.403.errors.code`; integer, optional)
  - `message` (`basin-list-tables.response.403.errors.message`; string, optional)
- `messages` (`basin-list-tables.response.403.messages`; array of object, optional)
- `success` (`basin-list-tables.response.403.success`; boolean, optional)
  - one of `false`

### 404

Catalog or namespace not found.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {}
  ],
  "success": false
}
```

- `errors` (`basin-list-tables.response.404.errors`; array of object, optional)
  - `code` (`basin-list-tables.response.404.errors.code`; integer, optional)
  - `message` (`basin-list-tables.response.404.errors.message`; string, optional)
- `messages` (`basin-list-tables.response.404.messages`; array of object, optional)
- `success` (`basin-list-tables.response.404.success`; boolean, optional)
  - one of `false`

### 500

Internal server error.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "messages": [
    {}
  ],
  "success": false
}
```

- `errors` (`basin-list-tables.response.500.errors`; array of object, optional)
  - `code` (`basin-list-tables.response.500.errors.code`; integer, optional)
  - `message` (`basin-list-tables.response.500.errors.message`; string, optional)
- `messages` (`basin-list-tables.response.500.messages`; array of object, optional)
- `success` (`basin-list-tables.response.500.success`; boolean, optional)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/basin-catalog/namespaces/tables/methods/list/index.md
