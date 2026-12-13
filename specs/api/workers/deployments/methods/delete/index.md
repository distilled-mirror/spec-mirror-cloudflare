---
title: "Delete Worker Deployment"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Worker Deployment

Path: API Reference › Workers › Deployments

`DELETE /accounts/{account_id}/workers/scripts/{script_name}/deployments/{deployment_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/scripts/{script_name}/deployments/{deployment_id}`

Delete a Worker Deployment. The latest deployment, which is actively serving traffic, cannot be deleted. All other deployments can be deleted.

Accepted token permissions (at least one required): `Workers Scripts Write`, `Workers Admin`, `Individual Workers Admin`, `Individual Workers Editor`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`worker-deployments-delete-deployment.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `script_name` (`worker-deployments-delete-deployment.path.script_name`; string, required) — Name of the script.
  - pattern: `^[a-z0-9_][a-z0-9-_]*$` · example: `"this-is_my_script-01"`
- `deployment_id` (`worker-deployments-delete-deployment.path.deployment_id`; string, required) — Identifier of the Worker Deployment.
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf workers deployments delete <deployment-id> \
    --worker <worker>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/scripts/$SCRIPT_NAME/deployments/$DEPLOYMENT_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const deployment = await client.workers.scripts.deployments.delete(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353', script_name: 'this-is_my_script-01' },
);

console.log(deployment.errors);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
deployment = client.workers.scripts.deployments.delete(
    deployment_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    script_name="this-is_my_script-01",
)
print(deployment.errors)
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
  deployment, err := client.Workers.Scripts.Deployments.Delete(
    context.TODO(),
    "this-is_my_script-01",
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    workers.ScriptDeploymentDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", deployment.Errors)
}

```

## Responses

### 200

Delete Deployment response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true
}
```

- `errors` (`worker-deployments-delete-deployment.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`worker-deployments-delete-deployment.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`worker-deployments-delete-deployment.response.200.errors.message`; string, required)
  - `documentation_url` (`worker-deployments-delete-deployment.response.200.errors.documentation_url`; string, optional)
  - `source` (`worker-deployments-delete-deployment.response.200.errors.source`; object, optional)
    - `pointer` (`worker-deployments-delete-deployment.response.200.errors.source.pointer`; string, optional)
- `messages` (`worker-deployments-delete-deployment.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`worker-deployments-delete-deployment.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`worker-deployments-delete-deployment.response.200.messages.message`; string, required)
  - `documentation_url` (`worker-deployments-delete-deployment.response.200.messages.documentation_url`; string, optional)
  - `source` (`worker-deployments-delete-deployment.response.200.messages.source`; object, optional)
    - `pointer` (`worker-deployments-delete-deployment.response.200.messages.source.pointer`; string, optional)
- `success` (`worker-deployments-delete-deployment.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Delete Deployment response failure.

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

- `errors` (`worker-deployments-delete-deployment.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`worker-deployments-delete-deployment.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`worker-deployments-delete-deployment.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`worker-deployments-delete-deployment.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers/deployments/methods/delete/index.md
