---
title: "Create a proximity word validator"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a proximity word validator

Path: API Reference › Zero Trust › DLP › Validators › Proximity Words

`POST /accounts/{account_id}/dlp/validators/proximity_words`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/validators/proximity_words`

Creates a reusable list of weighted words that detection entries can attach to in order to
refine their matches. An account may own at most 100 validators across all kinds.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-validators-create-proximity-words-validator.path.account_id`; string, required)

## Request body

_Required._

Attributes of the new validator.

- `name` (`dlp-validators-create-proximity-words-validator.name`; string, required) — A name for this validator, at most 50 characters.
  - example: `"HIPAA context words"`
- `words` (`dlp-validators-create-proximity-words-validator.words`; array of object, required) — The words that raise confidence when found near a match, at most 100 per validator. Matching ignores case, so the list may not contain the same word twice with different capitalisation. Words are stored as sent. For example, a validator for medical record numbers might use `[{"word": "patient", "weight": "strong"}, {"word": "diagnosis", "weight": "moderate"}, {"word": "mrn", "weight": "weak"}]`.
  - `weight` (`dlp-validators-create-proximity-words-validator.words.weight`; string, required) — How much a word contributes to a match's confidence when it is found nearby. Separate from a profile's high/medium/low confidence threshold: this describes how telling the word is, not how confident the resulting match is.
    - one of `"strong"`, `"moderate"`, `"weak"`
  - `word` (`dlp-validators-create-proximity-words-validator.words.word`; string, required) — The word or phrase to look for. Must contain 1–128 characters and is matched case-insensitively.
    - example: `"social security number"`

## Example request

```json
{
  "name": "HIPAA context words",
  "words": [
    {
      "weight": "strong",
      "word": "social security number"
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf zero-trust dlp validators proximity-words create \
    --name <name> \
    --words <words>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/validators/proximity_words \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"HIPAA context words","words":[{"weight":"strong","word":"social security number"}]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const proximityWordValidator = await client.zeroTrust.dlp.validators.proximityWords.create({
  account_id: 'account_id',
  name: 'HIPAA context words',
  words: [{ weight: 'strong', word: 'social security number' }],
});

console.log(proximityWordValidator.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
proximity_word_validator = client.zero_trust.dlp.validators.proximity_words.create(
    account_id="account_id",
    name="HIPAA context words",
    words=[{
        "weight": "strong",
        "word": "social security number",
    }],
)
print(proximity_word_validator.id)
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
  proximityWordValidator, err := client.ZeroTrust.DLP.Validators.ProximityWords.New(context.TODO(), zero_trust.DLPValidatorProximityWordNewParams{
    AccountID: cloudflare.F("account_id"),
    Name: cloudflare.F("HIPAA context words"),
    Words: cloudflare.F([]zero_trust.WordParam{zero_trust.WordParam{
      Weight: cloudflare.F(zero_trust.WeightStrong),
      Word: cloudflare.F("social security number"),
    }}),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", proximityWordValidator.ID)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_dlp_proximity_validator" "example_zero_trust_dlp_proximity_validator" {
  account_id = "account_id"
  name = "HIPAA context words"
  words = [{
    weight = "strong"
    word = "social security number"
  }]
}

# Import an existing cloudflare_zero_trust_dlp_proximity_validator:
# terraform import cloudflare_zero_trust_dlp_proximity_validator.example '<account_id>/<validator_id>'
```

## Responses

### 200

Create proximity word validator response.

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
    ]
  }
}
```

- `errors` (`dlp-validators-create-proximity-words-validator.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-validators-create-proximity-words-validator.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-validators-create-proximity-words-validator.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-validators-create-proximity-words-validator.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-validators-create-proximity-words-validator.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-validators-create-proximity-words-validator.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-validators-create-proximity-words-validator.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-validators-create-proximity-words-validator.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-validators-create-proximity-words-validator.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-validators-create-proximity-words-validator.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-validators-create-proximity-words-validator.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-validators-create-proximity-words-validator.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-validators-create-proximity-words-validator.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-validators-create-proximity-words-validator.response.200.result`; object, optional) — A reusable list of weighted words. Attaching it to a detection entry raises the confidence of that entry's matches when one of the words appears nearby, and lowers it when none do.
  - `created_at` (`dlp-validators-create-proximity-words-validator.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `id` (`dlp-validators-create-proximity-words-validator.response.200.result.id`; string, required)
    - format: `uuid`
  - `name` (`dlp-validators-create-proximity-words-validator.response.200.result.name`; string, required) — A name for this validator, at most 50 characters.
    - example: `"HIPAA context words"`
  - `referenced_by` (`dlp-validators-create-proximity-words-validator.response.200.result.referenced_by`; object, required) — What currently uses a validator. Deleting a validator that is still in use returns `409`, so check this first. Read-only. A validator is attached or detached by updating the detection entry that uses it, not by writing this back.
    - `entries` (`dlp-validators-create-proximity-words-validator.response.200.result.referenced_by.entries`; array of object, required) — The detection entries using this validator, ordered by name.
      - `id` (`dlp-validators-create-proximity-words-validator.response.200.result.referenced_by.entries.id`; string, required)
        - format: `uuid`
      - `name` (`dlp-validators-create-proximity-words-validator.response.200.result.referenced_by.entries.name`; string, required)
        - example: `"US Social Security Number"`
      - `type` (`dlp-validators-create-proximity-words-validator.response.200.result.referenced_by.entries.type`; string, required) — The type of a detection entry.
        - one of `"custom"`, `"custom_prompt_topic"`, `"predefined"`, `"integration"`, `"exact_data"`, `"document_fingerprint"`, `"word_list"`
    - `entry_count` (`dlp-validators-create-proximity-words-validator.response.200.result.referenced_by.entry_count`; integer, required) — Number of detection entries this validator is attached to.
      - format: `int32` · minimum: `0` · example: `3`
  - `updated_at` (`dlp-validators-create-proximity-words-validator.response.200.result.updated_at`; string, required)
    - format: `date-time`
  - `words` (`dlp-validators-create-proximity-words-validator.response.200.result.words`; array of object, required) — The words that raise confidence when found near a match.
    - `weight` (`dlp-validators-create-proximity-words-validator.response.200.result.words.weight`; string, required) — How much a word contributes to a match's confidence when it is found nearby. Separate from a profile's high/medium/low confidence threshold: this describes how telling the word is, not how confident the resulting match is.
      - one of `"strong"`, `"moderate"`, `"weak"`
    - `word` (`dlp-validators-create-proximity-words-validator.response.200.result.words.word`; string, required) — The word or phrase to look for. Must contain 1–128 characters and is matched case-insensitively.
      - example: `"social security number"`

### 4XX

Create proximity word validator failure response.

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

- `errors` (`dlp-validators-create-proximity-words-validator.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-validators-create-proximity-words-validator.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-validators-create-proximity-words-validator.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-validators-create-proximity-words-validator.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/validators/proximity-words/methods/create/index.md
