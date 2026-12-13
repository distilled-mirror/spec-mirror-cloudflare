---
title: "List Finetunes"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Finetunes

Path: API Reference › AI › Finetunes

`GET /accounts/{account_id}/ai/finetunes`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai/finetunes`

Lists all fine-tuning jobs created by the account, including status and metrics.

Accepted token permissions (at least one required): `Workers AI Metadata Read`, `AI Search Index Engine`, `Auto Rag Write Run Engine`, `Workers AI Write`, `Workers AI Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`workers-ai-list-finetunes.path.account_id`; string, required)
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Code samples

### cf CLI

```cf
cf ai finetunes list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai/finetunes \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const finetunes = await client.ai.finetunes.list({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
});

console.log(finetunes.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
finetunes = client.ai.finetunes.list(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
)
print(finetunes.id)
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
  finetunes, err := client.AI.Finetunes.List(context.TODO(), ai.FinetuneListParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", finetunes.ID)
}

```

## Responses

### 200

Returns all finetunes.

#### Example

```json
{
  "result": {
    "created_at": "2019-08-24T14:15:22Z",
    "description": "string",
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "model": "string",
    "modified_at": "2019-08-24T14:15:22Z",
    "name": "string"
  },
  "success": true
}
```

- `result` (`workers-ai-list-finetunes.response.200.result`; object, required)
  - `created_at` (`workers-ai-list-finetunes.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `id` (`workers-ai-list-finetunes.response.200.result.id`; string, required)
    - format: `uuid`
  - `model` (`workers-ai-list-finetunes.response.200.result.model`; string, required)
  - `modified_at` (`workers-ai-list-finetunes.response.200.result.modified_at`; string, required)
    - format: `date-time`
  - `name` (`workers-ai-list-finetunes.response.200.result.name`; string, required)
  - `description` (`workers-ai-list-finetunes.response.200.result.description`; string, optional)
- `success` (`workers-ai-list-finetunes.response.200.success`; boolean, required)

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

- `errors` (`workers-ai-list-finetunes.response.400.errors`; array of object, required)
  - `message` (`workers-ai-list-finetunes.response.400.errors.message`; string, required)
- `result` (`workers-ai-list-finetunes.response.400.result`; object, required)
- `success` (`workers-ai-list-finetunes.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai/finetunes/methods/list/index.md
