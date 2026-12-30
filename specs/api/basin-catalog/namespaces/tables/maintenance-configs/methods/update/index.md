---
title: "Update table maintenance configuration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://developers.cloudflare.com/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update table maintenance configuration

Path: API Reference › Basin Catalog › Namespaces › Tables › Maintenance Configs

`POST /accounts/{account_id}/basin-catalog/{bucket_name}/namespaces/{namespace}/tables/{table_name}/maintenance-configs`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/basin-catalog/{bucket_name}/namespaces/{namespace}/tables/{table_name}/maintenance-configs`

Update the maintenance configuration for a specific table. This allows you to
enable or disable compaction and adjust target file sizes for optimization.

Accepted token permissions (at least one required): `Workers R2 Data Catalog Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`basin-update-table-maintenance-config.path.account_id`; string, required) — Identifies the account.
  - pattern: `^[a-fA-F0-9]{32}$` · example: `"0123456789abcdef0123456789abcdef"`
- `bucket_name` (`basin-update-table-maintenance-config.path.bucket_name`; string, required) — Specifies the R2 bucket name.
  - maxLength: `63` · minLength: `3` · pattern: `^[a-z0-9]([a-z0-9\-]*[a-z0-9])?$` · example: `"my-data-bucket"`
- `namespace` (`basin-update-table-maintenance-config.path.namespace`; string, required) — The namespace identifier (use %1F as separator for nested namespaces).
  - example: `"my_namespace%1Fsub_namespace"`
- `table_name` (`basin-update-table-maintenance-config.path.table_name`; string, required) — The table name.
  - example: `"my_table"`

## Request body

_Required._

- `compaction` (`basin-update-table-maintenance-config.compaction`; object, optional) — Updates table compaction configuration; all fields are optional.
  - `state` (`basin-update-table-maintenance-config.compaction.state`; string, optional) — Specifies the state of maintenance operations.
    - one of `"enabled"`, `"disabled"` · example: `"enabled"`
  - `target_size_mb` (`basin-update-table-maintenance-config.compaction.target_size_mb`; string, optional) — Sets the target file size for compaction in megabytes. Defaults to "128".
    - one of `"64"`, `"128"`, `"256"`, `"512"` · example: `"128"`
- `snapshot_expiration` (`basin-update-table-maintenance-config.snapshot_expiration`; object, optional) — Updates snapshot expiration configuration (all fields optional).
  - `max_snapshot_age` (`basin-update-table-maintenance-config.snapshot_expiration.max_snapshot_age`; string, optional) — Updates the maximum age for snapshots optionally.
    - pattern: `^\d+(d|h|m|s)$`
  - `min_snapshots_to_keep` (`basin-update-table-maintenance-config.snapshot_expiration.min_snapshots_to_keep`; integer, optional) — Updates the minimum number of snapshots to retain optionally.
    - format: `int64` · minimum: `1`
  - `state` (`basin-update-table-maintenance-config.snapshot_expiration.state`; string, optional) — Specifies the state of maintenance operations.
    - one of `"enabled"`, `"disabled"` · example: `"enabled"`

## Example request

```json
{
  "compaction": {
    "state": "enabled",
    "target_size_mb": "256"
  },
  "snapshot_expiration": {
    "max_snapshot_age": "14d",
    "min_snapshots_to_keep": 5,
    "state": "enabled"
  }
}
```

## Code samples

### cf CLI

```cf
cf basin-catalog namespaces tables maintenance-configs update <table-name> \
    --bucket-name <bucket-name> \
    --namespace <namespace>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/basin-catalog/$BUCKET_NAME/namespaces/$NAMESPACE/tables/$TABLE_NAME/maintenance-configs \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"compaction":{"state":"enabled","target_size_mb":"256"},"snapshot_expiration":{"max_snapshot_age":"14d","min_snapshots_to_keep":5,"state":"enabled"}}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const maintenanceConfig = await client.basinCatalog.namespaces.tables.maintenanceConfigs.update(
  'my_table',
  {
    account_id: '0123456789abcdef0123456789abcdef',
    bucket_name: 'my-data-bucket',
    namespace: 'my_namespace%1Fsub_namespace',
    compaction: { state: 'enabled', target_size_mb: '256' },
    snapshot_expiration: {
      max_snapshot_age: '14d',
      min_snapshots_to_keep: 5,
      state: 'enabled',
    },
  },
);

console.log(maintenanceConfig.compaction);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
maintenance_config = client.basin_catalog.namespaces.tables.maintenance_configs.update(
    table_name="my_table",
    account_id="0123456789abcdef0123456789abcdef",
    bucket_name="my-data-bucket",
    namespace="my_namespace%1Fsub_namespace",
    compaction={
        "state": "enabled",
        "target_size_mb": "256",
    },
    snapshot_expiration={
        "max_snapshot_age": "14d",
        "min_snapshots_to_keep": 5,
        "state": "enabled",
    },
)
print(maintenance_config.compaction)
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
  maintenanceConfig, err := client.BasinCatalog.Namespaces.Tables.MaintenanceConfigs.Update(
    context.TODO(),
    "my-data-bucket",
    "my_namespace%1Fsub_namespace",
    "my_table",
    basin_catalog.NamespaceTableMaintenanceConfigUpdateParams{
      AccountID: cloudflare.F("0123456789abcdef0123456789abcdef"),
      Compaction: cloudflare.F(basin_catalog.NamespaceTableMaintenanceConfigUpdateParamsCompaction{
        State: cloudflare.F(basin_catalog.NamespaceTableMaintenanceConfigUpdateParamsCompactionStateEnabled),
        TargetSizeMB: cloudflare.F(basin_catalog.NamespaceTableMaintenanceConfigUpdateParamsCompactionTargetSizeMB256),
      }),
      SnapshotExpiration: cloudflare.F(basin_catalog.NamespaceTableMaintenanceConfigUpdateParamsSnapshotExpiration{
        MaxSnapshotAge: cloudflare.F("14d"),
        MinSnapshotsToKeep: cloudflare.F(int64(5)),
        State: cloudflare.F(basin_catalog.NamespaceTableMaintenanceConfigUpdateParamsSnapshotExpirationStateEnabled),
      }),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", maintenanceConfig.Compaction)
}

```

## Responses

### 200

Table maintenance configuration updated successfully.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "compaction": {
      "next_eligible_at": "2026-09-01T12:00:00Z",
      "state": "enabled",
      "target_size_mb": "256"
    },
    "interval": "1h",
    "snapshot_expiration": {
      "max_snapshot_age": "14d",
      "min_snapshots_to_keep": 5,
      "next_eligible_at": "2026-09-01T12:00:00Z",
      "state": "enabled"
    }
  },
  "success": true
}
```

- `errors` (`basin-update-table-maintenance-config.response.200.errors`; array of object, required) — Contains errors if the API call was unsuccessful.
  - `code` (`basin-update-table-maintenance-config.response.200.errors.code`; integer, required) — Specifies the error code.
  - `message` (`basin-update-table-maintenance-config.response.200.errors.message`; string, required) — Describes the error.
- `messages` (`basin-update-table-maintenance-config.response.200.messages`; array of object, required) — Contains informational messages.
  - `code` (`basin-update-table-maintenance-config.response.200.messages.code`; integer, required) — Specifies the message code.
  - `message` (`basin-update-table-maintenance-config.response.200.messages.message`; string, required) — Contains the message text.
- `success` (`basin-update-table-maintenance-config.response.200.success`; boolean, required) — Indicates whether the API call was successful.
  - example: `true`
- `result` (`basin-update-table-maintenance-config.response.200.result`; object, optional) — Configures maintenance for the table.
  - `compaction` (`basin-update-table-maintenance-config.response.200.result.compaction`; object, optional) — Configures compaction settings for table optimization.
    - `state` (`basin-update-table-maintenance-config.response.200.result.compaction.state`; string, required) — Specifies the state of maintenance operations.
      - one of `"enabled"`, `"disabled"` · example: `"enabled"`
    - `target_size_mb` (`basin-update-table-maintenance-config.response.200.result.compaction.target_size_mb`; string, required) — Sets the target file size for compaction in megabytes. Defaults to "128".
      - one of `"64"`, `"128"`, `"256"`, `"512"` · example: `"128"`
    - `next_eligible_at` (`basin-update-table-maintenance-config.response.200.result.compaction.next_eligible_at`; string, optional, nullable) — Earliest time when the scheduler can claim this operation. Null when disabled.
      - format: `date-time`
    - `next_eligible_reason` (`basin-update-table-maintenance-config.response.200.result.compaction.next_eligible_reason`; string, optional) — Why the operation is not eligible to run before next_eligible_at. Returned by the per-table GET only, and absent from the update response. `held_after_user_error` means a customer-caused failure holds the lease until it expires.
      - one of `"disabled"`, `"held_after_user_error"`, `"running"`, `"no_credential"`, `"scheduled"`
  - `interval` (`basin-update-table-maintenance-config.response.200.result.interval`; string, optional) — Scheduling interval between normal table maintenance runs.
    - pattern: `^\d+(d|h|m|s)$` · example: `"1h"`
  - `snapshot_expiration` (`basin-update-table-maintenance-config.response.200.result.snapshot_expiration`; object, optional)
    - `max_snapshot_age` (`basin-update-table-maintenance-config.response.200.result.snapshot_expiration.max_snapshot_age`; string, required) — Specifies the maximum age for snapshots. Defaults to "5d".
      - pattern: `^\d+(d|h|m|s)$` · example: `"5d"`
    - `min_snapshots_to_keep` (`basin-update-table-maintenance-config.response.200.result.snapshot_expiration.min_snapshots_to_keep`; integer, required) — Specifies the minimum number of snapshots to retain. Defaults to 5.
      - format: `int64` · minimum: `1` · example: `5`
    - `state` (`basin-update-table-maintenance-config.response.200.result.snapshot_expiration.state`; string, required) — Specifies the state of maintenance operations.
      - one of `"enabled"`, `"disabled"` · example: `"enabled"`
    - `next_eligible_at` (`basin-update-table-maintenance-config.response.200.result.snapshot_expiration.next_eligible_at`; string, optional, nullable) — Earliest time when the scheduler can claim this operation. Null when disabled.
      - format: `date-time`
    - `next_eligible_reason` (`basin-update-table-maintenance-config.response.200.result.snapshot_expiration.next_eligible_reason`; string, optional) — Why the operation is not eligible to run before next_eligible_at. Returned by the per-table GET only, and absent from the update response. `held_after_user_error` means a customer-caused failure holds the lease until it expires.
      - one of `"disabled"`, `"held_after_user_error"`, `"running"`, `"no_credential"`, `"scheduled"`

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

- `errors` (`basin-update-table-maintenance-config.response.400.errors`; array of object, optional)
  - `code` (`basin-update-table-maintenance-config.response.400.errors.code`; integer, optional)
  - `message` (`basin-update-table-maintenance-config.response.400.errors.message`; string, optional)
- `messages` (`basin-update-table-maintenance-config.response.400.messages`; array of object, optional)
- `success` (`basin-update-table-maintenance-config.response.400.success`; boolean, optional)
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

- `errors` (`basin-update-table-maintenance-config.response.401.errors`; array of object, optional)
  - `code` (`basin-update-table-maintenance-config.response.401.errors.code`; integer, optional)
  - `message` (`basin-update-table-maintenance-config.response.401.errors.message`; string, optional)
- `messages` (`basin-update-table-maintenance-config.response.401.messages`; array of object, optional)
- `success` (`basin-update-table-maintenance-config.response.401.success`; boolean, optional)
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

- `errors` (`basin-update-table-maintenance-config.response.403.errors`; array of object, optional)
  - `code` (`basin-update-table-maintenance-config.response.403.errors.code`; integer, optional)
  - `message` (`basin-update-table-maintenance-config.response.403.errors.message`; string, optional)
- `messages` (`basin-update-table-maintenance-config.response.403.messages`; array of object, optional)
- `success` (`basin-update-table-maintenance-config.response.403.success`; boolean, optional)
  - one of `false`

### 404

Table not found.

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

- `errors` (`basin-update-table-maintenance-config.response.404.errors`; array of object, optional)
  - `code` (`basin-update-table-maintenance-config.response.404.errors.code`; integer, optional)
  - `message` (`basin-update-table-maintenance-config.response.404.errors.message`; string, optional)
- `messages` (`basin-update-table-maintenance-config.response.404.messages`; array of object, optional)
- `success` (`basin-update-table-maintenance-config.response.404.success`; boolean, optional)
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

- `errors` (`basin-update-table-maintenance-config.response.500.errors`; array of object, optional)
  - `code` (`basin-update-table-maintenance-config.response.500.errors.code`; integer, optional)
  - `message` (`basin-update-table-maintenance-config.response.500.errors.message`; string, optional)
- `messages` (`basin-update-table-maintenance-config.response.500.messages`; array of object, optional)
- `success` (`basin-update-table-maintenance-config.response.500.success`; boolean, optional)
  - one of `false`


Source: https://developers.cloudflare.com/api/basin-catalog/namespaces/tables/maintenance-configs/methods/update/index.md
