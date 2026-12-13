---
title: "Get Threat Signals skill tag categories"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get Threat Signals skill tag categories

Path: API Reference › Cloudforce One › Threat Signals › Skills › Tag Categories

`GET /accounts/{account_id}/cloudforce-one/v2/threat-signals/skills/{skill_id}/tag-categories`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/threat-signals/skills/{skill_id}/tag-categories`

Retrieves the Tag Categories the managed default tagging skill may select tags from. This configures the managed default tagging skill, not Custom Skills.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`rssSkillTagCategoriesGet.path.account_id`; string, required)
- `skill_id` (`rssSkillTagCategoriesGet.path.skill_id`; string, required) — Must be default-tagging-skill; configures the managed default tagging skill
  - one of `"default-tagging-skill"`

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-signals skills tag-categories get <skill-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/threat-signals/skills/$SKILL_ID/tag-categories \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const tagCategory = await client.cloudforceOne.threatSignals.skills.tagCategories.get(
  'default-tagging-skill',
  { account_id: 'account_id' },
);

console.log(tagCategory.category_uuids);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
tag_category = client.cloudforce_one.threat_signals.skills.tag_categories.get(
    skill_id="default-tagging-skill",
    account_id="account_id",
)
print(tag_category.category_uuids)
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
  tagCategory, err := client.CloudforceOne.ThreatSignals.Skills.TagCategories.Get(
    context.TODO(),
    cloudforce_one.ThreatSignalSkillTagCategoryGetParamsSkillIDDefaultTaggingSkill,
    cloudforce_one.ThreatSignalSkillTagCategoryGetParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", tagCategory.CategoryUUIDs)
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
  "result": {
    "category_uuids": [
      "497f6eca-6276-4993-bfeb-53cbbbba6f08"
    ],
    "skill_id": "default-tagging-skill"
  },
  "success": true
}
```

- `errors` (`rssSkillTagCategoriesGet.response.200.errors`; array of object, required)
  - `message` (`rssSkillTagCategoriesGet.response.200.errors.message`; string, required)
- `result` (`rssSkillTagCategoriesGet.response.200.result`; object, required)
  - `category_uuids` (`rssSkillTagCategoriesGet.response.200.result.category_uuids`; array of string, required)
    - format: `uuid`
  - `skill_id` (`rssSkillTagCategoriesGet.response.200.result.skill_id`; string, required)
    - one of `"default-tagging-skill"`
- `success` (`rssSkillTagCategoriesGet.response.200.success`; boolean, required)
  - one of `true`

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-signals/skills/tag-categories/methods/get/index.md
