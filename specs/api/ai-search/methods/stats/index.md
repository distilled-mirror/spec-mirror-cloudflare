---
title: "Get instance statistics."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get instance statistics.

Path: API Reference › AI Search

`GET /accounts/{account_id}/ai-search/namespaces/{namespace}/instances/{id}/stats`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-search/namespaces/{namespace}/instances/{id}/stats`

Retrieve usage and indexing statistics for an AI Search instance.

Accepted token permissions (at least one required): `AI Search Metadata Read`, `AI Search Write`, `AI Search Read`, `Auto Rag Write`, `Auto Rag Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `id` (`ai-search-namespace-stats.path.id`; string, required) — AI Search instance ID. Lowercase alphanumeric, hyphens, and underscores.
  - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-ai-search"`
- `account_id` (`ai-search-namespace-stats.path.account_id`; string, required)
  - example: `"c3dc5f0b34a14ff8e1b3ec04895e1b22"`
- `namespace` (`ai-search-namespace-stats.path.namespace`; string, required) — Namespace name.
  - default: `"default"` · example: `"my-namespace"`

## Code samples

### cf CLI

```cf
cf ai-search stats <instance-id> \
    --namespace <namespace>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-search/namespaces/$NAMESPACE/instances/$ID/stats \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.aiSearch.namespaces.instances.stats('my-ai-search', {
  account_id: 'c3dc5f0b34a14ff8e1b3ec04895e1b22',
  namespace: 'my-namespace',
});

console.log(response.completed);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.aisearch.namespaces.instances.stats(
    id="my-ai-search",
    account_id="c3dc5f0b34a14ff8e1b3ec04895e1b22",
    namespace="my-namespace",
)
print(response.completed)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/ai_search"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.AISearch.Namespaces.Instances.Stats(
    context.TODO(),
    "my-namespace",
    "my-ai-search",
    ai_search.NamespaceInstanceStatsParams{
      AccountID: cloudflare.F("c3dc5f0b34a14ff8e1b3ec04895e1b22"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.Completed)
}

```

## Responses

### 200

Returns the AI Search stats.

#### Example

```json
{
  "result": {
    "completed": 0,
    "degraded": true,
    "engine": {
      "r2": {
        "metadataSizeBytes": 0,
        "objectCount": 0,
        "payloadSizeBytes": 0
      },
      "vectorize": {
        "dimensions": 0,
        "vectorsCount": 0
      }
    },
    "error": 0,
    "file_embed_errors": {},
    "index_source_errors": {},
    "last_activity": "2019-08-24T14:15:22Z",
    "outdated": 0,
    "queued": 0,
    "running": 0,
    "skipped": 0
  },
  "success": true
}
```

- `result` (`ai-search-namespace-stats.response.200.result`; object, required)
  - `completed` (`ai-search-namespace-stats.response.200.result.completed`; integer, optional)
  - `degraded` (`ai-search-namespace-stats.response.200.result.degraded`; boolean, optional) — True when the API cannot compute status counts (e.g. the legacy stats query exceeded the D1 statement-size limit). The response omits counts in this case.
  - `engine` (`ai-search-namespace-stats.response.200.result.engine`; object, optional) — Engine-specific metadata. Present only for managed (v3) instances.
    - `r2` (`ai-search-namespace-stats.response.200.result.engine.r2`; object, optional) — R2 bucket storage usage in bytes.
      - `metadataSizeBytes` (`ai-search-namespace-stats.response.200.result.engine.r2.metadataSizeBytes`; integer, required)
      - `objectCount` (`ai-search-namespace-stats.response.200.result.engine.r2.objectCount`; integer, required)
      - `payloadSizeBytes` (`ai-search-namespace-stats.response.200.result.engine.r2.payloadSizeBytes`; integer, required)
    - `vectorize` (`ai-search-namespace-stats.response.200.result.engine.vectorize`; object, optional) — Vectorize index metadata (dimensions, vector count).
      - `dimensions` (`ai-search-namespace-stats.response.200.result.engine.vectorize.dimensions`; integer, required)
      - `vectorsCount` (`ai-search-namespace-stats.response.200.result.engine.vectorize.vectorsCount`; integer, required)
  - `error` (`ai-search-namespace-stats.response.200.result.error`; integer, optional)
  - `file_embed_errors` (`ai-search-namespace-stats.response.200.result.file_embed_errors`; object, optional)
  - `index_source_errors` (`ai-search-namespace-stats.response.200.result.index_source_errors`; object, optional)
  - `last_activity` (`ai-search-namespace-stats.response.200.result.last_activity`; string, optional)
    - format: `date-time`
  - `outdated` (`ai-search-namespace-stats.response.200.result.outdated`; integer, optional)
  - `queued` (`ai-search-namespace-stats.response.200.result.queued`; integer, optional)
  - `running` (`ai-search-namespace-stats.response.200.result.running`; integer, optional)
  - `skipped` (`ai-search-namespace-stats.response.200.result.skipped`; integer, optional)
- `success` (`ai-search-namespace-stats.response.200.success`; boolean, required)

### 404

Not Found.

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

- `errors` (`ai-search-namespace-stats.response.404.errors`; array of object, required)
  - `code` (`ai-search-namespace-stats.response.404.errors.code`; number, required)
  - `message` (`ai-search-namespace-stats.response.404.errors.message`; string, required)
- `success` (`ai-search-namespace-stats.response.404.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-search/methods/stats/index.md
