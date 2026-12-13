---
title: "Delete an output"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete an output

Path: API Reference › Stream › Live Inputs › Outputs

`DELETE /accounts/{account_id}/stream/live_inputs/{live_input_identifier}/outputs/{output_identifier}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/stream/live_inputs/{live_input_identifier}/outputs/{output_identifier}`

Deletes an output and removes it from the associated live input.

Accepted token permissions (at least one required): `Stream Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `output_identifier` (`stream-live-inputs-delete-an-output.path.output_identifier`; string, required) — A unique identifier for the output.
  - maxLength: `32` · example: `"baea4d9c515887b80289d5c33cf01145"`
- `live_input_identifier` (`stream-live-inputs-delete-an-output.path.live_input_identifier`; string, required) — A unique identifier for a live input.
  - maxLength: `32` · example: `"66be4bf738797e01e1fca35a7bdecdcd"`
- `account_id` (`stream-live-inputs-delete-an-output.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf stream live-inputs outputs delete <output-identifier> \
    --live-input-identifier <live-input-identifier>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/stream/live_inputs/$LIVE_INPUT_IDENTIFIER/outputs/$OUTPUT_IDENTIFIER \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

await client.stream.liveInputs.outputs.delete('baea4d9c515887b80289d5c33cf01145', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  live_input_identifier: '66be4bf738797e01e1fca35a7bdecdcd',
});
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
client.stream.live_inputs.outputs.delete(
    output_identifier="baea4d9c515887b80289d5c33cf01145",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    live_input_identifier="66be4bf738797e01e1fca35a7bdecdcd",
)
```

### Go

```go
package main

import (
  "context"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/stream"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  err := client.Stream.LiveInputs.Outputs.Delete(
    context.TODO(),
    "66be4bf738797e01e1fca35a7bdecdcd",
    "baea4d9c515887b80289d5c33cf01145",
    stream.LiveInputOutputDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
}

```

## Responses

### 200

Delete an output response.

### 4XX

Delete an output response failure.


Source: https://docs.cf-api-docs.workers.dev/api/stream/live-inputs/outputs/methods/delete/index.md
