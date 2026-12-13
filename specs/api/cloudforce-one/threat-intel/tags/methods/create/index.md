---
title: "Create a tag"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Create a tag

Path: API Reference › Cloudforce One › Threat Intel › Tags

`POST /accounts/{account_id}/cloudforce-one/events/tags/create`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/cloudforce-one/events/tags/create`

Creates a tag in the account and returns the complete tag.

Accepted token permissions (at least one required): `Cloudforce One Write`, `Cloudforce One Read`.

## Authentication

- `api_token`, http bearer, header `Authorization`

## Path parameters

- `account_id` (`post_TagCreate.path.account_id`; string, required) — Account ID.

## Request body

- `value` (`post_TagCreate.value`; string, required)
  - example: `"APT28"`
- `activeDuration` (`post_TagCreate.activeDuration`; any of, optional)
  - any of the following:
    - `string`
    - `object`
      - `value` (`post_TagCreate.activeDuration.2.value`; string, required)
      - `confidence` (`post_TagCreate.activeDuration.2.confidence`; integer, optional)
        - maximum: `10` · minimum: `1`
      - `tlp` (`post_TagCreate.activeDuration.2.tlp`; string, optional)
        - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
- `actorCategory` (`post_TagCreate.actorCategory`; any of, optional)
  - any of the following:
    - `string`
    - `object`
      - `value` (`post_TagCreate.actorCategory.2.value`; string, required)
      - `confidence` (`post_TagCreate.actorCategory.2.confidence`; integer, optional)
        - maximum: `10` · minimum: `1`
      - `tlp` (`post_TagCreate.actorCategory.2.tlp`; string, optional)
        - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
- `aliasGroupNames` (`post_TagCreate.aliasGroupNames`; array of string, optional)
- `aliasGroupNamesInternal` (`post_TagCreate.aliasGroupNamesInternal`; array of string, optional)
- `aliases` (`post_TagCreate.aliases`; array of object, optional) — Structured aliases ({ value, confidence 1-10, tlp }). Public: returned to all accounts with per-entry TLP filtering (entries with tlp: purple are removed for non-CFONE accounts).
  - `value` (`post_TagCreate.aliases.value`; string, required)
    - example: `"Fancy Bear"`
  - `confidence` (`post_TagCreate.aliases.confidence`; integer, optional, nullable)
    - maximum: `10` · minimum: `1` · example: `8`
  - `tlp` (`post_TagCreate.aliases.tlp`; string, optional, nullable)
    - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"` · example: `"amber"`
- `attributionOrganization` (`post_TagCreate.attributionOrganization`; any of, optional)
  - any of the following:
    - `string`
    - `object`
      - `value` (`post_TagCreate.attributionOrganization.2.value`; string, required)
      - `confidence` (`post_TagCreate.attributionOrganization.2.confidence`; integer, optional)
        - maximum: `10` · minimum: `1`
      - `tlp` (`post_TagCreate.attributionOrganization.2.tlp`; string, optional)
        - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
- `categoryUuid` (`post_TagCreate.categoryUuid`; string, optional) — Tag type (category) UUID. Optional — when present, `properties` is validated against this category's schema. When absent, the tag is typeless and properties are accepted free-form.
  - example: `"12345678-1234-1234-1234-1234567890ab"`
- `confidence` (`post_TagCreate.confidence`; integer, optional) — Overall tag confidence (1-10). Optional.
  - maximum: `10` · minimum: `1` · example: `8`
- `dateOfDiscovery` (`post_TagCreate.dateOfDiscovery`; string, optional) — Date of discovery (ISO YYYY-MM-DD). Optional.
  - pattern: `^\d{4}-\d{2}-\d{2}$` · example: `"2024-01-15T00:00:00Z"`
- `description` (`post_TagCreate.description`; string, optional)
  - example: `"A suspected state-sponsored group."`
- `externalReferenceLinks` (`post_TagCreate.externalReferenceLinks`; array of string, optional)
- `externalReferences` (`post_TagCreate.externalReferences`; array of object, optional) — Structured external references ({ url, description }). Public: returned to all accounts.
  - `url` (`post_TagCreate.externalReferences.url`; string, required)
    - example: `"https://example.com/report"`
  - `description` (`post_TagCreate.externalReferences.description`; string, optional, nullable)
    - example: `"Vendor threat report"`
- `internalAliases` (`post_TagCreate.internalAliases`; array of object, optional) — Owner-private structured aliases ({ value, confidence 1-10, tlp }). Returned to the owning account and omitted from shared-catalog non-owner responses.
  - `value` (`post_TagCreate.internalAliases.value`; string, required)
    - example: `"Fancy Bear"`
  - `confidence` (`post_TagCreate.internalAliases.confidence`; integer, optional, nullable)
    - maximum: `10` · minimum: `1` · example: `8`
  - `tlp` (`post_TagCreate.internalAliases.tlp`; string, optional, nullable)
    - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"` · example: `"amber"`
- `internalDescription` (`post_TagCreate.internalDescription`; string, optional)
- `lastSeen` (`post_TagCreate.lastSeen`; string, optional)
- `motive` (`post_TagCreate.motive`; any of, optional)
  - any of the following:
    - `string`
    - `object`
      - `value` (`post_TagCreate.motive.2.value`; string, required)
      - `confidence` (`post_TagCreate.motive.2.confidence`; integer, optional)
        - maximum: `10` · minimum: `1`
      - `tlp` (`post_TagCreate.motive.2.tlp`; string, optional)
        - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
- `opsecLevel` (`post_TagCreate.opsecLevel`; any of, optional)
  - any of the following:
    - `string`
    - `object`
      - `value` (`post_TagCreate.opsecLevel.2.value`; string, required)
      - `confidence` (`post_TagCreate.opsecLevel.2.confidence`; integer, optional)
        - maximum: `10` · minimum: `1`
      - `tlp` (`post_TagCreate.opsecLevel.2.tlp`; string, optional)
        - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
- `originCountryISO` (`post_TagCreate.originCountryISO`; any of, optional)
  - any of the following:
    - `string`
    - `object`
      - `value` (`post_TagCreate.originCountryISO.2.value`; string, required)
      - `confidence` (`post_TagCreate.originCountryISO.2.confidence`; integer, optional)
        - maximum: `10` · minimum: `1`
      - `tlp` (`post_TagCreate.originCountryISO.2.tlp`; string, optional)
        - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
- `priority` (`post_TagCreate.priority`; any of, optional)
  - any of the following:
    - `number`
    - `object`
      - `value` (`post_TagCreate.priority.2.value`; number, required)
      - `confidence` (`post_TagCreate.priority.2.confidence`; integer, optional)
        - maximum: `10` · minimum: `1`
      - `tlp` (`post_TagCreate.priority.2.tlp`; string, optional)
        - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
- `properties` (`post_TagCreate.properties`; object, optional) — Structured metadata blob. Optional. When `categoryUuid` is given, validated against this category's schema on write. When typeless, accepted free-form. Use `{}` for a tag with no custom data.
- `sophisticationLevel` (`post_TagCreate.sophisticationLevel`; any of, optional)
  - any of the following:
    - `string`
    - `object`
      - `value` (`post_TagCreate.sophisticationLevel.2.value`; string, required)
      - `confidence` (`post_TagCreate.sophisticationLevel.2.confidence`; integer, optional)
        - maximum: `10` · minimum: `1`
      - `tlp` (`post_TagCreate.sophisticationLevel.2.tlp`; string, optional)
        - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
- `tlp` (`post_TagCreate.tlp`; string, optional) — Tag-level TLP handling marking. Optional. Allowed values: red, amber, amber-strict, green, clear, purple, amber+strict.
  - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"` · example: `"amber"`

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
  "description": "A suspected state-sponsored group.",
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
cf cloudforce-one threat-intel tags create \
    --value <value>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/cloudforce-one/events/tags/create \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"value":"APT28"}'
```

### TypeScript

```typescript
import Cloudflare from 'cloudflare';

const client = new Cloudflare({
  apiToken: process.env['CLOUDFLARE_API_TOKEN'], // This is the default and can be omitted
});

const tag = await client.cloudforceOne.threatEvents.tags.create({
  account_id: 'account_id',
  value: 'APT28',
});

console.log(tag.uuid);
```

### Python

```python
import os
from cloudflare import Cloudflare

client = Cloudflare(
    api_token=os.environ.get("CLOUDFLARE_API_TOKEN"),  # This is the default and can be omitted
)
tag = client.cloudforce_one.threat_events.tags.create(
    account_id="account_id",
    value="APT28",
)
print(tag.uuid)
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
  tag, err := client.CloudforceOne.ThreatEvents.Tags.New(context.TODO(), cloudforce_one.ThreatEventTagNewParams{
    AccountID: cloudflare.F("account_id"),
    Value: cloudflare.F("APT28"),
  })
  if err != nil {
    panic(err.Error())
  }
  fmt.Printf("%+v\n", tag.UUID)
}

```

## Responses

### 200

Returns the created tag.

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

- `uuid` (`post_TagCreate.response.200.uuid`; string, required)
  - example: `"12345678-1234-1234-1234-1234567890ab"`
- `value` (`post_TagCreate.response.200.value`; string, required)
  - example: `"APT28"`
- `activeDuration` (`post_TagCreate.response.200.activeDuration`; string, optional)
- `activeDuration_annotated` (`post_TagCreate.response.200.activeDuration_annotated`; object, optional, nullable)
  - `value` (`post_TagCreate.response.200.activeDuration_annotated.value`; string, required)
  - `tlp` (`post_TagCreate.response.200.activeDuration_annotated.tlp`; string, optional)
    - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
- `actorCategory` (`post_TagCreate.response.200.actorCategory`; string, optional)
- `actorCategory_annotated` (`post_TagCreate.response.200.actorCategory_annotated`; object, optional, nullable)
  - `value` (`post_TagCreate.response.200.actorCategory_annotated.value`; string, required)
  - `confidence` (`post_TagCreate.response.200.actorCategory_annotated.confidence`; number, optional)
  - `tlp` (`post_TagCreate.response.200.actorCategory_annotated.tlp`; string, optional)
    - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
- `aliasGroupNames` (`post_TagCreate.response.200.aliasGroupNames`; array of string, optional)
- `aliasGroupNamesInternal` (`post_TagCreate.response.200.aliasGroupNamesInternal`; array of string, optional)
- `aliases` (`post_TagCreate.response.200.aliases`; array of object, optional) — Structured aliases ({ value, confidence 1-10, tlp }). Public: returned to all accounts with per-entry TLP filtering (entries with tlp: purple are removed for non-CFONE accounts).
  - `value` (`post_TagCreate.response.200.aliases.value`; string, required)
    - example: `"Fancy Bear"`
  - `confidence` (`post_TagCreate.response.200.aliases.confidence`; integer, optional, nullable)
    - maximum: `10` · minimum: `1` · example: `8`
  - `tlp` (`post_TagCreate.response.200.aliases.tlp`; string, optional, nullable)
    - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"` · example: `"amber"`
- `attributionOrganization` (`post_TagCreate.response.200.attributionOrganization`; string, optional)
- `attributionOrganization_annotated` (`post_TagCreate.response.200.attributionOrganization_annotated`; object, optional, nullable)
  - `value` (`post_TagCreate.response.200.attributionOrganization_annotated.value`; string, required)
  - `confidence` (`post_TagCreate.response.200.attributionOrganization_annotated.confidence`; number, optional)
  - `tlp` (`post_TagCreate.response.200.attributionOrganization_annotated.tlp`; string, optional)
    - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
- `categoryName` (`post_TagCreate.response.200.categoryName`; string, optional)
  - example: `"Actor"`
- `categoryUuid` (`post_TagCreate.response.200.categoryUuid`; string, optional)
  - example: `"12345678-1234-1234-1234-1234567890ab"`
- `confidence` (`post_TagCreate.response.200.confidence`; integer, optional, nullable) — Overall tag confidence (1-10).
  - maximum: `10` · minimum: `1` · example: `8`
- `createdAt` (`post_TagCreate.response.200.createdAt`; string, optional)
- `dateOfDiscovery` (`post_TagCreate.response.200.dateOfDiscovery`; string, optional)
  - example: `"2024-01-15T00:00:00Z"`
- `description` (`post_TagCreate.response.200.description`; string, optional)
- `externalReferenceLinks` (`post_TagCreate.response.200.externalReferenceLinks`; array of string, optional)
- `externalReferences` (`post_TagCreate.response.200.externalReferences`; array of object, optional) — Structured external references ({ url, description }). Public: returned to all accounts.
  - `url` (`post_TagCreate.response.200.externalReferences.url`; string, required)
    - example: `"https://example.com/report"`
  - `description` (`post_TagCreate.response.200.externalReferences.description`; string, optional, nullable)
    - example: `"Vendor threat report"`
- `externalReferences_annotated` (`post_TagCreate.response.200.externalReferences_annotated`; array of object, optional, nullable)
  - `value` (`post_TagCreate.response.200.externalReferences_annotated.value`; string, required)
  - `tlp` (`post_TagCreate.response.200.externalReferences_annotated.tlp`; string, optional)
    - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
- `internalAliases` (`post_TagCreate.response.200.internalAliases`; array of object, optional) — Owner-private structured aliases ({ value, confidence 1-10, tlp }). Returned to the owning account and omitted from shared-catalog non-owner responses.
  - `value` (`post_TagCreate.response.200.internalAliases.value`; string, required)
    - example: `"Fancy Bear"`
  - `confidence` (`post_TagCreate.response.200.internalAliases.confidence`; integer, optional, nullable)
    - maximum: `10` · minimum: `1` · example: `8`
  - `tlp` (`post_TagCreate.response.200.internalAliases.tlp`; string, optional, nullable)
    - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"` · example: `"amber"`
- `internalDescription` (`post_TagCreate.response.200.internalDescription`; string, optional)
- `lastSeen` (`post_TagCreate.response.200.lastSeen`; string, optional)
- `motive` (`post_TagCreate.response.200.motive`; string, optional)
- `motive_annotated` (`post_TagCreate.response.200.motive_annotated`; object, optional, nullable)
  - `value` (`post_TagCreate.response.200.motive_annotated.value`; string, required)
  - `confidence` (`post_TagCreate.response.200.motive_annotated.confidence`; number, optional)
  - `tlp` (`post_TagCreate.response.200.motive_annotated.tlp`; string, optional)
    - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
- `opsecLevel` (`post_TagCreate.response.200.opsecLevel`; string, optional)
- `opsecLevel_annotated` (`post_TagCreate.response.200.opsecLevel_annotated`; object, optional, nullable)
  - `value` (`post_TagCreate.response.200.opsecLevel_annotated.value`; string, required)
  - `confidence` (`post_TagCreate.response.200.opsecLevel_annotated.confidence`; number, optional)
  - `tlp` (`post_TagCreate.response.200.opsecLevel_annotated.tlp`; string, optional)
    - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
- `originCountryISO` (`post_TagCreate.response.200.originCountryISO`; string, optional, nullable) — ISO country code (alpha-2 or alpha-3). Normalized to uppercase on read. Null when stored value is blank/whitespace.
- `originCountryISO_annotated` (`post_TagCreate.response.200.originCountryISO_annotated`; object, optional, nullable)
  - `value` (`post_TagCreate.response.200.originCountryISO_annotated.value`; string, required, nullable)
  - `confidence` (`post_TagCreate.response.200.originCountryISO_annotated.confidence`; number, optional)
  - `tlp` (`post_TagCreate.response.200.originCountryISO_annotated.tlp`; string, optional)
    - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
- `priority` (`post_TagCreate.response.200.priority`; number, optional)
- `priority_annotated` (`post_TagCreate.response.200.priority_annotated`; object, optional, nullable)
  - `value` (`post_TagCreate.response.200.priority_annotated.value`; number, required)
  - `tlp` (`post_TagCreate.response.200.priority_annotated.tlp`; string, optional)
    - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
- `properties` (`post_TagCreate.response.200.properties`; object, optional, nullable) — Parsed custom field values. Null when the tag has no custom fields.
- `sophisticationLevel` (`post_TagCreate.response.200.sophisticationLevel`; string, optional)
- `sophisticationLevel_annotated` (`post_TagCreate.response.200.sophisticationLevel_annotated`; object, optional, nullable)
  - `value` (`post_TagCreate.response.200.sophisticationLevel_annotated.value`; string, required)
  - `confidence` (`post_TagCreate.response.200.sophisticationLevel_annotated.confidence`; number, optional)
  - `tlp` (`post_TagCreate.response.200.sophisticationLevel_annotated.tlp`; string, optional)
    - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"`
- `tlp` (`post_TagCreate.response.200.tlp`; string, optional, nullable) — Tag-level TLP handling marking.
  - one of `"red"`, `"amber"`, `"amber-strict"`, `"green"`, `"clear"`, `"purple"`, `"amber+strict"` · example: `"amber"`
- `updatedAt` (`post_TagCreate.response.200.updatedAt`; string, optional)
- `version` (`post_TagCreate.response.200.version`; number, optional)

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

- `errors` (`post_TagCreate.response.400.errors`; array of object, required)
  - `message` (`post_TagCreate.response.400.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`post_TagCreate.response.400.result`; object, required)
- `success` (`post_TagCreate.response.400.success`; boolean, required)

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

- `errors` (`post_TagCreate.response.404.errors`; array of object, required)
  - `message` (`post_TagCreate.response.404.errors.message`; string, required)
    - example: `"An error occurred."`
- `result` (`post_TagCreate.response.404.result`; object, required)
- `success` (`post_TagCreate.response.404.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/cloudforce-one/threat-intel/tags/methods/create/index.md
