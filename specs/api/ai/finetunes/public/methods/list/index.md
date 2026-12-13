---
title: "List Public Finetunes"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Public Finetunes

Path: API Reference › AI › Finetunes › Public

`GET /accounts/{account_id}/ai/finetunes/public`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai/finetunes/public`

Lists publicly available fine-tuned models that can be used with Workers AI.

Accepted token permissions (at least one required): `Workers AI Metadata Read`, `AI Search Index Engine`, `Auto Rag Write Run Engine`, `Workers AI Write`, `Workers AI Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`workers-ai-list-public-finetunes.path.account_id`; string, required)
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `limit` (`workers-ai-list-public-finetunes.query.limit`; number, optional) — Pagination Limit.
  - default: `20`
- `offset` (`workers-ai-list-public-finetunes.query.offset`; number, optional) — Pagination Offset.
  - default: `0`
- `orderBy` (`workers-ai-list-public-finetunes.query.orderBy`; string, optional) — Order By Column Name.

## Code samples

### cf CLI

```cf
cf ai finetunes public list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai/finetunes/public \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const publicListResponse of client.ai.finetunes.public.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
})) {
  console.log(publicListResponse.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.ai.finetunes.public.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
page = page.result[0]
print(page.id)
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
  page, err := client.AI.Finetunes.Public.List(context.TODO(), ai.FinetunePublicListParams{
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

Returns all public finetunes.

#### Example

```json
{
  "result": [
    {
      "created_at": "2019-08-24T14:15:22Z",
      "description": "string",
      "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
      "model": "string",
      "modified_at": "2019-08-24T14:15:22Z",
      "name": "string",
      "public": true
    }
  ],
  "success": true
}
```

- `result` (`workers-ai-list-public-finetunes.response.200.result`; array of object, required)
  - `created_at` (`workers-ai-list-public-finetunes.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `id` (`workers-ai-list-public-finetunes.response.200.result.id`; string, required)
    - format: `uuid`
  - `model` (`workers-ai-list-public-finetunes.response.200.result.model`; string, required)
  - `modified_at` (`workers-ai-list-public-finetunes.response.200.result.modified_at`; string, required)
    - format: `date-time`
  - `name` (`workers-ai-list-public-finetunes.response.200.result.name`; string, required)
  - `public` (`workers-ai-list-public-finetunes.response.200.result.public`; boolean, required)
  - `description` (`workers-ai-list-public-finetunes.response.200.result.description`; string, optional)
- `success` (`workers-ai-list-public-finetunes.response.200.success`; boolean, required)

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

- `errors` (`workers-ai-list-public-finetunes.response.400.errors`; array of object, required)
  - `message` (`workers-ai-list-public-finetunes.response.400.errors.message`; string, required)
- `result` (`workers-ai-list-public-finetunes.response.400.result`; object, required)
- `success` (`workers-ai-list-public-finetunes.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai/finetunes/public/methods/list/index.md
