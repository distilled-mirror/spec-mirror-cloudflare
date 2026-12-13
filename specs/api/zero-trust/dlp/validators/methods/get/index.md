---
title: "Get a validator"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a validator

Path: API Reference › Zero Trust › DLP › Validators

`GET /accounts/{account_id}/dlp/validators/{validator_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/validators/{validator_id}`

Fetches a validator of any kind by ID.

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-validators-get-validator.path.account_id`; string, required)
- `validator_id` (`dlp-validators-get-validator.path.validator_id`; string, required)
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf zero-trust dlp validators get <validator-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/validators/$VALIDATOR_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const validator = await client.zeroTrust.dlp.validators.get(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: 'account_id' },
);

console.log(validator);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
validator = client.zero_trust.dlp.validators.get(
    validator_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
)
print(validator)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  validator, err := client.ZeroTrust.DLP.Validators.Get(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    zero_trust.DLPValidatorGetParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", validator)
}

```

## Responses

### 200

Get validator response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created_at": "2019-08-24T14:15:22Z",
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "name": "HIPAA context words",
    "referenced_by": {
      "entries": [
        {
          "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
          "name": "US Social Security Number",
          "type": "custom"
        }
      ],
      "entry_count": 3
    },
    "updated_at": "2019-08-24T14:15:22Z",
    "words": [
      {
        "weight": "strong",
        "word": "social security number"
      }
    ],
    "kind": "proximity_words"
  }
}
```

- `errors` (`dlp-validators-get-validator.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-validators-get-validator.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-validators-get-validator.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-validators-get-validator.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-validators-get-validator.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-validators-get-validator.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-validators-get-validator.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-validators-get-validator.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-validators-get-validator.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-validators-get-validator.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-validators-get-validator.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-validators-get-validator.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-validators-get-validator.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-validators-get-validator.response.200.result`; dlp\_Validator, optional) — Reusable logic that a detection entry can attach to in order to refine its matches. The `kind` field determines the rest of the body.
  - every option has:
    - `created_at` (`<option>.created_at`; string, required)
      - format: `date-time`
    - `id` (`<option>.id`; string, required)
      - format: `uuid`
    - `referenced_by` (`<option>.referenced_by`; object, required) — What currently uses a validator. Deleting a validator that is still in use returns `409`, so check this first. Read-only. A validator is attached or detached by updating the detection entry that uses it, not by writing this back.
      - `entries` (`<option>.referenced_by.entries`; array of object, required) — The detection entries using this validator, ordered by name.
        - `id` (`<option>.referenced_by.entries.id`; string, required)
          - format: `uuid`
        - `name` (`<option>.referenced_by.entries.name`; string, required)
          - example: `"US Social Security Number"`
        - `type` (`<option>.referenced_by.entries.type`; string, required) — The type of a detection entry.
          - one of `"custom"`, `"custom_prompt_topic"`, `"predefined"`, `"integration"`, `"exact_data"`, `"document_fingerprint"`, `"word_list"`
      - `entry_count` (`<option>.referenced_by.entry_count`; integer, required) — Number of detection entries this validator is attached to.
        - format: `int32` · minimum: `0` · example: `3`
    - `updated_at` (`<option>.updated_at`; string, required)
      - format: `date-time`
  - one of the following, each adding:
    - `Proximity Word Validator` (`dlp-validators-get-validator.response.200.result.1`)
      - `name` (`dlp-validators-get-validator.response.200.result.1.name`; string, required) — A name for this validator, at most 50 characters.
        - example: `"HIPAA context words"`
      - `words` (`dlp-validators-get-validator.response.200.result.1.words`; array of object, required) — The words that raise confidence when found near a match.
        - `weight` (`dlp-validators-get-validator.response.200.result.1.words.weight`; string, required) — How much a word contributes to a match's confidence when it is found nearby. Separate from a profile's high/medium/low confidence threshold: this describes how telling the word is, not how confident the resulting match is.
          - one of `"strong"`, `"moderate"`, `"weak"`
        - `word` (`dlp-validators-get-validator.response.200.result.1.words.word`; string, required) — The word or phrase to look for. Must contain 1–128 characters and is matched case-insensitively.
          - example: `"social security number"`
      - `kind` (`dlp-validators-get-validator.response.200.result.1.kind`; string, required)
        - one of `"proximity_words"`
    - `Worker Validator` (`dlp-validators-get-validator.response.200.result.2`)
      - `name` (`dlp-validators-get-validator.response.200.result.2.name`; string, required) — A name for this validator, at most 50 characters.
        - example: `"Invoice Validator"`
      - `script_tag` (`dlp-validators-get-validator.response.200.result.2.script_tag`; string, required) — The public script tag of the customer's Worker that scores matches.
        - example: `"0123456789abcdef0123456789abcdef"`
      - `kind` (`dlp-validators-get-validator.response.200.result.2.kind`; string, required)
        - one of `"worker"`
      - `default` (`dlp-validators-get-validator.response.200.result.2.default`; one of, optional)
        - one of the following:
          - `number`
          - `string`: one of `"veto"`

### 4XX

Get validator failure response.

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`dlp-validators-get-validator.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-validators-get-validator.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-validators-get-validator.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-validators-get-validator.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/validators/methods/get/index.md
