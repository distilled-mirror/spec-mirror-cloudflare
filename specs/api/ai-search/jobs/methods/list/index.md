---
title: "List Jobs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Jobs

Path: API Reference › AI Search › Jobs

`GET /accounts/{account_id}/ai-search/namespaces/{namespace}/instances/{id}/jobs`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-search/namespaces/{namespace}/instances/{id}/jobs`

Lists indexing jobs for an AI Search instance.

Accepted token permissions (at least one required): `AI Search Metadata Read`, `AI Search Write`, `AI Search Read`, `Auto Rag Write`, `Auto Rag Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `id` (`ai-search-namespace-instance-list-jobs.path.id`; string, required) — AI Search instance ID. Lowercase alphanumeric, hyphens, and underscores.
  - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-ai-search"`
- `account_id` (`ai-search-namespace-instance-list-jobs.path.account_id`; string, required)
  - example: `"c3dc5f0b34a14ff8e1b3ec04895e1b22"`
- `namespace` (`ai-search-namespace-instance-list-jobs.path.namespace`; string, required) — Namespace name.
  - default: `"default"` · example: `"my-namespace"`

## Query parameters

- `page` (`ai-search-namespace-instance-list-jobs.query.page`; integer, optional)
  - maximum: `10000` · minimum: `1` · default: `1`
- `per_page` (`ai-search-namespace-instance-list-jobs.query.per_page`; integer, optional)
  - maximum: `50` · minimum: `0` · default: `20`

## Code samples

### cf CLI

```cf
cf ai-search jobs list \
    --namespace <namespace> \
    --instance-id <instance-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-search/namespaces/$NAMESPACE/instances/$ID/jobs \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const jobListResponse of client.aiSearch.namespaces.instances.jobs.list('my-ai-search', {
  account_id: 'c3dc5f0b34a14ff8e1b3ec04895e1b22',
  namespace: 'my-namespace',
})) {
  console.log(jobListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.aisearch.namespaces.instances.jobs.list(
    id="my-ai-search",
    account_id="c3dc5f0b34a14ff8e1b3ec04895e1b22",
    namespace="my-namespace",
)
page = page.result[0]
print(page.id)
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
  page, err := client.AISearch.Namespaces.Instances.Jobs.List(
    context.TODO(),
    "my-namespace",
    "my-ai-search",
    ai_search.NamespaceInstanceJobListParams{
      AccountID: cloudflare.F("c3dc5f0b34a14ff8e1b3ec04895e1b22"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Returns a list of AI Search Jobs.

#### Example

```json
{
  "result": [
    {
      "description": "string",
      "end_reason": "string",
      "ended_at": "string",
      "id": "string",
      "last_seen_at": "string",
      "source": "user",
      "started_at": "string"
    }
  ],
  "result_info": {
    "count": 0,
    "page": 0,
    "per_page": 0,
    "total_count": 0
  },
  "success": true
}
```

- `result` (`ai-search-namespace-instance-list-jobs.response.200.result`; array of object, required)
  - `id` (`ai-search-namespace-instance-list-jobs.response.200.result.id`; string, required)
  - `source` (`ai-search-namespace-instance-list-jobs.response.200.result.source`; string, required)
    - one of `"user"`, `"schedule"`
  - `description` (`ai-search-namespace-instance-list-jobs.response.200.result.description`; string, optional)
  - `end_reason` (`ai-search-namespace-instance-list-jobs.response.200.result.end_reason`; string, optional)
  - `ended_at` (`ai-search-namespace-instance-list-jobs.response.200.result.ended_at`; string, optional)
  - `last_seen_at` (`ai-search-namespace-instance-list-jobs.response.200.result.last_seen_at`; string, optional)
  - `started_at` (`ai-search-namespace-instance-list-jobs.response.200.result.started_at`; string, optional)
- `result_info` (`ai-search-namespace-instance-list-jobs.response.200.result_info`; object, required)
  - `count` (`ai-search-namespace-instance-list-jobs.response.200.result_info.count`; integer, required)
  - `page` (`ai-search-namespace-instance-list-jobs.response.200.result_info.page`; integer, required)
  - `per_page` (`ai-search-namespace-instance-list-jobs.response.200.result_info.per_page`; integer, required)
  - `total_count` (`ai-search-namespace-instance-list-jobs.response.200.result_info.total_count`; integer, required)
- `success` (`ai-search-namespace-instance-list-jobs.response.200.success`; boolean, required)

### 400

Input Validation Error.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string",
      "path": [
        "string"
      ]
    }
  ],
  "success": false
}
```

- `errors` (`ai-search-namespace-instance-list-jobs.response.400.errors`; array of object, required)
  - `code` (`ai-search-namespace-instance-list-jobs.response.400.errors.code`; number, required)
  - `message` (`ai-search-namespace-instance-list-jobs.response.400.errors.message`; string, required)
  - `path` (`ai-search-namespace-instance-list-jobs.response.400.errors.path`; array of string, required)
- `success` (`ai-search-namespace-instance-list-jobs.response.400.success`; boolean, required)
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

- `errors` (`ai-search-namespace-instance-list-jobs.response.404.errors`; array of object, required)
  - `code` (`ai-search-namespace-instance-list-jobs.response.404.errors.code`; number, required)
  - `message` (`ai-search-namespace-instance-list-jobs.response.404.errors.message`; string, required)
- `success` (`ai-search-namespace-instance-list-jobs.response.404.success`; boolean, required)
  - one of `false`

### 503

Unable to connect to ai search.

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

- `errors` (`ai-search-namespace-instance-list-jobs.response.503.errors`; array of object, required)
  - `code` (`ai-search-namespace-instance-list-jobs.response.503.errors.code`; number, required)
  - `message` (`ai-search-namespace-instance-list-jobs.response.503.errors.message`; string, required)
- `success` (`ai-search-namespace-instance-list-jobs.response.503.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-search/jobs/methods/list/index.md
