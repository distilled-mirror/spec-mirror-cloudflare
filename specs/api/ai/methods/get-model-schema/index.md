---
title: "Get an AI model's input and output schemas"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get an AI model's input and output schemas

Path: API Reference › AI

`GET /accounts/{account_id}/ai/models/schema`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai/models/schema`

Retrieves the input and output JSON Schema definitions for an AI model. Use these definitions to determine the model-specific request fields and response format.

Accepted token permissions (at least one required): `Workers AI Metadata Read`, `AI Search Index Engine`, `Auto Rag Write Run Engine`, `Workers AI Write`, `Workers AI Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`workers-ai-get-model-schema.path.account_id`; string, required) — Cloudflare account ID used for this AI model request.
  - example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Query parameters

- `model` (`workers-ai-get-model-schema.query.model`; string, required) — AI model identifier, including its namespace and model name.
  - example: `"@cf/meta/llama-3.1-8b-instruct"`

## Code samples

### cf CLI

```cf
cf ai get-model-schema \
    --model <model>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai/models/schema \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "model=$MODEL"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const schema = await client.ai.models.schema.get({
  account_id: '023e105f4ecef8ad9ca31a8372d0c353',
  model: '@cf/meta/llama-3.1-8b-instruct',
});

console.log(schema.input);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
schema = client.ai.models.schema.get(
    account_id="023e105f4ecef8ad9ca31a8372d0c353",
    model="@cf/meta/llama-3.1-8b-instruct",
)
print(schema.input)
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
  schema, err := client.AI.Models.Schema.Get(context.TODO(), ai.ModelSchemaGetParams{
    AccountID: cloudflare.F("023e105f4ecef8ad9ca31a8372d0c353"),
    Model: cloudflare.F("@cf/meta/llama-3.1-8b-instruct"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", schema.Input)
}

```

## Responses

### 200

Model Schema

#### Example

```json
{
  "result": {
    "input": {
      "additionalProperties": true,
      "description": "JSON Schema definition for the model's input parameters",
      "type": "object"
    },
    "output": {
      "additionalProperties": true,
      "description": "JSON Schema definition for the model's output format",
      "type": "object"
    }
  },
  "success": true
}
```

- `result` (`workers-ai-get-model-schema.response.200.result`; object, required)
  - `input` (`workers-ai-get-model-schema.response.200.result.input`; object, required)
    - `additionalProperties` (`workers-ai-get-model-schema.response.200.result.input.additionalProperties`; boolean, required)
      - example: `true`
    - `description` (`workers-ai-get-model-schema.response.200.result.input.description`; string, required)
      - example: `"JSON Schema definition for the model's input parameters"`
    - `type` (`workers-ai-get-model-schema.response.200.result.input.type`; string, required)
      - example: `"object"`
  - `output` (`workers-ai-get-model-schema.response.200.result.output`; object, required)
    - `additionalProperties` (`workers-ai-get-model-schema.response.200.result.output.additionalProperties`; boolean, required)
      - example: `true`
    - `description` (`workers-ai-get-model-schema.response.200.result.output.description`; string, required)
      - example: `"JSON Schema definition for the model's output format"`
    - `type` (`workers-ai-get-model-schema.response.200.result.output.type`; string, required)
      - example: `"object"`
- `success` (`workers-ai-get-model-schema.response.200.success`; boolean, required)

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

- `errors` (`workers-ai-get-model-schema.response.400.errors`; array of object, required)
  - `message` (`workers-ai-get-model-schema.response.400.errors.message`; string, required)
  - `code` (`workers-ai-get-model-schema.response.400.errors.code`; number, optional)
- `result` (`workers-ai-get-model-schema.response.400.result`; object, required)
- `success` (`workers-ai-get-model-schema.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/ai/methods/get-model-schema/index.md
