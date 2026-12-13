---
title: "Generate Threat Signals article AI tags"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Generate Threat Signals article AI tags

Path: API Reference › Cloudforce One › Threat Signals › Articles › Tags

`POST /accounts/{account_id}/cloudforce-one/v2/threat-signals/articles/{article_id}/tag`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/threat-signals/articles/{article_id}/tag`

Runs the default AI tagging skill on an article and replaces its AI-applied tags.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`rssArticleTagGenerate.path.account_id`; string, required)
- `article_id` (`rssArticleTagGenerate.path.article_id`; string, required) — Threat Signals article UUID
  - format: `uuid`

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-signals articles tags generate <article-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/threat-signals/articles/$ARTICLE_ID/tag \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.cloudforceOne.threatSignals.articles.tags.generate(
  '182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e',
  { account_id: 'account_id' },
);

console.log(response.tag_skill_version);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.cloudforce_one.threat_signals.articles.tags.generate(
    article_id="182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    account_id="account_id",
)
print(response.tag_skill_version)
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
  response, err := client.CloudforceOne.ThreatSignals.Articles.Tags.Generate(
    context.TODO(),
    "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    cloudforce_one.ThreatSignalArticleTagGenerateParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.TagSkillVersion)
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
    "tag_skill_version": "string",
    "tags": [
      {
        "applied_by": "ai",
        "categoryId": "337f5e5d-288b-40d5-be14-901cc3acacc0",
        "uuid": "095be615-a8ad-4c33-8e9c-c7612fbf6c9f",
        "value": "string"
      }
    ]
  },
  "success": true
}
```

- `errors` (`rssArticleTagGenerate.response.200.errors`; array of object, required)
  - `message` (`rssArticleTagGenerate.response.200.errors.message`; string, required)
- `messages` (`rssArticleTagGenerate.response.200.messages`; array of object, required)
  - `message` (`rssArticleTagGenerate.response.200.messages.message`; string, required)
  - `code` (`rssArticleTagGenerate.response.200.messages.code`; number, optional)
  - `expected` (`rssArticleTagGenerate.response.200.messages.expected`; string, optional)
  - `path` (`rssArticleTagGenerate.response.200.messages.path`; array of string, optional)
- `result` (`rssArticleTagGenerate.response.200.result`; object, required)
  - `tag_skill_version` (`rssArticleTagGenerate.response.200.result.tag_skill_version`; string, required)
  - `tags` (`rssArticleTagGenerate.response.200.result.tags`; array of object, required) — Final hydrated assignment set; may be empty when no applicable tags are selected.
    - `applied_by` (`rssArticleTagGenerate.response.200.result.tags.applied_by`; string, required)
      - one of `"ai"`, `"analyst"`, `"system"`
    - `categoryId` (`rssArticleTagGenerate.response.200.result.tags.categoryId`; string, required, nullable)
      - format: `uuid`
    - `uuid` (`rssArticleTagGenerate.response.200.result.tags.uuid`; string, required)
      - format: `uuid`
    - `value` (`rssArticleTagGenerate.response.200.result.tags.value`; string, required)
- `success` (`rssArticleTagGenerate.response.200.success`; boolean, required)
  - one of `true`

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-signals/articles/tags/methods/generate/index.md
