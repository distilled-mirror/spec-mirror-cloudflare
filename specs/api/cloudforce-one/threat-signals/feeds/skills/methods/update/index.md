---
title: "Set Threat Signals feed skills"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Set Threat Signals feed skills

Path: API Reference › Cloudforce One › Threat Signals › Feeds › Skills

`PUT /accounts/{account_id}/cloudforce-one/v2/threat-signals/feeds/{feed_id}/skills`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/threat-signals/feeds/{feed_id}/skills`

Replaces the ordered custom skills assigned to a Threat Signals feed. Requires a paid Threat Signals subscription. Adding an active Custom Skill that would put the feed above its per-feed limit (`cfone.threat.threat_signals_active_skills_per_feed`) returns 403 with `errors[0].reason` `threat_signals_feed_skill_limit`, and `errors[0].feed_custom_skill_limit` and `errors[0].feed_custom_skill_count` give the limit and current count. Removing or reordering skills is always allowed.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`rssFeedSkillsSet.path.account_id`; string, required)
- `feed_id` (`rssFeedSkillsSet.path.feed_id`; string, required) — UUID of the Threat Signals feed
  - format: `uuid`

## Request body

- `skill_ids` (`rssFeedSkillsSet.skill_ids`; array of string, required) — Ordered array of Custom Skill UUIDs (max 20). Replaces the feed's custom skill assignments. Free accounts cannot assign custom skills. Managed default skills are unaffected.
  - format: `uuid`

## Example request

```json
{
  "skill_ids": [
    "497f6eca-6276-4993-bfeb-53cbbbba6f08"
  ]
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-signals feeds skills update <feed-id> \
    --skill-ids <skill-ids>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/threat-signals/feeds/$FEED_ID/skills \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"skill_ids":["<value>"]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const skill = await client.cloudforceOne.threatSignals.feeds.skills.update(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: 'account_id', skill_ids: ['182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e'] },
);

console.log(skill.feed_id);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
skill = client.cloudforce_one.threat_signals.feeds.skills.update(
    feed_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
    skill_ids=["182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"],
)
print(skill.feed_id)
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
  skill, err := client.CloudforceOne.ThreatSignals.Feeds.Skills.Update(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    cloudforce_one.ThreatSignalFeedSkillUpdateParams{
      AccountID: cloudflare.F("account_id"),
      SkillIDs: cloudflare.F([]string{"182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"}),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", skill.FeedID)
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
    "feed_id": "9369c69c-ec8e-4e41-ac71-b17373635837",
    "skills": [
      {
        "position": 0,
        "skill_id": "string"
      }
    ]
  },
  "success": true
}
```

- `errors` (`rssFeedSkillsSet.response.200.errors`; array of object, required)
  - `message` (`rssFeedSkillsSet.response.200.errors.message`; string, required)
- `messages` (`rssFeedSkillsSet.response.200.messages`; array of object, required)
  - `message` (`rssFeedSkillsSet.response.200.messages.message`; string, required)
  - `code` (`rssFeedSkillsSet.response.200.messages.code`; number, optional)
  - `expected` (`rssFeedSkillsSet.response.200.messages.expected`; string, optional)
  - `path` (`rssFeedSkillsSet.response.200.messages.path`; array of string, optional)
- `result` (`rssFeedSkillsSet.response.200.result`; object, required)
  - `feed_id` (`rssFeedSkillsSet.response.200.result.feed_id`; string, required)
    - format: `uuid`
  - `skills` (`rssFeedSkillsSet.response.200.result.skills`; array of object, required)
    - `position` (`rssFeedSkillsSet.response.200.result.skills.position`; integer, required) — Zero-based pipeline position.
    - `skill_id` (`rssFeedSkillsSet.response.200.result.skills.skill_id`; string, required)
- `success` (`rssFeedSkillsSet.response.200.success`; boolean, required)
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

- `errors` (`rssFeedSkillsSet.response.403.errors`; array of object, required)
  - `message` (`rssFeedSkillsSet.response.403.errors.message`; string, required)
  - `code` (`rssFeedSkillsSet.response.403.errors.code`; number, optional)
  - `expected` (`rssFeedSkillsSet.response.403.errors.expected`; string, optional)
  - `feed_custom_skill_count` (`rssFeedSkillsSet.response.403.errors.feed_custom_skill_count`; integer, optional) — The feed's current count of active Custom Skills.
    - minimum: `0`
  - `feed_custom_skill_limit` (`rssFeedSkillsSet.response.403.errors.feed_custom_skill_limit`; integer, optional) — The active Custom Skill limit for one feed.
    - minimum: `0`
  - `feed_id` (`rssFeedSkillsSet.response.403.errors.feed_id`; string, optional) — The feed that is at its active Custom Skill limit.
  - `path` (`rssFeedSkillsSet.response.403.errors.path`; array of string, optional)
  - `reason` (`rssFeedSkillsSet.response.403.errors.reason`; string, optional)
    - one of `"free_custom_skills_disabled"`, `"threat_signals_feed_skill_limit"`
- `messages` (`rssFeedSkillsSet.response.403.messages`; array of object, required)
  - `message` (`rssFeedSkillsSet.response.403.messages.message`; string, required)
  - `code` (`rssFeedSkillsSet.response.403.messages.code`; number, optional)
  - `expected` (`rssFeedSkillsSet.response.403.messages.expected`; string, optional)
  - `path` (`rssFeedSkillsSet.response.403.messages.path`; array of string, optional)
- `result` (`rssFeedSkillsSet.response.403.result`; object, required)
- `success` (`rssFeedSkillsSet.response.403.success`; boolean, required)
  - one of `false`

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-signals/feeds/skills/methods/update/index.md
