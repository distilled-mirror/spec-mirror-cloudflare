---
title: "Get Worker Deployment"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Worker Deployment

Path: API Reference › Workers › Deployments

`GET /accounts/{account_id}/workers/scripts/{script_name}/deployments/{deployment_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/scripts/{script_name}/deployments/{deployment_id}`

Get information about a Worker Deployment.

Accepted token permissions (at least one required): `Workers Tail Read`, `Workers Scripts Write`, `Workers Scripts Read`, `Workers Admin`, `Workers Editor`, `Workers Content Read-Only`, `Workers Metadata Read-Only`, `Individual Workers Admin`, `Individual Workers Editor`, `Individual Workers Content Read-Only`, `Individual Workers Metadata Read-Only`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`worker-deployments-get-deployment.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `script_name` (`worker-deployments-get-deployment.path.script_name`; string, required) — Name of the script.
  - pattern: `^[a-z0-9_][a-z0-9-_]*$` · example: `"this-is_my_script-01"`
- `deployment_id` (`worker-deployments-get-deployment.path.deployment_id`; string, required) — Identifier of the Worker Deployment.
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf workers deployments get <deployment-id> \
    --worker <worker>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/scripts/$SCRIPT_NAME/deployments/$DEPLOYMENT_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const deployment = await client.workers.scripts.deployments.get(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353', script_name: 'this-is_my_script-01' },
);

console.log(deployment.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
deployment = client.workers.scripts.deployments.get(
    deployment_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    script_name="this-is_my_script-01",
)
print(deployment.id)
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
  deployment, err := client.Workers.Scripts.Deployments.Get(
    context.TODO(),
    "this-is_my_script-01",
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    workers.ScriptDeploymentGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", deployment.ID)
}

```

### Terraform

```terraform
resource "cloudflare_workers_deployment" "example_workers_deployment" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  script_name = "this-is_my_script-01"
  strategy = "percentage"
  versions = [{
    percentage = 100
    version_id = "023e105f-2a42-4f8b-a1c1-73f6a2a30c0f"
  }]
  annotations = {
    workers_message = "Deploy bug fix."
  }
  code_update_strategy = {
    mode = "immediate"
  }
}

# Import an existing cloudflare_workers_deployment:
# terraform import cloudflare_workers_deployment.example '<account_id>/<script_name>/<deployment_id>'

data "cloudflare_workers_deployment" "example_workers_deployment" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  script_name = "this-is_my_script-01"
  deployment_id = "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
}
```

## Responses

### 200

Get Deployment response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "annotations": {
      "workers/message": "Deploy bug fix.",
      "workers/triggered_by": "deployment"
    },
    "author_email": "user@example.com",
    "created_on": "2019-08-24T14:15:22Z",
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "source": "api",
    "strategy": "percentage",
    "versions": [
      {
        "percentage": 100,
        "version_id": "023e105f-2a42-4f8b-a1c1-73f6a2a30c0f"
      }
    ]
  }
}
```

- `errors` (`worker-deployments-get-deployment.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`worker-deployments-get-deployment.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`worker-deployments-get-deployment.response.200.errors.message`; string, required)
  - `documentation_url` (`worker-deployments-get-deployment.response.200.errors.documentation_url`; string, optional)
  - `source` (`worker-deployments-get-deployment.response.200.errors.source`; object, optional)
    - `pointer` (`worker-deployments-get-deployment.response.200.errors.source.pointer`; string, optional)
- `messages` (`worker-deployments-get-deployment.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`worker-deployments-get-deployment.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`worker-deployments-get-deployment.response.200.messages.message`; string, required)
  - `documentation_url` (`worker-deployments-get-deployment.response.200.messages.documentation_url`; string, optional)
  - `source` (`worker-deployments-get-deployment.response.200.messages.source`; object, optional)
    - `pointer` (`worker-deployments-get-deployment.response.200.messages.source.pointer`; string, optional)
- `success` (`worker-deployments-get-deployment.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`worker-deployments-get-deployment.response.200.result`; object, required)
  - `created_on` (`worker-deployments-get-deployment.response.200.result.created_on`; string, required)
    - format: `date-time`
  - `id` (`worker-deployments-get-deployment.response.200.result.id`; string, required)
    - format: `uuid`
  - `source` (`worker-deployments-get-deployment.response.200.result.source`; string, required)
    - example: `"api"`
  - `strategy` (`worker-deployments-get-deployment.response.200.result.strategy`; string, required) — Strategy for routing traffic across the listed versions. `percentage` splits traffic according to each version's `percentage`.
    - one of `"percentage"`
  - `versions` (`worker-deployments-get-deployment.response.200.result.versions`; array of object, required) — Worker versions included in this deployment. Each object must contain a `version_id` UUID and a `percentage`; percentages across all objects must total 100. In the `cf` CLI, pass the entire array as one JSON value to `--versions`, either inline, for example `--versions '[{"version_id":"023e105f-2a42-4f8b-a1c1-73f6a2a30c0f","percentage":100}]'`, or from a JSON file with `--versions @versions.json`.
    - example: `[{"percentage":100,"version_id":"023e105f-2a42-4f8b-a1c1-73f6a2a30c0f"}]`
    - `percentage` (`worker-deployments-get-deployment.response.200.result.versions.percentage`; number, required) — Percentage of traffic served by this version.
      - maximum: `100` · minimum: `0.01` · example: `100`
    - `version_id` (`worker-deployments-get-deployment.response.200.result.versions.version_id`; string, required) — Identifier of the Worker Version.
      - format: `uuid`
  - `annotations` (`worker-deployments-get-deployment.response.200.result.annotations`; object, optional) — Metadata attached to the deployment.
    - `workers/message` (`worker-deployments-get-deployment.response.200.result.annotations.workers/message`; string, optional) — Human-readable message about the deployment. Truncated to 1000 bytes if longer.
      - maxLength: `1000` · example: `"Deploy bug fix."`
    - `workers/triggered_by` (`worker-deployments-get-deployment.response.200.result.annotations.workers/triggered_by`; string, optional) — Operation that triggered the creation of the deployment. This is read-only and set by the server.
      - example: `"deployment"`
  - `author_email` (`worker-deployments-get-deployment.response.200.result.author_email`; string, optional)
    - format: `email`

### 4XX

Get Deployment response failure.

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

- `errors` (`worker-deployments-get-deployment.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`worker-deployments-get-deployment.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`worker-deployments-get-deployment.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`worker-deployments-get-deployment.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers/deployments/methods/get/index.md
