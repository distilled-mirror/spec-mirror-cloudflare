---
title: "Cancel an indexing job."
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Cancel an indexing job.

Path: API Reference › AI Search › Jobs

`PATCH /accounts/{account_id}/ai-search/namespaces/{namespace}/instances/{id}/jobs/{job_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-search/namespaces/{namespace}/instances/{id}/jobs/{job_id}`

Cancels an in-progress indexing job for an AI Search instance.

Accepted token permissions (at least one required): `AI Search Write`, `Auto Rag Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `id` (`ai-search-namespace-instance-change-job-status.path.id`; string, required) — AI Search instance ID. Lowercase alphanumeric, hyphens, and underscores.
  - maxLength: `64` · minLength: `1` · pattern: `^[a-z0-9_]+(?:-[a-z0-9_]+)*$` · example: `"my-ai-search"`
- `job_id` (`ai-search-namespace-instance-change-job-status.path.job_id`; string, required)
- `account_id` (`ai-search-namespace-instance-change-job-status.path.account_id`; string, required)
  - example: `"c3dc5f0b34a14ff8e1b3ec04895e1b22"`
- `namespace` (`ai-search-namespace-instance-change-job-status.path.namespace`; string, required) — Namespace name.
  - default: `"default"` · example: `"my-namespace"`

## Request body

- `action` (`ai-search-namespace-instance-change-job-status.action`; string, required)
  - one of `"cancel"`

## Example request

```json
{
  "action": "cancel"
}
```

## Code samples

### cf CLI

```cf
cf ai-search jobs cancel <job-id> \
    --namespace <namespace> \
    --instance-id <instance-id> \
    --action <action>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-search/namespaces/$NAMESPACE/instances/$ID/jobs/$JOB_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"action":"cancel"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const job = await client.aiSearch.namespaces.instances.jobs.update('job_id', {
  account_id: 'c3dc5f0b34a14ff8e1b3ec04895e1b22',
  namespace: 'my-namespace',
  id: 'my-ai-search',
  action: 'cancel',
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
job = client.aisearch.namespaces.instances.jobs.update(
    job_id="job_id",
    account_id="c3dc5f0b34a14ff8e1b3ec04895e1b22",
    namespace="my-namespace",
    id="my-ai-search",
    action="cancel",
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
  job, err := client.AISearch.Namespaces.Instances.Jobs.Update(
    context.TODO(),
    "my-namespace",
    "my-ai-search",
    "job_id",
    ai_search.NamespaceInstanceJobUpdateParams{
      AccountID: cloudflare.F("c3dc5f0b34a14ff8e1b3ec04895e1b22"),
      Action: cloudflare.F(ai_search.NamespaceInstanceJobUpdateParamsActionCancel),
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

Returns the updated AI Search Job.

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

- `result` (`ai-search-namespace-instance-change-job-status.response.200.result`; object, required)
  - `id` (`ai-search-namespace-instance-change-job-status.response.200.result.id`; string, required)
  - `source` (`ai-search-namespace-instance-change-job-status.response.200.result.source`; string, required)
    - one of `"user"`, `"schedule"`
  - `description` (`ai-search-namespace-instance-change-job-status.response.200.result.description`; string, optional)
  - `end_reason` (`ai-search-namespace-instance-change-job-status.response.200.result.end_reason`; string, optional)
  - `ended_at` (`ai-search-namespace-instance-change-job-status.response.200.result.ended_at`; string, optional)
  - `last_seen_at` (`ai-search-namespace-instance-change-job-status.response.200.result.last_seen_at`; string, optional)
  - `started_at` (`ai-search-namespace-instance-change-job-status.response.200.result.started_at`; string, optional)
- `success` (`ai-search-namespace-instance-change-job-status.response.200.success`; boolean, required)

### 400

Job cannot be cancelled.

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

- `errors` (`ai-search-namespace-instance-change-job-status.response.400.errors`; array of object, required)
  - `code` (`ai-search-namespace-instance-change-job-status.response.400.errors.code`; number, required)
  - `message` (`ai-search-namespace-instance-change-job-status.response.400.errors.message`; string, required)
- `success` (`ai-search-namespace-instance-change-job-status.response.400.success`; boolean, required)
  - one of `false`

### 404

Job not found.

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

- `errors` (`ai-search-namespace-instance-change-job-status.response.404.errors`; array of object, required)
  - `code` (`ai-search-namespace-instance-change-job-status.response.404.errors.code`; number, required)
  - `message` (`ai-search-namespace-instance-change-job-status.response.404.errors.message`; string, required)
- `success` (`ai-search-namespace-instance-change-job-status.response.404.success`; boolean, required)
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

- `errors` (`ai-search-namespace-instance-change-job-status.response.503.errors`; array of object, required)
  - `code` (`ai-search-namespace-instance-change-job-status.response.503.errors.code`; number, required)
  - `message` (`ai-search-namespace-instance-change-job-status.response.503.errors.message`; string, required)
- `success` (`ai-search-namespace-instance-change-job-status.response.503.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai-search/jobs/methods/cancel/index.md
