---
title: "Delete captions or subtitles"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete captions or subtitles

Path: API Reference › Stream › Videos › Captions › Language

`DELETE /accounts/{account_id}/stream/{identifier}/captions/{language}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/stream/{identifier}/captions/{language}`

Removes the captions or subtitles from a video.

Accepted token permissions (at least one required): `Stream Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `language` (`stream-subtitles/-captions-delete-captions-or-subtitles.path.language`; string, required) — The language tag in BCP 47 format.
  - example: `"tr"`
- `identifier` (`stream-subtitles/-captions-delete-captions-or-subtitles.path.identifier`; string, required) — A Cloudflare-generated unique identifier for a media item.
  - maxLength: `32` · example: `"ea95132c15732412d22c1476fa83f27a"`
- `account_id` (`stream-subtitles/-captions-delete-captions-or-subtitles.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf stream videos captions language delete <language> \
    --identifier <identifier>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/stream/$IDENTIFIER/captions/$LANGUAGE \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const language = await client.stream.captions.language.delete('tr', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  identifier: 'ea95132c15732412d22c1476fa83f27a',
});

console.log(language);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
language = client.stream.captions.language.delete(
    language="tr",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    identifier="ea95132c15732412d22c1476fa83f27a",
)
print(language)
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
  language, err := client.Stream.Captions.Language.Delete(
    context.TODO(),
    "ea95132c15732412d22c1476fa83f27a",
    "tr",
    stream.CaptionLanguageDeleteParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", language)
}

```

### Terraform

```terraform
resource "cloudflare_stream_caption_language" "example_stream_caption_language" {
  account_id = "023e105f4ecef8ad9ca31a8372d0c353"
  identifier = "ea95132c15732412d22c1476fa83f27a"
  language = "tr"
}
```

## Responses

### 200

Delete captions or subtitles response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": ""
}
```

- `errors` (`stream-subtitles/-captions-delete-captions-or-subtitles.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`stream-subtitles/-captions-delete-captions-or-subtitles.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`stream-subtitles/-captions-delete-captions-or-subtitles.response.200.errors.message`; string, required)
  - `documentation_url` (`stream-subtitles/-captions-delete-captions-or-subtitles.response.200.errors.documentation_url`; string, optional)
  - `source` (`stream-subtitles/-captions-delete-captions-or-subtitles.response.200.errors.source`; object, optional)
    - `pointer` (`stream-subtitles/-captions-delete-captions-or-subtitles.response.200.errors.source.pointer`; string, optional)
- `messages` (`stream-subtitles/-captions-delete-captions-or-subtitles.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`stream-subtitles/-captions-delete-captions-or-subtitles.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`stream-subtitles/-captions-delete-captions-or-subtitles.response.200.messages.message`; string, required)
  - `documentation_url` (`stream-subtitles/-captions-delete-captions-or-subtitles.response.200.messages.documentation_url`; string, optional)
  - `source` (`stream-subtitles/-captions-delete-captions-or-subtitles.response.200.messages.source`; object, optional)
    - `pointer` (`stream-subtitles/-captions-delete-captions-or-subtitles.response.200.messages.source.pointer`; string, optional)
- `success` (`stream-subtitles/-captions-delete-captions-or-subtitles.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`stream-subtitles/-captions-delete-captions-or-subtitles.response.200.result`; string, optional)
  - example: `""`

### 4XX

Delete captions or subtitles response failure.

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

- `errors` (`stream-subtitles/-captions-delete-captions-or-subtitles.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`stream-subtitles/-captions-delete-captions-or-subtitles.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`stream-subtitles/-captions-delete-captions-or-subtitles.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`stream-subtitles/-captions-delete-captions-or-subtitles.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/stream/videos/captions/language/methods/delete/index.md
