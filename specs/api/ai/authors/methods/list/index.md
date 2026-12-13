---
title: "Author Search"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Author Search

Path: API Reference › AI › Authors

`GET /accounts/{account_id}/ai/authors/search`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai/authors/search`

Searches Workers AI models by author or organization name.

Accepted token permissions (at least one required): `Workers AI Metadata Read`, `AI Search Index Engine`, `Auto Rag Write Run Engine`, `Workers AI Write`, `Workers AI Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`workers-ai-search-author.path.account_id`; string, required)
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf ai authors list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai/authors/search \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const authorListResponse of client.ai.authors.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(authorListResponse);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.ai.authors.list(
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
  page, err := client.AI.Authors.List(context.TODO(), ai.AuthorListParams{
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

Returns a list of authors.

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

- `errors` (`workers-ai-search-author.response.200.errors`; array of object, required)
- `messages` (`workers-ai-search-author.response.200.messages`; array of string, required)
- `result` (`workers-ai-search-author.response.200.result`; array of object, required)
- `success` (`workers-ai-search-author.response.200.success`; boolean, required)

### 400

Bad Request.

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`workers-ai-search-author.response.400.errors`; array of object, required)
  - `message` (`workers-ai-search-author.response.400.errors.message`; string, required)
- `result` (`workers-ai-search-author.response.400.result`; object, required)
- `success` (`workers-ai-search-author.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai/authors/methods/list/index.md
