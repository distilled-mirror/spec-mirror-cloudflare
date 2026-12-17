---
title: "List Basin Catalogs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Basin Catalogs

Path: API Reference › Basin Catalog

`GET /accounts/{account_id}/basin-catalog`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/basin-catalog`

Returns a list of R2 buckets that have been enabled as Apache Iceberg catalogs
for the specified account. Each catalog represents an R2 bucket configured
to store Iceberg metadata and data files.

Accepted token permissions (at least one required): `Workers R2 SQL Read`, `Workers R2 Data Catalog Write`, `Workers R2 Data Catalog Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`basin-list-catalogs.path.account_id`; string, required) — Identifies the account.
  - pattern: `^[a-fA-F0-9]{32}$` · example: `"0123456789abcdef0123456789abcdef"`

## Code samples

### cf CLI

```cf
cf basin-catalog list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/basin-catalog \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const basinCatalogs = await client.basinCatalog.list({
  account_id: '0123456789abcdef0123456789abcdef',
});

console.log(basinCatalogs.warehouses);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
basin_catalogs = client.basin_catalog.list(
    account_id="0123456789abcdef0123456789abcdef",
)
print(basin_catalogs.warehouses)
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
  basinCatalogs, err := client.BasinCatalog.List(context.TODO(), basin_catalog.BasinCatalogListParams{
    AccountID: cloudflare.F("0123456789abcdef0123456789abcdef"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", basinCatalogs.Warehouses)
}

```

## Responses

### 200

List of Basin Catalogs.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "warehouses": [
      {
        "bucket": "analytics-bucket",
        "catalog_uri": "https://catalog.cloudflarestorage.com/account123/analytics-bucket",
        "id": "550e8400-e29b-41d4-a716-446655440000",
        "jurisdiction": "default",
        "maintenance_config": {
          "compaction": {
            "state": "enabled",
            "target_size_mb": "128"
          },
          "snapshot_expiration": {
            "max_snapshot_age": "7d",
            "min_snapshots_to_keep": 100,
            "state": "enabled"
          }
        },
        "name": "account123_analytics-bucket",
        "status": "active"
      },
      {
        "bucket": "logs-bucket",
        "id": "6ba7b810-9dad-11d1-80b4-00c04fd430c8",
        "maintenance_config": {
          "compaction": {
            "state": "disabled",
            "target_size_mb": "128"
          },
          "snapshot_expiration": {
            "max_snapshot_age": "7d",
            "min_snapshots_to_keep": 100,
            "state": "disabled"
          }
        },
        "name": "account123_logs-bucket",
        "status": "inactive"
      }
    ]
  },
  "success": true
}
```

- `errors` (`basin-list-catalogs.response.200.errors`; array of object, required) — Contains errors if the API call was unsuccessful.
  - `code` (`basin-list-catalogs.response.200.errors.code`; integer, required) — Specifies the error code.
  - `message` (`basin-list-catalogs.response.200.errors.message`; string, required) — Describes the error.
- `messages` (`basin-list-catalogs.response.200.messages`; array of object, required) — Contains informational messages.
  - `code` (`basin-list-catalogs.response.200.messages.code`; integer, required) — Specifies the message code.
  - `message` (`basin-list-catalogs.response.200.messages.message`; string, required) — Contains the message text.
- `success` (`basin-list-catalogs.response.200.success`; boolean, required) — Indicates whether the API call was successful.
  - example: `true`
- `result` (`basin-list-catalogs.response.200.result`; object, optional) — Contains the list of catalogs.
  - `warehouses` (`basin-list-catalogs.response.200.result.warehouses`; array of object, required) — Lists catalogs in the account.
    - `bucket` (`basin-list-catalogs.response.200.result.warehouses.bucket`; string, required) — Specifies the associated R2 bucket name.
      - example: `"my-data-bucket"`
    - `id` (`basin-list-catalogs.response.200.result.warehouses.id`; string, required) — Use this to uniquely identify the catalog.
      - format: `uuid` · example: `"550e8400-e29b-41d4-a716-446655440000"`
    - `name` (`basin-list-catalogs.response.200.result.warehouses.name`; string, required) — Specifies the catalog name (generated from account and bucket name).
      - example: `"account123_my-bucket"`
    - `status` (`basin-list-catalogs.response.200.result.warehouses.status`; string, required) — Indicates the status of the catalog.
      - one of `"active"`, `"inactive"` · example: `"active"`
    - `catalog_uri` (`basin-list-catalogs.response.200.result.warehouses.catalog_uri`; string, optional) — Specifies the Iceberg REST catalog URI that clients use to connect to the catalog.
      - format: `uri` · example: `"https://catalog.cloudflarestorage.com/account123/my-data-bucket"`
    - `credential_status` (`basin-list-catalogs.response.200.result.warehouses.credential_status`; string, optional, nullable) — Shows the credential configuration status.
      - one of `"present"`, `"absent"` · example: `"present"`
    - `jurisdiction` (`basin-list-catalogs.response.200.result.warehouses.jurisdiction`; string, optional) — Specifies the data-locality jurisdiction of the catalog. The first enable sets it, and it cannot change. Must match the jurisdiction of the R2 bucket.
      - one of `"default"`, `"fedramp"` · example: `"default"`
    - `maintenance_config` (`basin-list-catalogs.response.200.result.warehouses.maintenance_config`; object, optional, nullable) — Configures maintenance for the catalog.
      - `compaction` (`basin-list-catalogs.response.200.result.warehouses.maintenance_config.compaction`; object, optional) — Configures compaction for catalog maintenance.
        - `state` (`basin-list-catalogs.response.200.result.warehouses.maintenance_config.compaction.state`; string, required) — Specifies the state of maintenance operations.
          - one of `"enabled"`, `"disabled"` · example: `"enabled"`
        - `target_size_mb` (`basin-list-catalogs.response.200.result.warehouses.maintenance_config.compaction.target_size_mb`; string, required) — Sets the target file size for compaction in megabytes. Defaults to "128".
          - one of `"64"`, `"128"`, `"256"`, `"512"` · example: `"128"`
      - `interval` (`basin-list-catalogs.response.200.result.warehouses.maintenance_config.interval`; string, optional) — Scheduling interval between normal table maintenance runs.
        - pattern: `^\d+(d|h|m|s)$` · example: `"1h"`
      - `snapshot_expiration` (`basin-list-catalogs.response.200.result.warehouses.maintenance_config.snapshot_expiration`; object, optional) — Configures snapshot expiration settings.
        - `max_snapshot_age` (`basin-list-catalogs.response.200.result.warehouses.maintenance_config.snapshot_expiration.max_snapshot_age`; string, required) — Specifies the maximum age for snapshots. The system deletes snapshots older than this age. Format: <number><unit> where unit is d (days), h (hours), m (minutes), or s (seconds). Examples: "7d" (7 days), "48h" (48 hours), "2880m" (2,880 minutes). Defaults to "7d".
          - pattern: `^\d+(d|h|m|s)$` · example: `"7d"`
        - `min_snapshots_to_keep` (`basin-list-catalogs.response.200.result.warehouses.maintenance_config.snapshot_expiration.min_snapshots_to_keep`; integer, required) — Specifies the minimum number of snapshots to retain. Defaults to 100.
          - format: `int64` · minimum: `1` · example: `100`
        - `state` (`basin-list-catalogs.response.200.result.warehouses.maintenance_config.snapshot_expiration.state`; string, required) — Specifies the state of maintenance operations.
          - one of `"enabled"`, `"disabled"` · example: `"enabled"`

### 400

Bad request.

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

- `errors` (`basin-list-catalogs.response.400.errors`; array of object, optional)
  - `code` (`basin-list-catalogs.response.400.errors.code`; integer, optional)
  - `message` (`basin-list-catalogs.response.400.errors.message`; string, optional)
- `messages` (`basin-list-catalogs.response.400.messages`; array of object, optional)
- `success` (`basin-list-catalogs.response.400.success`; boolean, optional)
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

- `errors` (`basin-list-catalogs.response.401.errors`; array of object, optional)
  - `code` (`basin-list-catalogs.response.401.errors.code`; integer, optional)
  - `message` (`basin-list-catalogs.response.401.errors.message`; string, optional)
- `messages` (`basin-list-catalogs.response.401.messages`; array of object, optional)
- `success` (`basin-list-catalogs.response.401.success`; boolean, optional)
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

- `errors` (`basin-list-catalogs.response.403.errors`; array of object, optional)
  - `code` (`basin-list-catalogs.response.403.errors.code`; integer, optional)
  - `message` (`basin-list-catalogs.response.403.errors.message`; string, optional)
- `messages` (`basin-list-catalogs.response.403.messages`; array of object, optional)
- `success` (`basin-list-catalogs.response.403.success`; boolean, optional)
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

- `errors` (`basin-list-catalogs.response.500.errors`; array of object, optional)
  - `code` (`basin-list-catalogs.response.500.errors.code`; integer, optional)
  - `message` (`basin-list-catalogs.response.500.errors.message`; string, optional)
- `messages` (`basin-list-catalogs.response.500.messages`; array of object, optional)
- `success` (`basin-list-catalogs.response.500.success`; boolean, optional)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/basin-catalog/methods/list/index.md
