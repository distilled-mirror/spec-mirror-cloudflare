---
title: "Update custom profile"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update custom profile

Path: API Reference › Zero Trust › DLP › Profiles › Custom

`PUT /accounts/{account_id}/dlp/profiles/custom/{profile_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/profiles/custom/{profile_id}`

Updates a DLP custom profile.

Accepted token permissions (at least one required): `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-profiles-update-custom-profile.path.account_id`; string, required)
- `profile_id` (`dlp-profiles-update-custom-profile.path.profile_id`; string, required)
  - format: `uuid`

## Request body

_Required._

The updated parameters for the profile.

- `name` (`dlp-profiles-update-custom-profile.name`; string, required)
- `ai_context_enabled` (`dlp-profiles-update-custom-profile.ai_context_enabled`; boolean, optional)
  - default: `false`
- `allowed_match_count` (`dlp-profiles-update-custom-profile.allowed_match_count`; integer, optional, nullable)
  - format: `int32`
- `confidence_threshold` (`dlp-profiles-update-custom-profile.confidence_threshold`; string, optional, nullable)
  - default: `"low"`
- `context_awareness` (`dlp-profiles-update-custom-profile.context_awareness`; object, optional, deprecated) — Scan the context of predefined entries to only return matches surrounded by keywords.
  - `enabled` (`dlp-profiles-update-custom-profile.context_awareness.enabled`; boolean, required) — If true, scan the context of predefined entries to only return matches surrounded by keywords.
  - `skip` (`dlp-profiles-update-custom-profile.context_awareness.skip`; object, required) — Content types to exclude from context analysis and return all matches.
    - `files` (`dlp-profiles-update-custom-profile.context_awareness.skip.files`; boolean, required) — If the content type is a file, skip context analysis and return all matches.
- `data_classes` (`dlp-profiles-update-custom-profile.data_classes`; array of string, optional, nullable) — Data class IDs to associate with the profile. If omitted, existing associations are unchanged.
  - format: `uuid`
- `data_tags` (`dlp-profiles-update-custom-profile.data_tags`; array of string, optional, nullable) — Data tag IDs to associate with the profile. If omitted, existing associations are unchanged.
  - format: `uuid`
- `description` (`dlp-profiles-update-custom-profile.description`; string, optional, nullable) — The description of the profile.
- `entries` (`dlp-profiles-update-custom-profile.entries`; array of dlp\_ProfileEntryUpdate, optional, nullable, deprecated) — Custom entries from this profile. If this field is omitted, entries owned by this profile will not be changed.
  - every option has:
    - `enabled` (`<option>.enabled`; boolean, required)
    - `name` (`<option>.name`; string, required)
    - `pattern` (`<option>.pattern`; object, required)
      - `regex` (`<option>.pattern.regex`; string, required)
      - `validation` (`<option>.pattern.validation`; string, optional, deprecated)
        - one of `"luhn"`
    - `description` (`<option>.description`; string, optional, nullable)
  - one of the following, each adding:
    - `dlp_NewCustomEntryWithId`
      - `entry_id` (`dlp_NewCustomEntryWithId.entry_id`; string, required)
        - format: `uuid`
    - `dlp_NewCustomEntry`
- `ocr_enabled` (`dlp-profiles-update-custom-profile.ocr_enabled`; boolean, optional)
  - default: `false`
- `sensitivity_levels` (`dlp-profiles-update-custom-profile.sensitivity_levels`; array of object, optional, nullable) — Sensitivity levels to associate with the profile. If omitted, existing associations are unchanged.
  - `group_id` (`dlp-profiles-update-custom-profile.sensitivity_levels.group_id`; string, required)
    - format: `uuid`
  - `level_id` (`dlp-profiles-update-custom-profile.sensitivity_levels.level_id`; string, required)
    - format: `uuid`
- `shared_entries` (`dlp-profiles-update-custom-profile.shared_entries`; array of object, optional) — Other entries, e.g. predefined or integration.
  - `enabled` (`dlp-profiles-update-custom-profile.shared_entries.enabled`; boolean, required)
  - `entry_id` (`dlp-profiles-update-custom-profile.shared_entries.entry_id`; string, required)
    - format: `uuid`

## Example request

```json
{
  "ai_context_enabled": false,
  "allowed_match_count": 0,
  "confidence_threshold": "low",
  "context_awareness": {
    "enabled": true,
    "skip": {
      "files": true
    }
  },
  "data_classes": [
    "497f6eca-6276-4993-bfeb-53cbbbba6f08"
  ],
  "data_tags": [
    "497f6eca-6276-4993-bfeb-53cbbbba6f08"
  ],
  "description": "string",
  "entries": [
    {
      "description": "string",
      "enabled": true,
      "name": "string",
      "pattern": {
        "regex": "string",
        "validation": "luhn"
      },
      "entry_id": "31513983-613b-4481-b270-ae929f358bae"
    }
  ],
  "name": "string",
  "ocr_enabled": false,
  "sensitivity_levels": [
    {
      "group_id": "306db4e0-7449-4501-b76f-075576fe2d8f",
      "level_id": "3cb85fcc-c00c-4c83-ae89-cd2568531125"
    }
  ],
  "shared_entries": [
    {
      "enabled": true,
      "entry_id": "31513983-613b-4481-b270-ae929f358bae"
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf zero-trust dlp profiles custom update <profile-id> \
    --name <name>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/profiles/custom/$PROFILE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"<name>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const profile = await client.zeroTrust.dlp.profiles.custom.update(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: 'account_id', name: 'name' },
);

console.log(profile);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
profile = client.zero_trust.dlp.profiles.custom.update(
    profile_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
    name="name",
)
print(profile)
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
  profile, err := client.ZeroTrust.DLP.Profiles.Custom.Update(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    zero_trust.DLPProfileCustomUpdateParams{
      AccountID: cloudflare.F("account_id"),
      Name: cloudflare.F("name"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", profile)
}

```

### Terraform

```terraform
resource "cloudflare_zero_trust_dlp_custom_profile" "example_zero_trust_dlp_custom_profile" {
  account_id = "account_id"
  name = "name"
  ai_context_enabled = true
  allowed_match_count = 5
  confidence_threshold = "confidence_threshold"
  context_awareness = {
    enabled = true
    skip = {
      files = true
    }
  }
  data_classes = ["182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"]
  data_tags = ["182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"]
  description = "description"
  ocr_enabled = true
  sensitivity_levels = [{
    group_id = "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
    level_id = "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
  }]
  shared_entries = [{
    enabled = true
    entry_id = "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"
  }]
}

# Import an existing cloudflare_zero_trust_dlp_custom_profile:
# terraform import cloudflare_zero_trust_dlp_custom_profile.example '<account_id>/<profile_id>'
```

## Responses

### 200

Update custom profile response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "ai_context_enabled": false,
    "allowed_match_count": 5,
    "confidence_threshold": "low",
    "context_awareness": {
      "enabled": true,
      "skip": {
        "files": true
      }
    },
    "created_at": "2019-08-24T14:15:22Z",
    "data_classes": [
      "497f6eca-6276-4993-bfeb-53cbbbba6f08"
    ],
    "data_tags": [
      "497f6eca-6276-4993-bfeb-53cbbbba6f08"
    ],
    "description": "string",
    "entries": [
      {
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
    ],
    "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
    "name": "string",
    "ocr_enabled": false,
    "sensitivity_levels": [
      {
        "group_id": "306db4e0-7449-4501-b76f-075576fe2d8f",
        "level_id": "3cb85fcc-c00c-4c83-ae89-cd2568531125"
      }
    ],
    "shared_entries": [
      {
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
    ],
    "updated_at": "2019-08-24T14:15:22Z",
    "type": "custom"
  }
}
```

- `errors` (`dlp-profiles-update-custom-profile.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-profiles-update-custom-profile.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-profiles-update-custom-profile.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-profiles-update-custom-profile.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-profiles-update-custom-profile.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-profiles-update-custom-profile.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-profiles-update-custom-profile.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-profiles-update-custom-profile.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-profiles-update-custom-profile.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-profiles-update-custom-profile.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-profiles-update-custom-profile.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-profiles-update-custom-profile.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-profiles-update-custom-profile.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-profiles-update-custom-profile.response.200.result`; dlp\_Profile, optional)
  - one of the following:
    - `Custom Profile`
      - `allowed_match_count` (`dlp-profiles-update-custom-profile.response.200.result.1.allowed_match_count`; integer, required) — Related DLP policies will trigger when the match count exceeds the number set.
        - format: `int32` · maximum: `1000` · minimum: `0` · default: `0` · example: `5`
      - `created_at` (`dlp-profiles-update-custom-profile.response.200.result.1.created_at`; string, required) — When the profile was created.
        - format: `date-time`
      - `id` (`dlp-profiles-update-custom-profile.response.200.result.1.id`; string, required) — The id of the profile (uuid).
        - format: `uuid`
      - `name` (`dlp-profiles-update-custom-profile.response.200.result.1.name`; string, required) — The name of the profile.
      - `ocr_enabled` (`dlp-profiles-update-custom-profile.response.200.result.1.ocr_enabled`; boolean, required)
        - default: `false`
      - `updated_at` (`dlp-profiles-update-custom-profile.response.200.result.1.updated_at`; string, required) — When the profile was lasted updated.
        - format: `date-time`
      - `type` (`dlp-profiles-update-custom-profile.response.200.result.1.type`; string, required)
        - one of `"custom"`
      - `ai_context_enabled` (`dlp-profiles-update-custom-profile.response.200.result.1.ai_context_enabled`; boolean, optional)
        - default: `false`
      - `confidence_threshold` (`dlp-profiles-update-custom-profile.response.200.result.1.confidence_threshold`; string, optional)
        - one of `"low"`, `"medium"`, `"high"`, `"very_high"` · default: `"low"`
      - `context_awareness` (`dlp-profiles-update-custom-profile.response.200.result.1.context_awareness`; object, optional, deprecated) — Scan the context of predefined entries to only return matches surrounded by keywords.
        - `enabled` (`dlp-profiles-update-custom-profile.response.200.result.1.context_awareness.enabled`; boolean, required) — If true, scan the context of predefined entries to only return matches surrounded by keywords.
        - `skip` (`dlp-profiles-update-custom-profile.response.200.result.1.context_awareness.skip`; object, required) — Content types to exclude from context analysis and return all matches.
          - `files` (`dlp-profiles-update-custom-profile.response.200.result.1.context_awareness.skip.files`; boolean, required) — If the content type is a file, skip context analysis and return all matches.
      - `data_classes` (`dlp-profiles-update-custom-profile.response.200.result.1.data_classes`; array of string, optional) — Data classes associated with this profile.
        - format: `uuid`
      - `data_tags` (`dlp-profiles-update-custom-profile.response.200.result.1.data_tags`; array of string, optional) — Data tags associated with this profile.
        - format: `uuid`
      - `description` (`dlp-profiles-update-custom-profile.response.200.result.1.description`; string, optional, nullable) — The description of the profile.
      - `entries` (`dlp-profiles-update-custom-profile.response.200.result.1.entries`; array of dlp\_Entry, optional, deprecated)
        - every option has:
          - `id` (`<option>.id`; string, required)
            - format: `uuid`
          - `name` (`<option>.name`; string, required)
        - one of the following, each adding:
          - `Custom Entry` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.1`)
            - `created_at` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.1.created_at`; string, required)
              - format: `date-time`
            - `enabled` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.1.enabled`; boolean, required, deprecated)
            - `pattern` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.1.pattern`; object, required)
              - `regex` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.1.pattern.regex`; string, required)
              - `validation` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.1.pattern.validation`; string, optional, deprecated)
                - one of `"luhn"`
            - `updated_at` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.1.updated_at`; string, required)
              - format: `date-time`
            - `type` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.1.type`; string, required)
              - one of `"custom"`
            - `description` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.1.description`; string, optional, nullable)
            - `profile_id` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.1.profile_id`; string, optional, nullable, deprecated)
              - format: `uuid`
            - `validator_ids` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.1.validator_ids`; array of string, optional) — Validators this entry references, by id, at most 10. An empty list means the entry references none. Returned by the entry endpoints. Not returned on entries embedded in other responses, such as profiles.
              - format: `uuid`
          - `Custom Prompt Topic Entry` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.2`)
            - `created_at` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.2.created_at`; string, required)
              - format: `date-time`
            - `enabled` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.2.enabled`; boolean, required, deprecated)
            - `updated_at` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.2.updated_at`; string, required)
              - format: `date-time`
            - `type` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.2.type`; string, required)
              - one of `"custom_prompt_topic"`
            - `description` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.2.description`; string, optional, nullable) — The optional description of the custom prompt topic entry.
          - `Predefined Entry` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.3`)
            - `confidence` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.3.confidence`; object, required)
              - `ai_context_available` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.3.confidence.ai_context_available`; boolean, required) — Indicates whether this entry has AI remote service validation.
              - `available` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.3.confidence.available`; boolean, required) — Indicates whether this entry has any form of validation that is not an AI remote service.
            - `enabled` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.3.enabled`; boolean, required)
            - `type` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.3.type`; string, required)
              - one of `"predefined"`
            - `deprecated` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.3.deprecated`; boolean, optional) — Whether this entry is deprecated for new use. This is computed from the static catalog and emitted only when true.
            - `profile_id` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.3.profile_id`; string, optional, nullable, deprecated)
              - format: `uuid`
            - `variant` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.3.variant`; one of, optional)
              - one of the following:
                - `object`
                  - `topic_type` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.3.variant.1.topic_type`; string, required)
                    - one of `"Intent"`, `"Content"`
                  - `type` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.3.variant.1.type`; string, required)
                    - one of `"PromptTopic"`
                  - `description` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.3.variant.1.description`; string, optional, nullable) — A customer-facing explanation of what this predefined AI prompt topic represents.
                - `object`
                  - `type` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.3.variant.2.type`; string, required)
                    - one of `"General"`
                  - `description` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.3.variant.2.description`; string, optional, nullable) — A customer-facing explanation of what this predefined entry represents.
          - `Integration Entry` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.4`)
            - `created_at` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.4.created_at`; string, required)
              - format: `date-time`
            - `enabled` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.4.enabled`; boolean, required)
            - `updated_at` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.4.updated_at`; string, required)
              - format: `date-time`
            - `type` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.4.type`; string, required)
              - one of `"integration"`
            - `profile_id` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.4.profile_id`; string, optional, nullable)
              - format: `uuid`
          - `Exact Data Entry` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.5`)
            - `case_sensitive` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.5.case_sensitive`; boolean, required) — Only applies to custom word lists. Determines if the words should be matched in a case-sensitive manner Cannot be set to false if secret is true
            - `created_at` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.5.created_at`; string, required)
              - format: `date-time`
            - `enabled` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.5.enabled`; boolean, required)
            - `secret` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.5.secret`; boolean, required)
            - `updated_at` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.5.updated_at`; string, required)
              - format: `date-time`
            - `type` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.5.type`; string, required)
              - one of `"exact_data"`
            - `description` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.5.description`; string, optional, nullable) — The optional description of the exact data entry.
          - `Document Fingerprint Entry` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.6`)
            - `created_at` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.6.created_at`; string, required)
              - format: `date-time`
            - `enabled` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.6.enabled`; boolean, required)
            - `updated_at` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.6.updated_at`; string, required)
              - format: `date-time`
            - `type` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.6.type`; string, required)
              - one of `"document_fingerprint"`
            - `description` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.6.description`; string, optional, nullable) — The optional description of the document fingerprint entry.
          - `Word List Entry` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.7`)
            - `created_at` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.7.created_at`; string, required)
              - format: `date-time`
            - `enabled` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.7.enabled`; boolean, required)
            - `updated_at` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.7.updated_at`; string, required)
              - format: `date-time`
            - `word_list` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.7.word_list`; array of string, required)
            - `type` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.7.type`; string, required)
              - one of `"word_list"`
            - `profile_id` (`dlp-profiles-update-custom-profile.response.200.result.1.entries.7.profile_id`; string, optional, nullable)
              - format: `uuid`
      - `sensitivity_levels` (`dlp-profiles-update-custom-profile.response.200.result.1.sensitivity_levels`; array of object, optional) — Sensitivity levels associated with this profile.
        - `group_id` (`dlp-profiles-update-custom-profile.response.200.result.1.sensitivity_levels.group_id`; string, required)
          - format: `uuid`
        - `level_id` (`dlp-profiles-update-custom-profile.response.200.result.1.sensitivity_levels.level_id`; string, required)
          - format: `uuid`
      - `shared_entries` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries`; array of dlp\_Entry, optional)
        - every option has:
          - `id` (`<option>.id`; string, required)
            - format: `uuid`
          - `name` (`<option>.name`; string, required)
        - one of the following, each adding:
          - `Custom Entry` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.1`)
            - `created_at` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.1.created_at`; string, required)
              - format: `date-time`
            - `enabled` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.1.enabled`; boolean, required, deprecated)
            - `pattern` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.1.pattern`; object, required)
              - `regex` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.1.pattern.regex`; string, required)
              - `validation` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.1.pattern.validation`; string, optional, deprecated)
                - one of `"luhn"`
            - `updated_at` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.1.updated_at`; string, required)
              - format: `date-time`
            - `type` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.1.type`; string, required)
              - one of `"custom"`
            - `description` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.1.description`; string, optional, nullable)
            - `profile_id` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.1.profile_id`; string, optional, nullable, deprecated)
              - format: `uuid`
            - `validator_ids` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.1.validator_ids`; array of string, optional) — Validators this entry references, by id, at most 10. An empty list means the entry references none. Returned by the entry endpoints. Not returned on entries embedded in other responses, such as profiles.
              - format: `uuid`
          - `Custom Prompt Topic Entry` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.2`)
            - `created_at` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.2.created_at`; string, required)
              - format: `date-time`
            - `enabled` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.2.enabled`; boolean, required, deprecated)
            - `updated_at` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.2.updated_at`; string, required)
              - format: `date-time`
            - `type` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.2.type`; string, required)
              - one of `"custom_prompt_topic"`
            - `description` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.2.description`; string, optional, nullable) — The optional description of the custom prompt topic entry.
          - `Predefined Entry` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.3`)
            - `confidence` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.3.confidence`; object, required)
              - `ai_context_available` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.3.confidence.ai_context_available`; boolean, required) — Indicates whether this entry has AI remote service validation.
              - `available` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.3.confidence.available`; boolean, required) — Indicates whether this entry has any form of validation that is not an AI remote service.
            - `enabled` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.3.enabled`; boolean, required)
            - `type` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.3.type`; string, required)
              - one of `"predefined"`
            - `deprecated` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.3.deprecated`; boolean, optional) — Whether this entry is deprecated for new use. This is computed from the static catalog and emitted only when true.
            - `profile_id` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.3.profile_id`; string, optional, nullable, deprecated)
              - format: `uuid`
            - `variant` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.3.variant`; one of, optional)
              - one of the following:
                - `object`
                  - `topic_type` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.3.variant.1.topic_type`; string, required)
                    - one of `"Intent"`, `"Content"`
                  - `type` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.3.variant.1.type`; string, required)
                    - one of `"PromptTopic"`
                  - `description` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.3.variant.1.description`; string, optional, nullable) — A customer-facing explanation of what this predefined AI prompt topic represents.
                - `object`
                  - `type` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.3.variant.2.type`; string, required)
                    - one of `"General"`
                  - `description` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.3.variant.2.description`; string, optional, nullable) — A customer-facing explanation of what this predefined entry represents.
          - `Integration Entry` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.4`)
            - `created_at` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.4.created_at`; string, required)
              - format: `date-time`
            - `enabled` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.4.enabled`; boolean, required)
            - `updated_at` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.4.updated_at`; string, required)
              - format: `date-time`
            - `type` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.4.type`; string, required)
              - one of `"integration"`
            - `profile_id` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.4.profile_id`; string, optional, nullable)
              - format: `uuid`
          - `Exact Data Entry` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.5`)
            - `case_sensitive` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.5.case_sensitive`; boolean, required) — Only applies to custom word lists. Determines if the words should be matched in a case-sensitive manner Cannot be set to false if secret is true
            - `created_at` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.5.created_at`; string, required)
              - format: `date-time`
            - `enabled` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.5.enabled`; boolean, required)
            - `secret` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.5.secret`; boolean, required)
            - `updated_at` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.5.updated_at`; string, required)
              - format: `date-time`
            - `type` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.5.type`; string, required)
              - one of `"exact_data"`
            - `description` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.5.description`; string, optional, nullable) — The optional description of the exact data entry.
          - `Document Fingerprint Entry` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.6`)
            - `created_at` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.6.created_at`; string, required)
              - format: `date-time`
            - `enabled` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.6.enabled`; boolean, required)
            - `updated_at` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.6.updated_at`; string, required)
              - format: `date-time`
            - `type` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.6.type`; string, required)
              - one of `"document_fingerprint"`
            - `description` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.6.description`; string, optional, nullable) — The optional description of the document fingerprint entry.
          - `Word List Entry` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.7`)
            - `created_at` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.7.created_at`; string, required)
              - format: `date-time`
            - `enabled` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.7.enabled`; boolean, required)
            - `updated_at` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.7.updated_at`; string, required)
              - format: `date-time`
            - `word_list` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.7.word_list`; array of string, required)
            - `type` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.7.type`; string, required)
              - one of `"word_list"`
            - `profile_id` (`dlp-profiles-update-custom-profile.response.200.result.1.shared_entries.7.profile_id`; string, optional, nullable)
              - format: `uuid`
    - `Predefined Profile`
      - `allowed_match_count` (`dlp-profiles-update-custom-profile.response.200.result.2.allowed_match_count`; integer, required)
        - format: `int32`
      - `entries` (`dlp-profiles-update-custom-profile.response.200.result.2.entries`; array of dlp\_Entry, required, deprecated)
        - every option has:
          - `id` (`<option>.id`; string, required)
            - format: `uuid`
          - `name` (`<option>.name`; string, required)
        - one of the following, each adding:
          - `Custom Entry` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.1`)
            - `created_at` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.1.created_at`; string, required)
              - format: `date-time`
            - `enabled` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.1.enabled`; boolean, required, deprecated)
            - `pattern` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.1.pattern`; object, required)
              - `regex` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.1.pattern.regex`; string, required)
              - `validation` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.1.pattern.validation`; string, optional, deprecated)
                - one of `"luhn"`
            - `updated_at` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.1.updated_at`; string, required)
              - format: `date-time`
            - `type` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.1.type`; string, required)
              - one of `"custom"`
            - `description` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.1.description`; string, optional, nullable)
            - `profile_id` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.1.profile_id`; string, optional, nullable, deprecated)
              - format: `uuid`
            - `validator_ids` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.1.validator_ids`; array of string, optional) — Validators this entry references, by id, at most 10. An empty list means the entry references none. Returned by the entry endpoints. Not returned on entries embedded in other responses, such as profiles.
              - format: `uuid`
          - `Custom Prompt Topic Entry` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.2`)
            - `created_at` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.2.created_at`; string, required)
              - format: `date-time`
            - `enabled` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.2.enabled`; boolean, required, deprecated)
            - `updated_at` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.2.updated_at`; string, required)
              - format: `date-time`
            - `type` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.2.type`; string, required)
              - one of `"custom_prompt_topic"`
            - `description` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.2.description`; string, optional, nullable) — The optional description of the custom prompt topic entry.
          - `Predefined Entry` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.3`)
            - `confidence` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.3.confidence`; object, required)
              - `ai_context_available` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.3.confidence.ai_context_available`; boolean, required) — Indicates whether this entry has AI remote service validation.
              - `available` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.3.confidence.available`; boolean, required) — Indicates whether this entry has any form of validation that is not an AI remote service.
            - `enabled` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.3.enabled`; boolean, required)
            - `type` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.3.type`; string, required)
              - one of `"predefined"`
            - `deprecated` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.3.deprecated`; boolean, optional) — Whether this entry is deprecated for new use. This is computed from the static catalog and emitted only when true.
            - `profile_id` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.3.profile_id`; string, optional, nullable, deprecated)
              - format: `uuid`
            - `variant` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.3.variant`; one of, optional)
              - one of the following:
                - `object`
                  - `topic_type` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.3.variant.1.topic_type`; string, required)
                    - one of `"Intent"`, `"Content"`
                  - `type` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.3.variant.1.type`; string, required)
                    - one of `"PromptTopic"`
                  - `description` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.3.variant.1.description`; string, optional, nullable) — A customer-facing explanation of what this predefined AI prompt topic represents.
                - `object`
                  - `type` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.3.variant.2.type`; string, required)
                    - one of `"General"`
                  - `description` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.3.variant.2.description`; string, optional, nullable) — A customer-facing explanation of what this predefined entry represents.
          - `Integration Entry` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.4`)
            - `created_at` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.4.created_at`; string, required)
              - format: `date-time`
            - `enabled` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.4.enabled`; boolean, required)
            - `updated_at` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.4.updated_at`; string, required)
              - format: `date-time`
            - `type` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.4.type`; string, required)
              - one of `"integration"`
            - `profile_id` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.4.profile_id`; string, optional, nullable)
              - format: `uuid`
          - `Exact Data Entry` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.5`)
            - `case_sensitive` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.5.case_sensitive`; boolean, required) — Only applies to custom word lists. Determines if the words should be matched in a case-sensitive manner Cannot be set to false if secret is true
            - `created_at` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.5.created_at`; string, required)
              - format: `date-time`
            - `enabled` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.5.enabled`; boolean, required)
            - `secret` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.5.secret`; boolean, required)
            - `updated_at` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.5.updated_at`; string, required)
              - format: `date-time`
            - `type` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.5.type`; string, required)
              - one of `"exact_data"`
            - `description` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.5.description`; string, optional, nullable) — The optional description of the exact data entry.
          - `Document Fingerprint Entry` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.6`)
            - `created_at` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.6.created_at`; string, required)
              - format: `date-time`
            - `enabled` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.6.enabled`; boolean, required)
            - `updated_at` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.6.updated_at`; string, required)
              - format: `date-time`
            - `type` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.6.type`; string, required)
              - one of `"document_fingerprint"`
            - `description` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.6.description`; string, optional, nullable) — The optional description of the document fingerprint entry.
          - `Word List Entry` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.7`)
            - `created_at` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.7.created_at`; string, required)
              - format: `date-time`
            - `enabled` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.7.enabled`; boolean, required)
            - `updated_at` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.7.updated_at`; string, required)
              - format: `date-time`
            - `word_list` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.7.word_list`; array of string, required)
            - `type` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.7.type`; string, required)
              - one of `"word_list"`
            - `profile_id` (`dlp-profiles-update-custom-profile.response.200.result.2.entries.7.profile_id`; string, optional, nullable)
              - format: `uuid`
      - `id` (`dlp-profiles-update-custom-profile.response.200.result.2.id`; string, required) — The id of the predefined profile (uuid).
        - format: `uuid`
      - `name` (`dlp-profiles-update-custom-profile.response.200.result.2.name`; string, required) — The name of the predefined profile.
      - `type` (`dlp-profiles-update-custom-profile.response.200.result.2.type`; string, required)
        - one of `"predefined"`
      - `ai_context_enabled` (`dlp-profiles-update-custom-profile.response.200.result.2.ai_context_enabled`; boolean, optional)
        - default: `false`
      - `confidence_threshold` (`dlp-profiles-update-custom-profile.response.200.result.2.confidence_threshold`; string, optional)
        - one of `"low"`, `"medium"`, `"high"`, `"very_high"` · default: `"low"`
      - `context_awareness` (`dlp-profiles-update-custom-profile.response.200.result.2.context_awareness`; object, optional, deprecated) — Scan the context of predefined entries to only return matches surrounded by keywords.
        - `enabled` (`dlp-profiles-update-custom-profile.response.200.result.2.context_awareness.enabled`; boolean, required) — If true, scan the context of predefined entries to only return matches surrounded by keywords.
        - `skip` (`dlp-profiles-update-custom-profile.response.200.result.2.context_awareness.skip`; object, required) — Content types to exclude from context analysis and return all matches.
          - `files` (`dlp-profiles-update-custom-profile.response.200.result.2.context_awareness.skip.files`; boolean, required) — If the content type is a file, skip context analysis and return all matches.
      - `ocr_enabled` (`dlp-profiles-update-custom-profile.response.200.result.2.ocr_enabled`; boolean, optional)
        - default: `false`
      - `open_access` (`dlp-profiles-update-custom-profile.response.200.result.2.open_access`; boolean, optional) — Whether this profile can be accessed by anyone.
    - `Integration Profile`
      - `created_at` (`dlp-profiles-update-custom-profile.response.200.result.3.created_at`; string, required)
        - format: `date-time`
      - `entries` (`dlp-profiles-update-custom-profile.response.200.result.3.entries`; array of dlp\_Entry, required, deprecated)
        - every option has:
          - `id` (`<option>.id`; string, required)
            - format: `uuid`
          - `name` (`<option>.name`; string, required)
        - one of the following, each adding:
          - `Custom Entry` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.1`)
            - `created_at` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.1.created_at`; string, required)
              - format: `date-time`
            - `enabled` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.1.enabled`; boolean, required, deprecated)
            - `pattern` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.1.pattern`; object, required)
              - `regex` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.1.pattern.regex`; string, required)
              - `validation` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.1.pattern.validation`; string, optional, deprecated)
                - one of `"luhn"`
            - `updated_at` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.1.updated_at`; string, required)
              - format: `date-time`
            - `type` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.1.type`; string, required)
              - one of `"custom"`
            - `description` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.1.description`; string, optional, nullable)
            - `profile_id` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.1.profile_id`; string, optional, nullable, deprecated)
              - format: `uuid`
            - `validator_ids` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.1.validator_ids`; array of string, optional) — Validators this entry references, by id, at most 10. An empty list means the entry references none. Returned by the entry endpoints. Not returned on entries embedded in other responses, such as profiles.
              - format: `uuid`
          - `Custom Prompt Topic Entry` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.2`)
            - `created_at` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.2.created_at`; string, required)
              - format: `date-time`
            - `enabled` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.2.enabled`; boolean, required, deprecated)
            - `updated_at` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.2.updated_at`; string, required)
              - format: `date-time`
            - `type` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.2.type`; string, required)
              - one of `"custom_prompt_topic"`
            - `description` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.2.description`; string, optional, nullable) — The optional description of the custom prompt topic entry.
          - `Predefined Entry` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.3`)
            - `confidence` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.3.confidence`; object, required)
              - `ai_context_available` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.3.confidence.ai_context_available`; boolean, required) — Indicates whether this entry has AI remote service validation.
              - `available` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.3.confidence.available`; boolean, required) — Indicates whether this entry has any form of validation that is not an AI remote service.
            - `enabled` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.3.enabled`; boolean, required)
            - `type` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.3.type`; string, required)
              - one of `"predefined"`
            - `deprecated` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.3.deprecated`; boolean, optional) — Whether this entry is deprecated for new use. This is computed from the static catalog and emitted only when true.
            - `profile_id` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.3.profile_id`; string, optional, nullable, deprecated)
              - format: `uuid`
            - `variant` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.3.variant`; one of, optional)
              - one of the following:
                - `object`
                  - `topic_type` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.3.variant.1.topic_type`; string, required)
                    - one of `"Intent"`, `"Content"`
                  - `type` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.3.variant.1.type`; string, required)
                    - one of `"PromptTopic"`
                  - `description` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.3.variant.1.description`; string, optional, nullable) — A customer-facing explanation of what this predefined AI prompt topic represents.
                - `object`
                  - `type` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.3.variant.2.type`; string, required)
                    - one of `"General"`
                  - `description` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.3.variant.2.description`; string, optional, nullable) — A customer-facing explanation of what this predefined entry represents.
          - `Integration Entry` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.4`)
            - `created_at` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.4.created_at`; string, required)
              - format: `date-time`
            - `enabled` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.4.enabled`; boolean, required)
            - `updated_at` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.4.updated_at`; string, required)
              - format: `date-time`
            - `type` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.4.type`; string, required)
              - one of `"integration"`
            - `profile_id` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.4.profile_id`; string, optional, nullable)
              - format: `uuid`
          - `Exact Data Entry` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.5`)
            - `case_sensitive` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.5.case_sensitive`; boolean, required) — Only applies to custom word lists. Determines if the words should be matched in a case-sensitive manner Cannot be set to false if secret is true
            - `created_at` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.5.created_at`; string, required)
              - format: `date-time`
            - `enabled` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.5.enabled`; boolean, required)
            - `secret` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.5.secret`; boolean, required)
            - `updated_at` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.5.updated_at`; string, required)
              - format: `date-time`
            - `type` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.5.type`; string, required)
              - one of `"exact_data"`
            - `description` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.5.description`; string, optional, nullable) — The optional description of the exact data entry.
          - `Document Fingerprint Entry` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.6`)
            - `created_at` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.6.created_at`; string, required)
              - format: `date-time`
            - `enabled` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.6.enabled`; boolean, required)
            - `updated_at` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.6.updated_at`; string, required)
              - format: `date-time`
            - `type` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.6.type`; string, required)
              - one of `"document_fingerprint"`
            - `description` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.6.description`; string, optional, nullable) — The optional description of the document fingerprint entry.
          - `Word List Entry` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.7`)
            - `created_at` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.7.created_at`; string, required)
              - format: `date-time`
            - `enabled` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.7.enabled`; boolean, required)
            - `updated_at` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.7.updated_at`; string, required)
              - format: `date-time`
            - `word_list` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.7.word_list`; array of string, required)
            - `type` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.7.type`; string, required)
              - one of `"word_list"`
            - `profile_id` (`dlp-profiles-update-custom-profile.response.200.result.3.entries.7.profile_id`; string, optional, nullable)
              - format: `uuid`
      - `id` (`dlp-profiles-update-custom-profile.response.200.result.3.id`; string, required)
        - format: `uuid`
      - `integration_id` (`dlp-profiles-update-custom-profile.response.200.result.3.integration_id`; string, required)
        - format: `uuid`
      - `name` (`dlp-profiles-update-custom-profile.response.200.result.3.name`; string, required)
      - `shared_entries` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries`; array of dlp\_Entry, required)
        - every option has:
          - `id` (`<option>.id`; string, required)
            - format: `uuid`
          - `name` (`<option>.name`; string, required)
        - one of the following, each adding:
          - `Custom Entry` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.1`)
            - `created_at` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.1.created_at`; string, required)
              - format: `date-time`
            - `enabled` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.1.enabled`; boolean, required, deprecated)
            - `pattern` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.1.pattern`; object, required)
              - `regex` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.1.pattern.regex`; string, required)
              - `validation` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.1.pattern.validation`; string, optional, deprecated)
                - one of `"luhn"`
            - `updated_at` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.1.updated_at`; string, required)
              - format: `date-time`
            - `type` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.1.type`; string, required)
              - one of `"custom"`
            - `description` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.1.description`; string, optional, nullable)
            - `profile_id` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.1.profile_id`; string, optional, nullable, deprecated)
              - format: `uuid`
            - `validator_ids` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.1.validator_ids`; array of string, optional) — Validators this entry references, by id, at most 10. An empty list means the entry references none. Returned by the entry endpoints. Not returned on entries embedded in other responses, such as profiles.
              - format: `uuid`
          - `Custom Prompt Topic Entry` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.2`)
            - `created_at` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.2.created_at`; string, required)
              - format: `date-time`
            - `enabled` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.2.enabled`; boolean, required, deprecated)
            - `updated_at` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.2.updated_at`; string, required)
              - format: `date-time`
            - `type` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.2.type`; string, required)
              - one of `"custom_prompt_topic"`
            - `description` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.2.description`; string, optional, nullable) — The optional description of the custom prompt topic entry.
          - `Predefined Entry` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.3`)
            - `confidence` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.3.confidence`; object, required)
              - `ai_context_available` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.3.confidence.ai_context_available`; boolean, required) — Indicates whether this entry has AI remote service validation.
              - `available` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.3.confidence.available`; boolean, required) — Indicates whether this entry has any form of validation that is not an AI remote service.
            - `enabled` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.3.enabled`; boolean, required)
            - `type` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.3.type`; string, required)
              - one of `"predefined"`
            - `deprecated` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.3.deprecated`; boolean, optional) — Whether this entry is deprecated for new use. This is computed from the static catalog and emitted only when true.
            - `profile_id` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.3.profile_id`; string, optional, nullable, deprecated)
              - format: `uuid`
            - `variant` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.3.variant`; one of, optional)
              - one of the following:
                - `object`
                  - `topic_type` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.3.variant.1.topic_type`; string, required)
                    - one of `"Intent"`, `"Content"`
                  - `type` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.3.variant.1.type`; string, required)
                    - one of `"PromptTopic"`
                  - `description` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.3.variant.1.description`; string, optional, nullable) — A customer-facing explanation of what this predefined AI prompt topic represents.
                - `object`
                  - `type` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.3.variant.2.type`; string, required)
                    - one of `"General"`
                  - `description` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.3.variant.2.description`; string, optional, nullable) — A customer-facing explanation of what this predefined entry represents.
          - `Integration Entry` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.4`)
            - `created_at` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.4.created_at`; string, required)
              - format: `date-time`
            - `enabled` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.4.enabled`; boolean, required)
            - `updated_at` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.4.updated_at`; string, required)
              - format: `date-time`
            - `type` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.4.type`; string, required)
              - one of `"integration"`
            - `profile_id` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.4.profile_id`; string, optional, nullable)
              - format: `uuid`
          - `Exact Data Entry` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.5`)
            - `case_sensitive` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.5.case_sensitive`; boolean, required) — Only applies to custom word lists. Determines if the words should be matched in a case-sensitive manner Cannot be set to false if secret is true
            - `created_at` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.5.created_at`; string, required)
              - format: `date-time`
            - `enabled` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.5.enabled`; boolean, required)
            - `secret` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.5.secret`; boolean, required)
            - `updated_at` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.5.updated_at`; string, required)
              - format: `date-time`
            - `type` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.5.type`; string, required)
              - one of `"exact_data"`
            - `description` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.5.description`; string, optional, nullable) — The optional description of the exact data entry.
          - `Document Fingerprint Entry` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.6`)
            - `created_at` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.6.created_at`; string, required)
              - format: `date-time`
            - `enabled` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.6.enabled`; boolean, required)
            - `updated_at` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.6.updated_at`; string, required)
              - format: `date-time`
            - `type` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.6.type`; string, required)
              - one of `"document_fingerprint"`
            - `description` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.6.description`; string, optional, nullable) — The optional description of the document fingerprint entry.
          - `Word List Entry` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.7`)
            - `created_at` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.7.created_at`; string, required)
              - format: `date-time`
            - `enabled` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.7.enabled`; boolean, required)
            - `updated_at` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.7.updated_at`; string, required)
              - format: `date-time`
            - `word_list` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.7.word_list`; array of string, required)
            - `type` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.7.type`; string, required)
              - one of `"word_list"`
            - `profile_id` (`dlp-profiles-update-custom-profile.response.200.result.3.shared_entries.7.profile_id`; string, optional, nullable)
              - format: `uuid`
      - `updated_at` (`dlp-profiles-update-custom-profile.response.200.result.3.updated_at`; string, required)
        - format: `date-time`
      - `type` (`dlp-profiles-update-custom-profile.response.200.result.3.type`; string, required)
        - one of `"integration"`
      - `description` (`dlp-profiles-update-custom-profile.response.200.result.3.description`; string, optional, nullable) — The description of the profile.

### 4XX

Update custom profile failure response.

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

- `errors` (`dlp-profiles-update-custom-profile.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-profiles-update-custom-profile.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-profiles-update-custom-profile.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-profiles-update-custom-profile.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/profiles/custom/methods/update/index.md
