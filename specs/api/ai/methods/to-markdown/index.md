---
title: "Convert uploaded files to Markdown"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Convert uploaded files to Markdown

Path: API Reference › AI

`POST /accounts/{account_id}/ai/tomarkdown`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai/tomarkdown`

Converts files uploaded as multipart form data into Markdown using Workers AI. Returns a conversion result for each file. Use the supported-formats endpoint to check accepted file types.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `Workers AI Write`, `Workers AI Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`workers-ai-post-to-markdown.path.account_id`; string, required) — Cloudflare account ID used for this AI model request.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body (multipart/form-data)

- `files` (`workers-ai-post-to-markdown.files`; array of string, required) — Files to convert, supplied as multipart file uploads.
  - format: `binary`

## Example request

```text
{
  "files": [
    "<files>",
    "<files>"
  ]
}
```

## Code samples

### cf CLI

```cf
cf ai to-markdown
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const toMarkdownTransformResponse of client.ai.toMarkdown.transform({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  file: { files: [fs.createReadStream('path/to/file')] },
})) {
  console.log(toMarkdownTransformResponse.data);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.ai.to_markdown.transform(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    file={
        "files": [b"Example data"]
    },
)
page = page.result[0]
print(page.data)
```

### Go

```go
package main

import (
  "bytes"
  "context"
  "fmt"
  "io"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/ai"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.AI.ToMarkdown.Transform(context.TODO(), ai.ToMarkdownTransformParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    File: ai.ToMarkdownTransformParamsFile{
      Files: cloudflare.F([]io.Reader{io.Reader(bytes.NewBuffer([]byte("Example data")))}),
    },
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

## Responses

### 200

Conversion results for the uploaded files

#### Example

```json
{
  "result": [
    {
      "data": "string",
      "format": "string",
      "mimeType": "string",
      "name": "string",
      "tokens": "string"
    }
  ],
  "success": true
}
```

- `result` (`workers-ai-post-to-markdown.response.200.result`; array of object, required)
  - `data` (`workers-ai-post-to-markdown.response.200.result.data`; string, required)
  - `format` (`workers-ai-post-to-markdown.response.200.result.format`; string, required)
  - `mimeType` (`workers-ai-post-to-markdown.response.200.result.mimeType`; string, required)
  - `name` (`workers-ai-post-to-markdown.response.200.result.name`; string, required)
  - `tokens` (`workers-ai-post-to-markdown.response.200.result.tokens`; string, required)
- `success` (`workers-ai-post-to-markdown.response.200.success`; boolean, required)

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

- `errors` (`workers-ai-post-to-markdown.response.400.errors`; array of object, required)
  - `message` (`workers-ai-post-to-markdown.response.400.errors.message`; string, required)
  - `code` (`workers-ai-post-to-markdown.response.400.errors.code`; number, optional)
- `result` (`workers-ai-post-to-markdown.response.400.result`; object, required)
- `success` (`workers-ai-post-to-markdown.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai/methods/to-markdown/index.md
