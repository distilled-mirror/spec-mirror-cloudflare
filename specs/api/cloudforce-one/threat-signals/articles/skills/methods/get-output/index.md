---
title: "Get Threat Signals article skill output"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Threat Signals article skill output

Path: API Reference › Cloudforce One › Threat Signals › Articles › Skills

`GET /accounts/{account_id}/cloudforce-one/v2/threat-signals/articles/{article_id}/skills/{skill_id}/output`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/threat-signals/articles/{article_id}/skills/{skill_id}/output`

Retrieves the stored output of a skill for a Threat Signals article. The custom_output field is parsed JSON when the stored output is valid JSON, otherwise the raw string.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`rssArticleSkillOutputGet.path.account_id`; string, required)
- `article_id` (`rssArticleSkillOutputGet.path.article_id`; string, required) — Threat Signals article UUID
  - format: `uuid`
- `skill_id` (`rssArticleSkillOutputGet.path.skill_id`; string, required) — Custom Skill UUID or a Managed Default Skill ID (IOC-context: default-ioc-context-skill)

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-signals articles skills get-output <skill-id> \
    --article-id <article-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/threat-signals/articles/$ARTICLE_ID/skills/$SKILL_ID/output \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const skillOutput = await client.cloudforceOne.threatSignals.articles.skillOutputs.get('skill_id', {
  account_id: 'account_id',
  article_id: '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
});

console.log(skillOutput.article_id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
skill_output = client.cloudforce_one.threat_signals.articles.skill_outputs.get(
    skill_id="skill_id",
    account_id="account_id",
    article_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
)
print(skill_output.article_id)
```

### Go

```go
package main

import (
  "context"
  "fmt"

  "github.com/cloudflare/cloudflare-go"
  "github.com/cloudflare/cloudflare-go/cloudforce_one"
  "github.com/cloudflare/cloudflare-go/option"
)

func main() {
  client := cloudflare.NewClient(
    option.WithAPIToken("Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY"),
  )
  skillOutput, err := client.CloudforceOne.ThreatSignals.Articles.SkillOutputs.Get(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    "skill_id",
    cloudforce_one.ThreatSignalArticleSkillOutputGetParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", skillOutput.ArticleID)
}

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
    "article_id": "e4aad634-3311-4e79-b165-3911549b3b29",
    "custom_output": "string",
    "custom_output_parse_status": "parsed",
    "custom_output_validation_status": "valid",
    "custom_skill_version": "string",
    "output_schema": "string",
    "skill_id": "string"
  },
  "success": true
}
```

- `errors` (`rssArticleSkillOutputGet.response.200.errors`; array of object, required)
  - `message` (`rssArticleSkillOutputGet.response.200.errors.message`; string, required)
- `messages` (`rssArticleSkillOutputGet.response.200.messages`; array of object, required)
  - `message` (`rssArticleSkillOutputGet.response.200.messages.message`; string, required)
  - `code` (`rssArticleSkillOutputGet.response.200.messages.code`; number, optional)
  - `expected` (`rssArticleSkillOutputGet.response.200.messages.expected`; string, optional)
  - `path` (`rssArticleSkillOutputGet.response.200.messages.path`; array of string, optional)
- `result` (`rssArticleSkillOutputGet.response.200.result`; object, required)
  - `article_id` (`rssArticleSkillOutputGet.response.200.result.article_id`; string, required) — Article UUID that received the skill output.
    - format: `uuid`
  - `custom_output` (`rssArticleSkillOutputGet.response.200.result.custom_output`; any of, required) — Untrusted model output: parsed JSON when the stored completion text is valid JSON, otherwise raw text. Consumers must safely render or escape it.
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
  - `custom_output_parse_status` (`rssArticleSkillOutputGet.response.200.result.custom_output_parse_status`; string, required) — Whether custom_output was parsed from the stored completion text.
    - one of `"parsed"`, `"invalid_json"`
  - `custom_output_validation_status` (`rssArticleSkillOutputGet.response.200.result.custom_output_validation_status`; string, required) — Non-blocking validation classification for untrusted model output. `unknown` is retained only for historical rows.
    - one of `"valid"`, `"invalid_json"`, `"schema_invalid"`, `"unknown"`
  - `custom_skill_version` (`rssArticleSkillOutputGet.response.200.result.custom_skill_version`; string, required, nullable) — Custom Skill version that produced the output. Null when historical metadata is unavailable.
  - `output_schema` (`rssArticleSkillOutputGet.response.200.result.output_schema`; string, required, nullable) — JSON-encoded output schema. Null when historical skill metadata is unavailable.
  - `skill_id` (`rssArticleSkillOutputGet.response.200.result.skill_id`; string, required) — Custom Skill UUID that produced the output.
- `success` (`rssArticleSkillOutputGet.response.200.success`; boolean, required)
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

- `errors` (`rssArticleSkillOutputGet.response.403.errors`; array of object, required)
  - `message` (`rssArticleSkillOutputGet.response.403.errors.message`; string, required)
  - `code` (`rssArticleSkillOutputGet.response.403.errors.code`; number, optional)
  - `expected` (`rssArticleSkillOutputGet.response.403.errors.expected`; string, optional)
  - `path` (`rssArticleSkillOutputGet.response.403.errors.path`; array of string, optional)
  - `reason` (`rssArticleSkillOutputGet.response.403.errors.reason`; string, optional)
    - one of `"free_custom_skills_disabled"`
- `messages` (`rssArticleSkillOutputGet.response.403.messages`; array of object, required)
  - `message` (`rssArticleSkillOutputGet.response.403.messages.message`; string, required)
  - `code` (`rssArticleSkillOutputGet.response.403.messages.code`; number, optional)
  - `expected` (`rssArticleSkillOutputGet.response.403.messages.expected`; string, optional)
  - `path` (`rssArticleSkillOutputGet.response.403.messages.path`; array of string, optional)
- `result` (`rssArticleSkillOutputGet.response.403.result`; object, required)
- `success` (`rssArticleSkillOutputGet.response.403.success`; boolean, required)
  - one of `false`

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-signals/articles/skills/methods/get-output/index.md
