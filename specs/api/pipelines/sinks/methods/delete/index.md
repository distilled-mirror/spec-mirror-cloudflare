---
title: "Delete Sink"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Sink

Path: API Reference › Pipelines › Sinks

`DELETE /accounts/{account_id}/pipelines/v1/sinks/{sink_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/pipelines/v1/sinks/{sink_id}`

Delete Sink in Account.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`deleteV4AccountsByAccount_idPipelinesV1SinksBySink_id.path.account_id`; string, required) — Specifies the public ID of the account.
  - example: `"0123105f4ecef8ad9ca31a8372d0c353"`
- `sink_id` (`deleteV4AccountsByAccount_idPipelinesV1SinksBySink_id.path.sink_id`; string, required) — Specifies the publid ID of the sink.
  - maxLength: `32` · minLength: `32` · example: `"0223105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf pipelines sinks delete <sink-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/pipelines/v1/sinks/$SINK_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const sink = await client.pipelines.sinks.delete('0223105f4ecef8ad9ca31a8372d0c353', {
  account_id: '0123105f4ecef8ad9ca31a8372d0c353',
});

console.log(sink);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
sink = client.pipelines.sinks.delete(
    sink_id="0223105f4ecef8ad9ca31a8372d0c353",
    account_id="0123105f4ecef8ad9ca31a8372d0c353",
)
print(sink)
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
  sink, err := client.Pipelines.Sinks.Delete(
    context.TODO(),
    "0223105f4ecef8ad9ca31a8372d0c353",
    pipelines.SinkDeleteParams{
      AccountID: cloudflare.F("0123105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", sink)
}

```

### Terraform

```terraform
resource "cloudflare_pipeline_sink" "example_pipeline_sink" {
  account_id = "0123105f4ecef8ad9ca31a8372d0c353"
  name = "my_sink"
  type = "r2"
  config = {
    account_id = "account_id"
    bucket = "bucket"
    credentials = {
      access_key_id = "access_key_id"
      secret_access_key = "secret_access_key"
    }
    file_naming = {
      prefix = "prefix"
      strategy = "serial"
      suffix = "suffix"
    }
    jurisdiction = "jurisdiction"
    partitioning = {
      time_pattern = "year=%Y/month=%m/day=%d/hour=%H"
    }
    path = "path"
    rolling_policy = {
      file_size_bytes = 0
      inactivity_seconds = 1
      interval_seconds = 1
    }
  }
  format = {
    type = "json"
    compression = "uncompressed"
    decimal_encoding = "number"
    timestamp_format = "rfc3339"
    unstructured = true
  }
  schema = {
    fields = [{
      type = "int32"
      metadata_key = "metadata_key"
      name = "name"
      required = true
      sql_name = "sql_name"
    }]
    inferred = true
  }
}

# Import an existing cloudflare_pipeline_sink:
# terraform import cloudflare_pipeline_sink.example '<account_id>/<sink_id>'
```

## Responses

### 200

Indicates a successfully deleted Sink.

#### Example

```json
{
  "result": {},
  "success": true
}
```

- `result` (`deleteV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.result`; object, required)
- `success` (`deleteV4AccountsByAccount_idPipelinesV1SinksBySink_id.response.200.success`; boolean, required) — Indicates whether the API call was successful.
  - example: `true`

### 4XX

Indicates an error in listing Sinks.


Source: https://docs.cf-api-docs.workers.dev/api/pipelines/sinks/methods/delete/index.md
