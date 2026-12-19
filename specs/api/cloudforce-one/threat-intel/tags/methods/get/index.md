---
title: "Get a tag"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get a tag

Path: API Reference › Cloudforce One › Threat Intel › Tags

`GET /accounts/{account_id}/cloudforce-one/events/tags/{tag_uuid}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/tags/{tag_uuid}`

Returns a tag by its UUID, including its custom fields (`properties`). Tags marked TLP:PURPLE are visible only to Cloudforce One.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`get_TagDetail.path.account_id`; string, required) — Account ID.
- `tag_uuid` (`get_TagDetail.path.tag_uuid`; string, required) — Tag UUID.

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel tags get <tag-uuid>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/tags/$TAG_UUID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Returns the owning account's complete tag projection, or the public projection of a shared-catalog actor.

#### Example

```json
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
  "dateOfDiscovery": "2024-01-15",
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
```

- `uuid` (`get_TagDetail.response.200.uuid`; string, required)
  - example: `"12345678-1234-1234-1234-1234567890ab"`
- `value` (`get_TagDetail.response.200.value`; string, required)
  - example: `"APT28"`
- `activeDuration` (`get_TagDetail.response.200.activeDuration`; string, optional)
- `activeDuration_annotated` (`get_TagDetail.response.200.activeDuration_annotated`; object, optional, nullable)
  - `value` (`get_TagDetail.response.200.activeDuration_annotated.value`; string, required)
  - `tlp` (`get_TagDetail.response.200.activeDuration_annotated.tlp`; string, optional)
    - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
- `actorCategory` (`get_TagDetail.response.200.actorCategory`; string, optional)
- `actorCategory_annotated` (`get_TagDetail.response.200.actorCategory_annotated`; object, optional, nullable)
  - `value` (`get_TagDetail.response.200.actorCategory_annotated.value`; string, required)
  - `confidence` (`get_TagDetail.response.200.actorCategory_annotated.confidence`; number, optional)
  - `tlp` (`get_TagDetail.response.200.actorCategory_annotated.tlp`; string, optional)
    - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
- `aliasGroupNames` (`get_TagDetail.response.200.aliasGroupNames`; array of string, optional)
- `aliasGroupNamesInternal` (`get_TagDetail.response.200.aliasGroupNamesInternal`; array of string, optional)
- `aliases` (`get_TagDetail.response.200.aliases`; array of object, optional) — Structured aliases ({ value, confidence 1-10, tlp }). Public: returned to all accounts with per-entry TLP filtering (entries with tlp: purple are removed for non-CFONE accounts).
  - `value` (`get_TagDetail.response.200.aliases.value`; string, required)
    - example: `"Fancy Bear"`
  - `confidence` (`get_TagDetail.response.200.aliases.confidence`; integer, optional, nullable)
    - maximum: `10` · minimum: `1` · example: `8`
  - `tlp` (`get_TagDetail.response.200.aliases.tlp`; string, optional, nullable)
    - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"` · example: `"amber"`
- `attributionOrganization` (`get_TagDetail.response.200.attributionOrganization`; string, optional)
- `attributionOrganization_annotated` (`get_TagDetail.response.200.attributionOrganization_annotated`; object, optional, nullable)
  - `value` (`get_TagDetail.response.200.attributionOrganization_annotated.value`; string, required)
  - `confidence` (`get_TagDetail.response.200.attributionOrganization_annotated.confidence`; number, optional)
  - `tlp` (`get_TagDetail.response.200.attributionOrganization_annotated.tlp`; string, optional)
    - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
- `categoryName` (`get_TagDetail.response.200.categoryName`; string, optional)
  - example: `"Actor"`
- `categoryUuid` (`get_TagDetail.response.200.categoryUuid`; string, optional)
  - example: `"12345678-1234-1234-1234-1234567890ab"`
- `confidence` (`get_TagDetail.response.200.confidence`; integer, optional, nullable) — Overall tag confidence (1-10).
  - maximum: `10` · minimum: `1` · example: `8`
- `createdAt` (`get_TagDetail.response.200.createdAt`; string, optional)
- `dateOfDiscovery` (`get_TagDetail.response.200.dateOfDiscovery`; string, optional)
  - example: `"2024-01-15"`
- `description` (`get_TagDetail.response.200.description`; string, optional)
- `externalReferenceLinks` (`get_TagDetail.response.200.externalReferenceLinks`; array of string, optional)
- `externalReferences` (`get_TagDetail.response.200.externalReferences`; array of object, optional) — Structured external references ({ url, description }). Public: returned to all accounts.
  - `url` (`get_TagDetail.response.200.externalReferences.url`; string, required)
    - example: `"https://example.com/report"`
  - `description` (`get_TagDetail.response.200.externalReferences.description`; string, optional, nullable)
    - example: `"Vendor threat report"`
- `externalReferences_annotated` (`get_TagDetail.response.200.externalReferences_annotated`; array of object, optional, nullable)
  - `value` (`get_TagDetail.response.200.externalReferences_annotated.value`; string, required)
  - `tlp` (`get_TagDetail.response.200.externalReferences_annotated.tlp`; string, optional)
    - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
- `internalAliases` (`get_TagDetail.response.200.internalAliases`; array of object, optional) — Owner-private structured aliases ({ value, confidence 1-10, tlp }). Returned to the owning account and omitted from shared-catalog non-owner responses.
  - `value` (`get_TagDetail.response.200.internalAliases.value`; string, required)
    - example: `"Fancy Bear"`
  - `confidence` (`get_TagDetail.response.200.internalAliases.confidence`; integer, optional, nullable)
    - maximum: `10` · minimum: `1` · example: `8`
  - `tlp` (`get_TagDetail.response.200.internalAliases.tlp`; string, optional, nullable)
    - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"` · example: `"amber"`
- `internalDescription` (`get_TagDetail.response.200.internalDescription`; string, optional)
- `lastSeen` (`get_TagDetail.response.200.lastSeen`; string, optional)
- `motive` (`get_TagDetail.response.200.motive`; string, optional)
- `motive_annotated` (`get_TagDetail.response.200.motive_annotated`; object, optional, nullable)
  - `value` (`get_TagDetail.response.200.motive_annotated.value`; string, required)
  - `confidence` (`get_TagDetail.response.200.motive_annotated.confidence`; number, optional)
  - `tlp` (`get_TagDetail.response.200.motive_annotated.tlp`; string, optional)
    - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
- `opsecLevel` (`get_TagDetail.response.200.opsecLevel`; string, optional)
- `opsecLevel_annotated` (`get_TagDetail.response.200.opsecLevel_annotated`; object, optional, nullable)
  - `value` (`get_TagDetail.response.200.opsecLevel_annotated.value`; string, required)
  - `confidence` (`get_TagDetail.response.200.opsecLevel_annotated.confidence`; number, optional)
  - `tlp` (`get_TagDetail.response.200.opsecLevel_annotated.tlp`; string, optional)
    - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
- `originCountryISO` (`get_TagDetail.response.200.originCountryISO`; string, optional, nullable) — ISO country code (alpha-2 or alpha-3). Normalized to uppercase on read. Null when stored value is blank/whitespace.
- `originCountryISO_annotated` (`get_TagDetail.response.200.originCountryISO_annotated`; object, optional, nullable)
  - `value` (`get_TagDetail.response.200.originCountryISO_annotated.value`; string, required, nullable)
  - `confidence` (`get_TagDetail.response.200.originCountryISO_annotated.confidence`; number, optional)
  - `tlp` (`get_TagDetail.response.200.originCountryISO_annotated.tlp`; string, optional)
    - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
- `priority` (`get_TagDetail.response.200.priority`; number, optional)
- `priority_annotated` (`get_TagDetail.response.200.priority_annotated`; object, optional, nullable)
  - `value` (`get_TagDetail.response.200.priority_annotated.value`; number, required)
  - `tlp` (`get_TagDetail.response.200.priority_annotated.tlp`; string, optional)
    - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
- `properties` (`get_TagDetail.response.200.properties`; object, optional, nullable) — Parsed custom field values. Null when the tag has no custom fields.
- `sophisticationLevel` (`get_TagDetail.response.200.sophisticationLevel`; string, optional)
- `sophisticationLevel_annotated` (`get_TagDetail.response.200.sophisticationLevel_annotated`; object, optional, nullable)
  - `value` (`get_TagDetail.response.200.sophisticationLevel_annotated.value`; string, required)
  - `confidence` (`get_TagDetail.response.200.sophisticationLevel_annotated.confidence`; number, optional)
  - `tlp` (`get_TagDetail.response.200.sophisticationLevel_annotated.tlp`; string, optional)
    - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
- `tlp` (`get_TagDetail.response.200.tlp`; string, optional, nullable) — Tag-level TLP handling marking.
  - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"` · example: `"amber"`
- `updatedAt` (`get_TagDetail.response.200.updatedAt`; string, optional)
- `version` (`get_TagDetail.response.200.version`; number, optional)

### 404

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

- `errors` (`get_TagDetail.response.404.errors`; array of object, required)
  - `message` (`get_TagDetail.response.404.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`get_TagDetail.response.404.result`; object, required)
- `success` (`get_TagDetail.response.404.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/tags/methods/get/index.md
