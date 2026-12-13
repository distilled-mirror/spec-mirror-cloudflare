---
title: "Update Threat Signals skill"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update Threat Signals skill

Path: API Reference › Cloudforce One › Threat Signals › Skills

`PATCH /accounts/{account_id}/cloudforce-one/v2/threat-signals/skills/{skill_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/threat-signals/skills/{skill_id}`

Updates a Custom Skill. Managed Default Skills cannot be updated. Free Threat Signals accounts cannot update Custom Skills. Activating an inactive skill (`is_active` true) returns 403 with `errors[0].reason` `threat_signals_skill_limit` when the account is at its active Custom Skill limit, or `threat_signals_feed_skill_limit` (with `errors[0].feed_id`, `errors[0].feed_custom_skill_limit`, and `errors[0].feed_custom_skill_count`) when a feed it is assigned to is at its per-feed limit.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`rssSkillUpdate.path.account_id`; string, required)
- `skill_id` (`rssSkillUpdate.path.skill_id`; string, required) — Custom Skill UUID or a Managed Default Skill ID

## Request body

- `config` (`rssSkillUpdate.config`; string, optional) — Optional skill configuration (stored but not currently interpreted).
- `is_active` (`rssSkillUpdate.is_active`; boolean, optional) — Whether the skill is active and eligible for feed assignment.
- `name` (`rssSkillUpdate.name`; string, optional) — Custom Skill name (1–100 characters).
  - maxLength: `100` · minLength: `1`
- `output_schema` (`rssSkillUpdate.output_schema`; string, optional) — JSON Schema serialized as a string (max 4096 characters).
  - maxLength: `4096` · minLength: `1`
- `prompt` (`rssSkillUpdate.prompt`; string, optional) — AI prompt (1–4000 characters) defining the skill's instructions.
  - maxLength: `4000` · minLength: `1`

## Example request

```json
{
  "config": "string",
  "is_active": true,
  "name": "string",
  "output_schema": "string",
  "prompt": "string"
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-signals skills edit <skill-id>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/threat-signals/skills/$SKILL_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.cloudforceOne.threatSignals.skills.edit('skill_id', {
  account_id: 'account_id',
});

console.log(response.id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.cloudforce_one.threat_signals.skills.edit(
    skill_id="skill_id",
    account_id="account_id",
)
print(response.id)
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
  response, err := client.CloudforceOne.ThreatSignals.Skills.Edit(
    context.TODO(),
    "skill_id",
    cloudforce_one.ThreatSignalSkillEditParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.ID)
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

- `errors` (`rssSkillUpdate.response.200.errors`; array of object, required)
  - `message` (`rssSkillUpdate.response.200.errors.message`; string, required)
- `messages` (`rssSkillUpdate.response.200.messages`; array of object, required)
  - `message` (`rssSkillUpdate.response.200.messages.message`; string, required)
  - `code` (`rssSkillUpdate.response.200.messages.code`; number, optional)
  - `expected` (`rssSkillUpdate.response.200.messages.expected`; string, optional)
  - `path` (`rssSkillUpdate.response.200.messages.path`; array of string, optional)
- `result` (`rssSkillUpdate.response.200.result`; object, required)
  - `config` (`rssSkillUpdate.response.200.result.config`; string, required, nullable) — JSON-encoded skill configuration. Always null for default skills.
  - `created_at` (`rssSkillUpdate.response.200.result.created_at`; string, required)
  - `id` (`rssSkillUpdate.response.200.result.id`; string, required)
  - `is_active` (`rssSkillUpdate.response.200.result.is_active`; integer, required) — 1 when active, 0 when inactive.
  - `name` (`rssSkillUpdate.response.200.result.name`; string, required)
  - `output_schema` (`rssSkillUpdate.response.200.result.output_schema`; string, required, nullable) — JSON-encoded JSON Schema the skill output must satisfy.
  - `prompt` (`rssSkillUpdate.response.200.result.prompt`; string, required)
  - `source` (`rssSkillUpdate.response.200.result.source`; string, required) — `default` for Cloudforce One managed skills (read-only), `custom` for account skills.
    - one of `"default"`, `"custom"`
  - `type` (`rssSkillUpdate.response.200.result.type`; string, required)
    - example: `"summary"`
  - `updated_at` (`rssSkillUpdate.response.200.result.updated_at`; string, required)
- `success` (`rssSkillUpdate.response.200.success`; boolean, required)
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
      "feed_custom_skill_count": 0,
      "feed_custom_skill_limit": 0,
      "feed_id": "string",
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

- `errors` (`rssSkillUpdate.response.403.errors`; array of object, required)
  - `message` (`rssSkillUpdate.response.403.errors.message`; string, required)
  - `code` (`rssSkillUpdate.response.403.errors.code`; number, optional)
  - `custom_skill_count` (`rssSkillUpdate.response.403.errors.custom_skill_count`; integer, optional) — The current count of active Custom Skills for the account.
    - minimum: `0`
  - `custom_skill_limit` (`rssSkillUpdate.response.403.errors.custom_skill_limit`; integer, optional) — The active Custom Skill limit for the account.
    - minimum: `0`
  - `expected` (`rssSkillUpdate.response.403.errors.expected`; string, optional)
  - `feed_custom_skill_count` (`rssSkillUpdate.response.403.errors.feed_custom_skill_count`; integer, optional) — The feed's current count of active Custom Skills.
    - minimum: `0`
  - `feed_custom_skill_limit` (`rssSkillUpdate.response.403.errors.feed_custom_skill_limit`; integer, optional) — The active Custom Skill limit for one feed.
    - minimum: `0`
  - `feed_id` (`rssSkillUpdate.response.403.errors.feed_id`; string, optional) — The feed that is at its active Custom Skill limit.
  - `path` (`rssSkillUpdate.response.403.errors.path`; array of string, optional)
  - `reason` (`rssSkillUpdate.response.403.errors.reason`; string, optional)
    - one of `"free_custom_skills_disabled"`, `"threat_signals_skill_limit"`, `"threat_signals_feed_skill_limit"`
- `messages` (`rssSkillUpdate.response.403.messages`; array of object, required)
  - `message` (`rssSkillUpdate.response.403.messages.message`; string, required)
  - `code` (`rssSkillUpdate.response.403.messages.code`; number, optional)
  - `expected` (`rssSkillUpdate.response.403.messages.expected`; string, optional)
  - `path` (`rssSkillUpdate.response.403.messages.path`; array of string, optional)
- `result` (`rssSkillUpdate.response.403.result`; object, required)
- `success` (`rssSkillUpdate.response.403.success`; boolean, required)
  - one of `false`

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-signals/skills/methods/edit/index.md
