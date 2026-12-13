---
title: "List proximity word validators"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List proximity word validators

Path: API Reference › Zero Trust › DLP › Validators › Proximity Words

`GET /accounts/{account_id}/dlp/validators/proximity_words`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/validators/proximity_words`

Lists the `proximity_words` validators configured for the account.

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-validators-list-proximity-words-validators.path.account_id`; string, required)

## Code samples

### cf CLI

```cf
cf zero-trust dlp validators proximity-words list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/validators/proximity_words \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const proximityWordValidator of client.zeroTrust.dlp.validators.proximityWords.list({
  account_id: 'account_id',
})) {
  console.log(proximityWordValidator.id);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.zero_trust.dlp.validators.proximity_words.list(
    account_id="account_id",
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
  "github.com/cloudflare/cloudflare-go/option"
  "github.com/cloudflare/cloudflare-go/zero_trust"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  page, err := client.ZeroTrust.DLP.Validators.ProximityWords.List(context.TODO(), zero_trust.DLPValidatorProximityWordListParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
}

```

### Terraform

```terraform
data "cloudflare_zero_trust_dlp_proximity_validators" "example_zero_trust_dlp_proximity_validators" {
  account_id = "account_id"
}
```

## Responses

### 200

List proximity word validators response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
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
  ]
}
```

- `errors` (`dlp-validators-list-proximity-words-validators.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-validators-list-proximity-words-validators.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-validators-list-proximity-words-validators.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-validators-list-proximity-words-validators.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-validators-list-proximity-words-validators.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-validators-list-proximity-words-validators.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-validators-list-proximity-words-validators.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-validators-list-proximity-words-validators.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-validators-list-proximity-words-validators.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-validators-list-proximity-words-validators.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-validators-list-proximity-words-validators.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-validators-list-proximity-words-validators.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-validators-list-proximity-words-validators.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-validators-list-proximity-words-validators.response.200.result`; array of object, optional)
  - `created_at` (`dlp-validators-list-proximity-words-validators.response.200.result.created_at`; string, required)
    - format: `date-time`
  - `id` (`dlp-validators-list-proximity-words-validators.response.200.result.id`; string, required)
    - format: `uuid`
  - `name` (`dlp-validators-list-proximity-words-validators.response.200.result.name`; string, required) — A name for this validator, at most 50 characters.
    - example: `"HIPAA context words"`
  - `referenced_by` (`dlp-validators-list-proximity-words-validators.response.200.result.referenced_by`; object, required) — What currently uses a validator. Deleting a validator that is still in use returns `409`, so check this first. Read-only. A validator is attached or detached by updating the detection entry that uses it, not by writing this back.
    - `entries` (`dlp-validators-list-proximity-words-validators.response.200.result.referenced_by.entries`; array of object, required) — The detection entries using this validator, ordered by name.
      - `id` (`dlp-validators-list-proximity-words-validators.response.200.result.referenced_by.entries.id`; string, required)
        - format: `uuid`
      - `name` (`dlp-validators-list-proximity-words-validators.response.200.result.referenced_by.entries.name`; string, required)
        - example: `"US Social Security Number"`
      - `type` (`dlp-validators-list-proximity-words-validators.response.200.result.referenced_by.entries.type`; string, required) — The type of a detection entry.
        - one of `"custom"`, `"custom_prompt_topic"`, `"predefined"`, `"integration"`, `"exact_data"`, `"document_fingerprint"`, `"word_list"`
    - `entry_count` (`dlp-validators-list-proximity-words-validators.response.200.result.referenced_by.entry_count`; integer, required) — Number of detection entries this validator is attached to.
      - format: `int32` · minimum: `0` · example: `3`
  - `updated_at` (`dlp-validators-list-proximity-words-validators.response.200.result.updated_at`; string, required)
    - format: `date-time`
  - `words` (`dlp-validators-list-proximity-words-validators.response.200.result.words`; array of object, required) — The words that raise confidence when found near a match.
    - `weight` (`dlp-validators-list-proximity-words-validators.response.200.result.words.weight`; string, required) — How much a word contributes to a match's confidence when it is found nearby. Separate from a profile's high/medium/low confidence threshold: this describes how telling the word is, not how confident the resulting match is.
      - one of `"strong"`, `"moderate"`, `"weak"`
    - `word` (`dlp-validators-list-proximity-words-validators.response.200.result.words.word`; string, required) — The word or phrase to look for. Must contain 1–128 characters and is matched case-insensitively.
      - example: `"social security number"`

### 4XX

List proximity word validators failure response.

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

- `errors` (`dlp-validators-list-proximity-words-validators.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-validators-list-proximity-words-validators.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-validators-list-proximity-words-validators.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-validators-list-proximity-words-validators.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/validators/proximity-words/methods/list/index.md
