---
title: "Replace Threat Signals skill tag categories"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Replace Threat Signals skill tag categories

Path: API Reference › Cloudforce One › Threat Signals › Skills › Tag Categories

`PUT /accounts/{account_id}/cloudforce-one/v2/threat-signals/skills/{skill_id}/tag-categories`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/v2/threat-signals/skills/{skill_id}/tag-categories`

Replaces the Tag Categories the managed default tagging skill may select tags from. This configures the managed default tagging skill, not Custom Skills.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`rssSkillTagCategoriesReplace.path.account_id`; string, required)
- `skill_id` (`rssSkillTagCategoriesReplace.path.skill_id`; string, required) — Must be default-tagging-skill; configures the managed default tagging skill
  - one of `"default-tagging-skill"`

## Request body

- `category_uuids` (`rssSkillTagCategoriesReplace.category_uuids`; array of string, required) — Up to 100 unique tag category UUIDs that the managed default tagging skill may select tags from.
  - format: `uuid`

## Example request

```json
{
  "category_uuids": [
    "497f6eca-6276-4993-bfeb-53cbbbba6f08"
  ]
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-signals skills tag-categories update <skill-id> \
    --category-uuids <category-uuids>
```

### curl

```bash
curl -X PUT https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/v2/threat-signals/skills/$SKILL_ID/tag-categories \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"category_uuids":["<value>"]}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const tagCategory = await client.cloudforceOne.threatSignals.skills.tagCategories.update(
  'default-tagging-skill',
  { account_id: 'account_id', category_uuids: ['182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e'] },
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
tag_category = client.cloudforce_one.threat_signals.skills.tag_categories.update(
    skill_id="default-tagging-skill",
    account_id="account_id",
    category_uuids=["182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"],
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
  tagCategory, err := client.CloudforceOne.ThreatSignals.Skills.TagCategories.Update(
    context.TODO(),
    cloudforce_one.ThreatSignalSkillTagCategoryUpdateParamsSkillIDDefaultTaggingSkill,
    cloudforce_one.ThreatSignalSkillTagCategoryUpdateParams{
      AccountID: cloudflare.F("account_id"),
      CategoryUUIDs: cloudflare.F([]string{"182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e"}),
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

- `errors` (`rssSkillTagCategoriesReplace.response.200.errors`; array of object, required)
  - `message` (`rssSkillTagCategoriesReplace.response.200.errors.message`; string, required)
- `result` (`rssSkillTagCategoriesReplace.response.200.result`; object, required)
  - `category_uuids` (`rssSkillTagCategoriesReplace.response.200.result.category_uuids`; array of string, required)
    - format: `uuid`
  - `skill_id` (`rssSkillTagCategoriesReplace.response.200.result.skill_id`; string, required)
    - one of `"default-tagging-skill"`
- `success` (`rssSkillTagCategoriesReplace.response.200.success`; boolean, required)
  - one of `true`

### 4XX

Client error response.


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-signals/skills/tag-categories/methods/update/index.md
