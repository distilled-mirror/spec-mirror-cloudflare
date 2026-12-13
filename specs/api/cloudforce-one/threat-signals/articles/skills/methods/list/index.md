---
title: "List Threat Signals article custom skills"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Threat Signals article custom skills

Path: API Reference › Cloudforce One › Threat Signals › Articles › Skills

`GET /accounts/{account_id}/cloudforce-one/v2/threat-signals/articles/{article_id}/skills`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/threat-signals/articles/{article_id}/skills`

Lists active custom skills currently assigned to the article's feed and whether each has a stored output. Output content and skill configuration are retrieved separately. Free Threat Signals accounts cannot read Custom Skills.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`rssArticleCustomSkillsList.path.account_id`; string, required)
- `article_id` (`rssArticleCustomSkillsList.path.article_id`; string, required) — Threat Signals article UUID
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-signals articles skills list \
    --article-id <article-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/threat-signals/articles/$ARTICLE_ID/skills \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Threat Signals response.

#### Example

```json
{
  "errors": [
    {
      "message": "string"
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
    "count": 20,
    "skills": [
      {
        "name": "string",
        "output_saved_at": "2019-08-24T14:15:22Z",
        "output_status": "available",
        "output_validation_status": "valid",
        "skill_id": "3cd68bb3-8b7e-48be-8232-1b99b5b4b3aa"
      }
    ]
  },
  "success": true
}
```

- `errors` (`rssArticleCustomSkillsList.response.200.errors`; array of object, required)
  - `message` (`rssArticleCustomSkillsList.response.200.errors.message`; string, required)
- `messages` (`rssArticleCustomSkillsList.response.200.messages`; array of object, required)
  - `message` (`rssArticleCustomSkillsList.response.200.messages.message`; string, required)
  - `code` (`rssArticleCustomSkillsList.response.200.messages.code`; number, optional)
  - `expected` (`rssArticleCustomSkillsList.response.200.messages.expected`; string, optional)
  - `path` (`rssArticleCustomSkillsList.response.200.messages.path`; array of string, optional)
- `result` (`rssArticleCustomSkillsList.response.200.result`; object, required)
  - `count` (`rssArticleCustomSkillsList.response.200.result.count`; integer, required) — Number of returned custom skills, capped at 20.
    - maximum: `20` · minimum: `0`
  - `skills` (`rssArticleCustomSkillsList.response.200.result.skills`; array of object, required)
    - `name` (`rssArticleCustomSkillsList.response.200.result.skills.name`; string, required) — Current custom skill name.
    - `output_saved_at` (`rssArticleCustomSkillsList.response.200.result.skills.output_saved_at`; string, required, nullable) — RFC3339 time at which the stored output row was last written; null when no output is stored.
      - format: `date-time`
    - `output_status` (`rssArticleCustomSkillsList.response.200.result.skills.output_status`; string, required) — Whether a stored output is available for this article and custom skill.
      - one of `"available"`, `"no_output"`
    - `output_validation_status` (`rssArticleCustomSkillsList.response.200.result.skills.output_validation_status`; string, required, nullable) — Validation classification for the stored output. `unknown` denotes a legacy historical validation state; null when no output is stored.
      - one of `"valid"`, `"invalid_json"`, `"schema_invalid"`, `"unknown"`
    - `skill_id` (`rssArticleCustomSkillsList.response.200.result.skills.skill_id`; string, required) — UUID of the active custom skill.
      - format: `uuid`
- `success` (`rssArticleCustomSkillsList.response.200.success`; boolean, required)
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
      "reason": "free_custom_skills_disabled"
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

- `errors` (`rssArticleCustomSkillsList.response.403.errors`; array of object, required)
  - `message` (`rssArticleCustomSkillsList.response.403.errors.message`; string, required)
  - `code` (`rssArticleCustomSkillsList.response.403.errors.code`; number, optional)
  - `expected` (`rssArticleCustomSkillsList.response.403.errors.expected`; string, optional)
  - `path` (`rssArticleCustomSkillsList.response.403.errors.path`; array of string, optional)
  - `reason` (`rssArticleCustomSkillsList.response.403.errors.reason`; string, optional)
    - one of `"free_custom_skills_disabled"`
- `messages` (`rssArticleCustomSkillsList.response.403.messages`; array of object, required)
  - `message` (`rssArticleCustomSkillsList.response.403.messages.message`; string, required)
  - `code` (`rssArticleCustomSkillsList.response.403.messages.code`; number, optional)
  - `expected` (`rssArticleCustomSkillsList.response.403.messages.expected`; string, optional)
  - `path` (`rssArticleCustomSkillsList.response.403.messages.path`; array of string, optional)
- `result` (`rssArticleCustomSkillsList.response.403.result`; object, required)
- `success` (`rssArticleCustomSkillsList.response.403.success`; boolean, required)
  - one of `false`

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-signals/articles/skills/methods/list/index.md
