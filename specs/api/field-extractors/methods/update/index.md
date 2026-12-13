---
title: "Update Field Extractor"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Field Extractor

Path: API Reference › Field Extractors

`PUT /accounts/{account_id}/field_extractors/{extractor}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/field_extractors/{extractor}`

Replaces all custom extraction rules for an extractor type. Omitted rules are deleted.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`updateFieldExtractor.path.account_id`; string, required) — Cloudflare account ID.
  - minLength: `1` · example: `"123456"`
- `extractor` (`updateFieldExtractor.path.extractor`; string, required) — Extractor type.
  - minLength: `1` · example: `"llm_prompts"`

## Request body

Desired-state replacement of all rules for this extractor type.

- `rules` (`updateFieldExtractor.rules`; array of object, required)
  - `fields` (`updateFieldExtractor.rules.fields`; array of object, required)
    - `expression` (`updateFieldExtractor.rules.fields.expression`; string, required)
      - maxLength: `4096` · minLength: `1`
    - `name` (`updateFieldExtractor.rules.fields.name`; string, required)
      - minLength: `1`
  - `ref` (`updateFieldExtractor.rules.ref`; string, required)
    - maxLength: `64` · minLength: `1` · pattern: `^[a-zA-Z0-9_-]+$`
  - `description` (`updateFieldExtractor.rules.description`; string, optional)
    - maxLength: `4096`

## Example request

```json
{
  "rules": [
    {
      "description": "string",
      "fields": [
        {
          "expression": "string",
          "name": "string"
        }
      ],
      "ref": "string"
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf field-extractors update <extractor> \
    --rules <rules>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/field_extractors/$EXTRACTOR \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"rules":[{"fields":[{"expression":"<expression>","name":"<name>"}],"ref":"<ref>"}]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const fieldExtractor = await client.fieldExtractors.update('llm_prompts', {
  account_id: '123456',
  rules: [{ fields: [{ expression: 'x', name: 'x' }], ref: 'x' }],
});

console.log(fieldExtractor.extractor);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
field_extractor = client.field_extractors.update(
    extractor="llm_prompts",
    account_id="123456",
    rules=[{
        "fields": [{
            "expression": "x",
            "name": "x",
        }],
        "ref": "x",
    }],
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
  fieldExtractor, err := client.FieldExtractors.Update(
    context.TODO(),
    "llm_prompts",
    field_extractors.FieldExtractorUpdateParams{
      AccountID: cloudflare.F("123456"),
      Rules: cloudflare.F([]field_extractors.FieldExtractorUpdateParamsRule{field_extractors.FieldExtractorUpdateParamsRule{
        Fields: cloudflare.F([]field_extractors.FieldExtractorUpdateParamsRulesField{field_extractors.FieldExtractorUpdateParamsRulesField{
          Expression: cloudflare.F("x"),
          Name: cloudflare.F("x"),
        }}),
        Ref: cloudflare.F("x"),
      }}),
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
```

## Responses

### 200

Rules replaced successfully.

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

- `errors` (`updateFieldExtractor.response.200.errors`; array of object, required)
  - `code` (`updateFieldExtractor.response.200.errors.code`; number, required)
  - `message` (`updateFieldExtractor.response.200.errors.message`; string, required)
  - `source` (`updateFieldExtractor.response.200.errors.source`; object, optional) — Points to the offending input as a JSON Pointer into the request body.
    - example: `"/rules/0/fields/0/expression"`
    - `pointer` (`updateFieldExtractor.response.200.errors.source.pointer`; string, required)
- `messages` (`updateFieldExtractor.response.200.messages`; array of object, required) — Additional informational messages.
  - `code` (`updateFieldExtractor.response.200.messages.code`; number, required)
  - `message` (`updateFieldExtractor.response.200.messages.message`; string, required)
- `result` (`updateFieldExtractor.response.200.result`; object, required)
  - `extractor` (`updateFieldExtractor.response.200.result.extractor`; string, required) — Extractor type.
    - example: `"llm_prompts"`
  - `rules` (`updateFieldExtractor.response.200.result.rules`; array of object, required)
    - `fields` (`updateFieldExtractor.response.200.result.rules.fields`; array of object, required)
      - `expression` (`updateFieldExtractor.response.200.result.rules.fields.expression`; string, required) — Wirefilter value expression.
        - example: `"filter(http.request.body.json.strings.values, http.request.body.json.strings.pointers[*] matches \"^/messages/\\\\d+/content$\")"`
      - `name` (`updateFieldExtractor.response.200.result.rules.fields.name`; string, required) — Field name.
        - example: `"prompt"`
    - `ref` (`updateFieldExtractor.response.200.result.rules.ref`; string, required) — Stable rule identifier.
      - example: `"openai-chat"`
    - `description` (`updateFieldExtractor.response.200.result.rules.description`; string, optional) — Human-readable rule description.
- `success` (`updateFieldExtractor.response.200.success`; boolean, required)
  - one of `true`

### 400

Validation error.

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

- `errors` (`updateFieldExtractor.response.400.errors`; array of object, required)
  - `code` (`updateFieldExtractor.response.400.errors.code`; number, required)
  - `message` (`updateFieldExtractor.response.400.errors.message`; string, required)
  - `source` (`updateFieldExtractor.response.400.errors.source`; object, optional) — Points to the offending input as a JSON Pointer into the request body.
    - example: `"/rules/0/fields/0/expression"`
    - `pointer` (`updateFieldExtractor.response.400.errors.source.pointer`; string, required)
- `messages` (`updateFieldExtractor.response.400.messages`; array of object, required) — Additional informational messages.
  - `code` (`updateFieldExtractor.response.400.messages.code`; number, required)
  - `message` (`updateFieldExtractor.response.400.messages.message`; string, required)
- `result` (`updateFieldExtractor.response.400.result`; object, required, nullable) — Result is null.
- `success` (`updateFieldExtractor.response.400.success`; boolean, required)
  - one of `false`

### 404

Unknown extractor type.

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

- `errors` (`updateFieldExtractor.response.404.errors`; array of object, required)
  - `code` (`updateFieldExtractor.response.404.errors.code`; number, required)
  - `message` (`updateFieldExtractor.response.404.errors.message`; string, required)
  - `source` (`updateFieldExtractor.response.404.errors.source`; object, optional) — Points to the offending input as a JSON Pointer into the request body.
    - example: `"/rules/0/fields/0/expression"`
    - `pointer` (`updateFieldExtractor.response.404.errors.source.pointer`; string, required)
- `messages` (`updateFieldExtractor.response.404.messages`; array of object, required) — Additional informational messages.
  - `code` (`updateFieldExtractor.response.404.messages.code`; number, required)
  - `message` (`updateFieldExtractor.response.404.messages.message`; string, required)
- `result` (`updateFieldExtractor.response.404.result`; object, required, nullable) — Result is null.
- `success` (`updateFieldExtractor.response.404.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/field-extractors/methods/update/index.md
