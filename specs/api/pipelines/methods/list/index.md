---
title: "List Pipelines"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Pipelines

Path: API Reference › Pipelines

`GET /accounts/{account_id}/pipelines/v1/pipelines`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/pipelines/v1/pipelines`

List/Filter Pipelines in Account.

Accepted token permissions (at least one required): `Pipelines Write`, `Pipelines Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`getV4AccountsByAccount_idPipelinesV1Pipelines.path.account_id`; string, required) — Specifies the public ID of the account.
  - example: `"0123105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `page` (`getV4AccountsByAccount_idPipelinesV1Pipelines.query.page`; number, optional)
  - default: `1`
- `per_page` (`getV4AccountsByAccount_idPipelinesV1Pipelines.query.per_page`; number, optional)
  - minimum: `1`
- `name` (`getV4AccountsByAccount_idPipelinesV1Pipelines.query.name`; string, optional) — Filters pipelines by name (case-insensitive substring).
  - maxLength: `128` · minLength: `1`

## Code samples

### cf CLI

```cf
cf pipelines list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/pipelines/v1/pipelines \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const pipelineListV1Response of client.pipelines.listV1({
  account_id: '0123105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(pipelineListV1Response.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.pipelines.list_v1(
    account_id="0123105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.id)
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
  page, err := client.Pipelines.ListV1(context.TODO(), pipelines.PipelineListV1Params{
    AccountID: cloudflare.F("0123105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Indicates a successfully listed Pipelines.

#### Example

```json
{
  "result": [
    {
      "created_at": "string",
      "id": "01234567890123457689012345678901",
      "modified_at": "string",
      "name": "my_pipeline",
      "sql": "insert into sink select * from source;",
      "status": "string"
    }
  ],
  "result_info": {
    "count": 1,
    "page": 0,
    "per_page": 10,
    "total_count": 1
  },
  "success": true
}
```

- `result` (`getV4AccountsByAccount_idPipelinesV1Pipelines.response.200.result`; array of object, required)
  - `created_at` (`getV4AccountsByAccount_idPipelinesV1Pipelines.response.200.result.created_at`; string, required)
  - `id` (`getV4AccountsByAccount_idPipelinesV1Pipelines.response.200.result.id`; string, required) — Indicates a unique identifier for this pipeline.
    - example: `"01234567890123457689012345678901"`
  - `modified_at` (`getV4AccountsByAccount_idPipelinesV1Pipelines.response.200.result.modified_at`; string, required)
  - `name` (`getV4AccountsByAccount_idPipelinesV1Pipelines.response.200.result.name`; string, required) — Indicates the name of the Pipeline.
    - maxLength: `128` · minLength: `1` · example: `"my_pipeline"`
  - `sql` (`getV4AccountsByAccount_idPipelinesV1Pipelines.response.200.result.sql`; string, required) — Specifies SQL for the Pipeline processing flow.
    - example: `"insert into sink select * from source;"`
  - `status` (`getV4AccountsByAccount_idPipelinesV1Pipelines.response.200.result.status`; string, required) — Indicates the current status of the Pipeline.
- `result_info` (`getV4AccountsByAccount_idPipelinesV1Pipelines.response.200.result_info`; object, required)
  - `count` (`getV4AccountsByAccount_idPipelinesV1Pipelines.response.200.result_info.count`; number, required) — Indicates the number of items on current page.
    - example: `1`
  - `page` (`getV4AccountsByAccount_idPipelinesV1Pipelines.response.200.result_info.page`; number, required) — Indicates the current page number.
    - example: `0`
  - `per_page` (`getV4AccountsByAccount_idPipelinesV1Pipelines.response.200.result_info.per_page`; number, required) — Indicates the number of items per page.
    - example: `10`
  - `total_count` (`getV4AccountsByAccount_idPipelinesV1Pipelines.response.200.result_info.total_count`; number, required) — Indicates the total number of items.
    - example: `1`
- `success` (`getV4AccountsByAccount_idPipelinesV1Pipelines.response.200.success`; boolean, required) — Indicates whether the API call was successful.
  - example: `true`

### 4XX

Indicates an error in listing Pipelines.


Source: https://docs.cf-api-docs.workers.dev/api/pipelines/methods/list/index.md
