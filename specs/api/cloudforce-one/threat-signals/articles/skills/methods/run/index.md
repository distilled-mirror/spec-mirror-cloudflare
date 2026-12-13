---
title: "Run and persist skill output for a Threat Signals article"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Run and persist skill output for a Threat Signals article

Path: API Reference › Cloudforce One › Threat Signals › Articles › Skills

`POST /accounts/{account_id}/cloudforce-one/v2/threat-signals/articles/{article_id}/skills/{skill_id}/run`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/threat-signals/articles/{article_id}/skills/{skill_id}/run`

Run an active Custom Skill assigned to the article's feed, or run a managed default skill. Requires a paid Threat Signals subscription and the Cloudforce One Write permission. Always persists output; rerunning overwrites the previous result. Does not expose diagnostic model data or accept server-preview inputs.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`rssArticleSkillRun.path.account_id`; string, required)
- `article_id` (`rssArticleSkillRun.path.article_id`; string, required) — Threat Signals article UUID
  - format: `uuid`
- `skill_id` (`rssArticleSkillRun.path.skill_id`; any of, required) — UUID of an active Custom Skill that is assigned to the article's feed, or a managed default skill ID. Requires a paid Threat Signals subscription and the Cloudforce One Write permission. Always persists output; rerunning overwrites the previous result. No diagnostic or server-preview inputs.
  - any of the following:
    - `string`: one of `"default-tagging-skill"`, `"default-ioc-context-skill"`, `"default-summary-skill"`
    - `string`

## Example request

```json
{}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-signals articles skills run <skill-id> \
    --article-id <article-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/threat-signals/articles/$ARTICLE_ID/skills/$SKILL_ID/run \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

## Responses

### 200

Threat Signals response.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "expected": "string",
      "message": "string",
      "path": [
        "string"
      ]
    }
  ],
  "messages": [
    {
      "code": 0,
      "expected": "string",
      "message": "string",
      "path": [
        "string"
      ]
    }
  ],
  "result": {
    "bullet_points": {
      "impact": "string",
      "what_happened": "string",
      "who_affected": "string"
    },
    "persisted": true,
    "skill_id": "default-summary-skill",
    "skill_version": "string",
    "summary": "string"
  },
  "success": true
}
```

- `errors` (`rssArticleSkillRun.response.200.errors`; array of object, required)
  - `message` (`rssArticleSkillRun.response.200.errors.message`; string, required)
  - `code` (`rssArticleSkillRun.response.200.errors.code`; number, optional)
  - `expected` (`rssArticleSkillRun.response.200.errors.expected`; string, optional)
  - `path` (`rssArticleSkillRun.response.200.errors.path`; array of string, optional)
- `messages` (`rssArticleSkillRun.response.200.messages`; array of object, required)
  - `message` (`rssArticleSkillRun.response.200.messages.message`; string, required)
  - `code` (`rssArticleSkillRun.response.200.messages.code`; number, optional)
  - `expected` (`rssArticleSkillRun.response.200.messages.expected`; string, optional)
  - `path` (`rssArticleSkillRun.response.200.messages.path`; array of string, optional)
- `result` (`rssArticleSkillRun.response.200.result`; any of, required)
  - any of the following:
    - `Option 1`
      - every option has:
        - `persisted` (`<option>.persisted`; boolean, required)
          - one of `true`
      - one of the following, each adding:
        - `object` (`rssArticleSkillRun.response.200.result.1.1`)
          - `bullet_points` (`rssArticleSkillRun.response.200.result.1.1.bullet_points`; object, required, nullable)
            - `impact` (`rssArticleSkillRun.response.200.result.1.1.bullet_points.impact`; string, required)
            - `what_happened` (`rssArticleSkillRun.response.200.result.1.1.bullet_points.what_happened`; string, required)
            - `who_affected` (`rssArticleSkillRun.response.200.result.1.1.bullet_points.who_affected`; string, required)
          - `skill_id` (`rssArticleSkillRun.response.200.result.1.1.skill_id`; string, required)
            - one of `"default-summary-skill"`
          - `skill_version` (`rssArticleSkillRun.response.200.result.1.1.skill_version`; string, required)
          - `summary` (`rssArticleSkillRun.response.200.result.1.1.summary`; string, required)
        - `object` (`rssArticleSkillRun.response.200.result.1.2`)
          - `skill_id` (`rssArticleSkillRun.response.200.result.1.2.skill_id`; string, required)
            - one of `"default-tagging-skill"`
          - `tag_skill_version` (`rssArticleSkillRun.response.200.result.1.2.tag_skill_version`; string, required)
          - `tags` (`rssArticleSkillRun.response.200.result.1.2.tags`; array of object, required) — Final hydrated assignment set; may be empty when no applicable tags are selected.
            - `applied_by` (`rssArticleSkillRun.response.200.result.1.2.tags.applied_by`; string, required)
              - one of `"ai"`, `"analyst"`, `"system"`
            - `categoryId` (`rssArticleSkillRun.response.200.result.1.2.tags.categoryId`; string, required, nullable)
              - format: `uuid`
            - `uuid` (`rssArticleSkillRun.response.200.result.1.2.tags.uuid`; string, required)
              - format: `uuid`
            - `value` (`rssArticleSkillRun.response.200.result.1.2.tags.value`; string, required)
        - `object` (`rssArticleSkillRun.response.200.result.1.3`)
          - `article_id` (`rssArticleSkillRun.response.200.result.1.3.article_id`; string, required)
            - format: `uuid`
          - `custom_output` (`rssArticleSkillRun.response.200.result.1.3.custom_output`; object, required)
            - `enrichments` (`rssArticleSkillRun.response.200.result.1.3.custom_output.enrichments`; array of object, required)
              - `context` (`rssArticleSkillRun.response.200.result.1.3.custom_output.enrichments.context`; object, required)
                - `context_snippet` (`rssArticleSkillRun.response.200.result.1.3.custom_output.enrichments.context.context_snippet`; string, required)
                - `fetched_at` (`rssArticleSkillRun.response.200.result.1.3.custom_output.enrichments.context.fetched_at`; string, required)
                - `published_at` (`rssArticleSkillRun.response.200.result.1.3.custom_output.enrichments.context.published_at`; string, required)
                - `source_article_id` (`rssArticleSkillRun.response.200.result.1.3.custom_output.enrichments.context.source_article_id`; string, required)
                  - format: `uuid`
                - `source_feed_id` (`rssArticleSkillRun.response.200.result.1.3.custom_output.enrichments.context.source_feed_id`; string, required)
                  - format: `uuid`
                - `source_feed_name` (`rssArticleSkillRun.response.200.result.1.3.custom_output.enrichments.context.source_feed_name`; string, required)
                  - minLength: `1`
                - `source_url` (`rssArticleSkillRun.response.200.result.1.3.custom_output.enrichments.context.source_url`; string, required)
                - `source_feed_category` (`rssArticleSkillRun.response.200.result.1.3.custom_output.enrichments.context.source_feed_category`; string, optional, nullable)
              - `infrastructure_assessment` (`rssArticleSkillRun.response.200.result.1.3.custom_output.enrichments.infrastructure_assessment`; object, required)
                - `affected_scope` (`rssArticleSkillRun.response.200.result.1.3.custom_output.enrichments.infrastructure_assessment.affected_scope`; string, required)
                - `explanation` (`rssArticleSkillRun.response.200.result.1.3.custom_output.enrichments.infrastructure_assessment.explanation`; string, required)
                - `granularity` (`rssArticleSkillRun.response.200.result.1.3.custom_output.enrichments.infrastructure_assessment.granularity`; string, required)
                  - one of `"exact_indicator"`, `"subdomain"`, `"path"`, `"full_domain"`, `"unknown"`
                - `ownership` (`rssArticleSkillRun.response.200.result.1.3.custom_output.enrichments.infrastructure_assessment.ownership`; string, required)
                  - one of `"actor_owned"`, `"compromised"`, `"abused_service"`, `"unknown"`
                - `parent_domain_legitimate` (`rssArticleSkillRun.response.200.result.1.3.custom_output.enrichments.infrastructure_assessment.parent_domain_legitimate`; boolean, optional, nullable)
              - `role_classification` (`rssArticleSkillRun.response.200.result.1.3.custom_output.enrichments.role_classification`; object, required)
                - `confidence` (`rssArticleSkillRun.response.200.result.1.3.custom_output.enrichments.role_classification.confidence`; string, required)
                  - one of `"high"`, `"medium"`, `"low"`
                - `evidence_snippet` (`rssArticleSkillRun.response.200.result.1.3.custom_output.enrichments.role_classification.evidence_snippet`; string, required)
                - `primary_role` (`rssArticleSkillRun.response.200.result.1.3.custom_output.enrichments.role_classification.primary_role`; string, required)
                  - one of `"c2"`, `"dropper"`, `"phishing_host"`, `"loader"`, `"exfil"`, `"recon"`, `"unknown"`
                - `alternative_roles` (`rssArticleSkillRun.response.200.result.1.3.custom_output.enrichments.role_classification.alternative_roles`; array of string, optional)
                  - one of `"c2"`, `"dropper"`, `"phishing_host"`, `"loader"`, `"exfil"`, `"recon"`
              - `skill_metadata` (`rssArticleSkillRun.response.200.result.1.3.custom_output.enrichments.skill_metadata`; object, required)
                - `processing_method` (`rssArticleSkillRun.response.200.result.1.3.custom_output.enrichments.skill_metadata.processing_method`; string, required)
                  - one of `"llm_refined"`
                - `skill_name` (`rssArticleSkillRun.response.200.result.1.3.custom_output.enrichments.skill_metadata.skill_name`; string, required)
                  - one of `"ioc-context-skill"`
                - `skill_version` (`rssArticleSkillRun.response.200.result.1.3.custom_output.enrichments.skill_metadata.skill_version`; string, required)
                  - one of `"1.1.0"`
              - `target_indicator_id` (`rssArticleSkillRun.response.200.result.1.3.custom_output.enrichments.target_indicator_id`; string, required)
                - format: `uuid`
              - `target_indicator_type` (`rssArticleSkillRun.response.200.result.1.3.custom_output.enrichments.target_indicator_type`; string, required)
              - `target_indicator_value` (`rssArticleSkillRun.response.200.result.1.3.custom_output.enrichments.target_indicator_value`; string, required)
            - `generated_at` (`rssArticleSkillRun.response.200.result.1.3.custom_output.generated_at`; string, required)
            - `schema_version` (`rssArticleSkillRun.response.200.result.1.3.custom_output.schema_version`; string, required)
              - one of `"1.1.0"`
            - `source_article_id` (`rssArticleSkillRun.response.200.result.1.3.custom_output.source_article_id`; string, required)
              - format: `uuid`
          - `custom_skill_version` (`rssArticleSkillRun.response.200.result.1.3.custom_skill_version`; string, required)
          - `output_schema` (`rssArticleSkillRun.response.200.result.1.3.output_schema`; string, required)
          - `skill_id` (`rssArticleSkillRun.response.200.result.1.3.skill_id`; string, required)
            - one of `"default-ioc-context-skill"`
    - `object`
      - `article_id` (`rssArticleSkillRun.response.200.result.2.article_id`; string, required) — Article UUID that received the skill output.
        - format: `uuid`
      - `custom_output` (`rssArticleSkillRun.response.200.result.2.custom_output`; any of, required) — Untrusted model output: parsed JSON when the stored completion text is valid JSON, otherwise raw text. Consumers must safely render or escape it.
        - any of the following:
          - `string`
          - `number`
          - `boolean`
          - `string`
          - `object`
          - `array<any of>`
            - any of the following:
              - `string`
              - `number`
              - `boolean`
              - `string`
              - `object`
      - `custom_output_parse_status` (`rssArticleSkillRun.response.200.result.2.custom_output_parse_status`; string, required) — Whether custom_output was parsed from the stored completion text.
        - one of `"parsed"`, `"invalid_json"`
      - `custom_output_validation_status` (`rssArticleSkillRun.response.200.result.2.custom_output_validation_status`; string, required) — Non-blocking validation classification for untrusted model output. `unknown` is retained only for historical rows.
        - one of `"valid"`, `"invalid_json"`, `"schema_invalid"`, `"unknown"`
      - `custom_skill_version` (`rssArticleSkillRun.response.200.result.2.custom_skill_version`; string, required)
      - `output_schema` (`rssArticleSkillRun.response.200.result.2.output_schema`; string, required)
      - `persisted` (`rssArticleSkillRun.response.200.result.2.persisted`; boolean, required)
        - one of `true`
      - `skill_id` (`rssArticleSkillRun.response.200.result.2.skill_id`; string, required)
        - format: `uuid`
- `success` (`rssArticleSkillRun.response.200.success`; boolean, required)
  - one of `true`

### 403

Access forbidden.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "expected": "string",
      "message": "string",
      "path": [
        "string"
      ],
      "reason": "free_skill_run_disabled"
    }
  ],
  "messages": [
    {
      "code": 0,
      "expected": "string",
      "message": "string",
      "path": [
        "string"
      ]
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`rssArticleSkillRun.response.403.errors`; array of object, required)
  - `message` (`rssArticleSkillRun.response.403.errors.message`; string, required)
  - `code` (`rssArticleSkillRun.response.403.errors.code`; number, optional)
  - `expected` (`rssArticleSkillRun.response.403.errors.expected`; string, optional)
  - `path` (`rssArticleSkillRun.response.403.errors.path`; array of string, optional)
  - `reason` (`rssArticleSkillRun.response.403.errors.reason`; string, optional)
    - one of `"free_skill_run_disabled"`
- `messages` (`rssArticleSkillRun.response.403.messages`; array of object, required)
  - `message` (`rssArticleSkillRun.response.403.messages.message`; string, required)
  - `code` (`rssArticleSkillRun.response.403.messages.code`; number, optional)
  - `expected` (`rssArticleSkillRun.response.403.messages.expected`; string, optional)
  - `path` (`rssArticleSkillRun.response.403.messages.path`; array of string, optional)
- `result` (`rssArticleSkillRun.response.403.result`; object, required)
- `success` (`rssArticleSkillRun.response.403.success`; boolean, required)
  - one of `false`

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-signals/articles/skills/methods/run/index.md
