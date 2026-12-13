---
title: "Update a tag"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Update a tag

Path: API Reference › Cloudforce One › Threat Intel › Tags

`PATCH /accounts/{account_id}/cloudforce-one/events/tags/{tag_uuid}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/tags/{tag_uuid}`

Updates the given fields of a tag and returns the complete tag.

Accepted token permissions (at least one required): `Cloudforce One Write`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`patch_TagUpdate.path.account_id`; string, required) — Account ID.
- `tag_uuid` (`patch_TagUpdate.path.tag_uuid`; string, required) — Tag UUID.

## Request body

- `activeDuration` (`patch_TagUpdate.activeDuration`; any of, optional)
  - any of the following:
    - `string`
    - `object`
      - `value` (`patch_TagUpdate.activeDuration.2.value`; string, required)
      - `confidence` (`patch_TagUpdate.activeDuration.2.confidence`; integer, optional)
        - maximum: `10` · minimum: `1`
      - `tlp` (`patch_TagUpdate.activeDuration.2.tlp`; string, optional)
        - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
- `actorCategory` (`patch_TagUpdate.actorCategory`; any of, optional)
  - any of the following:
    - `string`
    - `object`
      - `value` (`patch_TagUpdate.actorCategory.2.value`; string, required)
      - `confidence` (`patch_TagUpdate.actorCategory.2.confidence`; integer, optional)
        - maximum: `10` · minimum: `1`
      - `tlp` (`patch_TagUpdate.actorCategory.2.tlp`; string, optional)
        - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
- `aliasGroupNames` (`patch_TagUpdate.aliasGroupNames`; array of string, optional)
- `aliasGroupNamesInternal` (`patch_TagUpdate.aliasGroupNamesInternal`; array of string, optional)
- `aliases` (`patch_TagUpdate.aliases`; array of object, optional) — Structured aliases ({ value, confidence 1-10, tlp }). Public: returned to all accounts with per-entry TLP filtering (entries with tlp: purple are removed for non-CFONE accounts).
  - `value` (`patch_TagUpdate.aliases.value`; string, required)
    - example: `"Fancy Bear"`
  - `confidence` (`patch_TagUpdate.aliases.confidence`; integer, optional, nullable)
    - maximum: `10` · minimum: `1` · example: `8`
  - `tlp` (`patch_TagUpdate.aliases.tlp`; string, optional, nullable)
    - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"` · example: `"amber"`
- `attributionOrganization` (`patch_TagUpdate.attributionOrganization`; any of, optional)
  - any of the following:
    - `string`
    - `object`
      - `value` (`patch_TagUpdate.attributionOrganization.2.value`; string, required)
      - `confidence` (`patch_TagUpdate.attributionOrganization.2.confidence`; integer, optional)
        - maximum: `10` · minimum: `1`
      - `tlp` (`patch_TagUpdate.attributionOrganization.2.tlp`; string, optional)
        - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
- `categoryUuid` (`patch_TagUpdate.categoryUuid`; string, optional) — Tag type (category) UUID. When changed, existing `properties` are re-validated against the new category's schema (400 on mismatch). Set to null to unlink (typeless; properties stop being validated).
  - example: `"12345678-1234-1234-1234-1234567890ab"`
- `confidence` (`patch_TagUpdate.confidence`; integer, optional) — Overall tag confidence (1-10). Omit to preserve existing.
  - maximum: `10` · minimum: `1` · example: `8`
- `dateOfDiscovery` (`patch_TagUpdate.dateOfDiscovery`; string, optional) — Date of discovery (ISO YYYY-MM-DD). Omit to preserve existing.
  - pattern: `^\d{4}-\d{2}-\d{2}$` · example: `"2024-01-15T00:00:00Z"`
- `description` (`patch_TagUpdate.description`; string, optional)
- `externalReferenceLinks` (`patch_TagUpdate.externalReferenceLinks`; array of string, optional)
- `externalReferences` (`patch_TagUpdate.externalReferences`; array of object, optional) — Structured external references ({ url, description }). Public: returned to all accounts.
  - `url` (`patch_TagUpdate.externalReferences.url`; string, required)
    - example: `"https://example.com/report"`
  - `description` (`patch_TagUpdate.externalReferences.description`; string, optional, nullable)
    - example: `"Vendor threat report"`
- `internalAliases` (`patch_TagUpdate.internalAliases`; array of object, optional) — Owner-private structured aliases ({ value, confidence 1-10, tlp }). Returned to the owning account and omitted from shared-catalog non-owner responses.
  - `value` (`patch_TagUpdate.internalAliases.value`; string, required)
    - example: `"Fancy Bear"`
  - `confidence` (`patch_TagUpdate.internalAliases.confidence`; integer, optional, nullable)
    - maximum: `10` · minimum: `1` · example: `8`
  - `tlp` (`patch_TagUpdate.internalAliases.tlp`; string, optional, nullable)
    - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"` · example: `"amber"`
- `internalDescription` (`patch_TagUpdate.internalDescription`; string, optional)
- `lastSeen` (`patch_TagUpdate.lastSeen`; string, optional)
- `motive` (`patch_TagUpdate.motive`; any of, optional)
  - any of the following:
    - `string`
    - `object`
      - `value` (`patch_TagUpdate.motive.2.value`; string, required)
      - `confidence` (`patch_TagUpdate.motive.2.confidence`; integer, optional)
        - maximum: `10` · minimum: `1`
      - `tlp` (`patch_TagUpdate.motive.2.tlp`; string, optional)
        - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
- `opsecLevel` (`patch_TagUpdate.opsecLevel`; any of, optional)
  - any of the following:
    - `string`
    - `object`
      - `value` (`patch_TagUpdate.opsecLevel.2.value`; string, required)
      - `confidence` (`patch_TagUpdate.opsecLevel.2.confidence`; integer, optional)
        - maximum: `10` · minimum: `1`
      - `tlp` (`patch_TagUpdate.opsecLevel.2.tlp`; string, optional)
        - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
- `originCountryISO` (`patch_TagUpdate.originCountryISO`; any of, optional)
  - any of the following:
    - `string`
    - `object`
      - `value` (`patch_TagUpdate.originCountryISO.2.value`; string, required)
      - `confidence` (`patch_TagUpdate.originCountryISO.2.confidence`; integer, optional)
        - maximum: `10` · minimum: `1`
      - `tlp` (`patch_TagUpdate.originCountryISO.2.tlp`; string, optional)
        - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
- `priority` (`patch_TagUpdate.priority`; any of, optional)
  - any of the following:
    - `number`
    - `object`
      - `value` (`patch_TagUpdate.priority.2.value`; number, required)
      - `confidence` (`patch_TagUpdate.priority.2.confidence`; integer, optional)
        - maximum: `10` · minimum: `1`
      - `tlp` (`patch_TagUpdate.priority.2.tlp`; string, optional)
        - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
- `properties` (`patch_TagUpdate.properties`; object, optional) — Custom field values blob. When omitted, the existing value is preserved. When provided, performs a shallow per-key merge over the stored value (unmentioned keys are retained). Setting an individual key to null deletes that key. Validation runs against the merged result, so a partial update may omit a schema-required key if the stored value supplies it.
- `sophisticationLevel` (`patch_TagUpdate.sophisticationLevel`; any of, optional)
  - any of the following:
    - `string`
    - `object`
      - `value` (`patch_TagUpdate.sophisticationLevel.2.value`; string, required)
      - `confidence` (`patch_TagUpdate.sophisticationLevel.2.confidence`; integer, optional)
        - maximum: `10` · minimum: `1`
      - `tlp` (`patch_TagUpdate.sophisticationLevel.2.tlp`; string, optional)
        - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
- `tlp` (`patch_TagUpdate.tlp`; string, optional) — Tag-level TLP marking. Omit to preserve existing. Cannot be cleared to null.
  - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"` · example: `"amber"`
- `value` (`patch_TagUpdate.value`; string, optional)
  - example: `"APT28"`

## Example request

```json
{
  "activeDuration": "string",
  "actorCategory": "string",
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
  "categoryUuid": "12345678-1234-1234-1234-1234567890ab",
  "confidence": 8,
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
  "opsecLevel": "string",
  "originCountryISO": "string",
  "priority": 0,
  "properties": {},
  "sophisticationLevel": "string",
  "tlp": "amber",
  "value": "APT28"
}
```

## Code samples

### cf CLI

```cf
cf cloudforce-one threat-intel tags edit <tag-uuid>
```

### curl

```bash
curl -X PATCH https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/tags/$TAG_UUID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"categoryUuid":"12345678-1234-1234-1234-1234567890ab","confidence":8,"dateOfDiscovery":"2024-01-15T00:00:00Z","tlp":"amber","value":"APT28"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const response = await client.cloudforceOne.threatEvents.tags.edit('tag_uuid', {
  account_id: 'account_id',
});

console.log(response.uuid);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
response = client.cloudforce_one.threat_events.tags.edit(
    tag_uuid="tag_uuid",
    account_id="account_id",
)
print(response.uuid)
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
  response, err := client.CloudforceOne.ThreatEvents.Tags.Edit(
    context.TODO(),
    "tag_uuid",
    cloudforce_one.ThreatEventTagEditParams{
      AccountID: cloudflare.F("account_id"),
    },
  )
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", response.UUID)
}

```

## Responses

### 200

Returns the updated tag.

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
```

- `uuid` (`patch_TagUpdate.response.200.uuid`; string, required)
  - example: `"12345678-1234-1234-1234-1234567890ab"`
- `value` (`patch_TagUpdate.response.200.value`; string, required)
  - example: `"APT28"`
- `activeDuration` (`patch_TagUpdate.response.200.activeDuration`; string, optional)
- `activeDuration_annotated` (`patch_TagUpdate.response.200.activeDuration_annotated`; object, optional, nullable)
  - `value` (`patch_TagUpdate.response.200.activeDuration_annotated.value`; string, required)
  - `tlp` (`patch_TagUpdate.response.200.activeDuration_annotated.tlp`; string, optional)
    - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
- `actorCategory` (`patch_TagUpdate.response.200.actorCategory`; string, optional)
- `actorCategory_annotated` (`patch_TagUpdate.response.200.actorCategory_annotated`; object, optional, nullable)
  - `value` (`patch_TagUpdate.response.200.actorCategory_annotated.value`; string, required)
  - `confidence` (`patch_TagUpdate.response.200.actorCategory_annotated.confidence`; number, optional)
  - `tlp` (`patch_TagUpdate.response.200.actorCategory_annotated.tlp`; string, optional)
    - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
- `aliasGroupNames` (`patch_TagUpdate.response.200.aliasGroupNames`; array of string, optional)
- `aliasGroupNamesInternal` (`patch_TagUpdate.response.200.aliasGroupNamesInternal`; array of string, optional)
- `aliases` (`patch_TagUpdate.response.200.aliases`; array of object, optional) — Structured aliases ({ value, confidence 1-10, tlp }). Public: returned to all accounts with per-entry TLP filtering (entries with tlp: purple are removed for non-CFONE accounts).
  - `value` (`patch_TagUpdate.response.200.aliases.value`; string, required)
    - example: `"Fancy Bear"`
  - `confidence` (`patch_TagUpdate.response.200.aliases.confidence`; integer, optional, nullable)
    - maximum: `10` · minimum: `1` · example: `8`
  - `tlp` (`patch_TagUpdate.response.200.aliases.tlp`; string, optional, nullable)
    - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"` · example: `"amber"`
- `attributionOrganization` (`patch_TagUpdate.response.200.attributionOrganization`; string, optional)
- `attributionOrganization_annotated` (`patch_TagUpdate.response.200.attributionOrganization_annotated`; object, optional, nullable)
  - `value` (`patch_TagUpdate.response.200.attributionOrganization_annotated.value`; string, required)
  - `confidence` (`patch_TagUpdate.response.200.attributionOrganization_annotated.confidence`; number, optional)
  - `tlp` (`patch_TagUpdate.response.200.attributionOrganization_annotated.tlp`; string, optional)
    - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
- `categoryName` (`patch_TagUpdate.response.200.categoryName`; string, optional)
  - example: `"Actor"`
- `categoryUuid` (`patch_TagUpdate.response.200.categoryUuid`; string, optional)
  - example: `"12345678-1234-1234-1234-1234567890ab"`
- `confidence` (`patch_TagUpdate.response.200.confidence`; integer, optional, nullable) — Overall tag confidence (1-10).
  - maximum: `10` · minimum: `1` · example: `8`
- `createdAt` (`patch_TagUpdate.response.200.createdAt`; string, optional)
- `dateOfDiscovery` (`patch_TagUpdate.response.200.dateOfDiscovery`; string, optional)
  - example: `"2024-01-15T00:00:00Z"`
- `description` (`patch_TagUpdate.response.200.description`; string, optional)
- `externalReferenceLinks` (`patch_TagUpdate.response.200.externalReferenceLinks`; array of string, optional)
- `externalReferences` (`patch_TagUpdate.response.200.externalReferences`; array of object, optional) — Structured external references ({ url, description }). Public: returned to all accounts.
  - `url` (`patch_TagUpdate.response.200.externalReferences.url`; string, required)
    - example: `"https://example.com/report"`
  - `description` (`patch_TagUpdate.response.200.externalReferences.description`; string, optional, nullable)
    - example: `"Vendor threat report"`
- `externalReferences_annotated` (`patch_TagUpdate.response.200.externalReferences_annotated`; array of object, optional, nullable)
  - `value` (`patch_TagUpdate.response.200.externalReferences_annotated.value`; string, required)
  - `tlp` (`patch_TagUpdate.response.200.externalReferences_annotated.tlp`; string, optional)
    - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
- `internalAliases` (`patch_TagUpdate.response.200.internalAliases`; array of object, optional) — Owner-private structured aliases ({ value, confidence 1-10, tlp }). Returned to the owning account and omitted from shared-catalog non-owner responses.
  - `value` (`patch_TagUpdate.response.200.internalAliases.value`; string, required)
    - example: `"Fancy Bear"`
  - `confidence` (`patch_TagUpdate.response.200.internalAliases.confidence`; integer, optional, nullable)
    - maximum: `10` · minimum: `1` · example: `8`
  - `tlp` (`patch_TagUpdate.response.200.internalAliases.tlp`; string, optional, nullable)
    - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"` · example: `"amber"`
- `internalDescription` (`patch_TagUpdate.response.200.internalDescription`; string, optional)
- `lastSeen` (`patch_TagUpdate.response.200.lastSeen`; string, optional)
- `motive` (`patch_TagUpdate.response.200.motive`; string, optional)
- `motive_annotated` (`patch_TagUpdate.response.200.motive_annotated`; object, optional, nullable)
  - `value` (`patch_TagUpdate.response.200.motive_annotated.value`; string, required)
  - `confidence` (`patch_TagUpdate.response.200.motive_annotated.confidence`; number, optional)
  - `tlp` (`patch_TagUpdate.response.200.motive_annotated.tlp`; string, optional)
    - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
- `opsecLevel` (`patch_TagUpdate.response.200.opsecLevel`; string, optional)
- `opsecLevel_annotated` (`patch_TagUpdate.response.200.opsecLevel_annotated`; object, optional, nullable)
  - `value` (`patch_TagUpdate.response.200.opsecLevel_annotated.value`; string, required)
  - `confidence` (`patch_TagUpdate.response.200.opsecLevel_annotated.confidence`; number, optional)
  - `tlp` (`patch_TagUpdate.response.200.opsecLevel_annotated.tlp`; string, optional)
    - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
- `originCountryISO` (`patch_TagUpdate.response.200.originCountryISO`; string, optional, nullable) — ISO country code (alpha-2 or alpha-3). Normalized to uppercase on read. Null when stored value is blank/whitespace.
- `originCountryISO_annotated` (`patch_TagUpdate.response.200.originCountryISO_annotated`; object, optional, nullable)
  - `value` (`patch_TagUpdate.response.200.originCountryISO_annotated.value`; string, required, nullable)
  - `confidence` (`patch_TagUpdate.response.200.originCountryISO_annotated.confidence`; number, optional)
  - `tlp` (`patch_TagUpdate.response.200.originCountryISO_annotated.tlp`; string, optional)
    - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
- `priority` (`patch_TagUpdate.response.200.priority`; number, optional)
- `priority_annotated` (`patch_TagUpdate.response.200.priority_annotated`; object, optional, nullable)
  - `value` (`patch_TagUpdate.response.200.priority_annotated.value`; number, required)
  - `tlp` (`patch_TagUpdate.response.200.priority_annotated.tlp`; string, optional)
    - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
- `properties` (`patch_TagUpdate.response.200.properties`; object, optional, nullable) — Parsed custom field values. Null when the tag has no custom fields.
- `sophisticationLevel` (`patch_TagUpdate.response.200.sophisticationLevel`; string, optional)
- `sophisticationLevel_annotated` (`patch_TagUpdate.response.200.sophisticationLevel_annotated`; object, optional, nullable)
  - `value` (`patch_TagUpdate.response.200.sophisticationLevel_annotated.value`; string, required)
  - `confidence` (`patch_TagUpdate.response.200.sophisticationLevel_annotated.confidence`; number, optional)
  - `tlp` (`patch_TagUpdate.response.200.sophisticationLevel_annotated.tlp`; string, optional)
    - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
- `tlp` (`patch_TagUpdate.response.200.tlp`; string, optional, nullable) — Tag-level TLP handling marking.
  - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"` · example: `"amber"`
- `updatedAt` (`patch_TagUpdate.response.200.updatedAt`; string, optional)
- `version` (`patch_TagUpdate.response.200.version`; number, optional)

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

- `errors` (`patch_TagUpdate.response.400.errors`; array of object, required)
  - `message` (`patch_TagUpdate.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`patch_TagUpdate.response.400.result`; object, required)
- `success` (`patch_TagUpdate.response.400.success`; boolean, required)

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

- `errors` (`patch_TagUpdate.response.404.errors`; array of object, required)
  - `message` (`patch_TagUpdate.response.404.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`patch_TagUpdate.response.404.result`; object, required)
- `success` (`patch_TagUpdate.response.404.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/tags/methods/edit/index.md
