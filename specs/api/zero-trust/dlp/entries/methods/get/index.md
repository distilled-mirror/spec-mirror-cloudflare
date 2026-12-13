---
title: "Get DLP Entry"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get DLP Entry

Path: API Reference › Zero Trust › DLP › Entries

`GET /accounts/{account_id}/dlp/entries/{entry_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/entries/{entry_id}`

Fetches a DLP entry by ID.

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-entries-get-dlp-entry.path.account_id`; string, required)
- `entry_id` (`dlp-entries-get-dlp-entry.path.entry_id`; string, required)
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf zero-trust dlp entries get <entry-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/entries/$ENTRY_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const entry = await client.zeroTrust.dlp.entries.get('182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e', {
  account_id: 'account_id',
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
entry = client.zero_trust.dlp.entries.get(
    entry_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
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
  entry, err := client.ZeroTrust.DLP.Entries.Get(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    zero_trust.DLPEntryGetParams{
      AccountID: cloudflare.F("account_id"),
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
resource "cloudflare_zero_trust_dlp_custom_entry" "example_zero_trust_dlp_custom_entry" {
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

# Import an existing cloudflare_zero_trust_dlp_custom_entry:
# terraform import cloudflare_zero_trust_dlp_custom_entry.example '<account_id>/<entry_id>'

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

resource "cloudflare_zero_trust_dlp_integration_entry" "example_zero_trust_dlp_integration_entry" {
  account_id = "account_id"
  enabled = true
  entry_id = "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
  profile_id = "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
}

# Import an existing cloudflare_zero_trust_dlp_integration_entry:
# terraform import cloudflare_zero_trust_dlp_integration_entry.example '<account_id>/<entry_id>'

resource "cloudflare_zero_trust_dlp_predefined_entry" "example_zero_trust_dlp_predefined_entry" {
  account_id = "account_id"
  enabled = true
  entry_id = "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
  profile_id = "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
}

# Import an existing cloudflare_zero_trust_dlp_predefined_entry:
# terraform import cloudflare_zero_trust_dlp_predefined_entry.example '<account_id>/<entry_id>'

data "cloudflare_zero_trust_dlp_custom_entry" "example_zero_trust_dlp_custom_entry" {
  account_id = "account_id"
  entry_id = "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
}

data "cloudflare_zero_trust_dlp_entry" "example_zero_trust_dlp_entry" {
  account_id = "account_id"
  entry_id = "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
}

data "cloudflare_zero_trust_dlp_integration_entry" "example_zero_trust_dlp_integration_entry" {
  account_id = "account_id"
  entry_id = "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
}

data "cloudflare_zero_trust_dlp_predefined_entry" "example_zero_trust_dlp_predefined_entry" {
  account_id = "account_id"
  entry_id = "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
}
```

## Responses

### 200

Get entry response.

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
    "type": "custom",
    "upload_status": "empty",
    "profiles": [
      {
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "name": "string"
      }
    ]
  }
}
```

- `errors` (`dlp-entries-get-dlp-entry.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-entries-get-dlp-entry.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-entries-get-dlp-entry.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-entries-get-dlp-entry.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-entries-get-dlp-entry.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-entries-get-dlp-entry.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-entries-get-dlp-entry.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-entries-get-dlp-entry.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-entries-get-dlp-entry.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-entries-get-dlp-entry.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-entries-get-dlp-entry.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-entries-get-dlp-entry.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-entries-get-dlp-entry.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-entries-get-dlp-entry.response.200.result`; dlp\_EntryWithSharedProfiles, optional)
  - `profiles` (`dlp-entries-get-dlp-entry.response.200.result.profiles`; array of object, required)
    - `id` (`dlp-entries-get-dlp-entry.response.200.result.profiles.id`; string, required)
      - format: `uuid`
    - `name` (`dlp-entries-get-dlp-entry.response.200.result.profiles.name`; string, required)
  - `upload_status` (`dlp-entries-get-dlp-entry.response.200.result.upload_status`; string, optional)
    - one of `"empty"`, `"uploading"`, `"pending"`, `"processing"`, `"failed"`, `"complete"`
  - every option also has:
    - `id` (`<option>.id`; string, required)
      - format: `uuid`
    - `name` (`<option>.name`; string, required)
  - and one of the following, each adding:
    - `Custom Entry` (`dlp-entries-get-dlp-entry.response.200.result.1`)
      - `created_at` (`dlp-entries-get-dlp-entry.response.200.result.1.created_at`; string, required)
        - format: `date-time`
      - `enabled` (`dlp-entries-get-dlp-entry.response.200.result.1.enabled`; boolean, required, deprecated)
      - `pattern` (`dlp-entries-get-dlp-entry.response.200.result.1.pattern`; object, required)
        - `regex` (`dlp-entries-get-dlp-entry.response.200.result.1.pattern.regex`; string, required)
        - `validation` (`dlp-entries-get-dlp-entry.response.200.result.1.pattern.validation`; string, optional, deprecated)
          - one of `"luhn"`
      - `updated_at` (`dlp-entries-get-dlp-entry.response.200.result.1.updated_at`; string, required)
        - format: `date-time`
      - `type` (`dlp-entries-get-dlp-entry.response.200.result.1.type`; string, required)
        - one of `"custom"`
      - `description` (`dlp-entries-get-dlp-entry.response.200.result.1.description`; string, optional, nullable)
      - `profile_id` (`dlp-entries-get-dlp-entry.response.200.result.1.profile_id`; string, optional, nullable, deprecated)
        - format: `uuid`
      - `validator_ids` (`dlp-entries-get-dlp-entry.response.200.result.1.validator_ids`; array of string, optional) — Validators this entry references, by id, at most 10. An empty list means the entry references none. Returned by the entry endpoints. Not returned on entries embedded in other responses, such as profiles.
        - format: `uuid`
    - `Custom Prompt Topic Entry` (`dlp-entries-get-dlp-entry.response.200.result.2`)
      - `created_at` (`dlp-entries-get-dlp-entry.response.200.result.2.created_at`; string, required)
        - format: `date-time`
      - `enabled` (`dlp-entries-get-dlp-entry.response.200.result.2.enabled`; boolean, required, deprecated)
      - `updated_at` (`dlp-entries-get-dlp-entry.response.200.result.2.updated_at`; string, required)
        - format: `date-time`
      - `type` (`dlp-entries-get-dlp-entry.response.200.result.2.type`; string, required)
        - one of `"custom_prompt_topic"`
      - `description` (`dlp-entries-get-dlp-entry.response.200.result.2.description`; string, optional, nullable) — The optional description of the custom prompt topic entry.
    - `Predefined Entry` (`dlp-entries-get-dlp-entry.response.200.result.3`)
      - `confidence` (`dlp-entries-get-dlp-entry.response.200.result.3.confidence`; object, required)
        - `ai_context_available` (`dlp-entries-get-dlp-entry.response.200.result.3.confidence.ai_context_available`; boolean, required) — Indicates whether this entry has AI remote service validation.
        - `available` (`dlp-entries-get-dlp-entry.response.200.result.3.confidence.available`; boolean, required) — Indicates whether this entry has any form of validation that is not an AI remote service.
      - `enabled` (`dlp-entries-get-dlp-entry.response.200.result.3.enabled`; boolean, required)
      - `type` (`dlp-entries-get-dlp-entry.response.200.result.3.type`; string, required)
        - one of `"predefined"`
      - `deprecated` (`dlp-entries-get-dlp-entry.response.200.result.3.deprecated`; boolean, optional) — Whether this entry is deprecated for new use. This is computed from the static catalog and emitted only when true.
      - `profile_id` (`dlp-entries-get-dlp-entry.response.200.result.3.profile_id`; string, optional, nullable, deprecated)
        - format: `uuid`
      - `variant` (`dlp-entries-get-dlp-entry.response.200.result.3.variant`; one of, optional)
        - one of the following:
          - `object`
            - `topic_type` (`dlp-entries-get-dlp-entry.response.200.result.3.variant.1.topic_type`; string, required)
              - one of `"Intent"`, `"Content"`
            - `type` (`dlp-entries-get-dlp-entry.response.200.result.3.variant.1.type`; string, required)
              - one of `"PromptTopic"`
            - `description` (`dlp-entries-get-dlp-entry.response.200.result.3.variant.1.description`; string, optional, nullable) — A customer-facing explanation of what this predefined AI prompt topic represents.
          - `object`
            - `type` (`dlp-entries-get-dlp-entry.response.200.result.3.variant.2.type`; string, required)
              - one of `"General"`
            - `description` (`dlp-entries-get-dlp-entry.response.200.result.3.variant.2.description`; string, optional, nullable) — A customer-facing explanation of what this predefined entry represents.
    - `Integration Entry` (`dlp-entries-get-dlp-entry.response.200.result.4`)
      - `created_at` (`dlp-entries-get-dlp-entry.response.200.result.4.created_at`; string, required)
        - format: `date-time`
      - `enabled` (`dlp-entries-get-dlp-entry.response.200.result.4.enabled`; boolean, required)
      - `updated_at` (`dlp-entries-get-dlp-entry.response.200.result.4.updated_at`; string, required)
        - format: `date-time`
      - `type` (`dlp-entries-get-dlp-entry.response.200.result.4.type`; string, required)
        - one of `"integration"`
      - `profile_id` (`dlp-entries-get-dlp-entry.response.200.result.4.profile_id`; string, optional, nullable)
        - format: `uuid`
    - `Exact Data Entry` (`dlp-entries-get-dlp-entry.response.200.result.5`)
      - `case_sensitive` (`dlp-entries-get-dlp-entry.response.200.result.5.case_sensitive`; boolean, required) — Only applies to custom word lists. Determines if the words should be matched in a case-sensitive manner Cannot be set to false if secret is true
      - `created_at` (`dlp-entries-get-dlp-entry.response.200.result.5.created_at`; string, required)
        - format: `date-time`
      - `enabled` (`dlp-entries-get-dlp-entry.response.200.result.5.enabled`; boolean, required)
      - `secret` (`dlp-entries-get-dlp-entry.response.200.result.5.secret`; boolean, required)
      - `updated_at` (`dlp-entries-get-dlp-entry.response.200.result.5.updated_at`; string, required)
        - format: `date-time`
      - `type` (`dlp-entries-get-dlp-entry.response.200.result.5.type`; string, required)
        - one of `"exact_data"`
      - `description` (`dlp-entries-get-dlp-entry.response.200.result.5.description`; string, optional, nullable) — The optional description of the exact data entry.
    - `Document Fingerprint Entry` (`dlp-entries-get-dlp-entry.response.200.result.6`)
      - `created_at` (`dlp-entries-get-dlp-entry.response.200.result.6.created_at`; string, required)
        - format: `date-time`
      - `enabled` (`dlp-entries-get-dlp-entry.response.200.result.6.enabled`; boolean, required)
      - `updated_at` (`dlp-entries-get-dlp-entry.response.200.result.6.updated_at`; string, required)
        - format: `date-time`
      - `type` (`dlp-entries-get-dlp-entry.response.200.result.6.type`; string, required)
        - one of `"document_fingerprint"`
      - `description` (`dlp-entries-get-dlp-entry.response.200.result.6.description`; string, optional, nullable) — The optional description of the document fingerprint entry.
    - `Word List Entry` (`dlp-entries-get-dlp-entry.response.200.result.7`)
      - `created_at` (`dlp-entries-get-dlp-entry.response.200.result.7.created_at`; string, required)
        - format: `date-time`
      - `enabled` (`dlp-entries-get-dlp-entry.response.200.result.7.enabled`; boolean, required)
      - `updated_at` (`dlp-entries-get-dlp-entry.response.200.result.7.updated_at`; string, required)
        - format: `date-time`
      - `word_list` (`dlp-entries-get-dlp-entry.response.200.result.7.word_list`; array of string, required)
      - `type` (`dlp-entries-get-dlp-entry.response.200.result.7.type`; string, required)
        - one of `"word_list"`
      - `profile_id` (`dlp-entries-get-dlp-entry.response.200.result.7.profile_id`; string, optional, nullable)
        - format: `uuid`

### 4XX

Get entry failure response.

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

- `errors` (`dlp-entries-get-dlp-entry.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-entries-get-dlp-entry.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-entries-get-dlp-entry.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-entries-get-dlp-entry.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/entries/methods/get/index.md
