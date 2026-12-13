---
title: "List account or zone datasets"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List account or zone datasets

Path: API Reference › Logs › Datasets

`GET /{account_or_zone}/{account_or_zone_id}/logs/explorer/datasets`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/logs/explorer/datasets`

Returns all Log Explorer datasets configured for the account or zone.

Pass `include_zones=true` to also include zone-level datasets that
belong to this account or zone. List responses omit the `fields` property;
use the single-dataset endpoint to retrieve field configuration.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_or_zone` (`accounts-logs-explorer-datasets-list.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `account_or_zone_id` (`accounts-logs-explorer-datasets-list.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - pattern: `^[a-f0-9]{32}$`

## Query parameters

- `include_zones` (`accounts-logs-explorer-datasets-list.query.include_zones`; boolean, optional) — Set to true to include zone-scoped datasets belonging to this account.

## Code samples

### cf CLI

```cf
cf logs datasets list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/logs/explorer/datasets \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const datasetSummary of client.logs.logExplorer.datasets.list({
  account_id: 'account_id',
})) {
  console.log(datasetSummary.dataset_id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.logs.log_explorer.datasets.list(
    account_id="account_id",
)
page = page.result[0]
print(page.dataset_id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/logs"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Logs.LogExplorer.Datasets.List(context.TODO(), logs.LogExplorerDatasetListParams{

  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_log_explorer_datasets" "example_log_explorer_datasets" {
  account_id = "account_id"
  include_zones = true
}
```

## Responses

### 200

The datasets the account or zone has configured.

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
    "string"
  ],
  "result": [
    {
      "created_at": "2019-08-24T14:15:22Z",
      "dataset": "string",
      "dataset_id": "string",
      "deletion_protection": true,
      "enabled": true,
      "object_id": "string",
      "object_type": "account",
      "updated_at": "2019-08-24T14:15:22Z"
    }
  ],
  "success": true
}
```

- `errors` (`accounts-logs-explorer-datasets-list.response.200.errors`; array of object, required)
  - `code` (`accounts-logs-explorer-datasets-list.response.200.errors.code`; integer, required)
    - format: `int32`
  - `message` (`accounts-logs-explorer-datasets-list.response.200.errors.message`; string, required)
- `messages` (`accounts-logs-explorer-datasets-list.response.200.messages`; array of string, required)
- `success` (`accounts-logs-explorer-datasets-list.response.200.success`; boolean, required)
- `result` (`accounts-logs-explorer-datasets-list.response.200.result`; array of object, optional, nullable)
  - `created_at` (`accounts-logs-explorer-datasets-list.response.200.result.created_at`; string, required) — RFC3339 timestamp recording when the API created this dataset.
    - format: `date-time`
  - `dataset` (`accounts-logs-explorer-datasets-list.response.200.result.dataset`; string, required) — Dataset type name (e.g. `http_requests`).
  - `dataset_id` (`accounts-logs-explorer-datasets-list.response.200.result.dataset_id`; string, required) — Unique dataset ID.
    - pattern: `^[a-f0-9]{32}$`
  - `deletion_protection` (`accounts-logs-explorer-datasets-list.response.200.result.deletion_protection`; boolean, required) — Whether deletion is blocked. Set to `false` before deleting the dataset.
    - default: `true`
  - `enabled` (`accounts-logs-explorer-datasets-list.response.200.result.enabled`; boolean, required) — Whether log ingest is currently active for this dataset.
    - default: `true`
  - `object_id` (`accounts-logs-explorer-datasets-list.response.200.result.object_id`; string, required) — Public ID of the account or zone that owns this dataset.
  - `object_type` (`accounts-logs-explorer-datasets-list.response.200.result.object_type`; string, required) — Whether this dataset belongs to an account or a zone.
    - one of `"account"`, `"zone"`
  - `updated_at` (`accounts-logs-explorer-datasets-list.response.200.result.updated_at`; string, required) — RFC3339 timestamp recording when the API last updated this dataset.
    - format: `date-time`

### 400

Invalid request, unsupported dataset, or invalid field configuration.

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
    "string"
  ],
  "result": {},
  "success": false
}
```

- `errors` (`accounts-logs-explorer-datasets-list.response.400.errors`; array of object, required)
  - `code` (`accounts-logs-explorer-datasets-list.response.400.errors.code`; integer, required)
    - format: `int32`
  - `message` (`accounts-logs-explorer-datasets-list.response.400.errors.message`; string, required)
- `messages` (`accounts-logs-explorer-datasets-list.response.400.messages`; array of string, required)
- `result` (`accounts-logs-explorer-datasets-list.response.400.result`; object, required, nullable)
- `success` (`accounts-logs-explorer-datasets-list.response.400.success`; boolean, required)
  - one of `false`

### 403

The caller lacks permission or entitlement to access this resource.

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
    "string"
  ],
  "result": {},
  "success": false
}
```

- `errors` (`accounts-logs-explorer-datasets-list.response.403.errors`; array of object, required)
  - `code` (`accounts-logs-explorer-datasets-list.response.403.errors.code`; integer, required)
    - format: `int32`
  - `message` (`accounts-logs-explorer-datasets-list.response.403.errors.message`; string, required)
- `messages` (`accounts-logs-explorer-datasets-list.response.403.messages`; array of string, required)
- `result` (`accounts-logs-explorer-datasets-list.response.403.result`; object, required, nullable)
- `success` (`accounts-logs-explorer-datasets-list.response.403.success`; boolean, required)
  - one of `false`

### 404

The requested resource does not exist.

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
    "string"
  ],
  "result": {},
  "success": false
}
```

- `errors` (`accounts-logs-explorer-datasets-list.response.404.errors`; array of object, required)
  - `code` (`accounts-logs-explorer-datasets-list.response.404.errors.code`; integer, required)
    - format: `int32`
  - `message` (`accounts-logs-explorer-datasets-list.response.404.errors.message`; string, required)
- `messages` (`accounts-logs-explorer-datasets-list.response.404.messages`; array of string, required)
- `result` (`accounts-logs-explorer-datasets-list.response.404.result`; object, required, nullable)
- `success` (`accounts-logs-explorer-datasets-list.response.404.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/logs/datasets/methods/list/index.md
