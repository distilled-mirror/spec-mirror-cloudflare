---
title: "Delete Pipeline"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Pipeline

Path: API Reference › Pipelines

`DELETE /accounts/{account_id}/pipelines/v1/pipelines/{pipeline_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/pipelines/v1/pipelines/{pipeline_id}`

Delete Pipeline in Account.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`deleteV4AccountsByAccount_idPipelinesV1PipelinesByPipeline_id.path.account_id`; string, required) — Specifies the public ID of the account.
  - example: `"0123105f4ecef8ad9ca31a8372d0c353"`
- `pipeline_id` (`deleteV4AccountsByAccount_idPipelinesV1PipelinesByPipeline_id.path.pipeline_id`; string, required) — Specifies the public ID of the pipeline.
  - maxLength: `32` · minLength: `32` · example: `"043e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf pipelines delete <pipeline-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/pipelines/v1/pipelines/$PIPELINE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.pipelines.deleteV1('043e105f4ecef8ad9ca31a8372d0c353', {
  account_id: '0123105f4ecef8ad9ca31a8372d0c353',
});

console.log(response);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.pipelines.delete_v1(
    pipeline_id="043e105f4ecef8ad9ca31a8372d0c353",
    account_id="0123105f4ecef8ad9ca31a8372d0c353",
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
  "github.com/cloudflare/cloudflare-go/pipelines"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  response, err := client.Pipelines.DeleteV1(
    context.TODO(),
    "043e105f4ecef8ad9ca31a8372d0c353",
    pipelines.PipelineDeleteV1Params{
      AccountID: cloudflare.F("0123105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response)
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
```

## Responses

### 200

Indicates a successfully deleted Pipeline.

#### Example

```json
{
  "result": {},
  "success": true
}
```

- `result` (`deleteV4AccountsByAccount_idPipelinesV1PipelinesByPipeline_id.response.200.result`; object, required)
- `success` (`deleteV4AccountsByAccount_idPipelinesV1PipelinesByPipeline_id.response.200.success`; boolean, required) — Indicates whether the API call was successful.
  - example: `true`

### 4XX

Indicates an error in listing Pipelines.


Source: https://docs.cf-api-docs.workers.dev/api/pipelines/methods/delete/index.md
