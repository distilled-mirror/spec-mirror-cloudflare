---
title: "List Job Logs"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Job Logs

Path: API Reference › AI Search › Jobs

`GET /accounts/{account_id}/ai-search/namespaces/{namespace}/instances/{id}/jobs/{job_id}/logs`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-search/namespaces/{namespace}/instances/{id}/jobs/{job_id}/logs`

Lists log entries for an AI Search indexing job.

Accepted token permissions (at least one required): `AI Search Metadata Read`, `AI Search Write`, `AI Search Read`, `Auto Rag Write`, `Auto Rag Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `id` (`ai-search-namespace-instance-list-job-logs.path.id`; string, required) — AI Search instance ID. Lowercase alphanumeric, hyphens, and underscores.
  - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-ai-search"`
- `job_id` (`ai-search-namespace-instance-list-job-logs.path.job_id`; string, required)
- `account_id` (`ai-search-namespace-instance-list-job-logs.path.account_id`; string, required)
  - example: `"c3dc5f0b34a14ff8e1b3ec04895e1b22"`
- `namespace` (`ai-search-namespace-instance-list-job-logs.path.namespace`; string, required) — Namespace name.
  - default: `"default"` · example: `"my-namespace"`

## Query parameters

- `page` (`ai-search-namespace-instance-list-job-logs.query.page`; integer, optional)
  - maximum: `10000` · minimum: `1` · default: `1`
- `per_page` (`ai-search-namespace-instance-list-job-logs.query.per_page`; integer, optional)
  - maximum: `500` · minimum: `0` · default: `20`

## Code samples

### cf CLI

```cf
cf ai-search jobs logs <job-id> \
    --namespace <namespace> \
    --instance-id <instance-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-search/namespaces/$NAMESPACE/instances/$ID/jobs/$JOB_ID/logs \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.aiSearch.namespaces.instances.jobs.logs('job_id', {
  account_id: 'c3dc5f0b34a14ff8e1b3ec04895e1b22',
  namespace: 'my-namespace',
  id: 'my-ai-search',
});

console.log(response);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.aisearch.namespaces.instances.jobs.logs(
    job_id="job_id",
    account_id="c3dc5f0b34a14ff8e1b3ec04895e1b22",
    namespace="my-namespace",
    id="my-ai-search",
)
print(response)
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
  response, err := client.AISearch.Namespaces.Instances.Jobs.Logs(
    context.TODO(),
    "my-namespace",
    "my-ai-search",
    "job_id",
    ai_search.NamespaceInstanceJobLogsParams{
      AccountID: cloudflare.F("c3dc5f0b34a14ff8e1b3ec04895e1b22"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response)
}

```

## Responses

### 200

Returns a list of AI Search Job Logs.

#### Example

```json
{
  "result": [
    {
      "created_at": 0,
      "id": 0,
      "message": "string",
      "message_type": 0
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

- `result` (`ai-search-namespace-instance-list-job-logs.response.200.result`; array of object, required)
  - `created_at` (`ai-search-namespace-instance-list-job-logs.response.200.result.created_at`; number, required)
  - `id` (`ai-search-namespace-instance-list-job-logs.response.200.result.id`; integer, required)
  - `message` (`ai-search-namespace-instance-list-job-logs.response.200.result.message`; string, required)
  - `message_type` (`ai-search-namespace-instance-list-job-logs.response.200.result.message_type`; integer, required)
- `result_info` (`ai-search-namespace-instance-list-job-logs.response.200.result_info`; object, required)
  - `count` (`ai-search-namespace-instance-list-job-logs.response.200.result_info.count`; integer, required)
  - `page` (`ai-search-namespace-instance-list-job-logs.response.200.result_info.page`; integer, required)
  - `per_page` (`ai-search-namespace-instance-list-job-logs.response.200.result_info.per_page`; integer, required)
  - `total_count` (`ai-search-namespace-instance-list-job-logs.response.200.result_info.total_count`; integer, required)
- `success` (`ai-search-namespace-instance-list-job-logs.response.200.success`; boolean, required)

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

- `errors` (`ai-search-namespace-instance-list-job-logs.response.400.errors`; array of object, required)
  - `code` (`ai-search-namespace-instance-list-job-logs.response.400.errors.code`; number, required)
  - `message` (`ai-search-namespace-instance-list-job-logs.response.400.errors.message`; string, required)
  - `path` (`ai-search-namespace-instance-list-job-logs.response.400.errors.path`; array of string, required)
- `success` (`ai-search-namespace-instance-list-job-logs.response.400.success`; boolean, required)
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

- `errors` (`ai-search-namespace-instance-list-job-logs.response.404.errors`; array of object, required)
  - `code` (`ai-search-namespace-instance-list-job-logs.response.404.errors.code`; number, required)
  - `message` (`ai-search-namespace-instance-list-job-logs.response.404.errors.message`; string, required)
- `success` (`ai-search-namespace-instance-list-job-logs.response.404.success`; boolean, required)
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

- `errors` (`ai-search-namespace-instance-list-job-logs.response.503.errors`; array of object, required)
  - `code` (`ai-search-namespace-instance-list-job-logs.response.503.errors.code`; number, required)
  - `message` (`ai-search-namespace-instance-list-job-logs.response.503.errors.message`; string, required)
- `success` (`ai-search-namespace-instance-list-job-logs.response.503.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-search/jobs/methods/logs/index.md
