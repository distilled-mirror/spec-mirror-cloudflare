---
title: "Get Threat Signals feed skills"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Threat Signals feed skills

Path: API Reference › Cloudforce One › Threat Signals › Feeds › Skills

`GET /accounts/{account_id}/cloudforce-one/v2/threat-signals/feeds/{feed_id}/skills`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/threat-signals/feeds/{feed_id}/skills`

Retrieves active non-IOC-context Managed Default Skills followed by active Custom Skills assigned to the feed, with each entry's source. Free Threat Signals accounts receive only those Managed Default Skills.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`rssFeedSkillsGet.path.account_id`; string, required)
- `feed_id` (`rssFeedSkillsGet.path.feed_id`; string, required) — UUID of the Threat Signals feed
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-signals feeds skills get <feed-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/threat-signals/feeds/$FEED_ID/skills \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const skill = await client.cloudforceOne.threatSignals.feeds.skills.get(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: 'account_id' },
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
skill = client.cloudforce_one.threat_signals.feeds.skills.get(
    feed_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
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
  skill, err := client.CloudforceOne.ThreatSignals.Feeds.Skills.Get(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    cloudforce_one.ThreatSignalFeedSkillGetParams{
      AccountID: cloudflare.F("account_id"),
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
    ]
  },
  "success": true
}
```

- `errors` (`rssFeedSkillsGet.response.200.errors`; array of object, required)
  - `message` (`rssFeedSkillsGet.response.200.errors.message`; string, required)
- `messages` (`rssFeedSkillsGet.response.200.messages`; array of object, required)
  - `message` (`rssFeedSkillsGet.response.200.messages.message`; string, required)
  - `code` (`rssFeedSkillsGet.response.200.messages.code`; number, optional)
  - `expected` (`rssFeedSkillsGet.response.200.messages.expected`; string, optional)
  - `path` (`rssFeedSkillsGet.response.200.messages.path`; array of string, optional)
- `result` (`rssFeedSkillsGet.response.200.result`; object, required)
  - `feed_id` (`rssFeedSkillsGet.response.200.result.feed_id`; string, required)
    - format: `uuid`
  - `skills` (`rssFeedSkillsGet.response.200.result.skills`; array of object, required)
    - `config` (`rssFeedSkillsGet.response.200.result.skills.config`; string, required, nullable) — JSON-encoded skill configuration. Always null for default skills.
    - `created_at` (`rssFeedSkillsGet.response.200.result.skills.created_at`; string, required)
    - `id` (`rssFeedSkillsGet.response.200.result.skills.id`; string, required)
    - `is_active` (`rssFeedSkillsGet.response.200.result.skills.is_active`; integer, required) — 1 when active, 0 when inactive.
    - `name` (`rssFeedSkillsGet.response.200.result.skills.name`; string, required)
    - `output_schema` (`rssFeedSkillsGet.response.200.result.skills.output_schema`; string, required, nullable) — JSON-encoded JSON Schema the skill output must satisfy.
    - `prompt` (`rssFeedSkillsGet.response.200.result.skills.prompt`; string, required)
    - `source` (`rssFeedSkillsGet.response.200.result.skills.source`; string, required) — `default` for Cloudforce One managed skills (read-only), `custom` for account skills.
      - one of `"default"`, `"custom"`
    - `type` (`rssFeedSkillsGet.response.200.result.skills.type`; string, required)
      - example: `"summary"`
    - `updated_at` (`rssFeedSkillsGet.response.200.result.skills.updated_at`; string, required)
- `success` (`rssFeedSkillsGet.response.200.success`; boolean, required)
  - one of `true`

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-signals/feeds/skills/methods/get/index.md
