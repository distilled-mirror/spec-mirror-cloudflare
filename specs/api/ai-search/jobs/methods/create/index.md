---
title: "Create new job"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create new job

Path: API Reference › AI Search › Jobs

`POST /accounts/{account_id}/ai-search/namespaces/{namespace}/instances/{id}/jobs`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-search/namespaces/{namespace}/instances/{id}/jobs`

Creates a new indexing job for an AI Search instance.

Accepted token permissions (at least one required): `AI Search Write`, `Auto Rag Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `id` (`ai-search-namespace-instance-create-job.path.id`; string, required) — AI Search instance ID. Lowercase alphanumeric, hyphens, and underscores.
  - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-ai-search"`
- `account_id` (`ai-search-namespace-instance-create-job.path.account_id`; string, required)
  - example: `"c3dc5f0b34a14ff8e1b3ec04895e1b22"`
- `namespace` (`ai-search-namespace-instance-create-job.path.namespace`; string, required) — Namespace name.
  - default: `"default"` · example: `"my-namespace"`

## Request body

- `description` (`ai-search-namespace-instance-create-job.description`; string, optional)
  - maxLength: `255`

## Example request

```json
{
  "description": "string"
}
```

## Code samples

### cf CLI

```cf
cf ai-search jobs create <instance-id> \
    --namespace <namespace>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-search/namespaces/$NAMESPACE/instances/$ID/jobs \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const job = await client.aiSearch.namespaces.instances.jobs.create('my-ai-search', {
  account_id: 'c3dc5f0b34a14ff8e1b3ec04895e1b22',
  namespace: 'my-namespace',
});

console.log(job.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
job = client.aisearch.namespaces.instances.jobs.create(
    id="my-ai-search",
    account_id="c3dc5f0b34a14ff8e1b3ec04895e1b22",
    namespace="my-namespace",
)
print(job.id)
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
  job, err := client.AISearch.Namespaces.Instances.Jobs.New(
    context.TODO(),
    "my-namespace",
    "my-ai-search",
    ai_search.NamespaceInstanceJobNewParams{
      AccountID: cloudflare.F("c3dc5f0b34a14ff8e1b3ec04895e1b22"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", job.ID)
}

```

## Responses

### 200

Returns the AI Search job id.

#### Example

```json
{
  "result": {
    "description": "string",
    "end_reason": "string",
    "ended_at": "string",
    "id": "string",
    "last_seen_at": "string",
    "source": "user",
    "started_at": "string"
  },
  "success": true
}
```

- `result` (`ai-search-namespace-instance-create-job.response.200.result`; object, required)
  - `id` (`ai-search-namespace-instance-create-job.response.200.result.id`; string, required)
  - `source` (`ai-search-namespace-instance-create-job.response.200.result.source`; string, required)
    - one of `"user"`, `"schedule"`
  - `description` (`ai-search-namespace-instance-create-job.response.200.result.description`; string, optional)
  - `end_reason` (`ai-search-namespace-instance-create-job.response.200.result.end_reason`; string, optional)
  - `ended_at` (`ai-search-namespace-instance-create-job.response.200.result.ended_at`; string, optional)
  - `last_seen_at` (`ai-search-namespace-instance-create-job.response.200.result.last_seen_at`; string, optional)
  - `started_at` (`ai-search-namespace-instance-create-job.response.200.result.started_at`; string, optional)
- `success` (`ai-search-namespace-instance-create-job.response.200.success`; boolean, required)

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

- `errors` (`ai-search-namespace-instance-create-job.response.400.errors`; array of object, required)
  - `code` (`ai-search-namespace-instance-create-job.response.400.errors.code`; number, required)
  - `message` (`ai-search-namespace-instance-create-job.response.400.errors.message`; string, required)
  - `path` (`ai-search-namespace-instance-create-job.response.400.errors.path`; array of string, required)
- `success` (`ai-search-namespace-instance-create-job.response.400.success`; boolean, required)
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

- `errors` (`ai-search-namespace-instance-create-job.response.404.errors`; array of object, required)
  - `code` (`ai-search-namespace-instance-create-job.response.404.errors.code`; number, required)
  - `message` (`ai-search-namespace-instance-create-job.response.404.errors.message`; string, required)
- `success` (`ai-search-namespace-instance-create-job.response.404.success`; boolean, required)
  - one of `false`

### 429

Sync in cooldown.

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

- `errors` (`ai-search-namespace-instance-create-job.response.429.errors`; array of object, required)
  - `code` (`ai-search-namespace-instance-create-job.response.429.errors.code`; number, required)
  - `message` (`ai-search-namespace-instance-create-job.response.429.errors.message`; string, required)
- `success` (`ai-search-namespace-instance-create-job.response.429.success`; boolean, required)
  - one of `false`

### 503

Unable to connect to ai search; Ai search temporarily unavailable.

#### Example

```json
{
  "errors": [
    {
      "code": 7017,
      "message": "string"
    }
  ],
  "success": false
}
```

Headers:

- `Retry-After` (`ai-search-namespace-instance-create-job.response.503.header.Retry-After`; string, optional) — Seconds to wait before retrying.
  - example: `"10"`

Body:

- `errors` (`ai-search-namespace-instance-create-job.response.503.errors`; array\<any of\>, required)
  - every option has:
    - `message` (`<option>.message`; string, required)
  - any of the following, each adding:
    - `object` (`ai-search-namespace-instance-create-job.response.503.errors.1`)
      - `code` (`ai-search-namespace-instance-create-job.response.503.errors.1.code`; number, required)
        - one of `7017`
    - `object` (`ai-search-namespace-instance-create-job.response.503.errors.2`)
      - `code` (`ai-search-namespace-instance-create-job.response.503.errors.2.code`; number, required)
        - one of `7125`
- `success` (`ai-search-namespace-instance-create-job.response.503.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-search/jobs/methods/create/index.md
