---
title: "Get catalog maintenance configuration"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get catalog maintenance configuration

Path: API Reference › Basin Catalog › Maintenance Configs

`GET /accounts/{account_id}/basin-catalog/{bucket_name}/maintenance-configs`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/basin-catalog/{bucket_name}/maintenance-configs`

Retrieve the maintenance configuration for a specific catalog,
including compaction settings and credential status.

Accepted token permissions (at least one required): `Workers R2 SQL Read`, `Workers R2 Data Catalog Write`, `Workers R2 Data Catalog Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`basin-get-maintenance-config.path.account_id`; string, required) — Identifies the account.
  - pattern: `^[a-fA-F0-9]{32}$` · example: `"0123456789abcdef0123456789abcdef"`
- `bucket_name` (`basin-get-maintenance-config.path.bucket_name`; string, required) — Specifies the R2 bucket name.
  - maxLength: `63` · minLength: `3` · pattern: `^[a-z0-9]([a-z0-9\-]*[a-z0-9])?$` · example: `"my-data-bucket"`

## Code samples

### cf CLI

```cf
cf basin-catalog maintenance-configs get <bucket-name>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/basin-catalog/$BUCKET_NAME/maintenance-configs \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const maintenanceConfig = await client.basinCatalog.maintenanceConfigs.get('my-data-bucket', {
  account_id: '0123456789abcdef0123456789abcdef',
});

console.log(maintenanceConfig.credential_status);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
maintenance_config = client.basin_catalog.maintenance_configs.get(
    bucket_name="my-data-bucket",
    account_id="0123456789abcdef0123456789abcdef",
)
print(maintenance_config.credential_status)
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
  maintenanceConfig, err := client.BasinCatalog.MaintenanceConfigs.Get(
    context.TODO(),
    "my-data-bucket",
    basin_catalog.MaintenanceConfigGetParams{
      AccountID: cloudflare.F("0123456789abcdef0123456789abcdef"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", maintenanceConfig.CredentialStatus)
}

```

## Responses

### 200

Maintenance configuration retrieved successfully.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "result": {
    "credential_status": "present",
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
    }
  },
  "success": true
}
```

- `errors` (`basin-get-maintenance-config.response.200.errors`; array of object, required) — Contains errors if the API call was unsuccessful.
  - `code` (`basin-get-maintenance-config.response.200.errors.code`; integer, required) — Specifies the error code.
  - `message` (`basin-get-maintenance-config.response.200.errors.message`; string, required) — Describes the error.
- `messages` (`basin-get-maintenance-config.response.200.messages`; array of object, required) — Contains informational messages.
  - `code` (`basin-get-maintenance-config.response.200.messages.code`; integer, required) — Specifies the message code.
  - `message` (`basin-get-maintenance-config.response.200.messages.message`; string, required) — Contains the message text.
- `success` (`basin-get-maintenance-config.response.200.success`; boolean, required) — Indicates whether the API call was successful.
  - example: `true`
- `result` (`basin-get-maintenance-config.response.200.result`; object, optional) — Contains maintenance configuration and credential status.
  - `credential_status` (`basin-get-maintenance-config.response.200.result.credential_status`; string, required) — Shows the credential configuration status.
    - one of `"present"`, `"absent"` · example: `"present"`
  - `maintenance_config` (`basin-get-maintenance-config.response.200.result.maintenance_config`; object, required) — Configures maintenance for the catalog.
    - `compaction` (`basin-get-maintenance-config.response.200.result.maintenance_config.compaction`; object, optional) — Configures compaction for catalog maintenance.
      - `state` (`basin-get-maintenance-config.response.200.result.maintenance_config.compaction.state`; string, required) — Specifies the state of maintenance operations.
        - one of `"enabled"`, `"disabled"` · example: `"enabled"`
      - `target_size_mb` (`basin-get-maintenance-config.response.200.result.maintenance_config.compaction.target_size_mb`; string, required) — Sets the target file size for compaction in megabytes. Defaults to "128".
        - one of `"64"`, `"128"`, `"256"`, `"512"` · example: `"128"`
    - `interval` (`basin-get-maintenance-config.response.200.result.maintenance_config.interval`; string, optional) — Scheduling interval between normal table maintenance runs.
      - pattern: `^\d+(d|h|m|s)$` · example: `"1h"`
    - `snapshot_expiration` (`basin-get-maintenance-config.response.200.result.maintenance_config.snapshot_expiration`; object, optional) — Configures snapshot expiration settings.
      - `max_snapshot_age` (`basin-get-maintenance-config.response.200.result.maintenance_config.snapshot_expiration.max_snapshot_age`; string, required) — Specifies the maximum age for snapshots. The system deletes snapshots older than this age. Format: <number><unit> where unit is d (days), h (hours), m (minutes), or s (seconds). Examples: "7d" (7 days), "48h" (48 hours), "2880m" (2,880 minutes). Defaults to "7d".
        - pattern: `^\d+(d|h|m|s)$` · example: `"7d"`
      - `min_snapshots_to_keep` (`basin-get-maintenance-config.response.200.result.maintenance_config.snapshot_expiration.min_snapshots_to_keep`; integer, required) — Specifies the minimum number of snapshots to retain. Defaults to 100.
        - format: `int64` · minimum: `1` · example: `100`
      - `state` (`basin-get-maintenance-config.response.200.result.maintenance_config.snapshot_expiration.state`; string, required) — Specifies the state of maintenance operations.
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

- `errors` (`basin-get-maintenance-config.response.400.errors`; array of object, optional)
  - `code` (`basin-get-maintenance-config.response.400.errors.code`; integer, optional)
  - `message` (`basin-get-maintenance-config.response.400.errors.message`; string, optional)
- `messages` (`basin-get-maintenance-config.response.400.messages`; array of object, optional)
- `success` (`basin-get-maintenance-config.response.400.success`; boolean, optional)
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

- `errors` (`basin-get-maintenance-config.response.401.errors`; array of object, optional)
  - `code` (`basin-get-maintenance-config.response.401.errors.code`; integer, optional)
  - `message` (`basin-get-maintenance-config.response.401.errors.message`; string, optional)
- `messages` (`basin-get-maintenance-config.response.401.messages`; array of object, optional)
- `success` (`basin-get-maintenance-config.response.401.success`; boolean, optional)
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

- `errors` (`basin-get-maintenance-config.response.403.errors`; array of object, optional)
  - `code` (`basin-get-maintenance-config.response.403.errors.code`; integer, optional)
  - `message` (`basin-get-maintenance-config.response.403.errors.message`; string, optional)
- `messages` (`basin-get-maintenance-config.response.403.messages`; array of object, optional)
- `success` (`basin-get-maintenance-config.response.403.success`; boolean, optional)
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

- `errors` (`basin-get-maintenance-config.response.404.errors`; array of object, optional)
  - `code` (`basin-get-maintenance-config.response.404.errors.code`; integer, optional)
  - `message` (`basin-get-maintenance-config.response.404.errors.message`; string, optional)
- `messages` (`basin-get-maintenance-config.response.404.messages`; array of object, optional)
- `success` (`basin-get-maintenance-config.response.404.success`; boolean, optional)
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

- `errors` (`basin-get-maintenance-config.response.500.errors`; array of object, optional)
  - `code` (`basin-get-maintenance-config.response.500.errors.code`; integer, optional)
  - `message` (`basin-get-maintenance-config.response.500.errors.message`; string, optional)
- `messages` (`basin-get-maintenance-config.response.500.messages`; array of object, optional)
- `success` (`basin-get-maintenance-config.response.500.success`; boolean, optional)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/basin-catalog/maintenance-configs/methods/get/index.md
