---
title: "List available account or zone datasets"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List available account or zone datasets

Path: API Reference › Logs › Datasets

`GET /{account_or_zone}/{account_or_zone_id}/logs/explorer/datasets/available`

URL: `https://api.cloudflare.com/client/v4/{account_or_zone}/{account_or_zone_id}/logs/explorer/datasets/available`

Returns all dataset types that this account or zone can create. Each entry
includes the dataset schema and timestamp field.

The schema shows all possible fields for a dataset. However, not all
fields may be available for your account or zone. When creating or updating a
dataset, only fields available to your account or zone can be enabled. If you
request a field that is not available, you will receive an error.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_or_zone` (`accounts-logs-explorer-datasets-available-list.path.account_or_zone`; string, required) — Whether ${account_or_zone} is an account ID (`accounts`) or a zone ID (`zones`).
  - one of `"accounts"`, `"zones"`
- `account_or_zone_id` (`accounts-logs-explorer-datasets-available-list.path.account_or_zone_id`; string, required) — The account ID or zone ID, as selected by ${account_or_zone}.
  - pattern: `^[a-f0-9]{32}$`

## Code samples

### cf CLI

```cf
cf logs datasets available
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/$ACCOUNT_OR_ZONE/$ACCOUNT_OR_ZONE_ID/logs/explorer/datasets/available \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const availableDataset of client.logs.logExplorer.datasets.available.list({
  account_id: 'account_id',
})) {
  console.log(availableDataset.dataset);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.logs.log_explorer.datasets.available.list(
    account_id="account_id",
)
page = page.result[0]
print(page.dataset)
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
  page, err := client.Logs.LogExplorer.Datasets.Available.List(context.TODO(), logs.LogExplorerDatasetAvailableListParams{

  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

List of dataset types available to create.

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
      "dataset": "string",
      "object_type": "account",
      "schema": {
        "properties": {},
        "required": [
          "string"
        ],
        "type": "object"
      },
      "timestamp_field": "string"
    }
  ],
  "success": true
}
```

- `errors` (`accounts-logs-explorer-datasets-available-list.response.200.errors`; array of object, required)
  - `code` (`accounts-logs-explorer-datasets-available-list.response.200.errors.code`; integer, required)
    - format: `int32`
  - `message` (`accounts-logs-explorer-datasets-available-list.response.200.errors.message`; string, required)
- `messages` (`accounts-logs-explorer-datasets-available-list.response.200.messages`; array of string, required)
- `success` (`accounts-logs-explorer-datasets-available-list.response.200.success`; boolean, required)
- `result` (`accounts-logs-explorer-datasets-available-list.response.200.result`; array of object, optional, nullable)
  - `dataset` (`accounts-logs-explorer-datasets-available-list.response.200.result.dataset`; string, required) — Dataset type name (e.g. `http_requests`).
  - `object_type` (`accounts-logs-explorer-datasets-available-list.response.200.result.object_type`; string, required) — Whether this dataset type is account-scoped or zone-scoped.
    - one of `"account"`, `"zone"`
  - `schema` (`accounts-logs-explorer-datasets-available-list.response.200.result.schema`; object, required) — JSON Schema that describes the fields this dataset exposes.
    - `properties` (`accounts-logs-explorer-datasets-available-list.response.200.result.schema.properties`; object, optional)
    - `required` (`accounts-logs-explorer-datasets-available-list.response.200.result.schema.required`; array of string, optional)
    - `type` (`accounts-logs-explorer-datasets-available-list.response.200.result.schema.type`; string, optional)
      - one of `"object"`
  - `timestamp_field` (`accounts-logs-explorer-datasets-available-list.response.200.result.timestamp_field`; string, required) — The primary timestamp field name for this dataset.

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

- `errors` (`accounts-logs-explorer-datasets-available-list.response.400.errors`; array of object, required)
  - `code` (`accounts-logs-explorer-datasets-available-list.response.400.errors.code`; integer, required)
    - format: `int32`
  - `message` (`accounts-logs-explorer-datasets-available-list.response.400.errors.message`; string, required)
- `messages` (`accounts-logs-explorer-datasets-available-list.response.400.messages`; array of string, required)
- `result` (`accounts-logs-explorer-datasets-available-list.response.400.result`; object, required, nullable)
- `success` (`accounts-logs-explorer-datasets-available-list.response.400.success`; boolean, required)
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

- `errors` (`accounts-logs-explorer-datasets-available-list.response.403.errors`; array of object, required)
  - `code` (`accounts-logs-explorer-datasets-available-list.response.403.errors.code`; integer, required)
    - format: `int32`
  - `message` (`accounts-logs-explorer-datasets-available-list.response.403.errors.message`; string, required)
- `messages` (`accounts-logs-explorer-datasets-available-list.response.403.messages`; array of string, required)
- `result` (`accounts-logs-explorer-datasets-available-list.response.403.result`; object, required, nullable)
- `success` (`accounts-logs-explorer-datasets-available-list.response.403.success`; boolean, required)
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

- `errors` (`accounts-logs-explorer-datasets-available-list.response.404.errors`; array of object, required)
  - `code` (`accounts-logs-explorer-datasets-available-list.response.404.errors.code`; integer, required)
    - format: `int32`
  - `message` (`accounts-logs-explorer-datasets-available-list.response.404.errors.message`; string, required)
- `messages` (`accounts-logs-explorer-datasets-available-list.response.404.messages`; array of string, required)
- `result` (`accounts-logs-explorer-datasets-available-list.response.404.result`; object, required, nullable)
- `success` (`accounts-logs-explorer-datasets-available-list.response.404.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/logs/datasets/methods/available/index.md
