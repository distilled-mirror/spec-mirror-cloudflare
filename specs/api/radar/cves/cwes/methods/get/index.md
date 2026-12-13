---
title: "Get CWE details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get CWE details

Path: API Reference › Radar › Cves › Cwes

`GET /radar/cves/cwes/{cwe_id}`

URL: `https://api.cloudflare.com/client/v4/radar/cves/cwes/{cwe_id}`

Retrieves everything MITRE's CWE catalog keeps about a weakness, category, grouping or view, synced weekly: what CVE details show, plus background details, technical nuance, notes, references and every observed example. Fields MITRE gives nothing for are left out.

Accepted token permissions (at least one required): `User Details Write`, `User Details Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `cwe_id` (`radar-get-cve-cwe.path.cwe_id`; string, required) — CWE ID, with or without its `CWE-` prefix.
  - pattern: `^(CWE-)?\d+$/i` · example: `"CWE-502"`

## Query parameters

- `format` (`radar-get-cve-cwe.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"json"`

## Code samples

### cf CLI

```cf
cf radar cves cwes get <cwe-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/cves/cwes/$CWE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Successful response.

#### Example

```json
{
  "result": {
    "cwe": {
      "abstraction": "string",
      "affectedResources": [
        "string"
      ],
      "alternateTerms": [
        {
          "description": "string",
          "term": "string"
        }
      ],
      "attackPatterns": [
        "string"
      ],
      "backgroundDetails": [
        "string"
      ],
      "consequences": [
        {
          "impacts": [
            "string"
          ],
          "likelihood": "string",
          "note": "string",
          "scopes": [
            "string"
          ]
        }
      ],
      "description": "string",
      "detectionMethods": [
        {
          "description": "string",
          "effectiveness": "string",
          "effectivenessNotes": "string",
          "method": "string"
        }
      ],
      "extendedDescription": "string",
      "functionalAreas": [
        "string"
      ],
      "id": "CWE-502",
      "introduction": [
        {
          "note": "string",
          "phase": "string"
        }
      ],
      "kind": "WEAKNESS",
      "likelihoodOfExploit": "string",
      "mappingUsage": "string",
      "mitigations": [
        {
          "description": "string",
          "effectiveness": "string",
          "effectivenessNotes": "string",
          "phases": [
            "string"
          ],
          "strategy": "string"
        }
      ],
      "modified": "2025-04-03T00:00:00Z",
      "name": "Deserialization of Untrusted Data",
      "notes": [
        {
          "text": "string",
          "type": "string"
        }
      ],
      "observedExamples": [
        {
          "description": "string",
          "reference": "string"
        }
      ],
      "ordinalities": [
        {
          "description": "string",
          "ordinality": "string"
        }
      ],
      "parents": [
        {
          "id": "CWE-913",
          "name": "string"
        }
      ],
      "platforms": {
        "architectures": [
          {
            "name": "string",
            "prevalence": "string"
          }
        ],
        "languages": [
          {
            "name": "string",
            "prevalence": "string"
          }
        ],
        "operatingSystems": [
          {
            "name": "string",
            "prevalence": "string"
          }
        ],
        "technologies": [
          {
            "name": "string",
            "prevalence": "string"
          }
        ]
      },
      "references": [
        {
          "authors": [
            "string"
          ],
          "id": "REF-6",
          "publication": "string",
          "publisher": "string",
          "section": "string",
          "title": "string",
          "url": "string",
          "year": "string"
        }
      ],
      "relatedWeaknesses": [
        {
          "id": "CWE-913",
          "nature": "string",
          "view": "string"
        }
      ],
      "status": "string",
      "submitted": "2006-07-19T00:00:00Z",
      "taxonomyMappings": [
        {
          "fit": "string",
          "id": "A1",
          "name": "string",
          "taxonomy": "OWASP Top Ten 2004"
        }
      ],
      "technicalNuance": "string"
    }
  },
  "success": true
}
```

- `result` (`radar-get-cve-cwe.response.200.result`; object, required)
  - `cwe` (`radar-get-cve-cwe.response.200.result.cwe`; object, required) — MITRE's CWE entry.
    - `id` (`radar-get-cve-cwe.response.200.result.cwe.id`; string, required) — The CWE ID.
      - example: `"CWE-502"`
    - `kind` (`radar-get-cve-cwe.response.200.result.cwe.kind`; string, required) — What the entry is in MITRE's catalog.
      - one of `"WEAKNESS"`, `"CATEGORY"`, `"GROUPING"`, `"VIEW"`
    - `name` (`radar-get-cve-cwe.response.200.result.cwe.name`; string, required) — MITRE's name.
      - example: `"Deserialization of Untrusted Data"`
    - `status` (`radar-get-cve-cwe.response.200.result.cwe.status`; string, required) — MITRE's status, e.g. `Draft`.
    - `abstraction` (`radar-get-cve-cwe.response.200.result.cwe.abstraction`; string, optional) — MITRE's value, e.g. `Pillar`, `Class`, `Base`, `Variant`, `Compound`.
    - `affectedResources` (`radar-get-cve-cwe.response.200.result.cwe.affectedResources`; array of string, optional) — Resources it affects, e.g. `Memory`.
    - `alternateTerms` (`radar-get-cve-cwe.response.200.result.cwe.alternateTerms`; array of object, optional) — Other names for it.
      - `term` (`radar-get-cve-cwe.response.200.result.cwe.alternateTerms.term`; string, required) — Another name for it.
      - `description` (`radar-get-cve-cwe.response.200.result.cwe.alternateTerms.description`; string, optional) — Where the name is used.
    - `attackPatterns` (`radar-get-cve-cwe.response.200.result.cwe.attackPatterns`; array of string, optional) — IDs of CAPEC attack patterns that exploit it.
    - `backgroundDetails` (`radar-get-cve-cwe.response.200.result.cwe.backgroundDetails`; array of string, optional) — Background to understand it.
    - `consequences` (`radar-get-cve-cwe.response.200.result.cwe.consequences`; array of object, optional) — What exploiting it can lead to.
      - `impacts` (`radar-get-cve-cwe.response.200.result.cwe.consequences.impacts`; array of string, required) — How, e.g. `Read Memory`.
      - `scopes` (`radar-get-cve-cwe.response.200.result.cwe.consequences.scopes`; array of string, required) — What it hits, e.g. `Confidentiality`.
      - `likelihood` (`radar-get-cve-cwe.response.200.result.cwe.consequences.likelihood`; string, optional) — MITRE's value, e.g. `High`, `Medium`, `Low`.
      - `note` (`radar-get-cve-cwe.response.200.result.cwe.consequences.note`; string, optional) — More about the consequence.
    - `description` (`radar-get-cve-cwe.response.200.result.cwe.description`; string, optional) — MITRE's description.
    - `detectionMethods` (`radar-get-cve-cwe.response.200.result.cwe.detectionMethods`; array of object, optional) — Ways to detect it.
      - `method` (`radar-get-cve-cwe.response.200.result.cwe.detectionMethods.method`; string, required) — The method, e.g. `Automated Static Analysis`.
      - `description` (`radar-get-cve-cwe.response.200.result.cwe.detectionMethods.description`; string, optional) — How it detects the weakness.
      - `effectiveness` (`radar-get-cve-cwe.response.200.result.cwe.detectionMethods.effectiveness`; string, optional) — MITRE's rating, e.g. `High`.
      - `effectivenessNotes` (`radar-get-cve-cwe.response.200.result.cwe.detectionMethods.effectivenessNotes`; string, optional) — More about how effective it is.
    - `extendedDescription` (`radar-get-cve-cwe.response.200.result.cwe.extendedDescription`; string, optional) — MITRE's longer description.
    - `functionalAreas` (`radar-get-cve-cwe.response.200.result.cwe.functionalAreas`; array of string, optional) — Functional areas it shows up in, e.g. `Authentication`.
    - `introduction` (`radar-get-cve-cwe.response.200.result.cwe.introduction`; array of object, optional) — When in the lifecycle it gets introduced.
      - `phase` (`radar-get-cve-cwe.response.200.result.cwe.introduction.phase`; string, required) — The phase, e.g. `Implementation`.
      - `note` (`radar-get-cve-cwe.response.200.result.cwe.introduction.note`; string, optional) — How it gets introduced then.
    - `likelihoodOfExploit` (`radar-get-cve-cwe.response.200.result.cwe.likelihoodOfExploit`; string, optional) — MITRE's value, e.g. `High`, `Medium`, `Low`.
    - `mappingUsage` (`radar-get-cve-cwe.response.200.result.cwe.mappingUsage`; string, optional) — Whether CVEs should cite it.
    - `mitigations` (`radar-get-cve-cwe.response.200.result.cwe.mitigations`; array of object, optional) — Ways to prevent it or limit its impact.
      - `description` (`radar-get-cve-cwe.response.200.result.cwe.mitigations.description`; string, required) — What to do.
      - `phases` (`radar-get-cve-cwe.response.200.result.cwe.mitigations.phases`; array of string, required) — When to apply it, e.g. `Implementation`.
      - `effectiveness` (`radar-get-cve-cwe.response.200.result.cwe.mitigations.effectiveness`; string, optional) — MITRE's rating, e.g. `High`.
      - `effectivenessNotes` (`radar-get-cve-cwe.response.200.result.cwe.mitigations.effectivenessNotes`; string, optional) — More about how effective it is.
      - `strategy` (`radar-get-cve-cwe.response.200.result.cwe.mitigations.strategy`; string, optional) — The strategy, e.g. `Input Validation`.
    - `modified` (`radar-get-cve-cwe.response.200.result.cwe.modified`; string, optional) — When MITRE last changed it, `YYYY-MM-DD`.
      - example: `"2025-04-03T00:00:00Z"`
    - `notes` (`radar-get-cve-cwe.response.200.result.cwe.notes`; array of object, optional) — MITRE's notes.
      - `text` (`radar-get-cve-cwe.response.200.result.cwe.notes.text`; string, required) — The note.
      - `type` (`radar-get-cve-cwe.response.200.result.cwe.notes.type`; string, optional) — e.g. `Relationship`, `Terminology`.
    - `observedExamples` (`radar-get-cve-cwe.response.200.result.cwe.observedExamples`; array of object, optional) — Real vulnerabilities that show it.
      - `description` (`radar-get-cve-cwe.response.200.result.cwe.observedExamples.description`; string, required) — How it shows the weakness.
      - `reference` (`radar-get-cve-cwe.response.200.result.cwe.observedExamples.reference`; string, required) — The example, usually a CVE ID.
    - `ordinalities` (`radar-get-cve-cwe.response.200.result.cwe.ordinalities`; array of object, optional) — Whether it occurs on its own or results from another weakness.
      - `ordinality` (`radar-get-cve-cwe.response.200.result.cwe.ordinalities.ordinality`; string, required) — `Primary`, `Resultant` or `Indirect`.
      - `description` (`radar-get-cve-cwe.response.200.result.cwe.ordinalities.description`; string, optional) — When it applies.
    - `parents` (`radar-get-cve-cwe.response.200.result.cwe.parents`; array of object, optional) — The CWEs it's a child of in the Research Concepts view (CWE-1000), else in any view, primary first.
      - `id` (`radar-get-cve-cwe.response.200.result.cwe.parents.id`; string, required) — The parent's CWE ID.
        - example: `"CWE-913"`
      - `name` (`radar-get-cve-cwe.response.200.result.cwe.parents.name`; string, optional) — The parent's name.
    - `platforms` (`radar-get-cve-cwe.response.200.result.cwe.platforms`; object, optional) — Where it shows up, and how often.
      - `architectures` (`radar-get-cve-cwe.response.200.result.cwe.platforms.architectures`; array of object, optional) — Hardware architectures.
        - `name` (`radar-get-cve-cwe.response.200.result.cwe.platforms.architectures.name`; string, required) — MITRE's name, e.g. `Java`, or class, e.g. `Not Language-Specific`.
        - `prevalence` (`radar-get-cve-cwe.response.200.result.cwe.platforms.architectures.prevalence`; string, optional) — MITRE's value, e.g. `Often`, `Sometimes`, `Rarely`, `Undetermined`.
      - `languages` (`radar-get-cve-cwe.response.200.result.cwe.platforms.languages`; array of object, optional) — Programming languages.
        - `name` (`radar-get-cve-cwe.response.200.result.cwe.platforms.languages.name`; string, required) — MITRE's name, e.g. `Java`, or class, e.g. `Not Language-Specific`.
        - `prevalence` (`radar-get-cve-cwe.response.200.result.cwe.platforms.languages.prevalence`; string, optional) — MITRE's value, e.g. `Often`, `Sometimes`, `Rarely`, `Undetermined`.
      - `operatingSystems` (`radar-get-cve-cwe.response.200.result.cwe.platforms.operatingSystems`; array of object, optional) — Operating systems.
        - `name` (`radar-get-cve-cwe.response.200.result.cwe.platforms.operatingSystems.name`; string, required) — MITRE's name, e.g. `Java`, or class, e.g. `Not Language-Specific`.
        - `prevalence` (`radar-get-cve-cwe.response.200.result.cwe.platforms.operatingSystems.prevalence`; string, optional) — MITRE's value, e.g. `Often`, `Sometimes`, `Rarely`, `Undetermined`.
      - `technologies` (`radar-get-cve-cwe.response.200.result.cwe.platforms.technologies`; array of object, optional) — Technologies, e.g. `Web Server`.
        - `name` (`radar-get-cve-cwe.response.200.result.cwe.platforms.technologies.name`; string, required) — MITRE's name, e.g. `Java`, or class, e.g. `Not Language-Specific`.
        - `prevalence` (`radar-get-cve-cwe.response.200.result.cwe.platforms.technologies.prevalence`; string, optional) — MITRE's value, e.g. `Often`, `Sometimes`, `Rarely`, `Undetermined`.
    - `references` (`radar-get-cve-cwe.response.200.result.cwe.references`; array of object, optional) — Sources MITRE cites.
      - `id` (`radar-get-cve-cwe.response.200.result.cwe.references.id`; string, required) — MITRE's reference ID.
        - example: `"REF-6"`
      - `title` (`radar-get-cve-cwe.response.200.result.cwe.references.title`; string, required) — The title.
      - `authors` (`radar-get-cve-cwe.response.200.result.cwe.references.authors`; array of string, optional) — The authors.
      - `publication` (`radar-get-cve-cwe.response.200.result.cwe.references.publication`; string, optional) — Where it was published.
      - `publisher` (`radar-get-cve-cwe.response.200.result.cwe.references.publisher`; string, optional) — The publisher.
      - `section` (`radar-get-cve-cwe.response.200.result.cwe.references.section`; string, optional) — Where in the source, e.g. `Chapter 10`.
      - `url` (`radar-get-cve-cwe.response.200.result.cwe.references.url`; string, optional) — Where to read it.
      - `year` (`radar-get-cve-cwe.response.200.result.cwe.references.year`; string, optional) — The year it was published.
    - `relatedWeaknesses` (`radar-get-cve-cwe.response.200.result.cwe.relatedWeaknesses`; array of object, optional) — How it relates to other CWEs.
      - `id` (`radar-get-cve-cwe.response.200.result.cwe.relatedWeaknesses.id`; string, required) — The related CWE's ID.
        - example: `"CWE-913"`
      - `nature` (`radar-get-cve-cwe.response.200.result.cwe.relatedWeaknesses.nature`; string, required) — e.g. `ChildOf`, `CanPrecede`.
      - `view` (`radar-get-cve-cwe.response.200.result.cwe.relatedWeaknesses.view`; string, optional) — The view the relationship is in, e.g. `1000`.
    - `submitted` (`radar-get-cve-cwe.response.200.result.cwe.submitted`; string, optional) — When MITRE added it, `YYYY-MM-DD`.
      - example: `"2006-07-19T00:00:00Z"`
    - `taxonomyMappings` (`radar-get-cve-cwe.response.200.result.cwe.taxonomyMappings`; array of object, optional) — Entries in other taxonomies it maps to.
      - `taxonomy` (`radar-get-cve-cwe.response.200.result.cwe.taxonomyMappings.taxonomy`; string, required) — The taxonomy.
        - example: `"OWASP Top Ten 2004"`
      - `fit` (`radar-get-cve-cwe.response.200.result.cwe.taxonomyMappings.fit`; string, optional) — How well it fits, e.g. `Exact`, `CWE More Specific`.
      - `id` (`radar-get-cve-cwe.response.200.result.cwe.taxonomyMappings.id`; string, optional) — The entry's ID in it.
        - example: `"A1"`
      - `name` (`radar-get-cve-cwe.response.200.result.cwe.taxonomyMappings.name`; string, optional) — The entry's name in it.
    - `technicalNuance` (`radar-get-cve-cwe.response.200.result.cwe.technicalNuance`; string, optional) — Technical subtleties of it.
- `success` (`radar-get-cve-cwe.response.200.success`; boolean, required)
  - example: `true`

### 400

Bad request.

#### Example

```json
{
  "errors": [
    {
      "message": "string"
    }
  ],
  "result": {},
  "success": false
}
```

- `errors` (`radar-get-cve-cwe.response.400.errors`; array of object, required)
  - `message` (`radar-get-cve-cwe.response.400.errors.message`; string, required)
- `result` (`radar-get-cve-cwe.response.400.result`; object, required)
- `success` (`radar-get-cve-cwe.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/cves/cwes/methods/get/index.md
