---
title: "Delete Field Extractor"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Field Extractor

Path: API Reference › Field Extractors

`DELETE /accounts/{account_id}/field_extractors/{extractor}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/field_extractors/{extractor}`

Deletes all custom extraction rules for an extractor type.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`deleteFieldExtractor.path.account_id`; string, required) — Cloudflare account ID.
  - minLength: `1` · example: `"123456"`
- `extractor` (`deleteFieldExtractor.path.extractor`; string, required) — Extractor type.
  - minLength: `1` · example: `"llm_prompts"`

## Code samples

### cf CLI

```cf
cf field-extractors delete <extractor>
```

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/field_extractors/$EXTRACTOR \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const fieldExtractor = await client.fieldExtractors.delete('llm_prompts', { account_id: '123456' });

console.log(fieldExtractor);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
field_extractor = client.field_extractors.delete(
    extractor="llm_prompts",
    account_id="123456",
)
print(field_extractor)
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
  fieldExtractor, err := client.FieldExtractors.Delete(
    context.TODO(),
    "llm_prompts",
    field_extractors.FieldExtractorDeleteParams{
      AccountID: cloudflare.F("123456"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", fieldExtractor)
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

Rules deleted successfully.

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
  "success": true
}
```

- `errors` (`deleteFieldExtractor.response.200.errors`; array of object, required)
  - `code` (`deleteFieldExtractor.response.200.errors.code`; number, required)
  - `message` (`deleteFieldExtractor.response.200.errors.message`; string, required)
  - `source` (`deleteFieldExtractor.response.200.errors.source`; object, optional) — Points to the offending input as a JSON Pointer into the request body.
    - example: `"/rules/0/fields/0/expression"`
    - `pointer` (`deleteFieldExtractor.response.200.errors.source.pointer`; string, required)
- `messages` (`deleteFieldExtractor.response.200.messages`; array of object, required) — Additional informational messages.
  - `code` (`deleteFieldExtractor.response.200.messages.code`; number, required)
  - `message` (`deleteFieldExtractor.response.200.messages.message`; string, required)
- `result` (`deleteFieldExtractor.response.200.result`; object, required, nullable) — Result is null.
- `success` (`deleteFieldExtractor.response.200.success`; boolean, required)
  - one of `true`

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

- `errors` (`deleteFieldExtractor.response.404.errors`; array of object, required)
  - `code` (`deleteFieldExtractor.response.404.errors.code`; number, required)
  - `message` (`deleteFieldExtractor.response.404.errors.message`; string, required)
  - `source` (`deleteFieldExtractor.response.404.errors.source`; object, optional) — Points to the offending input as a JSON Pointer into the request body.
    - example: `"/rules/0/fields/0/expression"`
    - `pointer` (`deleteFieldExtractor.response.404.errors.source.pointer`; string, required)
- `messages` (`deleteFieldExtractor.response.404.messages`; array of object, required) — Additional informational messages.
  - `code` (`deleteFieldExtractor.response.404.messages.code`; number, required)
  - `message` (`deleteFieldExtractor.response.404.messages.message`; string, required)
- `result` (`deleteFieldExtractor.response.404.result`; object, required, nullable) — Result is null.
- `success` (`deleteFieldExtractor.response.404.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/field-extractors/methods/delete/index.md
