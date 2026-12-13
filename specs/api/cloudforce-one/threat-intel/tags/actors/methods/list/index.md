---
title: "List threat actors"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# List threat actors

Path: API Reference › Cloudforce One › Threat Intel › Tags › Actors

`GET /accounts/{account_id}/cloudforce-one/events/tags/categories/actors`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/tags/categories/actors`

Lists threat actors from the Cloudforce One actor catalog. Use `value` to match actor names and `filters` to filter by fields such as origin country. Accounts outside Cloudforce One receive only public fields: identity, description, discovery date, TLP, confidence, custom properties, origin country, public aliases, and external references. Fields such as internal aliases, attribution, motive, and OPSEC level are omitted.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_TaggedActorList.path.account_id`; string, required) — Account ID.

## Query parameters

- `page` (`get_TaggedActorList.query.page`; number, optional)
- `pageSize` (`get_TaggedActorList.query.pageSize`; number, optional)
- `value` (`get_TaggedActorList.query.value`; string, optional) — Free-text substring match on actor name (Tag.value).
- `filters` (`get_TaggedActorList.query.filters`; array of object, optional) — Structured filters as a JSON array of {field, op, value} objects. Same shape as the events search API. Common use: filter actors by country with filters=[{"field":"originCountryISO","op":"in","value":["IR","CN"]}]. Country values may be passed as alpha-2, alpha-3, name, or alias (e.g. "iran"). Max 10 entries per request, max 100 values per 'in'. Accounts other than the catalog owner may only filter on fields that are also public-readable (`uuid`, `value`, `categoryName`, `aliasGroupNames`, `originCountryISO`); filtering on a redacted field returns 400. `uuid` filters accept only the `equals` and `in` operators. Performance notes: `originCountryISO` uses its B-tree index for equals/in. `endsWith` and `aliasGroupNames` contains/like are leading-wildcard scans and slow on large result sets. `aliasGroupNames` matches on JSON-encoded text, so substrings can cross alias boundaries ("apt28" also matches "apt280" when both appear in the same tag's alias list).
  - `field` (`get_TaggedActorList.query.filters.field`; string, required) — Tag field to search on. Allowed first-class fields: uuid, value, categoryName, description, dateOfDiscovery, tlp, confidence, actorCategory, motive, attributionOrganization, originCountryISO, aliases, externalReferences, opsecLevel, sophisticationLevel, activeDuration, priority, lastSeen, aliasGroupNames. Also supports properties.<key> to filter on custom field values (matches both raw values and annotated {value,confidence,tlp} shapes via COALESCE), and properties.<key>.tlp / properties.<key>.confidence to filter directly on annotation sub-fields.
    - example: `"value"`
  - `op` (`get_TaggedActorList.query.filters.op`; string, required) — Search operator. Use 'in' for bulk OR within a single field.
    - one of `"equals"`, `"not"`, `"gt"`, `"gte"`, `"lt"`, `"lte"`, `"like"`, `"contains"`, `"startsWith"`, `"endsWith"`, `"in"`, `"find"` · example: `"in"`
  - `value` (`get_TaggedActorList.query.filters.value`; any of, optional) — Search value. String or number for most operators. Array for 'in' (max 100 items).
    - any of the following:
      - `string`
      - `number`
      - `array<any of>`
        - any of the following:
          - `string`
          - `number`

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel tags actors list
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/tags/categories/actors \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Returns a paginated list of known Actors. The catalog owner receives the full owner projection; other accounts receive its public subset.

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

- `pagination` (`get_TaggedActorList.response.200.pagination`; object, required)
  - `page` (`get_TaggedActorList.response.200.pagination.page`; number, required)
  - `pageSize` (`get_TaggedActorList.response.200.pagination.pageSize`; number, required)
  - `totalCount` (`get_TaggedActorList.response.200.pagination.totalCount`; number, required)
  - `totalPages` (`get_TaggedActorList.response.200.pagination.totalPages`; number, required)
- `tags` (`get_TaggedActorList.response.200.tags`; array of object, required)
  - `uuid` (`get_TaggedActorList.response.200.tags.uuid`; string, required)
    - example: `"12345678-1234-1234-1234-1234567890ab"`
  - `value` (`get_TaggedActorList.response.200.tags.value`; string, required)
    - example: `"APT28"`
  - `activeDuration` (`get_TaggedActorList.response.200.tags.activeDuration`; string, optional)
  - `activeDuration_annotated` (`get_TaggedActorList.response.200.tags.activeDuration_annotated`; object, optional, nullable)
    - `value` (`get_TaggedActorList.response.200.tags.activeDuration_annotated.value`; string, required)
    - `tlp` (`get_TaggedActorList.response.200.tags.activeDuration_annotated.tlp`; string, optional)
      - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
  - `actorCategory` (`get_TaggedActorList.response.200.tags.actorCategory`; string, optional)
  - `actorCategory_annotated` (`get_TaggedActorList.response.200.tags.actorCategory_annotated`; object, optional, nullable)
    - `value` (`get_TaggedActorList.response.200.tags.actorCategory_annotated.value`; string, required)
    - `confidence` (`get_TaggedActorList.response.200.tags.actorCategory_annotated.confidence`; number, optional)
    - `tlp` (`get_TaggedActorList.response.200.tags.actorCategory_annotated.tlp`; string, optional)
      - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
  - `aliasGroupNames` (`get_TaggedActorList.response.200.tags.aliasGroupNames`; array of string, optional)
  - `aliasGroupNamesInternal` (`get_TaggedActorList.response.200.tags.aliasGroupNamesInternal`; array of string, optional)
  - `aliases` (`get_TaggedActorList.response.200.tags.aliases`; array of object, optional) — Structured aliases ({ value, confidence 1-10, tlp }). Public: returned to all accounts with per-entry TLP filtering (entries with tlp: purple are removed for non-CFONE accounts).
    - `value` (`get_TaggedActorList.response.200.tags.aliases.value`; string, required)
      - example: `"Fancy Bear"`
    - `confidence` (`get_TaggedActorList.response.200.tags.aliases.confidence`; integer, optional, nullable)
      - maximum: `10` · minimum: `1` · example: `8`
    - `tlp` (`get_TaggedActorList.response.200.tags.aliases.tlp`; string, optional, nullable)
      - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"` · example: `"amber"`
  - `attributionOrganization` (`get_TaggedActorList.response.200.tags.attributionOrganization`; string, optional)
  - `attributionOrganization_annotated` (`get_TaggedActorList.response.200.tags.attributionOrganization_annotated`; object, optional, nullable)
    - `value` (`get_TaggedActorList.response.200.tags.attributionOrganization_annotated.value`; string, required)
    - `confidence` (`get_TaggedActorList.response.200.tags.attributionOrganization_annotated.confidence`; number, optional)
    - `tlp` (`get_TaggedActorList.response.200.tags.attributionOrganization_annotated.tlp`; string, optional)
      - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
  - `categoryName` (`get_TaggedActorList.response.200.tags.categoryName`; string, optional)
    - example: `"Actor"`
  - `categoryUuid` (`get_TaggedActorList.response.200.tags.categoryUuid`; string, optional)
    - example: `"12345678-1234-1234-1234-1234567890ab"`
  - `confidence` (`get_TaggedActorList.response.200.tags.confidence`; integer, optional, nullable) — Overall tag confidence (1-10).
    - maximum: `10` · minimum: `1` · example: `8`
  - `createdAt` (`get_TaggedActorList.response.200.tags.createdAt`; string, optional)
  - `dateOfDiscovery` (`get_TaggedActorList.response.200.tags.dateOfDiscovery`; string, optional)
    - example: `"2024-01-15T00:00:00Z"`
  - `description` (`get_TaggedActorList.response.200.tags.description`; string, optional)
  - `externalReferenceLinks` (`get_TaggedActorList.response.200.tags.externalReferenceLinks`; array of string, optional)
  - `externalReferences` (`get_TaggedActorList.response.200.tags.externalReferences`; array of object, optional) — Structured external references ({ url, description }). Public: returned to all accounts.
    - `url` (`get_TaggedActorList.response.200.tags.externalReferences.url`; string, required)
      - example: `"https://example.com/report"`
    - `description` (`get_TaggedActorList.response.200.tags.externalReferences.description`; string, optional, nullable)
      - example: `"Vendor threat report"`
  - `externalReferences_annotated` (`get_TaggedActorList.response.200.tags.externalReferences_annotated`; array of object, optional, nullable)
    - `value` (`get_TaggedActorList.response.200.tags.externalReferences_annotated.value`; string, required)
    - `tlp` (`get_TaggedActorList.response.200.tags.externalReferences_annotated.tlp`; string, optional)
      - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
  - `internalAliases` (`get_TaggedActorList.response.200.tags.internalAliases`; array of object, optional) — Owner-private structured aliases ({ value, confidence 1-10, tlp }). Returned to the owning account and omitted from shared-catalog non-owner responses.
    - `value` (`get_TaggedActorList.response.200.tags.internalAliases.value`; string, required)
      - example: `"Fancy Bear"`
    - `confidence` (`get_TaggedActorList.response.200.tags.internalAliases.confidence`; integer, optional, nullable)
      - maximum: `10` · minimum: `1` · example: `8`
    - `tlp` (`get_TaggedActorList.response.200.tags.internalAliases.tlp`; string, optional, nullable)
      - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"` · example: `"amber"`
  - `internalDescription` (`get_TaggedActorList.response.200.tags.internalDescription`; string, optional)
  - `lastSeen` (`get_TaggedActorList.response.200.tags.lastSeen`; string, optional)
  - `motive` (`get_TaggedActorList.response.200.tags.motive`; string, optional)
  - `motive_annotated` (`get_TaggedActorList.response.200.tags.motive_annotated`; object, optional, nullable)
    - `value` (`get_TaggedActorList.response.200.tags.motive_annotated.value`; string, required)
    - `confidence` (`get_TaggedActorList.response.200.tags.motive_annotated.confidence`; number, optional)
    - `tlp` (`get_TaggedActorList.response.200.tags.motive_annotated.tlp`; string, optional)
      - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
  - `opsecLevel` (`get_TaggedActorList.response.200.tags.opsecLevel`; string, optional)
  - `opsecLevel_annotated` (`get_TaggedActorList.response.200.tags.opsecLevel_annotated`; object, optional, nullable)
    - `value` (`get_TaggedActorList.response.200.tags.opsecLevel_annotated.value`; string, required)
    - `confidence` (`get_TaggedActorList.response.200.tags.opsecLevel_annotated.confidence`; number, optional)
    - `tlp` (`get_TaggedActorList.response.200.tags.opsecLevel_annotated.tlp`; string, optional)
      - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
  - `originCountryISO` (`get_TaggedActorList.response.200.tags.originCountryISO`; string, optional, nullable) — ISO country code (alpha-2 or alpha-3). Normalized to uppercase on read. Null when stored value is blank/whitespace.
  - `originCountryISO_annotated` (`get_TaggedActorList.response.200.tags.originCountryISO_annotated`; object, optional, nullable)
    - `value` (`get_TaggedActorList.response.200.tags.originCountryISO_annotated.value`; string, required, nullable)
    - `confidence` (`get_TaggedActorList.response.200.tags.originCountryISO_annotated.confidence`; number, optional)
    - `tlp` (`get_TaggedActorList.response.200.tags.originCountryISO_annotated.tlp`; string, optional)
      - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
  - `priority` (`get_TaggedActorList.response.200.tags.priority`; number, optional)
  - `priority_annotated` (`get_TaggedActorList.response.200.tags.priority_annotated`; object, optional, nullable)
    - `value` (`get_TaggedActorList.response.200.tags.priority_annotated.value`; number, required)
    - `tlp` (`get_TaggedActorList.response.200.tags.priority_annotated.tlp`; string, optional)
      - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
  - `properties` (`get_TaggedActorList.response.200.tags.properties`; object, optional, nullable) — Parsed custom field values. Null when the tag has no custom fields.
  - `sophisticationLevel` (`get_TaggedActorList.response.200.tags.sophisticationLevel`; string, optional)
  - `sophisticationLevel_annotated` (`get_TaggedActorList.response.200.tags.sophisticationLevel_annotated`; object, optional, nullable)
    - `value` (`get_TaggedActorList.response.200.tags.sophisticationLevel_annotated.value`; string, required)
    - `confidence` (`get_TaggedActorList.response.200.tags.sophisticationLevel_annotated.confidence`; number, optional)
    - `tlp` (`get_TaggedActorList.response.200.tags.sophisticationLevel_annotated.tlp`; string, optional)
      - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
  - `tlp` (`get_TaggedActorList.response.200.tags.tlp`; string, optional, nullable) — Tag-level TLP handling marking.
    - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"` · example: `"amber"`
  - `updatedAt` (`get_TaggedActorList.response.200.tags.updatedAt`; string, optional)
  - `version` (`get_TaggedActorList.response.200.tags.version`; number, optional)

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

- `errors` (`get_TaggedActorList.response.400.errors`; array of object, required)
  - `message` (`get_TaggedActorList.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_TaggedActorList.response.400.result`; object, required)
- `success` (`get_TaggedActorList.response.400.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/tags/actors/methods/list/index.md
