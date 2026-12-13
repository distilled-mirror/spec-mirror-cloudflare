---
title: "Delete Worker"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Worker

Path: API Reference › Workers

`DELETE /accounts/{account_id}/workers/workers/{worker_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/workers/{worker_id}`

Delete a Worker and all its associated resources (versions, deployments, etc.).

Accepted token permissions (at least one required): `Workers Scripts Write`, `Workers Admin`, `Individual Workers Admin`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`deleteWorker.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `worker_id` (`deleteWorker.path.worker_id`; string, required) — Identifier for the Worker, which can be ID or name.

## Query parameters

- `force` (`deleteWorker.query.force`; boolean, optional) — If true, delete the Worker even when other Workers still reference it. Service bindings in those Workers may be left broken. Durable Object namespaces implemented by the deleted Worker are deleted even if other Workers reference them.

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/workers/$WORKER_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const worker = await client.workers.beta.workers.delete('worker_id', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(worker.errors);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
worker = client.workers.beta.workers.delete(
    worker_id="worker_id",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(worker.errors)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/workers"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  worker, err := client.Workers.Beta.Workers.Delete(
    context.TODO(),
    "worker_id",
    workers.BetaWorkerDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", worker.Errors)
}

```

### Terraform

```terraform
resource "cloudflare_worker" "example_worker" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  name = "my-worker"
  logpush = true
  observability = {
    enabled = true
    head_sampling_rate = 1
    issues = {
      enabled = true
    }
    logs = {
      destinations = ["string"]
      enabled = true
      head_sampling_rate = 1
      invocation_logs = true
      persist = true
    }
    redact_query_string = true
    traces = {
      destinations = ["string"]
      enabled = true
      head_sampling_rate = 1
      persist = true
      propagation_policy = "authenticated"
    }
  }
  previews_base_config = {
    cache_options = {
      enabled = true
      cross_version_cache = true
    }
    env = {
      MY_ENV_VAR = {
        type = "plain_text"
      }
    }
    limits = {
      cpu_ms = 50
      subrequests = 1000
    }
    logpush = true
    observability = {
      enabled = true
      head_sampling_rate = 1
      issues = {
        enabled = true
      }
      logs = {
        destinations = ["string"]
        enabled = true
        head_sampling_rate = 1
        invocation_logs = true
        persist = true
      }
      redact_query_string = true
      traces = {
        destinations = ["string"]
        enabled = true
        head_sampling_rate = 1
        persist = true
        propagation_policy = "authenticated"
      }
    }
    placement = {
      mode = "smart"
    }
    tail_consumers = [{
      name = "my-tail-consumer"
    }]
  }
  subdomain = {
    enabled = true
    previews_enabled = true
  }
  tags = ["my-team", "my-public-api"]
  tail_consumers = [{
    name = "my-tail-consumer"
  }]
}

# Import an existing cloudflare_worker:
# terraform import cloudflare_worker.example '<account_id>/<worker_id>'
```

## Responses

### 200

Delete Worker success.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true
}
```

- `errors` (`deleteWorker.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`deleteWorker.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`deleteWorker.response.200.errors.message`; string, required)
  - `documentation_url` (`deleteWorker.response.200.errors.documentation_url`; string, optional)
  - `source` (`deleteWorker.response.200.errors.source`; object, optional)
    - `pointer` (`deleteWorker.response.200.errors.source.pointer`; string, optional)
- `messages` (`deleteWorker.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`deleteWorker.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`deleteWorker.response.200.messages.message`; string, required)
  - `documentation_url` (`deleteWorker.response.200.messages.documentation_url`; string, optional)
  - `source` (`deleteWorker.response.200.messages.source`; object, optional)
    - `pointer` (`deleteWorker.response.200.messages.source.pointer`; string, optional)
- `success` (`deleteWorker.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 400

Bad Request - Missing or invalid parameters.

#### Example

```json
{
  "errors": [
    {
      "code": 10003,
      "message": "string"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`deleteWorker.response.400.errors`; array\<one of\>, required)
  - one of the following:
    - `workers_ErrorMissingParam` (`10003`)
      - `code` (`workers_ErrorMissingParam.code`; integer, required) — Code indicating that a required URL parameter is missing.
        - one of `10003`
      - `message` (`workers_ErrorMissingParam.message`; string, required) — Message explaining which required parameter is missing and suggesting to check the URL.
  - discriminator: `code`
- `messages` (`deleteWorker.response.400.messages`; array of object, required)
  - example: `[]`
- `result` (`deleteWorker.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`deleteWorker.response.400.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 401

Authentication required or insufficient permissions.

#### Example

```json
{
  "errors": [
    {
      "code": 10023,
      "message": "string"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`deleteWorker.response.401.errors`; array of object, required)
  - `code` (`deleteWorker.response.401.errors.code`; integer, required) — Code indicating that the user is not authorized to perform this action.
    - one of `10023`
  - `message` (`deleteWorker.response.401.errors.message`; string, required) — Message explaining that the user lacks access to this feature.
- `messages` (`deleteWorker.response.401.messages`; array of object, required)
  - example: `[]`
- `result` (`deleteWorker.response.401.result`; object, required, nullable)
  - one of `null`
- `success` (`deleteWorker.response.401.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 404

Not Found - Worker does not exist.

#### Example

```json
{
  "errors": [
    {
      "code": 10007,
      "message": "string"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`deleteWorker.response.404.errors`; array of object, required)
  - `code` (`deleteWorker.response.404.errors.code`; integer, required) — Code indicating that the Worker does not exist.
    - one of `10007`
  - `message` (`deleteWorker.response.404.errors.message`; string, required) — Message explaining that the Worker was not found.
- `messages` (`deleteWorker.response.404.messages`; array of object, required)
  - example: `[]`
- `result` (`deleteWorker.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`deleteWorker.response.404.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 500

Internal Server Error - An unexpected server error occurred.

#### Example

```json
{
  "errors": [
    {
      "code": 10002,
      "message": "string"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`deleteWorker.response.500.errors`; array of object, required)
  - `code` (`deleteWorker.response.500.errors.code`; integer, required) — Code indicating that an unknown internal server error has occurred.
    - one of `10002`
  - `message` (`deleteWorker.response.500.errors.message`; string, required) — Message explaining that an unknown error occurred and providing guidance for reporting the issue.
- `messages` (`deleteWorker.response.500.messages`; array of object, required)
  - example: `[]`
- `result` (`deleteWorker.response.500.result`; object, required, nullable)
  - one of `null`
- `success` (`deleteWorker.response.500.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers/methods/delete/index.md
