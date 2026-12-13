---
title: "Get Pipeline Details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Pipeline Details

Path: API Reference › Pipelines

`GET /accounts/{account_id}/pipelines/v1/pipelines/{pipeline_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/pipelines/v1/pipelines/{pipeline_id}`

Get Pipeline details.

Accepted token permissions (at least one required): `Pipelines Write`, `Pipelines Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`getV4AccountsByAccount_idPipelinesV1PipelinesByPipeline_id.path.account_id`; string, required) — Specifies the public ID of the account.
  - example: `"0123105f4ecef8ad9ca31a8372d0c353"`
- `pipeline_id` (`getV4AccountsByAccount_idPipelinesV1PipelinesByPipeline_id.path.pipeline_id`; string, required) — Specifies the public ID of the pipeline.
  - maxLength: `32` · minLength: `32` · example: `"043e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf pipelines get <pipeline-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/pipelines/v1/pipelines/$PIPELINE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.pipelines.getV1('043e105f4ecef8ad9ca31a8372d0c353', {
  account_id: '0123105f4ecef8ad9ca31a8372d0c353',
});

console.log(response.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.pipelines.get_v1(
    pipeline_id="043e105f4ecef8ad9ca31a8372d0c353",
    account_id="0123105f4ecef8ad9ca31a8372d0c353",
)
print(response.id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/pipelines"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.Pipelines.GetV1(
    context.TODO(),
    "043e105f4ecef8ad9ca31a8372d0c353",
    pipelines.PipelineGetV1Params{
      AccountID: cloudflare.F("0123105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ID)
}

```

### Terraform

```terraform
resource "cloudflare_pipeline" "example_pipeline" {
  account_id = "0123105f4ecef8ad9ca31a8372d0c353"
  name = "my_pipeline"
  sql = "insert into sink select * from source;"
}

# Import an existing cloudflare_pipeline:
# terraform import cloudflare_pipeline.example '<account_id>/<pipeline_id>'

data "cloudflare_pipeline" "example_pipeline" {
  account_id = "0123105f4ecef8ad9ca31a8372d0c353"
  pipeline_id = "043e105f4ecef8ad9ca31a8372d0c353"
}
```

## Responses

### 200

Indicates a successfully retrieved Pipeline.

#### Example

```json
{
  "result": {
    "created_at": "string",
    "failure_reason": "string",
    "id": "01234567890123457689012345678901",
    "modified_at": "string",
    "name": "my_pipeline",
    "outdated": false,
    "sql": "insert into sink select * from source;",
    "status": "string",
    "tables": [
      {
        "id": "1c9200d5872c018bb34e93e2cd8a438e",
        "latest": 5,
        "name": "my_table",
        "type": "stream",
        "version": 4
      }
    ]
  },
  "success": true
}
```

- `result` (`getV4AccountsByAccount_idPipelinesV1PipelinesByPipeline_id.response.200.result`; object, required)
  - `created_at` (`getV4AccountsByAccount_idPipelinesV1PipelinesByPipeline_id.response.200.result.created_at`; string, required)
  - `id` (`getV4AccountsByAccount_idPipelinesV1PipelinesByPipeline_id.response.200.result.id`; string, required) — Indicates a unique identifier for this pipeline.
    - example: `"01234567890123457689012345678901"`
  - `modified_at` (`getV4AccountsByAccount_idPipelinesV1PipelinesByPipeline_id.response.200.result.modified_at`; string, required)
  - `name` (`getV4AccountsByAccount_idPipelinesV1PipelinesByPipeline_id.response.200.result.name`; string, required) — Indicates the name of the Pipeline.
    - maxLength: `128` · minLength: `1` · example: `"my_pipeline"`
  - `outdated` (`getV4AccountsByAccount_idPipelinesV1PipelinesByPipeline_id.response.200.result.outdated`; boolean, required) — Indicates that a stream or sink has a newer version than the one this pipeline uses. Update Pipeline Tables moves the pipeline to the latest versions.
    - example: `false`
  - `sql` (`getV4AccountsByAccount_idPipelinesV1PipelinesByPipeline_id.response.200.result.sql`; string, required) — Specifies SQL for the Pipeline processing flow.
    - example: `"insert into sink select * from source;"`
  - `status` (`getV4AccountsByAccount_idPipelinesV1PipelinesByPipeline_id.response.200.result.status`; string, required) — Indicates the current status of the Pipeline.
  - `tables` (`getV4AccountsByAccount_idPipelinesV1PipelinesByPipeline_id.response.200.result.tables`; array of object, required) — List of streams and sinks used by this pipeline.
    - `id` (`getV4AccountsByAccount_idPipelinesV1PipelinesByPipeline_id.response.200.result.tables.id`; string, required) — Unique identifier for the connection (stream or sink).
      - example: `"1c9200d5872c018bb34e93e2cd8a438e"`
    - `latest` (`getV4AccountsByAccount_idPipelinesV1PipelinesByPipeline_id.response.200.result.tables.latest`; integer, required) — Latest available version of the connection.
      - example: `5`
    - `name` (`getV4AccountsByAccount_idPipelinesV1PipelinesByPipeline_id.response.200.result.tables.name`; string, required) — Name of the connection.
      - maxLength: `128` · minLength: `1` · example: `"my_table"`
    - `type` (`getV4AccountsByAccount_idPipelinesV1PipelinesByPipeline_id.response.200.result.tables.type`; string, required) — Type of the connection.
      - one of `"stream"`, `"sink"` · example: `"stream"`
    - `version` (`getV4AccountsByAccount_idPipelinesV1PipelinesByPipeline_id.response.200.result.tables.version`; integer, required) — Current version of the connection used by this pipeline.
      - example: `4`
  - `failure_reason` (`getV4AccountsByAccount_idPipelinesV1PipelinesByPipeline_id.response.200.result.failure_reason`; string, optional) — Indicates the reason for the failure of the Pipeline.
- `success` (`getV4AccountsByAccount_idPipelinesV1PipelinesByPipeline_id.response.200.success`; boolean, required) — Indicates whether the API call was successful.
  - example: `true`

### 4XX

Indicates an error in retrieving Pipelines.


Source: https://docs.cf-api-docs.workers.dev/api/pipelines/methods/get/index.md
