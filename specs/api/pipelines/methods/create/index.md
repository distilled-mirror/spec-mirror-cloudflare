---
title: "Create Pipeline"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create Pipeline

Path: API Reference › Pipelines

`POST /accounts/{account_id}/pipelines/v1/pipelines`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/pipelines/v1/pipelines`

Create a new Pipeline.

Accepted token permissions (at least one required): `Pipelines Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`postV4AccountsByAccount_idPipelinesV1Pipelines.path.account_id`; string, required) — Specifies the public ID of the account.
  - example: `"0123105f4ecef8ad9ca31a8372d0c353"`

## Request body

- `name` (`postV4AccountsByAccount_idPipelinesV1Pipelines.name`; string, required) — Specifies the name of the Pipeline.
  - maxLength: `128` · minLength: `1` · example: `"my_pipeline"`
- `sql` (`postV4AccountsByAccount_idPipelinesV1Pipelines.sql`; string, required) — Specifies SQL for the Pipeline processing flow.
  - example: `"insert into sink select * from source;"`

## Example request

```json
{
  "name": "my_pipeline",
  "sql": "insert into sink select * from source;"
}
```

## Code samples

### cf CLI

```cf
cf pipelines create \
    --name <name> \
    --sql <sql>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/pipelines/v1/pipelines \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"my_pipeline","sql":"insert into sink select * from source;"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.pipelines.createV1({
  account_id: '0123105f4ecef8ad9ca31a8372d0c353',
  name: 'my_pipeline',
  sql: 'insert into sink select * from source;',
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
response = client.pipelines.create_v1(
    account_id="0123105f4ecef8ad9ca31a8372d0c353",
    name="my_pipeline",
    sql="insert into sink select * from source;",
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
  response, err := client.Pipelines.NewV1(context.TODO(), pipelines.PipelineNewV1Params{
    AccountID: cloudflare.F("0123105f4ecef8ad9ca31a8372d0c353"),
    Name: cloudflare.F("my_pipeline"),
    Sql: cloudflare.F("insert into sink select * from source;"),
  })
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
```

## Responses

### 200

Indicates a successfully created Pipeline.

#### Example

```json
{
  "result": {
    "created_at": "string",
    "id": "01234567890123457689012345678901",
    "modified_at": "string",
    "name": "my_pipeline",
    "sql": "insert into sink select * from source;",
    "status": "string"
  },
  "success": true
}
```

- `result` (`postV4AccountsByAccount_idPipelinesV1Pipelines.response.200.result`; object, required)
  - `created_at` (`postV4AccountsByAccount_idPipelinesV1Pipelines.response.200.result.created_at`; string, required)
  - `id` (`postV4AccountsByAccount_idPipelinesV1Pipelines.response.200.result.id`; string, required) — Indicates a unique identifier for this pipeline.
    - example: `"01234567890123457689012345678901"`
  - `modified_at` (`postV4AccountsByAccount_idPipelinesV1Pipelines.response.200.result.modified_at`; string, required)
  - `name` (`postV4AccountsByAccount_idPipelinesV1Pipelines.response.200.result.name`; string, required) — Indicates the name of the Pipeline.
    - maxLength: `128` · minLength: `1` · example: `"my_pipeline"`
  - `sql` (`postV4AccountsByAccount_idPipelinesV1Pipelines.response.200.result.sql`; string, required) — Specifies SQL for the Pipeline processing flow.
    - example: `"insert into sink select * from source;"`
  - `status` (`postV4AccountsByAccount_idPipelinesV1Pipelines.response.200.result.status`; string, required) — Indicates the current status of the Pipeline.
- `success` (`postV4AccountsByAccount_idPipelinesV1Pipelines.response.200.success`; boolean, required) — Indicates whether the API call was successful.
  - example: `true`

### 4XX

Indicates an error in creating a Pipeline.


Source: https://docs.cf-api-docs.workers.dev/api/pipelines/methods/create/index.md
