---
title: "Get Threat Signals skill"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Threat Signals skill

Path: API Reference › Cloudforce One › Threat Signals › Skills

`GET /accounts/{account_id}/cloudforce-one/v2/threat-signals/skills/{skill_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/threat-signals/skills/{skill_id}`

Retrieves a Managed Default Skill or Custom Skill. Managed catalog definitions are readable. Free Threat Signals accounts cannot read Custom Skills.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`rssSkillGet.path.account_id`; string, required)
- `skill_id` (`rssSkillGet.path.skill_id`; string, required) — Custom Skill UUID or a Managed Default Skill ID

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-signals skills get <skill-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/threat-signals/skills/$SKILL_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const skill = await client.cloudforceOne.threatSignals.skills.get('skill_id', {
  account_id: 'account_id',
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
skill = client.cloudforce_one.threat_signals.skills.get(
    skill_id="skill_id",
    account_id="account_id",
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
  skill, err := client.CloudforceOne.ThreatSignals.Skills.Get(
    context.TODO(),
    "skill_id",
    cloudforce_one.ThreatSignalSkillGetParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", skill.ID)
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

- `errors` (`rssSkillGet.response.200.errors`; array of object, required)
  - `message` (`rssSkillGet.response.200.errors.message`; string, required)
- `messages` (`rssSkillGet.response.200.messages`; array of object, required)
  - `message` (`rssSkillGet.response.200.messages.message`; string, required)
  - `code` (`rssSkillGet.response.200.messages.code`; number, optional)
  - `expected` (`rssSkillGet.response.200.messages.expected`; string, optional)
  - `path` (`rssSkillGet.response.200.messages.path`; array of string, optional)
- `result` (`rssSkillGet.response.200.result`; object, required)
  - `config` (`rssSkillGet.response.200.result.config`; string, required, nullable) — JSON-encoded skill configuration. Always null for default skills.
  - `created_at` (`rssSkillGet.response.200.result.created_at`; string, required)
  - `id` (`rssSkillGet.response.200.result.id`; string, required)
  - `is_active` (`rssSkillGet.response.200.result.is_active`; integer, required) — 1 when active, 0 when inactive.
  - `name` (`rssSkillGet.response.200.result.name`; string, required)
  - `output_schema` (`rssSkillGet.response.200.result.output_schema`; string, required, nullable) — JSON-encoded JSON Schema the skill output must satisfy.
  - `prompt` (`rssSkillGet.response.200.result.prompt`; string, required)
  - `source` (`rssSkillGet.response.200.result.source`; string, required) — `default` for Cloudforce One managed skills (read-only), `custom` for account skills.
    - one of `"default"`, `"custom"`
  - `type` (`rssSkillGet.response.200.result.type`; string, required)
    - example: `"summary"`
  - `updated_at` (`rssSkillGet.response.200.result.updated_at`; string, required)
- `success` (`rssSkillGet.response.200.success`; boolean, required)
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

- `errors` (`rssSkillGet.response.403.errors`; array of object, required)
  - `message` (`rssSkillGet.response.403.errors.message`; string, required)
  - `code` (`rssSkillGet.response.403.errors.code`; number, optional)
  - `expected` (`rssSkillGet.response.403.errors.expected`; string, optional)
  - `path` (`rssSkillGet.response.403.errors.path`; array of string, optional)
  - `reason` (`rssSkillGet.response.403.errors.reason`; string, optional)
    - one of `"free_custom_skills_disabled"`
- `messages` (`rssSkillGet.response.403.messages`; array of object, required)
  - `message` (`rssSkillGet.response.403.messages.message`; string, required)
  - `code` (`rssSkillGet.response.403.messages.code`; number, optional)
  - `expected` (`rssSkillGet.response.403.messages.expected`; string, optional)
  - `path` (`rssSkillGet.response.403.messages.path`; array of string, optional)
- `result` (`rssSkillGet.response.403.result`; object, required)
- `success` (`rssSkillGet.response.403.success`; boolean, required)
  - one of `false`

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-signals/skills/methods/get/index.md
