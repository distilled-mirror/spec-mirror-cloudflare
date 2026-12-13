---
title: "Update entry"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update entry

Path: API Reference › Zero Trust › DLP › Entries

`PUT /accounts/{account_id}/dlp/entries/{entry_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/entries/{entry_id}`

Updates a DLP entry.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-entries-update-entry.path.account_id`; string, required)
- `entry_id` (`dlp-entries-update-entry.path.entry_id`; string, required)
  - format: `uuid`

## Request body

_Required._

Update to be applied to the entry.

- `enabled` (`dlp-entries-update-entry.enabled`; boolean, required)

And one of the following:

- `object`
  - `name` (`dlp-entries-update-entry.1.name`; string, required)
  - `pattern` (`dlp-entries-update-entry.1.pattern`; object, required)
    - `regex` (`dlp-entries-update-entry.1.pattern.regex`; string, required)
    - `validation` (`dlp-entries-update-entry.1.pattern.validation`; string, optional, deprecated)
      - one of `"luhn"`
  - `type` (`dlp-entries-update-entry.1.type`; string, required)
    - one of `"custom"`
  - `description` (`dlp-entries-update-entry.1.description`; string, optional, nullable)
  - `validator_ids` (`dlp-entries-update-entry.1.validator_ids`; array of string, optional) — Validators this entry should reference, by id, at most 10. Replaces the current set. Optional, unlike the rest of this body: omitting it leaves the current attachments alone, so a client that predates validators cannot detach them by accident. Send `[]` to detach.
    - format: `uuid`
- `object`
  - `type` (`dlp-entries-update-entry.2.type`; string, required)
    - one of `"predefined"`
- `object`
  - `type` (`dlp-entries-update-entry.3.type`; string, required)
    - one of `"integration"`

## Example request

```json
{
  "description": "string",
  "name": "string",
  "pattern": {
    "regex": "string",
    "validation": "luhn"
  },
  "type": "custom",
  "validator_ids": [
    "497f6eca-6276-4993-bfeb-53cbbbba6f08"
  ],
  "enabled": true
}
```

## Code samples

### cf CLI

```cf
cf zero-trust dlp entries update <entry-id> \
    --enabled
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/entries/$ENTRY_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"enabled":true}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const entry = await client.zeroTrust.dlp.entries.update('182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e', {
  account_id: 'account_id',
  name: 'name',
  pattern: { regex: 'regex' },
  type: 'custom',
});

console.log(entry);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
entry = client.zero_trust.dlp.entries.update(
    entry_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
    name="name",
    pattern={
        "regex": "regex"
    },
    type="custom",
)
print(entry)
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
  entry, err := client.ZeroTrust.DLP.Entries.Update(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    zero_trust.DLPEntryUpdateParams{
      AccountID: cloudflare.F("account_id"),
      Body: zero_trust.DLPEntryUpdateParamsBodyObject{
        Name: cloudflare.F("name"),
        Pattern: cloudflare.F(zero_trust.PatternParam{
          Regex: cloudflare.F("regex"),
        }),
        Type: cloudflare.F(zero_trust.DLPEntryUpdateParamsBodyObjectTypeCustom),
      },
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", entry)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_dlp_entry" "example_zero_trust_dlp_entry" {
  account_id = "account_id"
  enabled = true
  name = "name"
  pattern = {
    regex = "regex"
    validation = "luhn"
  }
  description = "description"
  profile_id = "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
  validator_ids = ["182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"]
}

# Import an existing cloudflare_zero_trust_dlp_entry:
# terraform import cloudflare_zero_trust_dlp_entry.example '<account_id>/<entry_id>'
```

## Responses

### 200

Update entry response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "created_at": "2019-08-24T14:15:22Z",
    "description": "string",
    "enabled": true,
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "name": "string",
    "pattern": {
      "regex": "string",
      "validation": "luhn"
    },
    "profile_id": "bfcb6779-b1f9-41fc-92d7-88f8bc1d12e8",
    "updated_at": "2019-08-24T14:15:22Z",
    "validator_ids": [
      "497f6eca-6276-4993-bfeb-53cbbbba6f08"
    ],
    "type": "custom"
  }
}
```

- `errors` (`dlp-entries-update-entry.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-entries-update-entry.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-entries-update-entry.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-entries-update-entry.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-entries-update-entry.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-entries-update-entry.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-entries-update-entry.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-entries-update-entry.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-entries-update-entry.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-entries-update-entry.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-entries-update-entry.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-entries-update-entry.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-entries-update-entry.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-entries-update-entry.response.200.result`; dlp\_Entry, optional)
  - every option has:
    - `id` (`<option>.id`; string, required)
      - format: `uuid`
    - `name` (`<option>.name`; string, required)
  - one of the following, each adding:
    - `Custom Entry` (`dlp-entries-update-entry.response.200.result.1`)
      - `created_at` (`dlp-entries-update-entry.response.200.result.1.created_at`; string, required)
        - format: `date-time`
      - `enabled` (`dlp-entries-update-entry.response.200.result.1.enabled`; boolean, required, deprecated)
      - `pattern` (`dlp-entries-update-entry.response.200.result.1.pattern`; object, required)
        - `regex` (`dlp-entries-update-entry.response.200.result.1.pattern.regex`; string, required)
        - `validation` (`dlp-entries-update-entry.response.200.result.1.pattern.validation`; string, optional, deprecated)
          - one of `"luhn"`
      - `updated_at` (`dlp-entries-update-entry.response.200.result.1.updated_at`; string, required)
        - format: `date-time`
      - `type` (`dlp-entries-update-entry.response.200.result.1.type`; string, required)
        - one of `"custom"`
      - `description` (`dlp-entries-update-entry.response.200.result.1.description`; string, optional, nullable)
      - `profile_id` (`dlp-entries-update-entry.response.200.result.1.profile_id`; string, optional, nullable, deprecated)
        - format: `uuid`
      - `validator_ids` (`dlp-entries-update-entry.response.200.result.1.validator_ids`; array of string, optional) — Validators this entry references, by id, at most 10. An empty list means the entry references none. Returned by the entry endpoints. Not returned on entries embedded in other responses, such as profiles.
        - format: `uuid`
    - `Custom Prompt Topic Entry` (`dlp-entries-update-entry.response.200.result.2`)
      - `created_at` (`dlp-entries-update-entry.response.200.result.2.created_at`; string, required)
        - format: `date-time`
      - `enabled` (`dlp-entries-update-entry.response.200.result.2.enabled`; boolean, required, deprecated)
      - `updated_at` (`dlp-entries-update-entry.response.200.result.2.updated_at`; string, required)
        - format: `date-time`
      - `type` (`dlp-entries-update-entry.response.200.result.2.type`; string, required)
        - one of `"custom_prompt_topic"`
      - `description` (`dlp-entries-update-entry.response.200.result.2.description`; string, optional, nullable) — The optional description of the custom prompt topic entry.
    - `Predefined Entry` (`dlp-entries-update-entry.response.200.result.3`)
      - `confidence` (`dlp-entries-update-entry.response.200.result.3.confidence`; object, required)
        - `ai_context_available` (`dlp-entries-update-entry.response.200.result.3.confidence.ai_context_available`; boolean, required) — Indicates whether this entry has AI remote service validation.
        - `available` (`dlp-entries-update-entry.response.200.result.3.confidence.available`; boolean, required) — Indicates whether this entry has any form of validation that is not an AI remote service.
      - `enabled` (`dlp-entries-update-entry.response.200.result.3.enabled`; boolean, required)
      - `type` (`dlp-entries-update-entry.response.200.result.3.type`; string, required)
        - one of `"predefined"`
      - `deprecated` (`dlp-entries-update-entry.response.200.result.3.deprecated`; boolean, optional) — Whether this entry is deprecated for new use. This is computed from the static catalog and emitted only when true.
      - `profile_id` (`dlp-entries-update-entry.response.200.result.3.profile_id`; string, optional, nullable, deprecated)
        - format: `uuid`
      - `variant` (`dlp-entries-update-entry.response.200.result.3.variant`; one of, optional)
        - one of the following:
          - `object`
            - `topic_type` (`dlp-entries-update-entry.response.200.result.3.variant.1.topic_type`; string, required)
              - one of `"Intent"`, `"Content"`
            - `type` (`dlp-entries-update-entry.response.200.result.3.variant.1.type`; string, required)
              - one of `"PromptTopic"`
            - `description` (`dlp-entries-update-entry.response.200.result.3.variant.1.description`; string, optional, nullable) — A customer-facing explanation of what this predefined AI prompt topic represents.
          - `object`
            - `type` (`dlp-entries-update-entry.response.200.result.3.variant.2.type`; string, required)
              - one of `"General"`
            - `description` (`dlp-entries-update-entry.response.200.result.3.variant.2.description`; string, optional, nullable) — A customer-facing explanation of what this predefined entry represents.
    - `Integration Entry` (`dlp-entries-update-entry.response.200.result.4`)
      - `created_at` (`dlp-entries-update-entry.response.200.result.4.created_at`; string, required)
        - format: `date-time`
      - `enabled` (`dlp-entries-update-entry.response.200.result.4.enabled`; boolean, required)
      - `updated_at` (`dlp-entries-update-entry.response.200.result.4.updated_at`; string, required)
        - format: `date-time`
      - `type` (`dlp-entries-update-entry.response.200.result.4.type`; string, required)
        - one of `"integration"`
      - `profile_id` (`dlp-entries-update-entry.response.200.result.4.profile_id`; string, optional, nullable)
        - format: `uuid`
    - `Exact Data Entry` (`dlp-entries-update-entry.response.200.result.5`)
      - `case_sensitive` (`dlp-entries-update-entry.response.200.result.5.case_sensitive`; boolean, required) — Only applies to custom word lists. Determines if the words should be matched in a case-sensitive manner Cannot be set to false if secret is true
      - `created_at` (`dlp-entries-update-entry.response.200.result.5.created_at`; string, required)
        - format: `date-time`
      - `enabled` (`dlp-entries-update-entry.response.200.result.5.enabled`; boolean, required)
      - `secret` (`dlp-entries-update-entry.response.200.result.5.secret`; boolean, required)
      - `updated_at` (`dlp-entries-update-entry.response.200.result.5.updated_at`; string, required)
        - format: `date-time`
      - `type` (`dlp-entries-update-entry.response.200.result.5.type`; string, required)
        - one of `"exact_data"`
      - `description` (`dlp-entries-update-entry.response.200.result.5.description`; string, optional, nullable) — The optional description of the exact data entry.
    - `Document Fingerprint Entry` (`dlp-entries-update-entry.response.200.result.6`)
      - `created_at` (`dlp-entries-update-entry.response.200.result.6.created_at`; string, required)
        - format: `date-time`
      - `enabled` (`dlp-entries-update-entry.response.200.result.6.enabled`; boolean, required)
      - `updated_at` (`dlp-entries-update-entry.response.200.result.6.updated_at`; string, required)
        - format: `date-time`
      - `type` (`dlp-entries-update-entry.response.200.result.6.type`; string, required)
        - one of `"document_fingerprint"`
      - `description` (`dlp-entries-update-entry.response.200.result.6.description`; string, optional, nullable) — The optional description of the document fingerprint entry.
    - `Word List Entry` (`dlp-entries-update-entry.response.200.result.7`)
      - `created_at` (`dlp-entries-update-entry.response.200.result.7.created_at`; string, required)
        - format: `date-time`
      - `enabled` (`dlp-entries-update-entry.response.200.result.7.enabled`; boolean, required)
      - `updated_at` (`dlp-entries-update-entry.response.200.result.7.updated_at`; string, required)
        - format: `date-time`
      - `word_list` (`dlp-entries-update-entry.response.200.result.7.word_list`; array of string, required)
      - `type` (`dlp-entries-update-entry.response.200.result.7.type`; string, required)
        - one of `"word_list"`
      - `profile_id` (`dlp-entries-update-entry.response.200.result.7.profile_id`; string, optional, nullable)
        - format: `uuid`

### 4XX

Update entry failure response.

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

- `errors` (`dlp-entries-update-entry.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-entries-update-entry.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-entries-update-entry.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-entries-update-entry.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/entries/methods/update/index.md
