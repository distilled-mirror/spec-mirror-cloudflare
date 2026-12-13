---
title: "List tags"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List tags

Path: API Reference › Cloudforce One › Threat Intel › Tags

`GET /accounts/{account_id}/cloudforce-one/events/tags`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/tags`

Lists the account's tags. Use `search` to match tag values, `categoryUuid` to limit results to one category, and `filters` (a JSON array) to filter by fields such as `originCountryISO`, `actorCategory`, `motive`, or `priority`. Country filters accept alpha-2 or alpha-3 codes, names, or common aliases. Tags marked TLP:PURPLE are visible only to Cloudforce One.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_TagList.path.account_id`; string, required) — Account ID.

## Query parameters

- `page` (`get_TagList.query.page`; number, optional)
- `pageSize` (`get_TagList.query.pageSize`; number, optional)
- `search` (`get_TagList.query.search`; string, optional) — Free-text substring match on tag value AND custom-field properties. Searches case-insensitively inside both `Tag.value` and the serialized `Tag.properties` JSON blob (keys, values, and annotation metadata like confidence/tlp are all searchable). Same serialized-text tradeoff as `aliasGroupNames` — substrings can cross JSON boundaries.
- `categoryUuid` (`get_TagList.query.categoryUuid`; string, optional)
- `filters` (`get_TagList.query.filters`; array of object, optional) — Structured filters as a JSON array of {field, op, value} objects. Searchable fields: uuid, value, categoryName, description, dateOfDiscovery, tlp, confidence, actorCategory, motive, attributionOrganization, originCountryISO, aliases, externalReferences, opsecLevel, sophisticationLevel, activeDuration, priority, lastSeen, aliasGroupNames. Operators: equals, not, contains, startsWith, endsWith, gt, lt, gte, lte, like, in, find. Use 'in' for bulk OR within a single field, e.g. filters=[{"field":"originCountryISO","op":"in","value":["IR","CN"]}]. Multiple entries are AND-joined. Max 10 entries per request, max 100 values per 'in'. Per-field notes: `uuid` accepts only 'equals' and 'in' (other operators throw ValidationError) — matched against the canonical lowercase storage but callers may pass either case (the server lowercases before comparison); index-backed by the column's UNIQUE constraint and intended for batched UUID → tag resolution. `originCountryISO` uses its B-tree index for equals/not/in. `priority` uses its B-tree index for numeric comparisons. Other string columns (`actorCategory`, `motive`, etc.) are case-insensitive and unindexed; current catalog size makes this a non-issue. `endsWith` and `aliasGroupNames` contains/like are leading-wildcard scans and slow on large result sets. `aliasGroupNames` matches on the JSON-encoded text, so substrings can cross alias boundaries (a search for "apt28" will also match "apt280" if both appear in the same tag's alias list).
  - `field` (`get_TagList.query.filters.field`; string, required) — Tag field to search on. Allowed first-class fields: uuid, value, categoryName, description, dateOfDiscovery, tlp, confidence, actorCategory, motive, attributionOrganization, originCountryISO, aliases, externalReferences, opsecLevel, sophisticationLevel, activeDuration, priority, lastSeen, aliasGroupNames. Also supports properties.<key> to filter on custom field values (matches both raw values and annotated {value,confidence,tlp} shapes via COALESCE), and properties.<key>.tlp / properties.<key>.confidence to filter directly on annotation sub-fields.
    - example: `"value"`
  - `op` (`get_TagList.query.filters.op`; string, required) — Search operator. Use 'in' for bulk OR within a single field.
    - one of `"equals"`, `"not"`, `"gt"`, `"gte"`, `"lt"`, `"lte"`, `"like"`, `"contains"`, `"startsWith"`, `"endsWith"`, `"in"`, `"find"` · example: `"in"`
  - `value` (`get_TagList.query.filters.value`; any of, optional) — Search value. String or number for most operators. Array for 'in' (max 100 items).
    - any of the following:
      - `string`
      - `number`
      - `array<any of>`
        - any of the following:
          - `string`
          - `number`
- `cache` (`get_TagList.query.cache`; string, optional) — Cache strategy. 'from-graph' serves results from the graph-node KV cache when all requested UUIDs are cached; falls back to normal path on partial/zero hit.
  - one of `"from-graph"`

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel tags list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/tags \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const tags = await client.cloudforceOne.threatEvents.tags.list({ account_id: 'account_id' });

console.log(tags.pagination);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
tags = client.cloudforce_one.threat_events.tags.list(
    account_id="account_id",
)
print(tags.pagination)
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
  tags, err := client.CloudforceOne.ThreatEvents.Tags.List(context.TODO(), cloudforce_one.ThreatEventTagListParams{
    AccountID: cloudflare.F("account_id"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", tags.Pagination)
}

```

## Responses

### 200

Returns the owning account's complete tag projection.

#### Example

```json
{
  "pagination": {
    "page": 0,
    "pageSize": 0,
    "totalCount": 0,
    "totalPages": 0
  },
  "tags": [
    {
      "activeDuration": "string",
      "activeDuration_annotated": {
        "tlp": "red",
        "value": "string"
      },
      "actorCategory": "string",
      "actorCategory_annotated": {
        "confidence": 0,
        "tlp": "red",
        "value": "string"
      },
      "aliasGroupNames": [
        "string"
      ],
      "aliasGroupNamesInternal": [
        "string"
      ],
      "aliases": [
        {
          "confidence": 8,
          "tlp": "amber",
          "value": "Fancy Bear"
        }
      ],
      "attributionOrganization": "string",
      "attributionOrganization_annotated": {
        "confidence": 0,
        "tlp": "red",
        "value": "string"
      },
      "categoryName": "Actor",
      "categoryUuid": "12345678-1234-1234-1234-1234567890ab",
      "confidence": 8,
      "createdAt": "string",
      "dateOfDiscovery": "2024-01-15T00:00:00Z",
      "description": "string",
      "externalReferenceLinks": [
        "string"
      ],
      "externalReferences": [
        {
          "description": "Vendor threat report",
          "url": "https://example.com/report"
        }
      ],
      "externalReferences_annotated": [
        {
          "tlp": "red",
          "value": "string"
        }
      ],
      "internalAliases": [
        {
          "confidence": 8,
          "tlp": "amber",
          "value": "Fancy Bear"
        }
      ],
      "internalDescription": "string",
      "lastSeen": "string",
      "motive": "string",
      "motive_annotated": {
        "confidence": 0,
        "tlp": "red",
        "value": "string"
      },
      "opsecLevel": "string",
      "opsecLevel_annotated": {
        "confidence": 0,
        "tlp": "red",
        "value": "string"
      },
      "originCountryISO": "string",
      "originCountryISO_annotated": {
        "confidence": 0,
        "tlp": "red",
        "value": "string"
      },
      "priority": 0,
      "priority_annotated": {
        "tlp": "red",
        "value": 0
      },
      "properties": {},
      "sophisticationLevel": "string",
      "sophisticationLevel_annotated": {
        "confidence": 0,
        "tlp": "red",
        "value": "string"
      },
      "tlp": "amber",
      "updatedAt": "string",
      "uuid": "12345678-1234-1234-1234-1234567890ab",
      "value": "APT28",
      "version": 0
    }
  ]
}
```

- `pagination` (`get_TagList.response.200.pagination`; object, required)
  - `page` (`get_TagList.response.200.pagination.page`; number, required)
  - `pageSize` (`get_TagList.response.200.pagination.pageSize`; number, required)
  - `totalCount` (`get_TagList.response.200.pagination.totalCount`; number, required)
  - `totalPages` (`get_TagList.response.200.pagination.totalPages`; number, required)
- `tags` (`get_TagList.response.200.tags`; array of object, required)
  - `uuid` (`get_TagList.response.200.tags.uuid`; string, required)
    - example: `"12345678-1234-1234-1234-1234567890ab"`
  - `value` (`get_TagList.response.200.tags.value`; string, required)
    - example: `"APT28"`
  - `activeDuration` (`get_TagList.response.200.tags.activeDuration`; string, optional)
  - `activeDuration_annotated` (`get_TagList.response.200.tags.activeDuration_annotated`; object, optional, nullable)
    - `value` (`get_TagList.response.200.tags.activeDuration_annotated.value`; string, required)
    - `tlp` (`get_TagList.response.200.tags.activeDuration_annotated.tlp`; string, optional)
      - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
  - `actorCategory` (`get_TagList.response.200.tags.actorCategory`; string, optional)
  - `actorCategory_annotated` (`get_TagList.response.200.tags.actorCategory_annotated`; object, optional, nullable)
    - `value` (`get_TagList.response.200.tags.actorCategory_annotated.value`; string, required)
    - `confidence` (`get_TagList.response.200.tags.actorCategory_annotated.confidence`; number, optional)
    - `tlp` (`get_TagList.response.200.tags.actorCategory_annotated.tlp`; string, optional)
      - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
  - `aliasGroupNames` (`get_TagList.response.200.tags.aliasGroupNames`; array of string, optional)
  - `aliasGroupNamesInternal` (`get_TagList.response.200.tags.aliasGroupNamesInternal`; array of string, optional)
  - `aliases` (`get_TagList.response.200.tags.aliases`; array of object, optional) — Structured aliases ({ value, confidence 1-10, tlp }). Public: returned to all accounts with per-entry TLP filtering (entries with tlp: purple are removed for non-CFONE accounts).
    - `value` (`get_TagList.response.200.tags.aliases.value`; string, required)
      - example: `"Fancy Bear"`
    - `confidence` (`get_TagList.response.200.tags.aliases.confidence`; integer, optional, nullable)
      - maximum: `10` · minimum: `1` · example: `8`
    - `tlp` (`get_TagList.response.200.tags.aliases.tlp`; string, optional, nullable)
      - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"` · example: `"amber"`
  - `attributionOrganization` (`get_TagList.response.200.tags.attributionOrganization`; string, optional)
  - `attributionOrganization_annotated` (`get_TagList.response.200.tags.attributionOrganization_annotated`; object, optional, nullable)
    - `value` (`get_TagList.response.200.tags.attributionOrganization_annotated.value`; string, required)
    - `confidence` (`get_TagList.response.200.tags.attributionOrganization_annotated.confidence`; number, optional)
    - `tlp` (`get_TagList.response.200.tags.attributionOrganization_annotated.tlp`; string, optional)
      - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
  - `categoryName` (`get_TagList.response.200.tags.categoryName`; string, optional)
    - example: `"Actor"`
  - `categoryUuid` (`get_TagList.response.200.tags.categoryUuid`; string, optional)
    - example: `"12345678-1234-1234-1234-1234567890ab"`
  - `confidence` (`get_TagList.response.200.tags.confidence`; integer, optional, nullable) — Overall tag confidence (1-10).
    - maximum: `10` · minimum: `1` · example: `8`
  - `createdAt` (`get_TagList.response.200.tags.createdAt`; string, optional)
  - `dateOfDiscovery` (`get_TagList.response.200.tags.dateOfDiscovery`; string, optional)
    - example: `"2024-01-15T00:00:00Z"`
  - `description` (`get_TagList.response.200.tags.description`; string, optional)
  - `externalReferenceLinks` (`get_TagList.response.200.tags.externalReferenceLinks`; array of string, optional)
  - `externalReferences` (`get_TagList.response.200.tags.externalReferences`; array of object, optional) — Structured external references ({ url, description }). Public: returned to all accounts.
    - `url` (`get_TagList.response.200.tags.externalReferences.url`; string, required)
      - example: `"https://example.com/report"`
    - `description` (`get_TagList.response.200.tags.externalReferences.description`; string, optional, nullable)
      - example: `"Vendor threat report"`
  - `externalReferences_annotated` (`get_TagList.response.200.tags.externalReferences_annotated`; array of object, optional, nullable)
    - `value` (`get_TagList.response.200.tags.externalReferences_annotated.value`; string, required)
    - `tlp` (`get_TagList.response.200.tags.externalReferences_annotated.tlp`; string, optional)
      - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
  - `internalAliases` (`get_TagList.response.200.tags.internalAliases`; array of object, optional) — Owner-private structured aliases ({ value, confidence 1-10, tlp }). Returned to the owning account and omitted from shared-catalog non-owner responses.
    - `value` (`get_TagList.response.200.tags.internalAliases.value`; string, required)
      - example: `"Fancy Bear"`
    - `confidence` (`get_TagList.response.200.tags.internalAliases.confidence`; integer, optional, nullable)
      - maximum: `10` · minimum: `1` · example: `8`
    - `tlp` (`get_TagList.response.200.tags.internalAliases.tlp`; string, optional, nullable)
      - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"` · example: `"amber"`
  - `internalDescription` (`get_TagList.response.200.tags.internalDescription`; string, optional)
  - `lastSeen` (`get_TagList.response.200.tags.lastSeen`; string, optional)
  - `motive` (`get_TagList.response.200.tags.motive`; string, optional)
  - `motive_annotated` (`get_TagList.response.200.tags.motive_annotated`; object, optional, nullable)
    - `value` (`get_TagList.response.200.tags.motive_annotated.value`; string, required)
    - `confidence` (`get_TagList.response.200.tags.motive_annotated.confidence`; number, optional)
    - `tlp` (`get_TagList.response.200.tags.motive_annotated.tlp`; string, optional)
      - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
  - `opsecLevel` (`get_TagList.response.200.tags.opsecLevel`; string, optional)
  - `opsecLevel_annotated` (`get_TagList.response.200.tags.opsecLevel_annotated`; object, optional, nullable)
    - `value` (`get_TagList.response.200.tags.opsecLevel_annotated.value`; string, required)
    - `confidence` (`get_TagList.response.200.tags.opsecLevel_annotated.confidence`; number, optional)
    - `tlp` (`get_TagList.response.200.tags.opsecLevel_annotated.tlp`; string, optional)
      - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
  - `originCountryISO` (`get_TagList.response.200.tags.originCountryISO`; string, optional, nullable) — ISO country code (alpha-2 or alpha-3). Normalized to uppercase on read. Null when stored value is blank/whitespace.
  - `originCountryISO_annotated` (`get_TagList.response.200.tags.originCountryISO_annotated`; object, optional, nullable)
    - `value` (`get_TagList.response.200.tags.originCountryISO_annotated.value`; string, required, nullable)
    - `confidence` (`get_TagList.response.200.tags.originCountryISO_annotated.confidence`; number, optional)
    - `tlp` (`get_TagList.response.200.tags.originCountryISO_annotated.tlp`; string, optional)
      - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
  - `priority` (`get_TagList.response.200.tags.priority`; number, optional)
  - `priority_annotated` (`get_TagList.response.200.tags.priority_annotated`; object, optional, nullable)
    - `value` (`get_TagList.response.200.tags.priority_annotated.value`; number, required)
    - `tlp` (`get_TagList.response.200.tags.priority_annotated.tlp`; string, optional)
      - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
  - `properties` (`get_TagList.response.200.tags.properties`; object, optional, nullable) — Parsed custom field values. Null when the tag has no custom fields.
  - `sophisticationLevel` (`get_TagList.response.200.tags.sophisticationLevel`; string, optional)
  - `sophisticationLevel_annotated` (`get_TagList.response.200.tags.sophisticationLevel_annotated`; object, optional, nullable)
    - `value` (`get_TagList.response.200.tags.sophisticationLevel_annotated.value`; string, required)
    - `confidence` (`get_TagList.response.200.tags.sophisticationLevel_annotated.confidence`; number, optional)
    - `tlp` (`get_TagList.response.200.tags.sophisticationLevel_annotated.tlp`; string, optional)
      - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
  - `tlp` (`get_TagList.response.200.tags.tlp`; string, optional, nullable) — Tag-level TLP handling marking.
    - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"` · example: `"amber"`
  - `updatedAt` (`get_TagList.response.200.tags.updatedAt`; string, optional)
  - `version` (`get_TagList.response.200.tags.version`; number, optional)

### 400

Bad Request.

#### Example

```json
{
  "errors": [
    {
      "message": "An error occurred."
    }
  ],
  "result": {},
  "success": true
}
```

- `errors` (`get_TagList.response.400.errors`; array of object, required)
  - `message` (`get_TagList.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_TagList.response.400.result`; object, required)
- `success` (`get_TagList.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/tags/methods/list/index.md
