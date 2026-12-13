---
title: "List supported Markdown conversion formats"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List supported Markdown conversion formats

Path: API Reference › AI

`GET /accounts/{account_id}/ai/tomarkdown/supported`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai/tomarkdown/supported`

Lists the file extensions and MIME types accepted by Workers AI's Markdown conversion endpoint. Use this list to check whether a file can be converted before uploading it.

Accepted token permissions (at least one required): `Workers AI Metadata Read`, `AI Search Index Engine`, `Auto Rag Write Run Engine`, `Workers AI Write`, `Workers AI Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`workers-ai-get-to-markdown-supported.path.account_id`; string, required) — Cloudflare account ID used for this AI model request.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf ai list-markdown-supported-formats
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai/tomarkdown/supported \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const toMarkdownSupportedResponse of client.ai.toMarkdown.supported({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(toMarkdownSupportedResponse.extension);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.ai.to_markdown.supported(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.extension)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/ai"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.AI.ToMarkdown.Supported(context.TODO(), ai.ToMarkdownSupportedParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Successful response

#### Example

```json
{
  "result": [
    {
      "extension": "string",
      "mimeType": "string"
    }
  ],
  "success": true
}
```

- `result` (`workers-ai-get-to-markdown-supported.response.200.result`; array of object, required)
  - `extension` (`workers-ai-get-to-markdown-supported.response.200.result.extension`; string, required)
  - `mimeType` (`workers-ai-get-to-markdown-supported.response.200.result.mimeType`; string, required)
- `success` (`workers-ai-get-to-markdown-supported.response.200.success`; boolean, required)

### 400

Bad Request

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`workers-ai-get-to-markdown-supported.response.400.errors`; array of object, required)
  - `message` (`workers-ai-get-to-markdown-supported.response.400.errors.message`; string, required)
  - `code` (`workers-ai-get-to-markdown-supported.response.400.errors.code`; number, optional)
- `result` (`workers-ai-get-to-markdown-supported.response.400.result`; object, required)
- `success` (`workers-ai-get-to-markdown-supported.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai/methods/list-markdown-supported-formats/index.md
