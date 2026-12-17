---
title: "Get Basin Catalog details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Basin Catalog details

Path: API Reference › Basin Catalog

`GET /accounts/{account_id}/basin-catalog/{bucket_name}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/basin-catalog/{bucket_name}`

Retrieve detailed information about a specific Basin Catalog by bucket name.
Returns catalog status, maintenance configuration, and credential status.

Accepted token permissions (at least one required): `Workers R2 SQL Read`, `Workers R2 Data Catalog Write`, `Workers R2 Data Catalog Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`basin-get-catalog-details.path.account_id`; string, required) — Identifies the account.
  - pattern: `^[a-fA-F0-9]{32}$` · example: `"0123456789abcdef0123456789abcdef"`
- `bucket_name` (`basin-get-catalog-details.path.bucket_name`; string, required) — Specifies the R2 bucket name.
  - maxLength: `63` · minLength: `3` · pattern: `^[a-z0-9]([a-z0-9\-]*[a-z0-9])?$` · example: `"my-data-bucket"`

## Code samples

### cf CLI

```cf
cf basin-catalog get <bucket-name>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/basin-catalog/$BUCKET_NAME \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const basinCatalog = await client.basinCatalog.get('my-data-bucket', {
  account_id: '0123456789abcdef0123456789abcdef',
});

console.log(basinCatalog.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
basin_catalog = client.basin_catalog.get(
    bucket_name="my-data-bucket",
    account_id="0123456789abcdef0123456789abcdef",
)
print(basin_catalog.id)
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
  basinCatalog, err := client.BasinCatalog.Get(
    context.TODO(),
    "my-data-bucket",
    basin_catalog.BasinCatalogGetParams{
      AccountID: cloudflare.F("0123456789abcdef0123456789abcdef"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", basinCatalog.ID)
}

```

## Responses

### 200

Basin Catalog details.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "bucket": "analytics-bucket",
    "catalog_uri": "https://catalog.cloudflarestorage.com/account123/analytics-bucket",
    "credential_status": "present",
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
  "success": true
}
```

- `errors` (`basin-get-catalog-details.response.200.errors`; array of object, required) — Contains errors if the API call was unsuccessful.
  - `code` (`basin-get-catalog-details.response.200.errors.code`; integer, required) — Specifies the error code.
  - `message` (`basin-get-catalog-details.response.200.errors.message`; string, required) — Describes the error.
- `messages` (`basin-get-catalog-details.response.200.messages`; array of object, required) — Contains informational messages.
  - `code` (`basin-get-catalog-details.response.200.messages.code`; integer, required) — Specifies the message code.
  - `message` (`basin-get-catalog-details.response.200.messages.message`; string, required) — Contains the message text.
- `success` (`basin-get-catalog-details.response.200.success`; boolean, required) — Indicates whether the API call was successful.
  - example: `true`
- `result` (`basin-get-catalog-details.response.200.result`; object, optional) — Contains catalog information.
  - `bucket` (`basin-get-catalog-details.response.200.result.bucket`; string, required) — Specifies the associated R2 bucket name.
    - example: `"my-data-bucket"`
  - `id` (`basin-get-catalog-details.response.200.result.id`; string, required) — Use this to uniquely identify the catalog.
    - format: `uuid` · example: `"550e8400-e29b-41d4-a716-446655440000"`
  - `name` (`basin-get-catalog-details.response.200.result.name`; string, required) — Specifies the catalog name (generated from account and bucket name).
    - example: `"account123_my-bucket"`
  - `status` (`basin-get-catalog-details.response.200.result.status`; string, required) — Indicates the status of the catalog.
    - one of `"active"`, `"inactive"` · example: `"active"`
  - `catalog_uri` (`basin-get-catalog-details.response.200.result.catalog_uri`; string, optional) — Specifies the Iceberg REST catalog URI that clients use to connect to the catalog.
    - format: `uri` · example: `"https://catalog.cloudflarestorage.com/account123/my-data-bucket"`
  - `credential_status` (`basin-get-catalog-details.response.200.result.credential_status`; string, optional, nullable) — Shows the credential configuration status.
    - one of `"present"`, `"absent"` · example: `"present"`
  - `jurisdiction` (`basin-get-catalog-details.response.200.result.jurisdiction`; string, optional) — Specifies the data-locality jurisdiction of the catalog. The first enable sets it, and it cannot change. Must match the jurisdiction of the R2 bucket.
    - one of `"default"`, `"fedramp"` · example: `"default"`
  - `maintenance_config` (`basin-get-catalog-details.response.200.result.maintenance_config`; object, optional, nullable) — Configures maintenance for the catalog.
    - `compaction` (`basin-get-catalog-details.response.200.result.maintenance_config.compaction`; object, optional) — Configures compaction for catalog maintenance.
      - `state` (`basin-get-catalog-details.response.200.result.maintenance_config.compaction.state`; string, required) — Specifies the state of maintenance operations.
        - one of `"enabled"`, `"disabled"` · example: `"enabled"`
      - `target_size_mb` (`basin-get-catalog-details.response.200.result.maintenance_config.compaction.target_size_mb`; string, required) — Sets the target file size for compaction in megabytes. Defaults to "128".
        - one of `"64"`, `"128"`, `"256"`, `"512"` · example: `"128"`
    - `interval` (`basin-get-catalog-details.response.200.result.maintenance_config.interval`; string, optional) — Scheduling interval between normal table maintenance runs.
      - pattern: `^\d+(d|h|m|s)$` · example: `"1h"`
    - `snapshot_expiration` (`basin-get-catalog-details.response.200.result.maintenance_config.snapshot_expiration`; object, optional) — Configures snapshot expiration settings.
      - `max_snapshot_age` (`basin-get-catalog-details.response.200.result.maintenance_config.snapshot_expiration.max_snapshot_age`; string, required) — Specifies the maximum age for snapshots. The system deletes snapshots older than this age. Format: <number><unit> where unit is d (days), h (hours), m (minutes), or s (seconds). Examples: "7d" (7 days), "48h" (48 hours), "2880m" (2,880 minutes). Defaults to "7d".
        - pattern: `^\d+(d|h|m|s)$` · example: `"7d"`
      - `min_snapshots_to_keep` (`basin-get-catalog-details.response.200.result.maintenance_config.snapshot_expiration.min_snapshots_to_keep`; integer, required) — Specifies the minimum number of snapshots to retain. Defaults to 100.
        - format: `int64` · minimum: `1` · example: `100`
      - `state` (`basin-get-catalog-details.response.200.result.maintenance_config.snapshot_expiration.state`; string, required) — Specifies the state of maintenance operations.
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

- `errors` (`basin-get-catalog-details.response.400.errors`; array of object, optional)
  - `code` (`basin-get-catalog-details.response.400.errors.code`; integer, optional)
  - `message` (`basin-get-catalog-details.response.400.errors.message`; string, optional)
- `messages` (`basin-get-catalog-details.response.400.messages`; array of object, optional)
- `success` (`basin-get-catalog-details.response.400.success`; boolean, optional)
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

- `errors` (`basin-get-catalog-details.response.401.errors`; array of object, optional)
  - `code` (`basin-get-catalog-details.response.401.errors.code`; integer, optional)
  - `message` (`basin-get-catalog-details.response.401.errors.message`; string, optional)
- `messages` (`basin-get-catalog-details.response.401.messages`; array of object, optional)
- `success` (`basin-get-catalog-details.response.401.success`; boolean, optional)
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

- `errors` (`basin-get-catalog-details.response.403.errors`; array of object, optional)
  - `code` (`basin-get-catalog-details.response.403.errors.code`; integer, optional)
  - `message` (`basin-get-catalog-details.response.403.errors.message`; string, optional)
- `messages` (`basin-get-catalog-details.response.403.messages`; array of object, optional)
- `success` (`basin-get-catalog-details.response.403.success`; boolean, optional)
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

- `errors` (`basin-get-catalog-details.response.404.errors`; array of object, optional)
  - `code` (`basin-get-catalog-details.response.404.errors.code`; integer, optional)
  - `message` (`basin-get-catalog-details.response.404.errors.message`; string, optional)
- `messages` (`basin-get-catalog-details.response.404.messages`; array of object, optional)
- `success` (`basin-get-catalog-details.response.404.success`; boolean, optional)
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

- `errors` (`basin-get-catalog-details.response.500.errors`; array of object, optional)
  - `code` (`basin-get-catalog-details.response.500.errors.code`; integer, optional)
  - `message` (`basin-get-catalog-details.response.500.errors.message`; string, optional)
- `messages` (`basin-get-catalog-details.response.500.messages`; array of object, optional)
- `success` (`basin-get-catalog-details.response.500.success`; boolean, optional)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/basin-catalog/methods/get/index.md
