---
title: "Profile Worker Version"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Profile Worker Version

Path: API Reference › Workers › Versions

`POST /accounts/{account_id}/workers/workers/{worker_id}/versions/{version_id}/profile`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/workers/{worker_id}/versions/{version_id}/profile`

Captures a CPU or heap profile from a recently active isolate running the specified Worker version. This endpoint requires the Worker profiling feature to be enabled for the account.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`profileWorkerVersion.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `worker_id` (`profileWorkerVersion.path.worker_id`; string, required) — Identifies the Worker by ID or name.
- `version_id` (`profileWorkerVersion.path.version_id`; string, required) — Identifies the version by UUID or UUID prefix with a minimum length of eight characters. Use "latest" to select the most recently created version, which may not be deployed. Use "latest-deployed" to profile a version in the active deployment. Versions are tried in order of traffic share until one has a loaded isolate.

## Request body

_Required._

- `duration_ms` (`profileWorkerVersion.duration_ms`; integer, required) — Profile duration in milliseconds.
  - format: `int32` · maximum: `50000` · minimum: `1000`
- `actor_id` (`profileWorkerVersion.actor_id`; string, optional) — Identifies the exact Durable Object actor to profile. Must be specified together with namespace_id. The actor must currently be active and running the requested version.
  - pattern: `^[0-9a-fA-F]{64}$`
- `namespace_id` (`profileWorkerVersion.namespace_id`; string, optional) — Identifies the Durable Object namespace containing the actor to profile. Must be specified together with actor_id.
- `profile_type` (`profileWorkerVersion.profile_type`; string, optional)
  - one of `"cpu"`, `"heap"` · default: `"cpu"`

## Example request

```json
{
  "actor_id": "string",
  "duration_ms": 1000,
  "namespace_id": "string",
  "profile_type": "cpu"
}
```

## Code samples

### cf CLI

```cf
cf workers versions profile <version-id> \
    --worker <worker> \
    --duration-ms <duration-ms>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/workers/$WORKER_ID/versions/$VERSION_ID/profile \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"duration_ms":0}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.workers.beta.workers.versions.profile('version_id', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  worker_id: 'worker_id',
  duration_ms: 1000,
});

console.log(response);

const content = await response.blob();
console.log(content);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.workers.beta.workers.versions.profile(
    version_id="version_id",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    worker_id="worker_id",
    duration_ms=1000,
)
print(response)
content = response.read()
print(content)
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
  response, err := client.Workers.Beta.Workers.Versions.Profile(
    context.TODO(),
    "worker_id",
    "version_id",
    workers.BetaWorkerVersionProfileParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      DurationMs: cloudflare.F(int64(1000)),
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

Compressed pprof profile data.

#### Example

```text
string
```

Headers:

- `Content-Disposition` (`profileWorkerVersion.response.200.header.Content-Disposition`; string, optional)
- `Content-Encoding` (`profileWorkerVersion.response.200.header.Content-Encoding`; string, optional)
  - one of `"gzip"`

#### Body (application/protobuf)

Type: `string`

- format: `binary`

### 400

Invalid profiling request or unsupported Worker.

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`profileWorkerVersion.response.400.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`profileWorkerVersion.response.400.messages`; array of object, required)
  - example: `[]`
- `result` (`profileWorkerVersion.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`profileWorkerVersion.response.400.success`; boolean, required) — Whether the API call was successful.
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

- `errors` (`profileWorkerVersion.response.401.errors`; array of object, required)
  - `code` (`profileWorkerVersion.response.401.errors.code`; integer, required) — Code indicating that the user is not authorized to perform this action.
    - one of `10023`
  - `message` (`profileWorkerVersion.response.401.errors.message`; string, required) — Message explaining that the user lacks access to this feature.
- `messages` (`profileWorkerVersion.response.401.messages`; array of object, required)
  - example: `[]`
- `result` (`profileWorkerVersion.response.401.result`; object, required, nullable)
  - one of `null`
- `success` (`profileWorkerVersion.response.401.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 403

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

- `errors` (`profileWorkerVersion.response.403.errors`; array of object, required)
  - `code` (`profileWorkerVersion.response.403.errors.code`; integer, required) — Code indicating that the user is not authorized to perform this action.
    - one of `10023`
  - `message` (`profileWorkerVersion.response.403.errors.message`; string, required) — Message explaining that the user lacks access to this feature.
- `messages` (`profileWorkerVersion.response.403.messages`; array of object, required)
  - example: `[]`
- `result` (`profileWorkerVersion.response.403.result`; object, required, nullable)
  - one of `null`
- `success` (`profileWorkerVersion.response.403.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 404

The Worker, an active deployment, a recent execution location, or a loaded isolate was not found.

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`profileWorkerVersion.response.404.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`profileWorkerVersion.response.404.messages`; array of object, required)
  - example: `[]`
- `result` (`profileWorkerVersion.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`profileWorkerVersion.response.404.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 429

The profiling request rate limit was exceeded.

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

Headers:

- `Retry-After` (`profileWorkerVersion.response.429.header.Retry-After`; integer, optional)
  - minimum: `0`
- `X-RateLimit-Limit` (`profileWorkerVersion.response.429.header.X-RateLimit-Limit`; integer, optional)
  - minimum: `0`
- `X-RateLimit-Remaining` (`profileWorkerVersion.response.429.header.X-RateLimit-Remaining`; integer, optional)
  - minimum: `0`
- `X-RateLimit-Reset` (`profileWorkerVersion.response.429.header.X-RateLimit-Reset`; integer, optional)
  - minimum: `0`

Body:

- `errors` (`profileWorkerVersion.response.429.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`profileWorkerVersion.response.429.messages`; array of object, required)
  - example: `[]`
- `result` (`profileWorkerVersion.response.429.result`; object, required, nullable)
  - one of `null`
- `success` (`profileWorkerVersion.response.429.success`; boolean, required) — Whether the API call was successful.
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

- `errors` (`profileWorkerVersion.response.500.errors`; array of object, required)
  - `code` (`profileWorkerVersion.response.500.errors.code`; integer, required) — Code indicating that an unknown internal server error has occurred.
    - one of `10002`
  - `message` (`profileWorkerVersion.response.500.errors.message`; string, required) — Message explaining that an unknown error occurred and providing guidance for reporting the issue.
- `messages` (`profileWorkerVersion.response.500.messages`; array of object, required)
  - example: `[]`
- `result` (`profileWorkerVersion.response.500.result`; object, required, nullable)
  - one of `null`
- `success` (`profileWorkerVersion.response.500.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 503

Worker profiling is temporarily unavailable.

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`profileWorkerVersion.response.503.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`profileWorkerVersion.response.503.messages`; array of object, required)
  - example: `[]`
- `result` (`profileWorkerVersion.response.503.result`; object, required, nullable)
  - one of `null`
- `success` (`profileWorkerVersion.response.503.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers/versions/methods/profile/index.md
