---
title: "Model Search"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Model Search

Path: API Reference › AI › Models

`GET /accounts/{account_id}/ai/models/search`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai/models/search`

Searches Workers AI models by name or description.

Accepted token permissions (at least one required): `Workers AI Metadata Read`, `AI Search Index Engine`, `Auto Rag Write Run Engine`, `Workers AI Write`, `Workers AI Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`workers-ai-search-model.path.account_id`; string, required)
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `per_page` (`workers-ai-search-model.query.per_page`; integer, optional)
  - minimum: `1` · default: `100`
- `page` (`workers-ai-search-model.query.page`; integer, optional)
  - minimum: `1` · default: `1`
- `task` (`workers-ai-search-model.query.task`; string, optional) — Filter by Task Name.
  - default: `""` · example: `"Text Generation"`
- `author` (`workers-ai-search-model.query.author`; string, optional) — Filter by Author.
  - default: `""`
- `source` (`workers-ai-search-model.query.source`; number, optional) — Filter by Source Id.
- `hide_experimental` (`workers-ai-search-model.query.hide_experimental`; boolean, optional) — Filter to hide experimental models.
  - default: `false`
- `search` (`workers-ai-search-model.query.search`; string, optional) — Search.
  - default: `""`
- `include_deprecated` (`workers-ai-search-model.query.include_deprecated`; boolean, optional) — If true, include models for up to three months after their deprecation date. Defaults to false.
  - default: `false`
- `format` (`workers-ai-search-model.query.format`; string, optional) — If set, return models in the requested marketplace format instead of the default response.
  - one of `"openrouter"`

## Code samples

### cf CLI

```cf
cf ai models list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai/models/search \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const modelListResponse of client.ai.models.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(modelListResponse);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.ai.models.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page)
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
  page, err := client.AI.Models.List(context.TODO(), ai.ModelListParams{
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

Returns a list of models. Default shape is the standard envelope; when `format` is supplied the marketplace-specific shape is returned instead.

#### Example

```json
{
  "errors": [
    {}
  ],
  "messages": [
    "string"
  ],
  "result": [
    {}
  ],
  "success": true
}
```

Any of the following:

- `object`
  - `errors` (`workers-ai-search-model.response.200.1.errors`; array of object, required)
  - `messages` (`workers-ai-search-model.response.200.1.messages`; array of string, required)
  - `result` (`workers-ai-search-model.response.200.1.result`; array of object, required)
  - `success` (`workers-ai-search-model.response.200.1.success`; boolean, required)
- `object`
  - `data` (`workers-ai-search-model.response.200.2.data`; array of object, required)

### 404

Object not found.

#### Example

```json
{
  "errors": [
    {}
  ],
  "success": true
}
```

- `errors` (`workers-ai-search-model.response.404.errors`; array of object, required)
- `success` (`workers-ai-search-model.response.404.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/ai/models/methods/list/index.md
