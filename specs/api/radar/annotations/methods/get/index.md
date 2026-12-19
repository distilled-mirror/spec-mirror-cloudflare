---
title: "Get annotation by ID"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get annotation by ID

Path: API Reference › Radar › Annotations

`GET /radar/annotations/{id}`

URL: `https://api.cloudflare.com/client/v4/radar/annotations/{id}`

Retrieves a single annotation by ID.

Accepted token permissions (at least one required): `Radar Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `id` (`radar-get-annotation-by-id.path.id`; string, required) — Annotation ID.
  - pattern: `^[1-9]\d{0,18}$` · example: `"550"`

## Query parameters

- `format` (`radar-get-annotation-by-id.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"JSON"`

## Code samples

### cf CLI

```cf
cf radar annotations get <id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/annotations/$ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Successful response.

#### Example

```json
{
  "result": {
    "annotation": {
      "asns": [
        189
      ],
      "asnsDetails": [
        {
          "asn": "189",
          "location": {
            "code": "US",
            "name": "United States"
          },
          "name": "LUMEN-LEGACY-L3-PARTITION"
        }
      ],
      "dataSource": "ALL",
      "description": "example",
      "endDate": "2019-08-24T14:15:22Z",
      "entities": [
        {
          "entityLocation": "PT",
          "entityName": "GPTBot",
          "entityType": "BOT",
          "entityValue": "gptbot"
        }
      ],
      "eventType": "OUTAGE",
      "geoIds": [
        "2267057"
      ],
      "id": "550",
      "linkedUrl": "http://example.com",
      "locations": [
        "US"
      ],
      "locationsDetails": [
        {
          "code": "US",
          "name": "United States"
        }
      ],
      "origins": [
        "amazon-us-east-1"
      ],
      "originsDetails": [
        {
          "name": "us-east-1 Amazon Web Services",
          "origin": "amazon-us-east-1"
        }
      ],
      "outage": {
        "outageCause": "CABLE_CUT",
        "outageType": "NATIONWIDE"
      },
      "scope": "Colima, Michoacán, México",
      "startDate": "2019-08-24T14:15:22Z",
      "tags": [
        "string"
      ]
    }
  },
  "success": true
}
```

- `result` (`radar-get-annotation-by-id.response.200.result`; object, required)
  - `annotation` (`radar-get-annotation-by-id.response.200.result.annotation`; object, required)
    - `asns` (`radar-get-annotation-by-id.response.200.result.annotation.asns`; array of integer, required)
    - `asnsDetails` (`radar-get-annotation-by-id.response.200.result.annotation.asnsDetails`; array of object, required)
      - `asn` (`radar-get-annotation-by-id.response.200.result.annotation.asnsDetails.asn`; string, required)
        - example: `"189"`
      - `location` (`radar-get-annotation-by-id.response.200.result.annotation.asnsDetails.location`; object, required, nullable)
        - `code` (`radar-get-annotation-by-id.response.200.result.annotation.asnsDetails.location.code`; string, required)
          - example: `"US"`
        - `name` (`radar-get-annotation-by-id.response.200.result.annotation.asnsDetails.location.name`; string, required)
          - example: `"United States"`
      - `name` (`radar-get-annotation-by-id.response.200.result.annotation.asnsDetails.name`; string, required, nullable)
        - example: `"LUMEN-LEGACY-L3-PARTITION"`
    - `dataSource` (`radar-get-annotation-by-id.response.200.result.annotation.dataSource`; string, required)
      - example: `"ALL"`
    - `description` (`radar-get-annotation-by-id.response.200.result.annotation.description`; string, required, nullable)
      - example: `"example"`
    - `endDate` (`radar-get-annotation-by-id.response.200.result.annotation.endDate`; string, required, nullable)
      - format: `date-time`
    - `entities` (`radar-get-annotation-by-id.response.200.result.annotation.entities`; array of object, required)
      - `entityLocation` (`radar-get-annotation-by-id.response.200.result.annotation.entities.entityLocation`; string, required, nullable) — Alpha-2 code of the country the entity belongs to (GEOLOCATION and AS entities only).
        - example: `"PT"`
      - `entityName` (`radar-get-annotation-by-id.response.200.result.annotation.entities.entityName`; string, required, nullable)
        - example: `"GPTBot"`
      - `entityType` (`radar-get-annotation-by-id.response.200.result.annotation.entities.entityType`; string, required)
        - example: `"BOT"`
      - `entityValue` (`radar-get-annotation-by-id.response.200.result.annotation.entities.entityValue`; string, required)
        - example: `"gptbot"`
    - `eventType` (`radar-get-annotation-by-id.response.200.result.annotation.eventType`; string, required)
      - example: `"OUTAGE"`
    - `geoIds` (`radar-get-annotation-by-id.response.200.result.annotation.geoIds`; array of string, required)
    - `id` (`radar-get-annotation-by-id.response.200.result.annotation.id`; string, required)
      - example: `"550"`
    - `linkedUrl` (`radar-get-annotation-by-id.response.200.result.annotation.linkedUrl`; string, required, nullable)
      - example: `"http://example.com"`
    - `locations` (`radar-get-annotation-by-id.response.200.result.annotation.locations`; array of string, required)
    - `locationsDetails` (`radar-get-annotation-by-id.response.200.result.annotation.locationsDetails`; array of object, required)
      - `code` (`radar-get-annotation-by-id.response.200.result.annotation.locationsDetails.code`; string, required)
        - example: `"US"`
      - `name` (`radar-get-annotation-by-id.response.200.result.annotation.locationsDetails.name`; string, required)
        - example: `"United States"`
    - `origins` (`radar-get-annotation-by-id.response.200.result.annotation.origins`; array of string, required)
    - `originsDetails` (`radar-get-annotation-by-id.response.200.result.annotation.originsDetails`; array of object, required)
      - `name` (`radar-get-annotation-by-id.response.200.result.annotation.originsDetails.name`; string, required, nullable)
        - example: `"us-east-1 Amazon Web Services"`
      - `origin` (`radar-get-annotation-by-id.response.200.result.annotation.originsDetails.origin`; string, required)
        - example: `"amazon-us-east-1"`
    - `outage` (`radar-get-annotation-by-id.response.200.result.annotation.outage`; object, required, nullable)
      - `outageCause` (`radar-get-annotation-by-id.response.200.result.annotation.outage.outageCause`; string, required)
        - example: `"CABLE_CUT"`
      - `outageType` (`radar-get-annotation-by-id.response.200.result.annotation.outage.outageType`; string, required)
        - example: `"NATIONWIDE"`
    - `scope` (`radar-get-annotation-by-id.response.200.result.annotation.scope`; string, required, nullable)
      - example: `"Colima, Michoacán, México"`
    - `startDate` (`radar-get-annotation-by-id.response.200.result.annotation.startDate`; string, required)
      - format: `date-time`
    - `tags` (`radar-get-annotation-by-id.response.200.result.annotation.tags`; array of string, required)
- `success` (`radar-get-annotation-by-id.response.200.success`; boolean, required)
  - example: `true`

### 404

Not found.

#### Example

```json
{
  "error": "Not Found."
}
```

- `error` (`radar-get-annotation-by-id.response.404.error`; string, required)
  - example: `"Not Found."`


Source: https://docs.cf-api-docs.workers.dev/api/radar/annotations/methods/get/index.md
