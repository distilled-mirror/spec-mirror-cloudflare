---
title: "Deprecated: Retrieve legacy embed code HTML"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Deprecated: Retrieve legacy embed code HTML

> **Deprecated.**

Path: API Reference › Stream › Videos

`GET /accounts/{account_id}/stream/{identifier}/embed`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/stream/{identifier}/embed`

Fetches the legacy HTML code snippet to embed a video in a web page delivered through Cloudflare. On success, returns an HTML fragment for use on web pages to display a video. On failure, returns a JSON response body.

Accepted token permissions (at least one required): `Stream Metadata Read`, `AI Search Index Engine`, `Stream Write`, `Stream Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `identifier` (`stream-videos-retreieve-embed-code-html.path.identifier`; string, required) — A Cloudflare-generated unique identifier for a media item.
  - maxLength: `32` · example: `"ea95132c15732412d22c1476fa83f27a"`
- `account_id` (`stream-videos-retreieve-embed-code-html.path.account_id`; string, required) — The account identifier tag.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/stream/$IDENTIFIER/embed \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const embed = await client.stream.embed.get('ea95132c15732412d22c1476fa83f27a', {
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(embed);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
embed = client.stream.embed.get(
    identifier="ea95132c15732412d22c1476fa83f27a",
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(embed)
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
  embed, err := client.Stream.Embed.Get(
    context.TODO(),
    "ea95132c15732412d22c1476fa83f27a",
    stream.EmbedGetParams{
      AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", embed)
}

```

## Responses

### 200

Retrieve embed Code HTML response.

#### Example

```text
<stream id="ea95132c15732412d22c1476fa83f27a"></stream><script data-cfasync="false" defer type="text/javascript" src="https://embed.cloudflarestream.com/embed/we4g.fla9.latest.js"></script>
```

#### Body (text/html)

Type: `string`

- example: `"<stream id=\"ea95132c15732412d22c1476fa83f27a\"></stream><script data-cfasync=\"false\" defer type=\"text/javascript\" src=\"https://embed.cloudflarestream.com/embed/we4g.fla9.latest.js\"></script>"`

### 4XX

Retrieve embed Code HTML response failure.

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

- `errors` (`stream-videos-retreieve-embed-code-html.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`stream-videos-retreieve-embed-code-html.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`stream-videos-retreieve-embed-code-html.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`stream-videos-retreieve-embed-code-html.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/stream/videos/methods/embed/index.md
