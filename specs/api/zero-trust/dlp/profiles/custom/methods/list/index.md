---
title: "List all custom profiles"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List all custom profiles

Path: API Reference › Zero Trust › DLP › Profiles › Custom

`GET /accounts/{account_id}/dlp/profiles/custom`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/dlp/profiles/custom`

Lists all DLP custom profiles in an account.

Accepted token permissions (at least one required): `Zero Trust Read`, `Zero Trust Write`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`dlp-profiles-list-all-custom-profiles.path.account_id`; string, required)

## Code samples

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/dlp/profiles/custom \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

List all custom profiles response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": [
    {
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
      "updated_at": "2019-08-24T14:15:22Z"
    }
  ]
}
```

- `errors` (`dlp-profiles-list-all-custom-profiles.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`dlp-profiles-list-all-custom-profiles.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-profiles-list-all-custom-profiles.response.200.errors.message`; string, required)
  - `documentation_url` (`dlp-profiles-list-all-custom-profiles.response.200.errors.documentation_url`; string, optional)
  - `source` (`dlp-profiles-list-all-custom-profiles.response.200.errors.source`; object, optional)
    - `pointer` (`dlp-profiles-list-all-custom-profiles.response.200.errors.source.pointer`; string, optional)
- `messages` (`dlp-profiles-list-all-custom-profiles.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`dlp-profiles-list-all-custom-profiles.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`dlp-profiles-list-all-custom-profiles.response.200.messages.message`; string, required)
  - `documentation_url` (`dlp-profiles-list-all-custom-profiles.response.200.messages.documentation_url`; string, optional)
  - `source` (`dlp-profiles-list-all-custom-profiles.response.200.messages.source`; object, optional)
    - `pointer` (`dlp-profiles-list-all-custom-profiles.response.200.messages.source.pointer`; string, optional)
- `success` (`dlp-profiles-list-all-custom-profiles.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`dlp-profiles-list-all-custom-profiles.response.200.result`; array of object, optional)
  - `allowed_match_count` (`dlp-profiles-list-all-custom-profiles.response.200.result.allowed_match_count`; integer, required) — Related DLP policies will trigger when the match count exceeds the number set.
    - format: `int32` · maximum: `1000` · minimum: `0` · default: `0` · example: `5`
  - `created_at` (`dlp-profiles-list-all-custom-profiles.response.200.result.created_at`; string, required) — When the profile was created.
    - format: `date-time`
  - `id` (`dlp-profiles-list-all-custom-profiles.response.200.result.id`; string, required) — The id of the profile (uuid).
    - format: `uuid`
  - `name` (`dlp-profiles-list-all-custom-profiles.response.200.result.name`; string, required) — The name of the profile.
  - `ocr_enabled` (`dlp-profiles-list-all-custom-profiles.response.200.result.ocr_enabled`; boolean, required)
    - default: `false`
  - `updated_at` (`dlp-profiles-list-all-custom-profiles.response.200.result.updated_at`; string, required) — When the profile was lasted updated.
    - format: `date-time`
  - `ai_context_enabled` (`dlp-profiles-list-all-custom-profiles.response.200.result.ai_context_enabled`; boolean, optional)
    - default: `false`
  - `confidence_threshold` (`dlp-profiles-list-all-custom-profiles.response.200.result.confidence_threshold`; string, optional)
    - one of `"low"`, `"medium"`, `"high"`, `"very_high"` · default: `"low"`
  - `context_awareness` (`dlp-profiles-list-all-custom-profiles.response.200.result.context_awareness`; object, optional, deprecated) — Scan the context of predefined entries to only return matches surrounded by keywords.
    - `enabled` (`dlp-profiles-list-all-custom-profiles.response.200.result.context_awareness.enabled`; boolean, required) — If true, scan the context of predefined entries to only return matches surrounded by keywords.
    - `skip` (`dlp-profiles-list-all-custom-profiles.response.200.result.context_awareness.skip`; object, required) — Content types to exclude from context analysis and return all matches.
      - `files` (`dlp-profiles-list-all-custom-profiles.response.200.result.context_awareness.skip.files`; boolean, required) — If the content type is a file, skip context analysis and return all matches.
  - `data_classes` (`dlp-profiles-list-all-custom-profiles.response.200.result.data_classes`; array of string, optional) — Data classes associated with this profile.
    - format: `uuid`
  - `data_tags` (`dlp-profiles-list-all-custom-profiles.response.200.result.data_tags`; array of string, optional) — Data tags associated with this profile.
    - format: `uuid`
  - `description` (`dlp-profiles-list-all-custom-profiles.response.200.result.description`; string, optional, nullable) — The description of the profile.
  - `entries` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries`; array of dlp\_Entry, optional, deprecated)
    - every option has:
      - `id` (`<option>.id`; string, required)
        - format: `uuid`
      - `name` (`<option>.name`; string, required)
    - one of the following, each adding:
      - `Custom Entry` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.1`)
        - `created_at` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.1.created_at`; string, required)
          - format: `date-time`
        - `enabled` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.1.enabled`; boolean, required, deprecated)
        - `pattern` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.1.pattern`; object, required)
          - `regex` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.1.pattern.regex`; string, required)
          - `validation` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.1.pattern.validation`; string, optional, deprecated)
            - one of `"luhn"`
        - `updated_at` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.1.updated_at`; string, required)
          - format: `date-time`
        - `type` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.1.type`; string, required)
          - one of `"custom"`
        - `description` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.1.description`; string, optional, nullable)
        - `profile_id` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.1.profile_id`; string, optional, nullable, deprecated)
          - format: `uuid`
        - `validator_ids` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.1.validator_ids`; array of string, optional) — Validators this entry references, by id, at most 10. An empty list means the entry references none. Returned by the entry endpoints. Not returned on entries embedded in other responses, such as profiles.
          - format: `uuid`
      - `Custom Prompt Topic Entry` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.2`)
        - `created_at` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.2.created_at`; string, required)
          - format: `date-time`
        - `enabled` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.2.enabled`; boolean, required, deprecated)
        - `updated_at` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.2.updated_at`; string, required)
          - format: `date-time`
        - `type` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.2.type`; string, required)
          - one of `"custom_prompt_topic"`
        - `description` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.2.description`; string, optional, nullable) — The optional description of the custom prompt topic entry.
      - `Predefined Entry` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.3`)
        - `confidence` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.3.confidence`; object, required)
          - `ai_context_available` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.3.confidence.ai_context_available`; boolean, required) — Indicates whether this entry has AI remote service validation.
          - `available` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.3.confidence.available`; boolean, required) — Indicates whether this entry has any form of validation that is not an AI remote service.
        - `enabled` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.3.enabled`; boolean, required)
        - `type` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.3.type`; string, required)
          - one of `"predefined"`
        - `deprecated` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.3.deprecated`; boolean, optional) — Whether this entry is deprecated for new use. This is computed from the static catalog and emitted only when true.
        - `profile_id` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.3.profile_id`; string, optional, nullable, deprecated)
          - format: `uuid`
        - `variant` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.3.variant`; one of, optional)
          - one of the following:
            - `object`
              - `topic_type` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.3.variant.1.topic_type`; string, required)
                - one of `"Intent"`, `"Content"`
              - `type` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.3.variant.1.type`; string, required)
                - one of `"PromptTopic"`
              - `description` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.3.variant.1.description`; string, optional, nullable) — A customer-facing explanation of what this predefined AI prompt topic represents.
            - `object`
              - `type` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.3.variant.2.type`; string, required)
                - one of `"General"`
              - `description` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.3.variant.2.description`; string, optional, nullable) — A customer-facing explanation of what this predefined entry represents.
      - `Integration Entry` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.4`)
        - `created_at` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.4.created_at`; string, required)
          - format: `date-time`
        - `enabled` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.4.enabled`; boolean, required)
        - `updated_at` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.4.updated_at`; string, required)
          - format: `date-time`
        - `type` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.4.type`; string, required)
          - one of `"integration"`
        - `profile_id` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.4.profile_id`; string, optional, nullable)
          - format: `uuid`
      - `Exact Data Entry` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.5`)
        - `case_sensitive` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.5.case_sensitive`; boolean, required) — Only applies to custom word lists. Determines if the words should be matched in a case-sensitive manner Cannot be set to false if secret is true
        - `created_at` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.5.created_at`; string, required)
          - format: `date-time`
        - `enabled` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.5.enabled`; boolean, required)
        - `secret` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.5.secret`; boolean, required)
        - `updated_at` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.5.updated_at`; string, required)
          - format: `date-time`
        - `type` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.5.type`; string, required)
          - one of `"exact_data"`
        - `description` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.5.description`; string, optional, nullable) — The optional description of the exact data entry.
      - `Document Fingerprint Entry` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.6`)
        - `created_at` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.6.created_at`; string, required)
          - format: `date-time`
        - `enabled` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.6.enabled`; boolean, required)
        - `updated_at` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.6.updated_at`; string, required)
          - format: `date-time`
        - `type` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.6.type`; string, required)
          - one of `"document_fingerprint"`
        - `description` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.6.description`; string, optional, nullable) — The optional description of the document fingerprint entry.
      - `Word List Entry` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.7`)
        - `created_at` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.7.created_at`; string, required)
          - format: `date-time`
        - `enabled` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.7.enabled`; boolean, required)
        - `updated_at` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.7.updated_at`; string, required)
          - format: `date-time`
        - `word_list` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.7.word_list`; array of string, required)
        - `type` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.7.type`; string, required)
          - one of `"word_list"`
        - `profile_id` (`dlp-profiles-list-all-custom-profiles.response.200.result.entries.7.profile_id`; string, optional, nullable)
          - format: `uuid`
  - `sensitivity_levels` (`dlp-profiles-list-all-custom-profiles.response.200.result.sensitivity_levels`; array of object, optional) — Sensitivity levels associated with this profile.
    - `group_id` (`dlp-profiles-list-all-custom-profiles.response.200.result.sensitivity_levels.group_id`; string, required)
      - format: `uuid`
    - `level_id` (`dlp-profiles-list-all-custom-profiles.response.200.result.sensitivity_levels.level_id`; string, required)
      - format: `uuid`
  - `shared_entries` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries`; array of dlp\_Entry, optional)
    - every option has:
      - `id` (`<option>.id`; string, required)
        - format: `uuid`
      - `name` (`<option>.name`; string, required)
    - one of the following, each adding:
      - `Custom Entry` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.1`)
        - `created_at` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.1.created_at`; string, required)
          - format: `date-time`
        - `enabled` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.1.enabled`; boolean, required, deprecated)
        - `pattern` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.1.pattern`; object, required)
          - `regex` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.1.pattern.regex`; string, required)
          - `validation` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.1.pattern.validation`; string, optional, deprecated)
            - one of `"luhn"`
        - `updated_at` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.1.updated_at`; string, required)
          - format: `date-time`
        - `type` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.1.type`; string, required)
          - one of `"custom"`
        - `description` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.1.description`; string, optional, nullable)
        - `profile_id` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.1.profile_id`; string, optional, nullable, deprecated)
          - format: `uuid`
        - `validator_ids` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.1.validator_ids`; array of string, optional) — Validators this entry references, by id, at most 10. An empty list means the entry references none. Returned by the entry endpoints. Not returned on entries embedded in other responses, such as profiles.
          - format: `uuid`
      - `Custom Prompt Topic Entry` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.2`)
        - `created_at` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.2.created_at`; string, required)
          - format: `date-time`
        - `enabled` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.2.enabled`; boolean, required, deprecated)
        - `updated_at` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.2.updated_at`; string, required)
          - format: `date-time`
        - `type` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.2.type`; string, required)
          - one of `"custom_prompt_topic"`
        - `description` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.2.description`; string, optional, nullable) — The optional description of the custom prompt topic entry.
      - `Predefined Entry` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.3`)
        - `confidence` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.3.confidence`; object, required)
          - `ai_context_available` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.3.confidence.ai_context_available`; boolean, required) — Indicates whether this entry has AI remote service validation.
          - `available` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.3.confidence.available`; boolean, required) — Indicates whether this entry has any form of validation that is not an AI remote service.
        - `enabled` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.3.enabled`; boolean, required)
        - `type` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.3.type`; string, required)
          - one of `"predefined"`
        - `deprecated` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.3.deprecated`; boolean, optional) — Whether this entry is deprecated for new use. This is computed from the static catalog and emitted only when true.
        - `profile_id` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.3.profile_id`; string, optional, nullable, deprecated)
          - format: `uuid`
        - `variant` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.3.variant`; one of, optional)
          - one of the following:
            - `object`
              - `topic_type` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.3.variant.1.topic_type`; string, required)
                - one of `"Intent"`, `"Content"`
              - `type` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.3.variant.1.type`; string, required)
                - one of `"PromptTopic"`
              - `description` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.3.variant.1.description`; string, optional, nullable) — A customer-facing explanation of what this predefined AI prompt topic represents.
            - `object`
              - `type` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.3.variant.2.type`; string, required)
                - one of `"General"`
              - `description` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.3.variant.2.description`; string, optional, nullable) — A customer-facing explanation of what this predefined entry represents.
      - `Integration Entry` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.4`)
        - `created_at` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.4.created_at`; string, required)
          - format: `date-time`
        - `enabled` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.4.enabled`; boolean, required)
        - `updated_at` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.4.updated_at`; string, required)
          - format: `date-time`
        - `type` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.4.type`; string, required)
          - one of `"integration"`
        - `profile_id` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.4.profile_id`; string, optional, nullable)
          - format: `uuid`
      - `Exact Data Entry` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.5`)
        - `case_sensitive` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.5.case_sensitive`; boolean, required) — Only applies to custom word lists. Determines if the words should be matched in a case-sensitive manner Cannot be set to false if secret is true
        - `created_at` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.5.created_at`; string, required)
          - format: `date-time`
        - `enabled` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.5.enabled`; boolean, required)
        - `secret` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.5.secret`; boolean, required)
        - `updated_at` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.5.updated_at`; string, required)
          - format: `date-time`
        - `type` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.5.type`; string, required)
          - one of `"exact_data"`
        - `description` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.5.description`; string, optional, nullable) — The optional description of the exact data entry.
      - `Document Fingerprint Entry` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.6`)
        - `created_at` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.6.created_at`; string, required)
          - format: `date-time`
        - `enabled` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.6.enabled`; boolean, required)
        - `updated_at` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.6.updated_at`; string, required)
          - format: `date-time`
        - `type` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.6.type`; string, required)
          - one of `"document_fingerprint"`
        - `description` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.6.description`; string, optional, nullable) — The optional description of the document fingerprint entry.
      - `Word List Entry` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.7`)
        - `created_at` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.7.created_at`; string, required)
          - format: `date-time`
        - `enabled` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.7.enabled`; boolean, required)
        - `updated_at` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.7.updated_at`; string, required)
          - format: `date-time`
        - `word_list` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.7.word_list`; array of string, required)
        - `type` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.7.type`; string, required)
          - one of `"word_list"`
        - `profile_id` (`dlp-profiles-list-all-custom-profiles.response.200.result.shared_entries.7.profile_id`; string, optional, nullable)
          - format: `uuid`

### 4XX

List all profiles failure response.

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

- `errors` (`dlp-profiles-list-all-custom-profiles.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`dlp-profiles-list-all-custom-profiles.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`dlp-profiles-list-all-custom-profiles.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`dlp-profiles-list-all-custom-profiles.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/zero-trust/dlp/profiles/custom/methods/list/index.md
