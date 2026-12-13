---
title: "Delete Worker Version"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Worker Version

Path: API Reference › Workers › Versions

`DELETE /accounts/{account_id}/workers/workers/{worker_id}/versions/{version_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/workers/{worker_id}/versions/{version_id}`

Delete a Worker version.

Accepted token permissions (at least one required): `Workers Scripts Write`, `Workers Admin`, `Individual Workers Admin`, `Individual Workers Editor`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`deleteWorkerVersion.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `worker_id` (`deleteWorkerVersion.path.worker_id`; string, required) — Identifier for the Worker, which can be ID or name.
- `version_id` (`deleteWorkerVersion.path.version_id`; string, required) — Identifier for the version, which can be a UUID, a UUID prefix (minimum length 8), or the literal "latest" to operate on the most recently created version.

## Code samples

### cf CLI

```cf
cf workers versions delete <version-id> \
    --worker <worker>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/workers/$WORKER_ID/versions/$VERSION_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const version = await client.workers.beta.workers.versions.delete('version_id', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  worker_id: 'worker_id',
});

console.log(version.errors);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
version = client.workers.beta.workers.versions.delete(
    version_id="version_id",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    worker_id="worker_id",
)
print(version.errors)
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
  version, err := client.Workers.Beta.Workers.Versions.Delete(
    context.TODO(),
    "worker_id",
    "version_id",
    workers.BetaWorkerVersionDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", version.Errors)
}

```

## Responses

### 200

Delete version success.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true
}
```

- `errors` (`deleteWorkerVersion.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`deleteWorkerVersion.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`deleteWorkerVersion.response.200.errors.message`; string, required)
  - `documentation_url` (`deleteWorkerVersion.response.200.errors.documentation_url`; string, optional)
  - `source` (`deleteWorkerVersion.response.200.errors.source`; object, optional)
    - `pointer` (`deleteWorkerVersion.response.200.errors.source.pointer`; string, optional)
- `messages` (`deleteWorkerVersion.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`deleteWorkerVersion.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`deleteWorkerVersion.response.200.messages.message`; string, required)
  - `documentation_url` (`deleteWorkerVersion.response.200.messages.documentation_url`; string, optional)
  - `source` (`deleteWorkerVersion.response.200.messages.source`; object, optional)
    - `pointer` (`deleteWorkerVersion.response.200.messages.source.pointer`; string, optional)
- `success` (`deleteWorkerVersion.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Delete version failure.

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

- `errors` (`deleteWorkerVersion.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`deleteWorkerVersion.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`deleteWorkerVersion.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`deleteWorkerVersion.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers/versions/methods/delete/index.md
