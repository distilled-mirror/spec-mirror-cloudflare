---
title: "List Worker Deployments"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Worker Deployments

Path: API Reference › Workers › Deployments

`GET /accounts/{account_id}/workers/scripts/{script_name}/deployments`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/scripts/{script_name}/deployments`

List Worker deployments. The first deployment in the list is the latest deployment actively serving traffic.

Accepted token permissions (at least one required): `Workers Tail Read`, `Workers Scripts Write`, `Workers Scripts Read`, `Workers Admin`, `Workers Editor`, `Workers Content Read-Only`, `Workers Metadata Read-Only`, `Individual Workers Admin`, `Individual Workers Editor`, `Individual Workers Content Read-Only`, `Individual Workers Metadata Read-Only`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`worker-deployments-list-deployments.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `script_name` (`worker-deployments-list-deployments.path.script_name`; string, required) — Name of the script.
  - pattern: `^[a-z0-9_][a-z0-9-_]*$` · example: `"this-is_my_script-01"`

## Query parameters

- `since` (`worker-deployments-list-deployments.query.since`; string, optional) — Start of the deployment creation time range, inclusive.
  - format: `date-time`
- `until` (`worker-deployments-list-deployments.query.until`; string, optional) — End of the deployment creation time range, inclusive.
  - format: `date-time`
- `page` (`worker-deployments-list-deployments.query.page`; integer, optional) — Current page.
  - minimum: `1` · default: `1`
- `per_page` (`worker-deployments-list-deployments.query.per_page`; integer, optional) — Items per page.
  - maximum: `100` · minimum: `1` · default: `10`

## Code samples

### cf CLI

```cf
cf workers deployments list \
    --worker <worker>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/scripts/$SCRIPT_NAME/deployments \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const deploymentListResponse of client.workers.scripts.deployments.list(
  'this-is_my_script-01',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
)) {
  console.log(deploymentListResponse.deployments);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.workers.scripts.deployments.list(
    script_name="this-is_my_script-01",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result.items[0]
print(page.deployments)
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
  page, err := client.Workers.Scripts.Deployments.List(
    context.TODO(),
    "this-is_my_script-01",
    workers.ScriptDeploymentListParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_workers_deployments" "example_workers_deployments" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  script_name = "this-is_my_script-01"
  since = "2019-12-27T18:11:19.117Z"
  until = "2019-12-27T18:11:19.117Z"
}
```

## Responses

### 200

List Deployments response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result_info": {
    "count": 1,
    "page": 1,
    "per_page": 20,
    "total_count": 2000,
    "total_pages": 100
  },
  "result": {
    "deployments": [
      {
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
    ]
  }
}
```

- `errors` (`worker-deployments-list-deployments.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`worker-deployments-list-deployments.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`worker-deployments-list-deployments.response.200.errors.message`; string, required)
  - `documentation_url` (`worker-deployments-list-deployments.response.200.errors.documentation_url`; string, optional)
  - `source` (`worker-deployments-list-deployments.response.200.errors.source`; object, optional)
    - `pointer` (`worker-deployments-list-deployments.response.200.errors.source.pointer`; string, optional)
- `messages` (`worker-deployments-list-deployments.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`worker-deployments-list-deployments.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`worker-deployments-list-deployments.response.200.messages.message`; string, required)
  - `documentation_url` (`worker-deployments-list-deployments.response.200.messages.documentation_url`; string, optional)
  - `source` (`worker-deployments-list-deployments.response.200.messages.source`; object, optional)
    - `pointer` (`worker-deployments-list-deployments.response.200.messages.source.pointer`; string, optional)
- `success` (`worker-deployments-list-deployments.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`worker-deployments-list-deployments.response.200.result`; object, required)
  - `deployments` (`worker-deployments-list-deployments.response.200.result.deployments`; array of object, required)
    - `created_on` (`worker-deployments-list-deployments.response.200.result.deployments.created_on`; string, required)
      - format: `date-time`
    - `id` (`worker-deployments-list-deployments.response.200.result.deployments.id`; string, required)
      - format: `uuid`
    - `source` (`worker-deployments-list-deployments.response.200.result.deployments.source`; string, required)
      - example: `"api"`
    - `strategy` (`worker-deployments-list-deployments.response.200.result.deployments.strategy`; string, required) — Strategy for routing traffic across the listed versions. `percentage` splits traffic according to each version's `percentage`.
      - one of `"percentage"`
    - `versions` (`worker-deployments-list-deployments.response.200.result.deployments.versions`; array of object, required) — Worker versions included in this deployment. Each object must contain a `version_id` UUID and a `percentage`; percentages across all objects must total 100. In the `cf` CLI, pass the entire array as one JSON value to `--versions`, either inline, for example `--versions '[{"version_id":"023e105f-2a42-4f8b-a1c1-73f6a2a30c0f","percentage":100}]'`, or from a JSON file with `--versions @versions.json`.
      - example: `[{"percentage":100,"version_id":"023e105f-2a42-4f8b-a1c1-73f6a2a30c0f"}]`
      - `percentage` (`worker-deployments-list-deployments.response.200.result.deployments.versions.percentage`; number, required) — Percentage of traffic served by this version.
        - maximum: `100` · minimum: `0.01` · example: `100`
      - `version_id` (`worker-deployments-list-deployments.response.200.result.deployments.versions.version_id`; string, required) — Identifier of the Worker Version.
        - format: `uuid`
    - `annotations` (`worker-deployments-list-deployments.response.200.result.deployments.annotations`; object, optional) — Metadata attached to the deployment.
      - `workers/message` (`worker-deployments-list-deployments.response.200.result.deployments.annotations.workers/message`; string, optional) — Human-readable message about the deployment. Truncated to 1000 bytes if longer.
        - maxLength: `1000` · example: `"Deploy bug fix."`
      - `workers/triggered_by` (`worker-deployments-list-deployments.response.200.result.deployments.annotations.workers/triggered_by`; string, optional) — Operation that triggered the creation of the deployment. This is read-only and set by the server.
        - example: `"deployment"`
    - `author_email` (`worker-deployments-list-deployments.response.200.result.deployments.author_email`; string, optional)
      - format: `email`
- `result_info` (`worker-deployments-list-deployments.response.200.result_info`; object, optional)
  - `count` (`worker-deployments-list-deployments.response.200.result_info.count`; number, optional) — Total number of results for the requested service.
    - example: `1`
  - `page` (`worker-deployments-list-deployments.response.200.result_info.page`; number, optional) — Current page within paginated list of results.
    - example: `1`
  - `per_page` (`worker-deployments-list-deployments.response.200.result_info.per_page`; number, optional) — Number of results per page of results.
    - example: `20`
  - `total_count` (`worker-deployments-list-deployments.response.200.result_info.total_count`; number, optional) — Total results available without any search parameters.
    - example: `2000`
  - `total_pages` (`worker-deployments-list-deployments.response.200.result_info.total_pages`; number, optional) — The number of total pages in the entire result set.
    - example: `100`

### 4XX

List Deployments response failure.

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

- `errors` (`worker-deployments-list-deployments.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`worker-deployments-list-deployments.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`worker-deployments-list-deployments.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`worker-deployments-list-deployments.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers/deployments/methods/list/index.md
