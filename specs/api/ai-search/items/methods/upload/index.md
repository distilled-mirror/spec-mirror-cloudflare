---
title: "Upload Item."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Upload Item.

Path: API Reference › AI Search › Items

`POST /accounts/{account_id}/ai-search/namespaces/{namespace}/instances/{id}/items`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-search/namespaces/{namespace}/instances/{id}/items`

Uploads a file to a managed AI Search instance via multipart/form-data.

Accepted token permissions (at least one required): `AI Search Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `id` (`ai-search-namespace-instance-upload-item.path.id`; string, required) — AI Search instance ID. Lowercase alphanumeric, hyphens, and underscores.
  - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-ai-search"`
- `account_id` (`ai-search-namespace-instance-upload-item.path.account_id`; string, required)
  - example: `"c3dc5f0b34a14ff8e1b3ec04895e1b22"`
- `namespace` (`ai-search-namespace-instance-upload-item.path.namespace`; string, required) — Namespace name.
  - default: `"default"` · example: `"my-namespace"`

## Request body (multipart/form-data)

- `file` (`ai-search-namespace-instance-upload-item.file`; string, required) — The file to upload. Filename must not exceed 128 characters.
  - format: `binary`
- `metadata` (`ai-search-namespace-instance-upload-item.metadata`; string, optional) — JSON string of custom metadata key-value pairs.
- `wait_for_completion` (`ai-search-namespace-instance-upload-item.wait_for_completion`; boolean, optional) — Wait for indexing before responding. After processing, vector-indexed instances use any time remaining in a 25s wait budget to confirm Vectorize ingestion. Processing itself continues uninterrupted and can exceed that budget. If confirmation times out, the response returns the current item state and background indexing continues. Defaults to false.
  - default: `false`

## Example request

```text
{
  "file": "<file>",
  "metadata": "string",
  "wait_for_completion": false
}
```

## Code samples

### cf CLI

```cf
cf ai-search items upload <instance-id> \
    --namespace <namespace>
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.aiSearch.namespaces.instances.items.upload('my-ai-search', {
  account_id: 'c3dc5f0b34a14ff8e1b3ec04895e1b22',
  namespace: 'my-namespace',
  file: { file: fs.createReadStream('path/to/file') },
});

console.log(response.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.aisearch.namespaces.instances.items.upload(
    id="my-ai-search",
    account_id="c3dc5f0b34a14ff8e1b3ec04895e1b22",
    namespace="my-namespace",
    file={
        "file": b"Example data"
    },
)
print(response.id)
```

### Go

```go
package main

import (
  "bytes"
  "context"
  "fmt"
  "io"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/ai_search"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.AISearch.Namespaces.Instances.Items.Upload(
    context.TODO(),
    "my-namespace",
    "my-ai-search",
    ai_search.NamespaceInstanceItemUploadParams{
      AccountID: cloudflare.F("c3dc5f0b34a14ff8e1b3ec04895e1b22"),
      File: ai_search.NamespaceInstanceItemUploadParamsFile{
        File: cloudflare.F(io.Reader(bytes.NewBuffer([]byte("Example data")))),
      },
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ID)
}

```

## Responses

### 200

Item uploaded successfully.

#### Example

```json
{
  "result": {
    "checksum": "string",
    "chunks_count": 0,
    "created_at": "2019-08-24T14:15:22Z",
    "error": "string",
    "file_size": 0,
    "id": "string",
    "key": "string",
    "last_seen_at": "2019-08-24T14:15:22Z",
    "metadata": {
      "property1": "string",
      "property2": "string"
    },
    "namespace": "string",
    "next_action": "INDEX",
    "source_id": "string",
    "status": "queued",
    "warnings": [
      {
        "code": "custom_metadata_value_not_indexed",
        "expected_type": "text",
        "field": "string"
      }
    ]
  },
  "success": true
}
```

- `result` (`ai-search-namespace-instance-upload-item.response.200.result`; object, required)
  - `checksum` (`ai-search-namespace-instance-upload-item.response.200.result.checksum`; string, required)
  - `chunks_count` (`ai-search-namespace-instance-upload-item.response.200.result.chunks_count`; integer, required, nullable)
  - `created_at` (`ai-search-namespace-instance-upload-item.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `file_size` (`ai-search-namespace-instance-upload-item.response.200.result.file_size`; number, required, nullable)
  - `id` (`ai-search-namespace-instance-upload-item.response.200.result.id`; string, required)
  - `key` (`ai-search-namespace-instance-upload-item.response.200.result.key`; string, required)
  - `last_seen_at` (`ai-search-namespace-instance-upload-item.response.200.result.last_seen_at`; string, required)
    - format: `date-time`
  - `metadata` (`ai-search-namespace-instance-upload-item.response.200.result.metadata`; map of any of, required, nullable) — Built-in, configured filterable, and retained source metadata for the item.
  - `namespace` (`ai-search-namespace-instance-upload-item.response.200.result.namespace`; string, required)
  - `next_action` (`ai-search-namespace-instance-upload-item.response.200.result.next_action`; string, required, nullable)
    - one of `"INDEX"`, `"DELETE"`, `null`
  - `source_id` (`ai-search-namespace-instance-upload-item.response.200.result.source_id`; string, required, nullable) — Identifies which data source this item belongs to. "builtin" for uploaded files, "{type}:{source}" for external sources, null for legacy items.
  - `status` (`ai-search-namespace-instance-upload-item.response.200.result.status`; string, required)
    - one of `"queued"`, `"running"`, `"completed"`, `"error"`, `"skipped"`, `"outdated"`
  - `error` (`ai-search-namespace-instance-upload-item.response.200.result.error`; string, optional)
  - `warnings` (`ai-search-namespace-instance-upload-item.response.200.result.warnings`; array\<one of\>, optional)
    - every option has:
      - `field` (`<option>.field`; string, required)
        - maxLength: `512`
    - one of the following, each adding:
      - `object` (`ai-search-namespace-instance-upload-item.response.200.result.warnings.1`)
        - `code` (`ai-search-namespace-instance-upload-item.response.200.result.warnings.1.code`; string, required)
          - one of `"custom_metadata_value_not_indexed"`
        - `expected_type` (`ai-search-namespace-instance-upload-item.response.200.result.warnings.1.expected_type`; string, required)
          - one of `"text"`, `"number"`, `"boolean"`, `"datetime"`
      - `object` (`ai-search-namespace-instance-upload-item.response.200.result.warnings.2`)
        - `code` (`ai-search-namespace-instance-upload-item.response.200.result.warnings.2.code`; string, required)
          - one of `"custom_metadata_field_not_filterable"`
- `success` (`ai-search-namespace-instance-upload-item.response.200.success`; boolean, required)

### 400

This operation requires a managed instance; Ai search is paused; File field is required; Filename exceeds maximum length; Unsupported file type; Invalid metadata format.

#### Example

```json
{
  "errors": [
    {
      "code": 7053,
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`ai-search-namespace-instance-upload-item.response.400.errors`; array\<any of\>, required)
  - every option has:
    - `message` (`<option>.message`; string, required)
  - any of the following, each adding:
    - `object` (`ai-search-namespace-instance-upload-item.response.400.errors.1`)
      - `code` (`ai-search-namespace-instance-upload-item.response.400.errors.1.code`; number, required)
        - one of `7053`
    - `object` (`ai-search-namespace-instance-upload-item.response.400.errors.2`)
      - `code` (`ai-search-namespace-instance-upload-item.response.400.errors.2.code`; number, required)
        - one of `7032`
    - `object` (`ai-search-namespace-instance-upload-item.response.400.errors.3`)
      - `code` (`ai-search-namespace-instance-upload-item.response.400.errors.3.code`; number, required)
        - one of `7055`
    - `object` (`ai-search-namespace-instance-upload-item.response.400.errors.4`)
      - `code` (`ai-search-namespace-instance-upload-item.response.400.errors.4.code`; number, required)
        - one of `7072`
    - `object` (`ai-search-namespace-instance-upload-item.response.400.errors.5`)
      - `code` (`ai-search-namespace-instance-upload-item.response.400.errors.5.code`; number, required)
        - one of `7060`
    - `object` (`ai-search-namespace-instance-upload-item.response.400.errors.6`)
      - `code` (`ai-search-namespace-instance-upload-item.response.400.errors.6.code`; number, required)
        - one of `7056`
- `success` (`ai-search-namespace-instance-upload-item.response.400.success`; boolean, required)
  - one of `false`

### 404

Ai search not found.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`ai-search-namespace-instance-upload-item.response.404.errors`; array of object, required)
  - `code` (`ai-search-namespace-instance-upload-item.response.404.errors.code`; number, required)
  - `message` (`ai-search-namespace-instance-upload-item.response.404.errors.message`; string, required)
- `success` (`ai-search-namespace-instance-upload-item.response.404.success`; boolean, required)
  - one of `false`

### 409

Item key already exist; Ai search managed resources unavailable.

#### Example

```json
{
  "errors": [
    {
      "code": 7042,
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`ai-search-namespace-instance-upload-item.response.409.errors`; array\<any of\>, required)
  - every option has:
    - `message` (`<option>.message`; string, required)
  - any of the following, each adding:
    - `object` (`ai-search-namespace-instance-upload-item.response.409.errors.1`)
      - `code` (`ai-search-namespace-instance-upload-item.response.409.errors.1.code`; number, required)
        - one of `7042`
    - `object` (`ai-search-namespace-instance-upload-item.response.409.errors.2`)
      - `code` (`ai-search-namespace-instance-upload-item.response.409.errors.2.code`; number, required)
        - one of `7123`
- `success` (`ai-search-namespace-instance-upload-item.response.409.success`; boolean, required)
  - one of `false`

### 413

File exceeds maximum size.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`ai-search-namespace-instance-upload-item.response.413.errors`; array of object, required)
  - `code` (`ai-search-namespace-instance-upload-item.response.413.errors.code`; number, required)
  - `message` (`ai-search-namespace-instance-upload-item.response.413.errors.message`; string, required)
- `success` (`ai-search-namespace-instance-upload-item.response.413.success`; boolean, required)
  - one of `false`

### 429

Item write rate limited; Monthly ingestion quota exceeded; Monthly storage quota exceeded; Ai search instance overloaded.

#### Example

```json
{
  "errors": [
    {
      "code": 7095,
      "message": "string"
    }
  ],
  "success": false
}
```

Headers:

- `Retry-After` (`ai-search-namespace-instance-upload-item.response.429.header.Retry-After`; string, optional) — Seconds to wait before retrying.
  - example: `"10"`

Body:

- `errors` (`ai-search-namespace-instance-upload-item.response.429.errors`; array\<any of\>, required)
  - every option has:
    - `message` (`<option>.message`; string, required)
  - any of the following, each adding:
    - `object` (`ai-search-namespace-instance-upload-item.response.429.errors.1`)
      - `code` (`ai-search-namespace-instance-upload-item.response.429.errors.1.code`; number, required)
        - one of `7095`
    - `object` (`ai-search-namespace-instance-upload-item.response.429.errors.2`)
      - `code` (`ai-search-namespace-instance-upload-item.response.429.errors.2.code`; number, required)
        - one of `7116`
    - `object` (`ai-search-namespace-instance-upload-item.response.429.errors.3`)
      - `code` (`ai-search-namespace-instance-upload-item.response.429.errors.3.code`; number, required)
        - one of `7112`
    - `object` (`ai-search-namespace-instance-upload-item.response.429.errors.4`)
      - `code` (`ai-search-namespace-instance-upload-item.response.429.errors.4.code`; number, required)
        - one of `7114`
- `success` (`ai-search-namespace-instance-upload-item.response.429.success`; boolean, required)
  - one of `false`

### 499

Client disconnected during upload.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "success": false
}
```

- `errors` (`ai-search-namespace-instance-upload-item.response.499.errors`; array of object, required)
  - `code` (`ai-search-namespace-instance-upload-item.response.499.errors.code`; number, required)
  - `message` (`ai-search-namespace-instance-upload-item.response.499.errors.message`; string, required)
- `success` (`ai-search-namespace-instance-upload-item.response.499.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-search/items/methods/upload/index.md
