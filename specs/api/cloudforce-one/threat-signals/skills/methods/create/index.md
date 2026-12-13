---
title: "Create Threat Signals skill"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create Threat Signals skill

Path: API Reference › Cloudforce One › Threat Signals › Skills

`POST /accounts/{account_id}/cloudforce-one/v2/threat-signals/skills`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/threat-signals/skills`

Creates an active Custom Skill for the account. Free Threat Signals accounts cannot create Custom Skills. When the account is at its active Custom Skill limit (`cfone.threat.threat_signals_skills`), returns 403 with `errors[0].reason` `threat_signals_skill_limit`, and `errors[0].custom_skill_limit` and `errors[0].custom_skill_count` give the limit and current count. Managed Default Skills do not count.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`rssSkillCreate.path.account_id`; string, required)

## Request body

- `name` (`rssSkillCreate.name`; string, required) — Custom Skill name (1–100 characters).
  - maxLength: `100` · minLength: `1`
- `output_schema` (`rssSkillCreate.output_schema`; string, required) — JSON Schema serialized as a string (max 4096 characters).
  - maxLength: `4096` · minLength: `1`
- `prompt` (`rssSkillCreate.prompt`; string, required) — AI prompt (1–4000 characters) defining the skill's instructions.
  - maxLength: `4000` · minLength: `1`
- `type` (`rssSkillCreate.type`; string, optional) — Optional label; does not affect execution. Defaults to "summary".
  - one of `"summary"`, `"tags"` · default: `"summary"` · example: `"summary"`

## Example request

```json
{
  "name": "string",
  "output_schema": "string",
  "prompt": "string",
  "type": "summary"
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-signals skills create \
    --name <name> \
    --output-schema <output-schema> \
    --prompt <prompt>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/threat-signals/skills \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"name":"<name>","output_schema":"<output_schema>","prompt":"<prompt>"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const skill = await client.cloudforceOne.threatSignals.skills.create({
  account_id: 'account_id',
  name: 'x',
  output_schema: 'x',
  prompt: 'x',
});

console.log(skill.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
skill = client.cloudforce_one.threat_signals.skills.create(
    account_id="account_id",
    name="x",
    output_schema="x",
    prompt="x",
)
print(skill.id)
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
  skill, err := client.CloudforceOne.ThreatSignals.Skills.New(context.TODO(), cloudforce_one.ThreatSignalSkillNewParams{
    AccountID: cloudflare.F("account_id"),
    Name: cloudflare.F("x"),
    OutputSchema: cloudflare.F("x"),
    Prompt: cloudflare.F("x"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", skill.ID)
}

```

## Responses

### 201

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
    "config": "string",
    "created_at": "string",
    "id": "string",
    "is_active": 0,
    "name": "string",
    "output_schema": "string",
    "prompt": "string",
    "source": "default",
    "type": "summary",
    "updated_at": "string"
  },
  "success": true
}
```

- `errors` (`rssSkillCreate.response.201.errors`; array of object, required)
  - `message` (`rssSkillCreate.response.201.errors.message`; string, required)
- `messages` (`rssSkillCreate.response.201.messages`; array of object, required)
  - `message` (`rssSkillCreate.response.201.messages.message`; string, required)
  - `code` (`rssSkillCreate.response.201.messages.code`; number, optional)
  - `expected` (`rssSkillCreate.response.201.messages.expected`; string, optional)
  - `path` (`rssSkillCreate.response.201.messages.path`; array of string, optional)
- `result` (`rssSkillCreate.response.201.result`; object, required)
  - `config` (`rssSkillCreate.response.201.result.config`; string, required, nullable) — JSON-encoded skill configuration. Always null for default skills.
  - `created_at` (`rssSkillCreate.response.201.result.created_at`; string, required)
  - `id` (`rssSkillCreate.response.201.result.id`; string, required)
  - `is_active` (`rssSkillCreate.response.201.result.is_active`; integer, required) — 1 when active, 0 when inactive.
  - `name` (`rssSkillCreate.response.201.result.name`; string, required)
  - `output_schema` (`rssSkillCreate.response.201.result.output_schema`; string, required, nullable) — JSON-encoded JSON Schema the skill output must satisfy.
  - `prompt` (`rssSkillCreate.response.201.result.prompt`; string, required)
  - `source` (`rssSkillCreate.response.201.result.source`; string, required) — `default` for Cloudforce One managed skills (read-only), `custom` for account skills.
    - one of `"default"`, `"custom"`
  - `type` (`rssSkillCreate.response.201.result.type`; string, required)
    - example: `"summary"`
  - `updated_at` (`rssSkillCreate.response.201.result.updated_at`; string, required)
- `success` (`rssSkillCreate.response.201.success`; boolean, required)
  - one of `true`

### 403

Access forbidden.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "custom_skill_count": 0,
      "custom_skill_limit": 0,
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

- `errors` (`rssSkillCreate.response.403.errors`; array of object, required)
  - `message` (`rssSkillCreate.response.403.errors.message`; string, required)
  - `code` (`rssSkillCreate.response.403.errors.code`; number, optional)
  - `custom_skill_count` (`rssSkillCreate.response.403.errors.custom_skill_count`; integer, optional) — The current count of active Custom Skills for the account.
    - minimum: `0`
  - `custom_skill_limit` (`rssSkillCreate.response.403.errors.custom_skill_limit`; integer, optional) — The active Custom Skill limit for the account.
    - minimum: `0`
  - `expected` (`rssSkillCreate.response.403.errors.expected`; string, optional)
  - `path` (`rssSkillCreate.response.403.errors.path`; array of string, optional)
  - `reason` (`rssSkillCreate.response.403.errors.reason`; string, optional)
    - one of `"free_custom_skills_disabled"`, `"threat_signals_skill_limit"`
- `messages` (`rssSkillCreate.response.403.messages`; array of object, required)
  - `message` (`rssSkillCreate.response.403.messages.message`; string, required)
  - `code` (`rssSkillCreate.response.403.messages.code`; number, optional)
  - `expected` (`rssSkillCreate.response.403.messages.expected`; string, optional)
  - `path` (`rssSkillCreate.response.403.messages.path`; array of string, optional)
- `result` (`rssSkillCreate.response.403.result`; object, required)
- `success` (`rssSkillCreate.response.403.success`; boolean, required)
  - one of `false`

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-signals/skills/methods/create/index.md
