---
title: "Get Field Extractor"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Field Extractor

Path: API Reference › Field Extractors

`GET /accounts/{account_id}/field_extractors/{extractor}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/field_extractors/{extractor}`

Retrieves the custom extraction rules configured for a given extractor type.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`getFieldExtractor.path.account_id`; string, required) — Cloudflare account ID.
  - minLength: `1` · example: `"123456"`
- `extractor` (`getFieldExtractor.path.extractor`; string, required) — Extractor type.
  - minLength: `1` · example: `"llm_prompts"`

## Code samples

### cf CLI

```cf
cf field-extractors get <extractor>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/field_extractors/$EXTRACTOR \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const fieldExtractor = await client.fieldExtractors.get('llm_prompts', { account_id: '123456' });

console.log(fieldExtractor.extractor);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
field_extractor = client.field_extractors.get(
    extractor="llm_prompts",
    account_id="123456",
)
print(field_extractor.extractor)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/field_extractors"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  fieldExtractor, err := client.FieldExtractors.Get(
    context.TODO(),
    "llm_prompts",
    field_extractors.FieldExtractorGetParams{
      AccountID: cloudflare.F("123456"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", fieldExtractor.Extractor)
}

```

### Terraform

```terraform
resource "cloudflare_field_extractor" "example_field_extractor" {
  account_id = "123456"
  extractor = "llm_prompts"
  rules = [{
    fields = [{
      expression = "x"
      name = "x"
    }]
    ref = "x"
    description = "description"
  }]
}

# Import an existing cloudflare_field_extractor:
# terraform import cloudflare_field_extractor.example '<account_id>/<extractor>'

data "cloudflare_field_extractor" "example_field_extractor" {
  account_id = "123456"
  extractor = "llm_prompts"
}
```

## Responses

### 200

Custom extraction rules for this extractor type.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string",
      "source": "/rules/0/fields/0/expression"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {
    "extractor": "llm_prompts",
    "rules": [
      {
        "description": "string",
        "fields": [
          {
            "expression": "filter(http.request.body.json.strings.values, http.request.body.json.strings.pointers[*] matches \"^/messages/\\\\d+/content$\")",
            "name": "prompt"
          }
        ],
        "ref": "openai-chat"
      }
    ]
  },
  "success": true
}
```

- `errors` (`getFieldExtractor.response.200.errors`; array of object, required)
  - `code` (`getFieldExtractor.response.200.errors.code`; number, required)
  - `message` (`getFieldExtractor.response.200.errors.message`; string, required)
  - `source` (`getFieldExtractor.response.200.errors.source`; object, optional) — Points to the offending input as a JSON Pointer into the request body.
    - example: `"/rules/0/fields/0/expression"`
    - `pointer` (`getFieldExtractor.response.200.errors.source.pointer`; string, required)
- `messages` (`getFieldExtractor.response.200.messages`; array of object, required) — Additional informational messages.
  - `code` (`getFieldExtractor.response.200.messages.code`; number, required)
  - `message` (`getFieldExtractor.response.200.messages.message`; string, required)
- `result` (`getFieldExtractor.response.200.result`; object, required)
  - `extractor` (`getFieldExtractor.response.200.result.extractor`; string, required) — Extractor type.
    - example: `"llm_prompts"`
  - `rules` (`getFieldExtractor.response.200.result.rules`; array of object, required)
    - `fields` (`getFieldExtractor.response.200.result.rules.fields`; array of object, required)
      - `expression` (`getFieldExtractor.response.200.result.rules.fields.expression`; string, required) — Wirefilter value expression.
        - example: `"filter(http.request.body.json.strings.values, http.request.body.json.strings.pointers[*] matches \"^/messages/\\\\d+/content$\")"`
      - `name` (`getFieldExtractor.response.200.result.rules.fields.name`; string, required) — Field name.
        - example: `"prompt"`
    - `ref` (`getFieldExtractor.response.200.result.rules.ref`; string, required) — Stable rule identifier.
      - example: `"openai-chat"`
    - `description` (`getFieldExtractor.response.200.result.rules.description`; string, optional) — Human-readable rule description.
- `success` (`getFieldExtractor.response.200.success`; boolean, required)
  - one of `true`

### 404

Unknown extractor type or no rules configured.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string",
      "source": "/rules/0/fields/0/expression"
    }
  ],
  "messages": [
    {
      "code": 0,
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`getFieldExtractor.response.404.errors`; array of object, required)
  - `code` (`getFieldExtractor.response.404.errors.code`; number, required)
  - `message` (`getFieldExtractor.response.404.errors.message`; string, required)
  - `source` (`getFieldExtractor.response.404.errors.source`; object, optional) — Points to the offending input as a JSON Pointer into the request body.
    - example: `"/rules/0/fields/0/expression"`
    - `pointer` (`getFieldExtractor.response.404.errors.source.pointer`; string, required)
- `messages` (`getFieldExtractor.response.404.messages`; array of object, required) — Additional informational messages.
  - `code` (`getFieldExtractor.response.404.messages.code`; number, required)
  - `message` (`getFieldExtractor.response.404.messages.message`; string, required)
- `result` (`getFieldExtractor.response.404.result`; object, required, nullable) — Result is null.
- `success` (`getFieldExtractor.response.404.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/field-extractors/methods/get/index.md
