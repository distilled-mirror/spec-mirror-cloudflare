---
title: "Get CAPEC attack pattern details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get CAPEC attack pattern details

Path: API Reference › Radar › Cves › Capecs

`GET /radar/cves/capecs/{capec_id}`

URL: `https://api.cloudflare.com/client/v4/radar/cves/capecs/{capec_id}`

Retrieves everything MITRE's CAPEC catalog says about an attack pattern, synced weekly. Fields MITRE gives nothing for are left out.

Accepted token permissions (at least one required): `User Details Write`, `User Details Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `capec_id` (`radar-get-cve-capec.path.capec_id`; string, required) — CAPEC ID, with or without its `CAPEC-` prefix.
  - pattern: `^(CAPEC-)?\d+$/i` · example: `"CAPEC-586"`

## Query parameters

- `format` (`radar-get-cve-capec.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"json"`

## Code samples

### cf CLI

```cf
cf radar cves capecs get <capec-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/cves/capecs/$CAPEC_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Successful response.

#### Example

```json
{
  "result": {
    "capec": {
      "alternateTerms": [
        {
          "description": "string",
          "term": "string"
        }
      ],
      "attackTechniques": [
        {
          "id": "T1574.010",
          "name": "string"
        }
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
      "examples": [
        "string"
      ],
      "executionFlow": [
        {
          "description": "string",
          "phase": "string",
          "step": 0,
          "techniques": [
            "string"
          ]
        }
      ],
      "extendedDescription": "string",
      "id": "CAPEC-586",
      "indicators": [
        "string"
      ],
      "likelihood": "string",
      "mitigations": [
        "string"
      ],
      "modified": "2025-04-03T00:00:00Z",
      "name": "Object Injection",
      "notes": [
        {
          "text": "string",
          "type": "string"
        }
      ],
      "prerequisites": [
        "string"
      ],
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
      "relatedPatterns": [
        {
          "id": "CAPEC-248",
          "nature": "string"
        }
      ],
      "relatedWeaknesses": [
        "string"
      ],
      "resources": [
        "string"
      ],
      "severity": "string",
      "skills": [
        {
          "description": "string",
          "level": "string"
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
      ]
    }
  },
  "success": true
}
```

- `result` (`radar-get-cve-capec.response.200.result`; object, required)
  - `capec` (`radar-get-cve-capec.response.200.result.capec`; object, required) — MITRE's CAPEC entry.
    - `id` (`radar-get-cve-capec.response.200.result.capec.id`; string, required) — The CAPEC ID.
      - example: `"CAPEC-586"`
    - `name` (`radar-get-cve-capec.response.200.result.capec.name`; string, required) — MITRE's name.
      - example: `"Object Injection"`
    - `status` (`radar-get-cve-capec.response.200.result.capec.status`; string, required) — MITRE's status, e.g. `Draft`.
    - `alternateTerms` (`radar-get-cve-capec.response.200.result.capec.alternateTerms`; array of object, optional) — Other names for it.
      - `term` (`radar-get-cve-capec.response.200.result.capec.alternateTerms.term`; string, required) — Another name for it.
      - `description` (`radar-get-cve-capec.response.200.result.capec.alternateTerms.description`; string, optional) — Where the name is used.
    - `attackTechniques` (`radar-get-cve-capec.response.200.result.capec.attackTechniques`; array of object, optional) — MITRE ATT&CK techniques it maps to.
      - `id` (`radar-get-cve-capec.response.200.result.capec.attackTechniques.id`; string, required) — The ATT&CK technique ID.
        - example: `"T1574.010"`
      - `name` (`radar-get-cve-capec.response.200.result.capec.attackTechniques.name`; string, optional) — The technique's name.
    - `consequences` (`radar-get-cve-capec.response.200.result.capec.consequences`; array of object, optional) — What a successful attack leads to.
      - `impacts` (`radar-get-cve-capec.response.200.result.capec.consequences.impacts`; array of string, required) — How, e.g. `Modify Data`.
      - `scopes` (`radar-get-cve-capec.response.200.result.capec.consequences.scopes`; array of string, required) — What it hits, e.g. `Confidentiality`.
      - `likelihood` (`radar-get-cve-capec.response.200.result.capec.consequences.likelihood`; string, optional) — MITRE's likelihood, e.g. `High`.
      - `note` (`radar-get-cve-capec.response.200.result.capec.consequences.note`; string, optional) — More about the consequence.
    - `description` (`radar-get-cve-capec.response.200.result.capec.description`; string, optional) — MITRE's description.
    - `examples` (`radar-get-cve-capec.response.200.result.capec.examples`; array of string, optional) — Example attacks.
    - `executionFlow` (`radar-get-cve-capec.response.200.result.capec.executionFlow`; array of object, optional) — The steps of the attack, in order.
      - `description` (`radar-get-cve-capec.response.200.result.capec.executionFlow.description`; string, optional) — What the attacker does.
      - `phase` (`radar-get-cve-capec.response.200.result.capec.executionFlow.phase`; string, optional) — `Explore`, `Experiment` or `Exploit`.
      - `step` (`radar-get-cve-capec.response.200.result.capec.executionFlow.step`; integer, optional) — The step number.
      - `techniques` (`radar-get-cve-capec.response.200.result.capec.executionFlow.techniques`; array of string, optional) — Ways to do it.
    - `extendedDescription` (`radar-get-cve-capec.response.200.result.capec.extendedDescription`; string, optional) — MITRE's longer description.
    - `indicators` (`radar-get-cve-capec.response.200.result.capec.indicators`; array of string, optional) — Signs an attack is under way.
    - `likelihood` (`radar-get-cve-capec.response.200.result.capec.likelihood`; string, optional) — Likelihood of attack.
    - `mitigations` (`radar-get-cve-capec.response.200.result.capec.mitigations`; array of string, optional) — Ways to prevent it.
    - `modified` (`radar-get-cve-capec.response.200.result.capec.modified`; string, optional) — When MITRE last changed it, `YYYY-MM-DD`.
      - example: `"2025-04-03T00:00:00Z"`
    - `notes` (`radar-get-cve-capec.response.200.result.capec.notes`; array of object, optional) — MITRE's notes.
      - `text` (`radar-get-cve-capec.response.200.result.capec.notes.text`; string, required) — The note.
      - `type` (`radar-get-cve-capec.response.200.result.capec.notes.type`; string, optional) — e.g. `Relationship`, `Terminology`.
    - `prerequisites` (`radar-get-cve-capec.response.200.result.capec.prerequisites`; array of string, optional) — What must be true for the attack to work.
    - `references` (`radar-get-cve-capec.response.200.result.capec.references`; array of object, optional) — Sources MITRE cites.
      - `id` (`radar-get-cve-capec.response.200.result.capec.references.id`; string, required) — MITRE's reference ID.
        - example: `"REF-6"`
      - `title` (`radar-get-cve-capec.response.200.result.capec.references.title`; string, required) — The title.
      - `authors` (`radar-get-cve-capec.response.200.result.capec.references.authors`; array of string, optional) — The authors.
      - `publication` (`radar-get-cve-capec.response.200.result.capec.references.publication`; string, optional) — Where it was published.
      - `publisher` (`radar-get-cve-capec.response.200.result.capec.references.publisher`; string, optional) — The publisher.
      - `section` (`radar-get-cve-capec.response.200.result.capec.references.section`; string, optional) — Where in the source, e.g. `Chapter 10`.
      - `url` (`radar-get-cve-capec.response.200.result.capec.references.url`; string, optional) — Where to read it.
      - `year` (`radar-get-cve-capec.response.200.result.capec.references.year`; string, optional) — The year it was published.
    - `relatedPatterns` (`radar-get-cve-capec.response.200.result.capec.relatedPatterns`; array of object, optional) — How it relates to other attack patterns.
      - `id` (`radar-get-cve-capec.response.200.result.capec.relatedPatterns.id`; string, required) — The related pattern's CAPEC ID.
        - example: `"CAPEC-248"`
      - `nature` (`radar-get-cve-capec.response.200.result.capec.relatedPatterns.nature`; string, required) — e.g. `ChildOf`.
    - `relatedWeaknesses` (`radar-get-cve-capec.response.200.result.capec.relatedWeaknesses`; array of string, optional) — CWEs it exploits.
    - `resources` (`radar-get-cve-capec.response.200.result.capec.resources`; array of string, optional) — What an attacker needs to have.
    - `severity` (`radar-get-cve-capec.response.200.result.capec.severity`; string, optional) — Typical severity.
    - `skills` (`radar-get-cve-capec.response.200.result.capec.skills`; array of object, optional) — What an attacker needs to know, and how well.
      - `description` (`radar-get-cve-capec.response.200.result.capec.skills.description`; string, optional) — The skill.
      - `level` (`radar-get-cve-capec.response.200.result.capec.skills.level`; string, optional) — MITRE's level, e.g. `High`, `Medium`, `Low`.
    - `submitted` (`radar-get-cve-capec.response.200.result.capec.submitted`; string, optional) — When MITRE added it, `YYYY-MM-DD`.
      - example: `"2006-07-19T00:00:00Z"`
    - `taxonomyMappings` (`radar-get-cve-capec.response.200.result.capec.taxonomyMappings`; array of object, optional) — Entries in other taxonomies it maps to.
      - `taxonomy` (`radar-get-cve-capec.response.200.result.capec.taxonomyMappings.taxonomy`; string, required) — The taxonomy.
        - example: `"OWASP Top Ten 2004"`
      - `fit` (`radar-get-cve-capec.response.200.result.capec.taxonomyMappings.fit`; string, optional) — How well it fits, e.g. `Exact`, `CWE More Specific`.
      - `id` (`radar-get-cve-capec.response.200.result.capec.taxonomyMappings.id`; string, optional) — The entry's ID in it.
        - example: `"A1"`
      - `name` (`radar-get-cve-capec.response.200.result.capec.taxonomyMappings.name`; string, optional) — The entry's name in it.
- `success` (`radar-get-cve-capec.response.200.success`; boolean, required)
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

- `errors` (`radar-get-cve-capec.response.400.errors`; array of object, required)
  - `message` (`radar-get-cve-capec.response.400.errors.message`; string, required)
- `result` (`radar-get-cve-capec.response.400.result`; object, required)
- `success` (`radar-get-cve-capec.response.400.success`; boolean, required)
  - example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/cves/capecs/methods/get/index.md
