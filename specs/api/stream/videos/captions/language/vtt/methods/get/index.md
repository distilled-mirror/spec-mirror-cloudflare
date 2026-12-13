---
title: "Return WebVTT captions for a provided language"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Return WebVTT captions for a provided language

Path: API Reference › Stream › Videos › Captions › Language › Vtt

`GET /accounts/{account_id}/stream/{identifier}/captions/{language}/vtt`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/stream/{identifier}/captions/{language}/vtt`

Return WebVTT captions for a provided language.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Stream Write`, `Stream Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `language` (`stream-subtitles/-captions-get-vtt-caption-or-subtitle.path.language`; string, required) — The language tag in BCP 47 format.
  - example: `"tr"`
- `identifier` (`stream-subtitles/-captions-get-vtt-caption-or-subtitle.path.identifier`; string, required) — A Cloudflare-generated unique identifier for a media item.
  - maxLength: `32` · example: `"ea95132c15732412d22c1476fa83f27a"`
- `account_id` (`stream-subtitles/-captions-get-vtt-caption-or-subtitle.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf stream videos captions language vtt get <language> \
    --identifier <identifier>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/stream/$IDENTIFIER/captions/$LANGUAGE/vtt \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const vtt = await client.stream.captions.language.vtt.get('tr', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  identifier: 'ea95132c15732412d22c1476fa83f27a',
});

console.log(vtt);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
vtt = client.stream.captions.language.vtt.get(
    language="tr",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    identifier="ea95132c15732412d22c1476fa83f27a",
)
print(vtt)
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
  vtt, err := client.Stream.Captions.Language.Vtt.Get(
    context.TODO(),
    "ea95132c15732412d22c1476fa83f27a",
    "tr",
    stream.CaptionLanguageVttGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", vtt)
}

```

## Responses

### 200

Return WebVTT caption or subtitle response.

#### Example

```text
'WEBVTT
 00:00:00.000 --> 00:00:02.480
 This is example response'

```

#### Body (text/vtt)

Type: `string`

- example: `"'WEBVTT\n 00:00:00.000 --> 00:00:02.480\n This is example response'\n"`

### 4XX

Return WebVTT caption or subtitle response failure.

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

- `errors` (`stream-subtitles/-captions-get-vtt-caption-or-subtitle.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`stream-subtitles/-captions-get-vtt-caption-or-subtitle.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`stream-subtitles/-captions-get-vtt-caption-or-subtitle.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`stream-subtitles/-captions-get-vtt-caption-or-subtitle.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/stream/videos/captions/language/vtt/methods/get/index.md
