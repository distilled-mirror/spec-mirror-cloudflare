---
title: "Patch multiple Workers for Platforms script secrets"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Patch multiple Workers for Platforms script secrets

Path: API Reference › Workers For Platforms › Dispatch Namespaces › Scripts › Secrets

`PATCH /accounts/{account_id}/workers/dispatch/namespaces/{dispatch_namespace}/scripts/{script_name}/secrets-bulk`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/dispatch/namespaces/{dispatch_namespace}/scripts/{script_name}/secrets-bulk`

Create, update, or delete multiple secrets on a Workers for Platforms script in a single operation using JSON Merge Patch (RFC 7396).
This operation creates a single version with all changes included.
Prefer this API instead of changing many secrets individually.

Usage:

- To create or update a secret, set its value to a secret object.
- To delete a secret, set its value to `null`.
- Secrets not included in the request are left unchanged.

Accepted token permissions (at least one required): `Workers Scripts Write`, `Workers Admin`, `Workers Editor`, `Workers Namespace Admin`, `Workers Namespace Editor`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`namespace-worker-patch-script-secrets-bulk.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `dispatch_namespace` (`namespace-worker-patch-script-secrets-bulk.path.dispatch_namespace`; string, required) — Name of the Workers for Platforms dispatch namespace.
  - pattern: `^.+$` · example: `"my-dispatch-namespace"`
- `script_name` (`namespace-worker-patch-script-secrets-bulk.path.script_name`; string, required) — Name of the script.
  - pattern: `^[a-z0-9_][a-z0-9-_]*$` · example: `"this-is_my_script-01"`

## Request body (application/json)

_Required._

- `secrets` (`namespace-worker-patch-script-secrets-bulk.secrets`; map of one of, optional) — Map of secret names to secret values: - Set to a secret object to create or update. - Set to `null` to delete. - Omit to leave unchanged.
- `version_tags` (`namespace-worker-patch-script-secrets-bulk.version_tags`; object, optional) — Optional version tags to apply to the new script version.

## Example request

```json
{
  "secrets": {
    "property1": {
      "name": "myBinding",
      "text": "My secret.",
      "type": "secret_text"
    },
    "property2": {
      "name": "myBinding",
      "text": "My secret.",
      "type": "secret_text"
    }
  },
  "version_tags": {}
}
```

## Request body (application/merge-patch+json)

- `secrets` (`namespace-worker-patch-script-secrets-bulk.application-merge-patch-json.secrets`; map of one of, optional) — Map of secret names to secret values: - Set to a secret object to create or update. - Set to `null` to delete. - Omit to leave unchanged.
- `version_tags` (`namespace-worker-patch-script-secrets-bulk.application-merge-patch-json.version_tags`; object, optional) — Optional version tags to apply to the new script version.

### Example

```json
{
  "secrets": {
    "property1": {
      "name": "myBinding",
      "text": "My secret.",
      "type": "secret_text"
    },
    "property2": {
      "name": "myBinding",
      "text": "My secret.",
      "type": "secret_text"
    }
  },
  "version_tags": {}
}
```

## Code samples

### cf CLI

```cf
cf workers-for-platforms dispatch-namespaces scripts secrets bulk-edit \
    --dispatch-namespace <dispatch-namespace> \
    --script-name <script-name>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/dispatch/namespaces/$DISPATCH_NAMESPACE/scripts/$SCRIPT_NAME/secrets-bulk \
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

const response = await client.workersForPlatforms.dispatch.namespaces.scripts.secrets.bulkUpdate(
  'this-is_my_script-01',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353', dispatch_namespace: 'my-dispatch-namespace' },
);

console.log(response);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.workers_for_platforms.dispatch.namespaces.scripts.secrets.bulk_update(
    script_name="this-is_my_script-01",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    dispatch_namespace="my-dispatch-namespace",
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
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/workers_for_platforms"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.WorkersForPlatforms.Dispatch.Namespaces.Scripts.Secrets.BulkUpdate(
    context.TODO(),
    "my-dispatch-namespace",
    "this-is_my_script-01",
    workers_for_platforms.DispatchNamespaceScriptSecretBulkUpdateParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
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

Patch script secrets bulk success (Workers for Platforms).

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "property1": {
      "name": "myBinding",
      "type": "secret_text"
    },
    "property2": {
      "name": "myBinding",
      "type": "secret_text"
    }
  }
}
```

- `errors` (`namespace-worker-patch-script-secrets-bulk.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`namespace-worker-patch-script-secrets-bulk.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`namespace-worker-patch-script-secrets-bulk.response.200.errors.message`; string, required)
  - `documentation_url` (`namespace-worker-patch-script-secrets-bulk.response.200.errors.documentation_url`; string, optional)
  - `source` (`namespace-worker-patch-script-secrets-bulk.response.200.errors.source`; object, optional)
    - `pointer` (`namespace-worker-patch-script-secrets-bulk.response.200.errors.source.pointer`; string, optional)
- `messages` (`namespace-worker-patch-script-secrets-bulk.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`namespace-worker-patch-script-secrets-bulk.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`namespace-worker-patch-script-secrets-bulk.response.200.messages.message`; string, required)
  - `documentation_url` (`namespace-worker-patch-script-secrets-bulk.response.200.messages.documentation_url`; string, optional)
  - `source` (`namespace-worker-patch-script-secrets-bulk.response.200.messages.source`; object, optional)
    - `pointer` (`namespace-worker-patch-script-secrets-bulk.response.200.messages.source.pointer`; string, optional)
- `success` (`namespace-worker-patch-script-secrets-bulk.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`namespace-worker-patch-script-secrets-bulk.response.200.result`; map of workers\_secret, required) — Map of secret names to secret metadata for resulting secrets.

### 429

Too many requests are currently modifying the script.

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

- `errors` (`namespace-worker-patch-script-secrets-bulk.response.429.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`namespace-worker-patch-script-secrets-bulk.response.429.messages`; array of object, required)
  - example: `[]`
- `result` (`namespace-worker-patch-script-secrets-bulk.response.429.result`; object, required, nullable)
  - one of `null`
- `success` (`namespace-worker-patch-script-secrets-bulk.response.429.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 4XX

Patch script secrets bulk failure (Workers for Platforms).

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

- `errors` (`namespace-worker-patch-script-secrets-bulk.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`namespace-worker-patch-script-secrets-bulk.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`namespace-worker-patch-script-secrets-bulk.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`namespace-worker-patch-script-secrets-bulk.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers-for-platforms/dispatch-namespaces/scripts/secrets/methods/bulk-edit/index.md
