---
title: "List namespaces in catalog"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List namespaces in catalog

Path: API Reference › Basin Catalog › Namespaces

`GET /accounts/{account_id}/basin-catalog/{bucket_name}/namespaces`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/basin-catalog/{bucket_name}/namespaces`

Returns a list of namespaces in the specified Basin Catalog.
Supports hierarchical filtering and pagination for efficient traversal
of large namespace hierarchies.

Accepted token permissions (at least one required): `Workers R2 SQL Read`, `Workers R2 Data Catalog Write`, `Workers R2 Data Catalog Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`basin-list-namespaces.path.account_id`; string, required) — Identifies the account.
  - pattern: `^[a-fA-F0-9]{32}$` · example: `"0123456789abcdef0123456789abcdef"`
- `bucket_name` (`basin-list-namespaces.path.bucket_name`; string, required) — Specifies the R2 bucket name.
  - maxLength: `63` · minLength: `3` · pattern: `^[a-z0-9]([a-z0-9\-]*[a-z0-9])?$` · example: `"my-data-bucket"`

## Query parameters

- `page_token` (`basin-list-namespaces.query.page_token`; string, optional) — Opaque pagination token from a previous response. Use this to fetch the next page of results.
  - example: `"MSYxNzU5NzU1NTc4NTA0MTk0JjAxOTliOTliLTJjODgtNzNiMy04ZGJiLTQyMWUwZThmMjc1Nw"`
- `page_size` (`basin-list-namespaces.query.page_size`; integer, optional) — Maximum number of namespaces to return per page. Defaults to 100, maximum 1000.
  - maximum: `1000` · minimum: `1` · default: `100` · example: `100`
- `parent` (`basin-list-namespaces.query.parent`; string, optional) — Parent namespace to filter by. Only returns direct children of this namespace. For nested namespaces, use %1F as separator (e.g., "bronze%1Fanalytics"). Omit this parameter to list top-level namespaces.
  - example: `"bronze"`
- `return_uuids` (`basin-list-namespaces.query.return_uuids`; boolean, optional) — Whether to include namespace UUIDs in the response. Set to true to receive the namespace_uuids array.
  - default: `false` · example: `true`
- `return_details` (`basin-list-namespaces.query.return_details`; boolean, optional) — Whether to include additional metadata (timestamps). When true, response includes created_at and updated_at arrays.
  - default: `false` · example: `true`

## Code samples

### cf CLI

```cf
cf basin-catalog namespaces list \
    --bucket-name <bucket-name>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/basin-catalog/$BUCKET_NAME/namespaces \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const namespaces = await client.basinCatalog.namespaces.list('my-data-bucket', {
  account_id: '0123456789abcdef0123456789abcdef',
});

console.log(namespaces.namespace_uuids);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
namespaces = client.basin_catalog.namespaces.list(
    bucket_name="my-data-bucket",
    account_id="0123456789abcdef0123456789abcdef",
)
print(namespaces.namespace_uuids)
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
  namespaces, err := client.BasinCatalog.Namespaces.List(
    context.TODO(),
    "my-data-bucket",
    basin_catalog.NamespaceListParams{
      AccountID: cloudflare.F("0123456789abcdef0123456789abcdef"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", namespaces.NamespaceUUIDs)
}

```

## Responses

### 200

List of namespaces retrieved successfully.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "details": [
      {
        "created_at": "2025-10-07T10:00:00Z",
        "namespace": [
          "bronze"
        ],
        "namespace_uuid": "0199b999-6869-7383-bb1f-d30e059d5326",
        "updated_at": "2025-10-07T12:00:00Z"
      },
      {
        "created_at": "2025-10-07T10:15:00Z",
        "namespace": [
          "silver"
        ],
        "namespace_uuid": "0199b99b-2c88-73b3-8dbb-421e0e8f2757",
        "updated_at": null
      },
      {
        "created_at": "2025-10-07T10:30:00Z",
        "namespace": [
          "gold"
        ],
        "namespace_uuid": "0199b99c-3d99-73c4-9dcc-532f1f9f3868",
        "updated_at": "2025-10-07T11:00:00Z"
      }
    ],
    "namespace_uuids": [
      "0199b999-6869-7383-bb1f-d30e059d5326",
      "0199b99b-2c88-73b3-8dbb-421e0e8f2757",
      "0199b99c-3d99-73c4-9dcc-532f1f9f3868"
    ],
    "namespaces": [
      [
        "bronze"
      ],
      [
        "silver"
      ],
      [
        "gold"
      ]
    ],
    "next_page_token": null
  },
  "success": true
}
```

- `errors` (`basin-list-namespaces.response.200.errors`; array of object, required) — Contains errors if the API call was unsuccessful.
  - `code` (`basin-list-namespaces.response.200.errors.code`; integer, required) — Specifies the error code.
  - `message` (`basin-list-namespaces.response.200.errors.message`; string, required) — Describes the error.
- `messages` (`basin-list-namespaces.response.200.messages`; array of object, required) — Contains informational messages.
  - `code` (`basin-list-namespaces.response.200.messages.code`; integer, required) — Specifies the message code.
  - `message` (`basin-list-namespaces.response.200.messages.message`; string, required) — Contains the message text.
- `success` (`basin-list-namespaces.response.200.success`; boolean, required) — Indicates whether the API call was successful.
  - example: `true`
- `result` (`basin-list-namespaces.response.200.result`; object, optional) — Contains the list of namespaces with optional pagination.
  - `namespaces` (`basin-list-namespaces.response.200.result.namespaces`; array of array\<string\>, required) — Lists namespaces in the catalog.
  - `details` (`basin-list-namespaces.response.200.result.details`; array of object, optional, nullable) — Contains detailed metadata for each namespace when return_details is true. Each object includes the namespace, UUID, and timestamps.
    - `namespace` (`basin-list-namespaces.response.200.result.details.namespace`; array of string, required) — Specifies the hierarchical namespace parts as an array of strings. For example, ["bronze", "analytics"] represents the namespace "bronze.analytics".
      - example: `["bronze","analytics"]`
    - `namespace_uuid` (`basin-list-namespaces.response.200.result.details.namespace_uuid`; string, required) — Contains the UUID that persists across renames.
      - format: `uuid`
    - `created_at` (`basin-list-namespaces.response.200.result.details.created_at`; string, optional, nullable) — Indicates the creation timestamp in ISO 8601 format.
      - format: `date-time`
    - `updated_at` (`basin-list-namespaces.response.200.result.details.updated_at`; string, optional, nullable) — Shows the last update timestamp in ISO 8601 format. Null if never updated.
      - format: `date-time`
  - `namespace_uuids` (`basin-list-namespaces.response.200.result.namespace_uuids`; array of string, optional, nullable) — Contains UUIDs for each namespace when return_uuids is true. The order corresponds to the namespaces array.
    - format: `uuid` · example: `["0199b999-6869-7383-bb1f-d30e059d5326","0199b99b-2c88-73b3-8dbb-421e0e8f2757"]`
  - `next_page_token` (`basin-list-namespaces.response.200.result.next_page_token`; string, optional, nullable) — Use this opaque token to fetch the next page of results. A null or absent value indicates the last page.
    - example: `"MSYxNzU5NzU1NTc4NTA0MTk0JjAxOTliOTliLTJjODgtNzNiMy04ZGJiLTQyMWUwZThmMjc1Nw"`

### 400

Bad request (e.g., invalid page_size, malformed parent namespace).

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

- `errors` (`basin-list-namespaces.response.400.errors`; array of object, optional)
  - `code` (`basin-list-namespaces.response.400.errors.code`; integer, optional)
  - `message` (`basin-list-namespaces.response.400.errors.message`; string, optional)
- `messages` (`basin-list-namespaces.response.400.messages`; array of object, optional)
- `success` (`basin-list-namespaces.response.400.success`; boolean, optional)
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

- `errors` (`basin-list-namespaces.response.401.errors`; array of object, optional)
  - `code` (`basin-list-namespaces.response.401.errors.code`; integer, optional)
  - `message` (`basin-list-namespaces.response.401.errors.message`; string, optional)
- `messages` (`basin-list-namespaces.response.401.messages`; array of object, optional)
- `success` (`basin-list-namespaces.response.401.success`; boolean, optional)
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

- `errors` (`basin-list-namespaces.response.403.errors`; array of object, optional)
  - `code` (`basin-list-namespaces.response.403.errors.code`; integer, optional)
  - `message` (`basin-list-namespaces.response.403.errors.message`; string, optional)
- `messages` (`basin-list-namespaces.response.403.messages`; array of object, optional)
- `success` (`basin-list-namespaces.response.403.success`; boolean, optional)
  - one of `false`

### 404

Catalog not found.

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

- `errors` (`basin-list-namespaces.response.404.errors`; array of object, optional)
  - `code` (`basin-list-namespaces.response.404.errors.code`; integer, optional)
  - `message` (`basin-list-namespaces.response.404.errors.message`; string, optional)
- `messages` (`basin-list-namespaces.response.404.messages`; array of object, optional)
- `success` (`basin-list-namespaces.response.404.success`; boolean, optional)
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

- `errors` (`basin-list-namespaces.response.500.errors`; array of object, optional)
  - `code` (`basin-list-namespaces.response.500.errors.code`; integer, optional)
  - `message` (`basin-list-namespaces.response.500.errors.message`; string, optional)
- `messages` (`basin-list-namespaces.response.500.messages`; array of object, optional)
- `success` (`basin-list-namespaces.response.500.success`; boolean, optional)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/basin-catalog/namespaces/methods/list/index.md
