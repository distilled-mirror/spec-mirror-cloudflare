---
title: "List all outputs associated with a specified live input"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List all outputs associated with a specified live input

Path: API Reference › Stream › Live Inputs › Outputs

`GET /accounts/{account_id}/stream/live_inputs/{live_input_identifier}/outputs`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/stream/live_inputs/{live_input_identifier}/outputs`

Retrieves all outputs associated with a specified live input.

Accepted token permissions (at least one required): `Stream Metadata Read`, `Stream Write`, `Stream Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `live_input_identifier` (`stream-live-inputs-list-all-outputs-associated-with-a-specified-live-input.path.live_input_identifier`; string, required) — A unique identifier for a live input.
  - maxLength: `32` · example: `"66be4bf738797e01e1fca35a7bdecdcd"`
- `account_id` (`stream-live-inputs-list-all-outputs-associated-with-a-specified-live-input.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf stream live-inputs outputs list \
    --live-input-identifier <live-input-identifier>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/stream/live_inputs/$LIVE_INPUT_IDENTIFIER/outputs \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const output of client.stream.liveInputs.outputs.list(
  '66be4bf738797e01e1fca35a7bdecdcd',
  { account_id: '023e105f4ecef8ad9ca31a8372d0c353' },
)) {
  console.log(output.uid);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.stream.live_inputs.outputs.list(
    live_input_identifier="66be4bf738797e01e1fca35a7bdecdcd",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.uid)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/stream"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.Stream.LiveInputs.Outputs.List(
    context.TODO(),
    "66be4bf738797e01e1fca35a7bdecdcd",
    stream.LiveInputOutputListParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

List all outputs associated with a specified live input response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
      "enabled": true,
      "streamKey": "uzya-f19y-g2g9-a2ee-51j2",
      "uid": "baea4d9c515887b80289d5c33cf01145",
      "url": "rtmp://a.rtmp.youtube.com/live2"
    }
  ]
}
```

- `errors` (`stream-live-inputs-list-all-outputs-associated-with-a-specified-live-input.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`stream-live-inputs-list-all-outputs-associated-with-a-specified-live-input.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`stream-live-inputs-list-all-outputs-associated-with-a-specified-live-input.response.200.errors.message`; string, required)
  - `documentation_url` (`stream-live-inputs-list-all-outputs-associated-with-a-specified-live-input.response.200.errors.documentation_url`; string, optional)
  - `source` (`stream-live-inputs-list-all-outputs-associated-with-a-specified-live-input.response.200.errors.source`; object, optional)
    - `pointer` (`stream-live-inputs-list-all-outputs-associated-with-a-specified-live-input.response.200.errors.source.pointer`; string, optional)
- `messages` (`stream-live-inputs-list-all-outputs-associated-with-a-specified-live-input.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`stream-live-inputs-list-all-outputs-associated-with-a-specified-live-input.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`stream-live-inputs-list-all-outputs-associated-with-a-specified-live-input.response.200.messages.message`; string, required)
  - `documentation_url` (`stream-live-inputs-list-all-outputs-associated-with-a-specified-live-input.response.200.messages.documentation_url`; string, optional)
  - `source` (`stream-live-inputs-list-all-outputs-associated-with-a-specified-live-input.response.200.messages.source`; object, optional)
    - `pointer` (`stream-live-inputs-list-all-outputs-associated-with-a-specified-live-input.response.200.messages.source.pointer`; string, optional)
- `success` (`stream-live-inputs-list-all-outputs-associated-with-a-specified-live-input.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`stream-live-inputs-list-all-outputs-associated-with-a-specified-live-input.response.200.result`; array of object, optional)
  - `enabled` (`stream-live-inputs-list-all-outputs-associated-with-a-specified-live-input.response.200.result.enabled`; boolean, optional) — When enabled, live video streamed to the associated live input will be sent to the output URL. When disabled, live video will not be sent to the output URL, even when streaming to the associated live input. Use this to control precisely when you start and stop simulcasting to specific destinations like YouTube and Twitch.
    - default: `true` · example: `true`
  - `streamKey` (`stream-live-inputs-list-all-outputs-associated-with-a-specified-live-input.response.200.result.streamKey`; string, optional) — The streamKey used to authenticate against an output's target.
    - example: `"uzya-f19y-g2g9-a2ee-51j2"`
  - `uid` (`stream-live-inputs-list-all-outputs-associated-with-a-specified-live-input.response.200.result.uid`; string, optional) — A unique identifier for the output.
    - maxLength: `32` · example: `"baea4d9c515887b80289d5c33cf01145"`
  - `url` (`stream-live-inputs-list-all-outputs-associated-with-a-specified-live-input.response.200.result.url`; string, optional) — The URL an output uses to restream.
    - example: `"rtmp://a.rtmp.youtube.com/live2"`

### 4XX

List all outputs associated with a specified live input response failure.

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

- `errors` (`stream-live-inputs-list-all-outputs-associated-with-a-specified-live-input.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`stream-live-inputs-list-all-outputs-associated-with-a-specified-live-input.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`stream-live-inputs-list-all-outputs-associated-with-a-specified-live-input.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`stream-live-inputs-list-all-outputs-associated-with-a-specified-live-input.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/stream/live-inputs/outputs/methods/list/index.md
