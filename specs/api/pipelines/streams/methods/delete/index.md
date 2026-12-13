---
title: "Delete Stream"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Stream

Path: API Reference › Pipelines › Streams

`DELETE /accounts/{account_id}/pipelines/v1/streams/{stream_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/pipelines/v1/streams/{stream_id}`

Delete Stream in Account.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`deleteV4AccountsByAccount_idPipelinesV1StreamsByStream_id.path.account_id`; string, required) — Specifies the public ID of the account.
  - example: `"0123105f4ecef8ad9ca31a8372d0c353"`
- `stream_id` (`deleteV4AccountsByAccount_idPipelinesV1StreamsByStream_id.path.stream_id`; string, required) — Specifies the public ID of the stream.
  - maxLength: `32` · minLength: `32` · example: `"033e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf pipelines streams delete <stream-id>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/pipelines/v1/streams/$STREAM_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const stream = await client.pipelines.streams.delete('033e105f4ecef8ad9ca31a8372d0c353', {
  account_id: '0123105f4ecef8ad9ca31a8372d0c353',
});

console.log(stream);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
stream = client.pipelines.streams.delete(
    stream_id="033e105f4ecef8ad9ca31a8372d0c353",
    account_id="0123105f4ecef8ad9ca31a8372d0c353",
)
print(stream)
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
  stream, err := client.Pipelines.Streams.Delete(
    context.TODO(),
    "033e105f4ecef8ad9ca31a8372d0c353",
    pipelines.StreamDeleteParams{
      AccountID: cloudflare.F("0123105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", stream)
}

```

### Terraform

```terraform
resource "cloudflare_pipeline_stream" "example_pipeline_stream" {
  account_id = "0123105f4ecef8ad9ca31a8372d0c353"
  name = "my_stream"
  format = {
    type = "json"
    decimal_encoding = "number"
    timestamp_format = "rfc3339"
    unstructured = true
  }
  http = {
    authentication = false
    enabled = true
    cors = {
      origins = ["string"]
    }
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
  worker_binding = {
    enabled = true
  }
}

# Import an existing cloudflare_pipeline_stream:
# terraform import cloudflare_pipeline_stream.example '<account_id>/<stream_id>'
```

## Responses

### 200

Indicates a successfully deleted Stream.

#### Example

```json
{
  "result": {},
  "success": true
}
```

- `result` (`deleteV4AccountsByAccount_idPipelinesV1StreamsByStream_id.response.200.result`; object, required)
- `success` (`deleteV4AccountsByAccount_idPipelinesV1StreamsByStream_id.response.200.success`; boolean, required) — Indicates whether the API call was successful.
  - example: `true`

### 4XX

Indicates an error in listing Streams.


Source: https://docs.cf-api-docs.workers.dev/api/pipelines/streams/methods/delete/index.md
