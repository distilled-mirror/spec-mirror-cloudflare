---
title: "Create an account or zone dataset"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create an account or zone dataset

Path: API Reference › Logs › Datasets

`POST /{account_or_zone}/{account_or_zone_id}/logs/explorer/datasets`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/logs/explorer/datasets`

Create a new Log Explorer dataset for the account or zone.

List available account or zone datasets to see the dataset types and fields you
can use.

The `fields` property is optional. If not specified, all available fields
will be enabled.

For dataset field definitions, see: https://developers.cloudflare.com/logs/logpush/logpush-job/datasets/

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_or_zone` (`accounts-logs-explorer-datasets-create.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `account_or_zone_id` (`accounts-logs-explorer-datasets-create.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - pattern: `^[a-f0-9]{32}$`

## Request body

_Required._

- `dataset` (`accounts-logs-explorer-datasets-create.dataset`; string, required) — Dataset type name to create (e.g. `http_requests`).
- `fields` (`accounts-logs-explorer-datasets-create.fields`; array of object, optional) — Controls which fields the API ingests. Defaults to all available fields when absent.
  - `enabled` (`accounts-logs-explorer-datasets-create.fields.enabled`; boolean, required) — Whether the API includes this field in log ingest.
  - `name` (`accounts-logs-explorer-datasets-create.fields.name`; string, required) — Field name in lowercase.
- `filter` (`accounts-logs-explorer-datasets-create.filter`; string, optional) — Optional Logpush filter predicate to restrict which events are ingested. Deprecated from 2027-01-01T00:00:00Z onwards: setting a non-empty filter on dataset creation is rejected with HTTP 400. See [Logpush filters](https://developers.cloudflare.com/logs/reference/filters/) for syntax and examples.
- `filter_attack_traffic` (`accounts-logs-explorer-datasets-create.filter_attack_traffic`; boolean, optional) — Whether to filter attack traffic from the Logpush job. Defaults to `true` for supported datasets when omitted. Supported datasets are `http_requests`, `firewall_events`, and `network_analytics_logs`.

## Example request

```json
{
  "dataset": "string",
  "fields": [
    {
      "enabled": true,
      "name": "string"
    }
  ],
  "filter": "string",
  "filter_attack_traffic": true
}
```

## Code samples

### cf CLI

```cf
cf logs datasets create \
    --dataset <dataset>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/logs/explorer/datasets \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"dataset":"<dataset>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const dataset = await client.logs.logExplorer.datasets.create({
  dataset: 'dataset',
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
dataset = client.logs.log_explorer.datasets.create(
    dataset="dataset",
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
  dataset, err := client.Logs.LogExplorer.Datasets.New(context.TODO(), logs.LogExplorerDatasetNewParams{
    CreateRequest: logs.CreateRequestParam{
      Dataset: cloudflare.F("dataset"),
    },
  })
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

### 201

Dataset created successfully.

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

- `errors` (`accounts-logs-explorer-datasets-create.response.201.errors`; array of object, required)
  - `code` (`accounts-logs-explorer-datasets-create.response.201.errors.code`; integer, required)
    - format: `int32`
  - `message` (`accounts-logs-explorer-datasets-create.response.201.errors.message`; string, required)
- `messages` (`accounts-logs-explorer-datasets-create.response.201.messages`; array of string, required)
- `success` (`accounts-logs-explorer-datasets-create.response.201.success`; boolean, required)
- `result` (`accounts-logs-explorer-datasets-create.response.201.result`; object, optional) — A Log Explorer dataset summary. List endpoints return this type and omit field configuration; use the single-dataset endpoint to retrieve it.
  - `created_at` (`accounts-logs-explorer-datasets-create.response.201.result.created_at`; string, required) — RFC3339 timestamp recording when the API created this dataset.
    - format: `date-time`
  - `dataset` (`accounts-logs-explorer-datasets-create.response.201.result.dataset`; string, required) — Dataset type name (e.g. `http_requests`).
  - `dataset_id` (`accounts-logs-explorer-datasets-create.response.201.result.dataset_id`; string, required) — Unique dataset ID.
    - pattern: `^[a-f0-9]{32}$`
  - `deletion_protection` (`accounts-logs-explorer-datasets-create.response.201.result.deletion_protection`; boolean, required) — Whether deletion is blocked. Set to `false` before deleting the dataset.
    - default: `true`
  - `enabled` (`accounts-logs-explorer-datasets-create.response.201.result.enabled`; boolean, required) — Whether log ingest is currently active for this dataset.
    - default: `true`
  - `object_id` (`accounts-logs-explorer-datasets-create.response.201.result.object_id`; string, required) — Public ID of the account or zone that owns this dataset.
  - `object_type` (`accounts-logs-explorer-datasets-create.response.201.result.object_type`; string, required) — Whether this dataset belongs to an account or a zone.
    - one of `"account"`, `"zone"`
  - `updated_at` (`accounts-logs-explorer-datasets-create.response.201.result.updated_at`; string, required) — RFC3339 timestamp recording when the API last updated this dataset.
    - format: `date-time`
  - `fields` (`accounts-logs-explorer-datasets-create.response.201.result.fields`; array of object, required) — The field configuration for this dataset.
    - `enabled` (`accounts-logs-explorer-datasets-create.response.201.result.fields.enabled`; boolean, required) — Whether the API includes this field in log ingest.
    - `name` (`accounts-logs-explorer-datasets-create.response.201.result.fields.name`; string, required) — Field name in lowercase.
  - `filter` (`accounts-logs-explorer-datasets-create.response.201.result.filter`; string, optional) — The Logpush filter predicate applied to this dataset. Omitted when no filter is set.
  - `filter_attack_traffic` (`accounts-logs-explorer-datasets-create.response.201.result.filter_attack_traffic`; boolean, optional) — Whether the Logpush job filters attack traffic. Omitted for datasets that do not support this option.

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

- `errors` (`accounts-logs-explorer-datasets-create.response.400.errors`; array of object, required)
  - `code` (`accounts-logs-explorer-datasets-create.response.400.errors.code`; integer, required)
    - format: `int32`
  - `message` (`accounts-logs-explorer-datasets-create.response.400.errors.message`; string, required)
- `messages` (`accounts-logs-explorer-datasets-create.response.400.messages`; array of string, required)
- `result` (`accounts-logs-explorer-datasets-create.response.400.result`; object, required, nullable)
- `success` (`accounts-logs-explorer-datasets-create.response.400.success`; boolean, required)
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

- `errors` (`accounts-logs-explorer-datasets-create.response.403.errors`; array of object, required)
  - `code` (`accounts-logs-explorer-datasets-create.response.403.errors.code`; integer, required)
    - format: `int32`
  - `message` (`accounts-logs-explorer-datasets-create.response.403.errors.message`; string, required)
- `messages` (`accounts-logs-explorer-datasets-create.response.403.messages`; array of string, required)
- `result` (`accounts-logs-explorer-datasets-create.response.403.result`; object, required, nullable)
- `success` (`accounts-logs-explorer-datasets-create.response.403.success`; boolean, required)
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

- `errors` (`accounts-logs-explorer-datasets-create.response.404.errors`; array of object, required)
  - `code` (`accounts-logs-explorer-datasets-create.response.404.errors.code`; integer, required)
    - format: `int32`
  - `message` (`accounts-logs-explorer-datasets-create.response.404.errors.message`; string, required)
- `messages` (`accounts-logs-explorer-datasets-create.response.404.messages`; array of string, required)
- `result` (`accounts-logs-explorer-datasets-create.response.404.result`; object, required, nullable)
- `success` (`accounts-logs-explorer-datasets-create.response.404.success`; boolean, required)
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

- `errors` (`accounts-logs-explorer-datasets-create.response.409.errors`; array of object, required)
  - `code` (`accounts-logs-explorer-datasets-create.response.409.errors.code`; integer, required)
    - format: `int32`
  - `message` (`accounts-logs-explorer-datasets-create.response.409.errors.message`; string, required)
- `messages` (`accounts-logs-explorer-datasets-create.response.409.messages`; array of string, required)
- `result` (`accounts-logs-explorer-datasets-create.response.409.result`; object, required, nullable)
- `success` (`accounts-logs-explorer-datasets-create.response.409.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/logs/datasets/methods/create/index.md
