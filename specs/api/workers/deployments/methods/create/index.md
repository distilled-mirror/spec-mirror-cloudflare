---
title: "Create Worker Deployment"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create Worker Deployment

Path: API Reference › Workers › Deployments

`POST /accounts/{account_id}/workers/scripts/{script_name}/deployments`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/scripts/{script_name}/deployments`

Deployments configure how [Worker Versions](https://developers.cloudflare.com/api/operations/worker-versions-list-versions) are deployed to traffic. A deployment can consist of multiple versions of a Worker.

Accepted token permissions (at least one required): `Workers Scripts Write`, `Workers Admin`, `Workers Editor`, `Individual Workers Admin`, `Individual Workers Editor`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`worker-deployments-create-deployment.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `script_name` (`worker-deployments-create-deployment.path.script_name`; string, required) — Name of the script.
  - pattern: `^[a-z0-9_][a-z0-9-_]*$` · example: `"this-is_my_script-01"`

## Query parameters

- `force` (`worker-deployments-create-deployment.query.force`; boolean, optional) — If set to true, the deployment will be created even if normally blocked by something such rolling back to an older version when a secret has changed.

## Request body

_Required._

- `strategy` (`worker-deployments-create-deployment.strategy`; string, required) — Strategy for routing traffic across the listed versions. `percentage` splits traffic according to each version's `percentage`.
  - one of `"percentage"`
- `versions` (`worker-deployments-create-deployment.versions`; array of object, required) — Worker versions included in this deployment. Each object must contain a `version_id` UUID and a `percentage`; percentages across all objects must total 100. In the `cf` CLI, pass the entire array as one JSON value to `--versions`, either inline, for example `--versions '[{"version_id":"023e105f-2a42-4f8b-a1c1-73f6a2a30c0f","percentage":100}]'`, or from a JSON file with `--versions @versions.json`.
  - example: `[{"percentage":100,"version_id":"023e105f-2a42-4f8b-a1c1-73f6a2a30c0f"}]`
  - `percentage` (`worker-deployments-create-deployment.versions.percentage`; number, required) — Percentage of traffic served by this version.
    - maximum: `100` · minimum: `0.01` · example: `100`
  - `version_id` (`worker-deployments-create-deployment.versions.version_id`; string, required) — Identifier of the Worker Version.
    - format: `uuid`
- `annotations` (`worker-deployments-create-deployment.annotations`; object, optional) — Metadata attached to the deployment.
  - `workers/message` (`worker-deployments-create-deployment.annotations.workers/message`; string, optional) — Human-readable message about the deployment. Truncated to 1000 bytes if longer.
    - maxLength: `1000` · example: `"Deploy bug fix."`
- `code_update_strategy` (`worker-deployments-create-deployment.code_update_strategy`; one of, optional) — Choose whether to apply Durable Object code updates immediately or defer them. When omitted, the default strategy applies.
  - one of the following:
    - `workers_code_update_strategy`
      - one of the following:
        - `object`
          - `mode` (`workers_code_update_strategy.1.mode`; string, required) — Apply Durable Object code updates immediately.
            - one of `"immediate"`
        - `object`
          - `mode` (`workers_code_update_strategy.2.mode`; string, required) — Allow active Durable Objects to hibernate before updating their code.
            - one of `"deferred"`
          - `max_delay` (`workers_code_update_strategy.2.max_delay`; number, optional, nullable) — Set the maximum number of seconds to wait before forcing the update. When omitted, the default maximum delay applies.
            - maximum: `86400` · minimum: `0`
    - `object`: one of `null`

## Example request

```json
{
  "annotations": {
    "workers/message": "Deploy bug fix."
  },
  "code_update_strategy": {
    "mode": "immediate"
  },
  "strategy": "percentage",
  "versions": [
    {
      "percentage": 100,
      "version_id": "023e105f-2a42-4f8b-a1c1-73f6a2a30c0f"
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf workers deployments create \
    --worker <worker> \
    --strategy <strategy> \
    --versions <versions>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/scripts/$SCRIPT_NAME/deployments \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"created_on":"<created_on>","id":"<id>","source":"api","strategy":"percentage","versions":[{"percentage":100,"version_id":"023e105f-2a42-4f8b-a1c1-73f6a2a30c0f"}]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const deployment = await client.workers.scripts.deployments.create('this-is_my_script-01', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  strategy: 'percentage',
  versions: [{ percentage: 100, version_id: '023e105f-2a42-4f8b-a1c1-73f6a2a30c0f' }],
});

console.log(deployment.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
deployment = client.workers.scripts.deployments.create(
    script_name="this-is_my_script-01",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    strategy="percentage",
    versions=[{
        "percentage": 100,
        "version_id": "023e105f-2a42-4f8b-a1c1-73f6a2a30c0f",
    }],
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
  deployment, err := client.Workers.Scripts.Deployments.New(
    context.TODO(),
    "this-is_my_script-01",
    workers.ScriptDeploymentNewParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
      Deployment: workers.DeploymentParam{
        Strategy: cloudflare.F(workers.DeploymentStrategyPercentage),
        Versions: cloudflare.F([]workers.DeploymentVersionParam{workers.DeploymentVersionParam{
          Percentage: cloudflare.F(100.000000),
          VersionID: cloudflare.F("023e105f-2a42-4f8b-a1c1-73f6a2a30c0f"),
        }}),
      },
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
```

## Responses

### 200

Create Deployment response.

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

- `errors` (`worker-deployments-create-deployment.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`worker-deployments-create-deployment.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`worker-deployments-create-deployment.response.200.errors.message`; string, required)
  - `documentation_url` (`worker-deployments-create-deployment.response.200.errors.documentation_url`; string, optional)
  - `source` (`worker-deployments-create-deployment.response.200.errors.source`; object, optional)
    - `pointer` (`worker-deployments-create-deployment.response.200.errors.source.pointer`; string, optional)
- `messages` (`worker-deployments-create-deployment.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`worker-deployments-create-deployment.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`worker-deployments-create-deployment.response.200.messages.message`; string, required)
  - `documentation_url` (`worker-deployments-create-deployment.response.200.messages.documentation_url`; string, optional)
  - `source` (`worker-deployments-create-deployment.response.200.messages.source`; object, optional)
    - `pointer` (`worker-deployments-create-deployment.response.200.messages.source.pointer`; string, optional)
- `success` (`worker-deployments-create-deployment.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`worker-deployments-create-deployment.response.200.result`; object, required)
  - `created_on` (`worker-deployments-create-deployment.response.200.result.created_on`; string, required)
    - format: `date-time`
  - `id` (`worker-deployments-create-deployment.response.200.result.id`; string, required)
    - format: `uuid`
  - `source` (`worker-deployments-create-deployment.response.200.result.source`; string, required)
    - example: `"api"`
  - `strategy` (`worker-deployments-create-deployment.response.200.result.strategy`; string, required) — Strategy for routing traffic across the listed versions. `percentage` splits traffic according to each version's `percentage`.
    - one of `"percentage"`
  - `versions` (`worker-deployments-create-deployment.response.200.result.versions`; array of object, required) — Worker versions included in this deployment. Each object must contain a `version_id` UUID and a `percentage`; percentages across all objects must total 100. In the `cf` CLI, pass the entire array as one JSON value to `--versions`, either inline, for example `--versions '[{"version_id":"023e105f-2a42-4f8b-a1c1-73f6a2a30c0f","percentage":100}]'`, or from a JSON file with `--versions @versions.json`.
    - example: `[{"percentage":100,"version_id":"023e105f-2a42-4f8b-a1c1-73f6a2a30c0f"}]`
    - `percentage` (`worker-deployments-create-deployment.response.200.result.versions.percentage`; number, required) — Percentage of traffic served by this version.
      - maximum: `100` · minimum: `0.01` · example: `100`
    - `version_id` (`worker-deployments-create-deployment.response.200.result.versions.version_id`; string, required) — Identifier of the Worker Version.
      - format: `uuid`
  - `annotations` (`worker-deployments-create-deployment.response.200.result.annotations`; object, optional) — Metadata attached to the deployment.
    - `workers/message` (`worker-deployments-create-deployment.response.200.result.annotations.workers/message`; string, optional) — Human-readable message about the deployment. Truncated to 1000 bytes if longer.
      - maxLength: `1000` · example: `"Deploy bug fix."`
    - `workers/triggered_by` (`worker-deployments-create-deployment.response.200.result.annotations.workers/triggered_by`; string, optional) — Operation that triggered the creation of the deployment. This is read-only and set by the server.
      - example: `"deployment"`
  - `author_email` (`worker-deployments-create-deployment.response.200.result.author_email`; string, optional)
    - format: `email`

### 4XX

Create Deployment response failure.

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

- `errors` (`worker-deployments-create-deployment.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`worker-deployments-create-deployment.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`worker-deployments-create-deployment.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`worker-deployments-create-deployment.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers/deployments/methods/create/index.md
