---
title: "List Threat Signals skills"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List Threat Signals skills

Path: API Reference › Cloudforce One › Threat Signals › Skills

`GET /accounts/{account_id}/cloudforce-one/v2/threat-signals/skills`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/threat-signals/skills`

Lists active Managed Default Skills and Custom Skills. Free Threat Signals accounts see active managed defaults only, with custom_skills_available: false.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`rssSkillList.path.account_id`; string, required)

## Query parameters

- `page` (`rssSkillList.query.page`; integer, optional) — Page number (≥ 1, default 1).
  - minimum: `1` · default: `1`
- `per_page` (`rssSkillList.query.per_page`; integer, optional) — Results per page (1–100, default 20).
  - maximum: `100` · minimum: `1` · default: `20`

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-signals skills list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/threat-signals/skills \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

// Automatically fetches more pages as needed.
for await (const skillListResponse of client.cloudforceOne.threatSignals.skills.list({
  account_id: 'account_id',
})) {
  console.log(skillListResponse.count);
}
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
page = client.cloudforce_one.threat_signals.skills.list(
    account_id="account_id",
)
page = page.result.items[0]
print(page.count)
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
  page, err := client.CloudforceOne.ThreatSignals.Skills.List(context.TODO(), cloudforce_one.ThreatSignalSkillListParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", page)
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
    "count": 0,
    "custom_skills_available": true,
    "page": 0,
    "per_page": 0,
    "skills": [
      {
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
      }
    ],
    "total_count": 0
  },
  "success": true
}
```

- `errors` (`rssSkillList.response.200.errors`; array of object, required)
  - `message` (`rssSkillList.response.200.errors.message`; string, required)
- `messages` (`rssSkillList.response.200.messages`; array of object, required)
  - `message` (`rssSkillList.response.200.messages.message`; string, required)
  - `code` (`rssSkillList.response.200.messages.code`; number, optional)
  - `expected` (`rssSkillList.response.200.messages.expected`; string, optional)
  - `path` (`rssSkillList.response.200.messages.path`; array of string, optional)
- `result` (`rssSkillList.response.200.result`; object, required)
  - `count` (`rssSkillList.response.200.result.count`; integer, required) — Number of skills on this page.
  - `custom_skills_available` (`rssSkillList.response.200.result.custom_skills_available`; boolean, required) — Whether Custom Skills are available to the account. False for Free Threat Signals accounts, which receive managed default skills only.
  - `page` (`rssSkillList.response.200.result.page`; integer, required)
  - `per_page` (`rssSkillList.response.200.result.per_page`; integer, required)
  - `skills` (`rssSkillList.response.200.result.skills`; array of object, required)
    - `config` (`rssSkillList.response.200.result.skills.config`; string, required, nullable) — JSON-encoded skill configuration. Always null for default skills.
    - `created_at` (`rssSkillList.response.200.result.skills.created_at`; string, required)
    - `id` (`rssSkillList.response.200.result.skills.id`; string, required)
    - `is_active` (`rssSkillList.response.200.result.skills.is_active`; integer, required) — 1 when active, 0 when inactive.
    - `name` (`rssSkillList.response.200.result.skills.name`; string, required)
    - `output_schema` (`rssSkillList.response.200.result.skills.output_schema`; string, required, nullable) — JSON-encoded JSON Schema the skill output must satisfy.
    - `prompt` (`rssSkillList.response.200.result.skills.prompt`; string, required)
    - `source` (`rssSkillList.response.200.result.skills.source`; string, required) — `default` for Cloudforce One managed skills (read-only), `custom` for account skills.
      - one of `"default"`, `"custom"`
    - `type` (`rssSkillList.response.200.result.skills.type`; string, required)
      - example: `"summary"`
    - `updated_at` (`rssSkillList.response.200.result.skills.updated_at`; string, required)
  - `total_count` (`rssSkillList.response.200.result.total_count`; integer, required)
- `success` (`rssSkillList.response.200.success`; boolean, required)
  - one of `true`

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-signals/skills/methods/list/index.md
