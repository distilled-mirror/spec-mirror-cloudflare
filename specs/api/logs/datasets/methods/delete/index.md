---
title: "Delete an account or zone dataset"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete an account or zone dataset

Path: API Reference › Logs › Datasets

`DELETE /{account_or_zone}/{account_or_zone_id}/logs/explorer/datasets/{dataset_id}`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/logs/explorer/datasets/{dataset_id}`

Deletes a Log Explorer dataset for the account or zone. Dataset deletion must not
be protected.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_or_zone` (`accounts-logs-explorer-datasets-delete.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `account_or_zone_id` (`accounts-logs-explorer-datasets-delete.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - pattern: `^[a-f0-9]{32}$`
- `dataset_id` (`accounts-logs-explorer-datasets-delete.path.dataset_id`; string, required) — Log Explorer dataset ID.
  - pattern: `^[a-f0-9]{32}$`

## Code samples

### cf CLI

```cf
cf logs datasets delete <dataset-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/logs/explorer/datasets/$DATASET_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const dataset = await client.logs.logExplorer.datasets.delete('dataset_id', {
  account_id: 'account_id',
});

console.log(dataset.dataset_id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
dataset = client.logs.log_explorer.datasets.delete(
    dataset_id="dataset_id",
    account_id="account_id",
)
print(dataset.dataset_id)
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
  dataset, err := client.Logs.LogExplorer.Datasets.Delete(
    context.TODO(),
    "dataset_id",
    logs.LogExplorerDatasetDeleteParams{

    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", dataset.DatasetID)
}

```

### Terraform

```terraform
resource "cloudflare_log_explorer_dataset" "example_log_explorer_dataset" {
  dataset               = "http_requests"
  zone_id               = "zone_id"
  filter_attack_traffic = false
  fields = [
    {
      enabled = true
      name    = "edgeendtimestamp"
    },
    {
      enabled = true
      name    = "clientip"
    }
  ]
}

# Import an existing cloudflare_log_explorer_dataset:
# terraform import cloudflare_log_explorer_dataset.example '<{accounts|zones}/{account_id|zone_id}>/<dataset_id>'
```

## Responses

### 202

Dataset deletion accepted.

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
  "result": {
    "created_at": "2019-08-24T14:15:22Z",
    "dataset": "string",
    "dataset_id": "string",
    "deletion_protection": true,
    "enabled": true,
    "object_id": "string",
    "object_type": "account",
    "updated_at": "2019-08-24T14:15:22Z",
    "fields": [
      {
        "enabled": true,
        "name": "string"
      }
    ],
    "filter": "string",
    "filter_attack_traffic": true
  },
  "success": true
}
```

- `errors` (`accounts-logs-explorer-datasets-delete.response.202.errors`; array of object, required)
  - `code` (`accounts-logs-explorer-datasets-delete.response.202.errors.code`; integer, required)
    - format: `int32`
  - `message` (`accounts-logs-explorer-datasets-delete.response.202.errors.message`; string, required)
- `messages` (`accounts-logs-explorer-datasets-delete.response.202.messages`; array of string, required)
- `success` (`accounts-logs-explorer-datasets-delete.response.202.success`; boolean, required)
- `result` (`accounts-logs-explorer-datasets-delete.response.202.result`; object, optional) — A Log Explorer dataset summary. List endpoints return this type and omit field configuration; use the single-dataset endpoint to retrieve it.
  - `created_at` (`accounts-logs-explorer-datasets-delete.response.202.result.created_at`; string, required) — RFC3339 timestamp recording when the API created this dataset.
    - format: `date-time`
  - `dataset` (`accounts-logs-explorer-datasets-delete.response.202.result.dataset`; string, required) — Dataset type name (e.g. `http_requests`).
  - `dataset_id` (`accounts-logs-explorer-datasets-delete.response.202.result.dataset_id`; string, required) — Unique dataset ID.
    - pattern: `^[a-f0-9]{32}$`
  - `deletion_protection` (`accounts-logs-explorer-datasets-delete.response.202.result.deletion_protection`; boolean, required) — Whether deletion is blocked. Set to `false` before deleting the dataset.
    - default: `true`
  - `enabled` (`accounts-logs-explorer-datasets-delete.response.202.result.enabled`; boolean, required) — Whether log ingest is currently active for this dataset.
    - default: `true`
  - `object_id` (`accounts-logs-explorer-datasets-delete.response.202.result.object_id`; string, required) — Public ID of the account or zone that owns this dataset.
  - `object_type` (`accounts-logs-explorer-datasets-delete.response.202.result.object_type`; string, required) — Whether this dataset belongs to an account or a zone.
    - one of `"account"`, `"zone"`
  - `updated_at` (`accounts-logs-explorer-datasets-delete.response.202.result.updated_at`; string, required) — RFC3339 timestamp recording when the API last updated this dataset.
    - format: `date-time`
  - `fields` (`accounts-logs-explorer-datasets-delete.response.202.result.fields`; array of object, required) — The field configuration for this dataset.
    - `enabled` (`accounts-logs-explorer-datasets-delete.response.202.result.fields.enabled`; boolean, required) — Whether the API includes this field in log ingest.
    - `name` (`accounts-logs-explorer-datasets-delete.response.202.result.fields.name`; string, required) — Field name in lowercase.
  - `filter` (`accounts-logs-explorer-datasets-delete.response.202.result.filter`; string, optional) — The Logpush filter predicate applied to this dataset. Omitted when no filter is set.
  - `filter_attack_traffic` (`accounts-logs-explorer-datasets-delete.response.202.result.filter_attack_traffic`; boolean, optional) — Whether the Logpush job filters attack traffic. Omitted for datasets that do not support this option.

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

- `errors` (`accounts-logs-explorer-datasets-delete.response.400.errors`; array of object, required)
  - `code` (`accounts-logs-explorer-datasets-delete.response.400.errors.code`; integer, required)
    - format: `int32`
  - `message` (`accounts-logs-explorer-datasets-delete.response.400.errors.message`; string, required)
- `messages` (`accounts-logs-explorer-datasets-delete.response.400.messages`; array of string, required)
- `result` (`accounts-logs-explorer-datasets-delete.response.400.result`; object, required, nullable)
- `success` (`accounts-logs-explorer-datasets-delete.response.400.success`; boolean, required)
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

- `errors` (`accounts-logs-explorer-datasets-delete.response.403.errors`; array of object, required)
  - `code` (`accounts-logs-explorer-datasets-delete.response.403.errors.code`; integer, required)
    - format: `int32`
  - `message` (`accounts-logs-explorer-datasets-delete.response.403.errors.message`; string, required)
- `messages` (`accounts-logs-explorer-datasets-delete.response.403.messages`; array of string, required)
- `result` (`accounts-logs-explorer-datasets-delete.response.403.result`; object, required, nullable)
- `success` (`accounts-logs-explorer-datasets-delete.response.403.success`; boolean, required)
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

- `errors` (`accounts-logs-explorer-datasets-delete.response.404.errors`; array of object, required)
  - `code` (`accounts-logs-explorer-datasets-delete.response.404.errors.code`; integer, required)
    - format: `int32`
  - `message` (`accounts-logs-explorer-datasets-delete.response.404.errors.message`; string, required)
- `messages` (`accounts-logs-explorer-datasets-delete.response.404.messages`; array of string, required)
- `result` (`accounts-logs-explorer-datasets-delete.response.404.result`; object, required, nullable)
- `success` (`accounts-logs-explorer-datasets-delete.response.404.success`; boolean, required)
  - one of `false`

### 409

A dataset of this type already exists for this account or zone.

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

- `errors` (`accounts-logs-explorer-datasets-delete.response.409.errors`; array of object, required)
  - `code` (`accounts-logs-explorer-datasets-delete.response.409.errors.code`; integer, required)
    - format: `int32`
  - `message` (`accounts-logs-explorer-datasets-delete.response.409.errors.message`; string, required)
- `messages` (`accounts-logs-explorer-datasets-delete.response.409.messages`; array of string, required)
- `result` (`accounts-logs-explorer-datasets-delete.response.409.result`; object, required, nullable)
- `success` (`accounts-logs-explorer-datasets-delete.response.409.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/logs/datasets/methods/delete/index.md
