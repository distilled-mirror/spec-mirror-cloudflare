---
title: "Create a new Finetune"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a new Finetune

Path: API Reference › AI › Finetunes

`POST /accounts/{account_id}/ai/finetunes`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai/finetunes`

Creates a new fine-tuning job for a Workers AI model using custom training data.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `Workers AI Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`workers-ai-create-finetune.path.account_id`; string, required)
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

- `model` (`workers-ai-create-finetune.model`; string, required)
- `name` (`workers-ai-create-finetune.name`; string, required)
- `description` (`workers-ai-create-finetune.description`; string, optional)
- `public` (`workers-ai-create-finetune.public`; boolean, optional)
  - default: `false`

## Example request

```json
{
  "description": "string",
  "model": "string",
  "name": "string",
  "public": false
}
```

## Code samples

### cf CLI

```cf
cf ai finetunes create \
    --model <model> \
    --name <name>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai/finetunes \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"model":"<model>","name":"<name>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const finetune = await client.ai.finetunes.create({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  model: 'model',
  name: 'name',
});

console.log(finetune.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
finetune = client.ai.finetunes.create(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    model="model",
    name="name",
)
print(finetune.id)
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
  finetune, err := client.AI.Finetunes.New(context.TODO(), ai.FinetuneNewParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Model: cloudflare.F("model"),
    Name: cloudflare.F("name"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", finetune.ID)
}

```

## Responses

### 200

Returns the created finetune.

#### Example

```json
{
  "result": {
    "created_at": "2019-08-24T14:15:22Z",
    "description": "string",
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "model": "string",
    "modified_at": "2019-08-24T14:15:22Z",
    "name": "string",
    "public": true
  },
  "success": true
}
```

- `result` (`workers-ai-create-finetune.response.200.result`; object, required)
  - `created_at` (`workers-ai-create-finetune.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `id` (`workers-ai-create-finetune.response.200.result.id`; string, required)
    - format: `uuid`
  - `model` (`workers-ai-create-finetune.response.200.result.model`; string, required)
  - `modified_at` (`workers-ai-create-finetune.response.200.result.modified_at`; string, required)
    - format: `date-time`
  - `name` (`workers-ai-create-finetune.response.200.result.name`; string, required)
  - `public` (`workers-ai-create-finetune.response.200.result.public`; boolean, required)
  - `description` (`workers-ai-create-finetune.response.200.result.description`; string, optional)
- `success` (`workers-ai-create-finetune.response.200.success`; boolean, required)

### 400

Finetune creation failed.

#### Example

```json
{
  "errors": [
    {}
  ],
  "success": true
}
```

- `errors` (`workers-ai-create-finetune.response.400.errors`; array of object, required)
- `success` (`workers-ai-create-finetune.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/ai/finetunes/methods/create/index.md
