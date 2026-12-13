---
title: "Get CVE details"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Get CVE details

Path: API Reference › Radar › Cves

`GET /radar/cves/{cve_id}`

URL: `https://api.cloudflare.com/client/v4/radar/cves/{cve_id}`

Retrieves a CVE from the CVE List and NVD, with its CVSS scores, CWE weaknesses and their CAPEC attack patterns, affected products, references, CISA's KEV entry and SSVC decision, and FIRST's EPSS score. A CVE that isn't published here yet is a 404, whose `errors[0].state` is the CVE Program's state for the ID when known: `RESERVED` until its CNA publishes it, `PUBLISHED` until it is ingested, or `REJECTED`.

Accepted token permissions (at least one required): `User Details Write`, `User Details Read`.

## Authentication

- `api_email`, apiKey, in header, header `X-Auth-Email`
- `api_key`, apiKey, in header, header `X-Auth-Key`
- `api_token`, http bearer, header `Authorization`

## Path parameters

- `cve_id` (`radar-get-cve.path.cve_id`; string, required) — CVE ID, in any case.
  - pattern: `^CVE-\d{4}-\d{4,}$/i` · example: `"CVE-2021-44228"`

## Query parameters

- `format` (`radar-get-cve.query.format`; string, optional) — Format in which results will be returned.
  - one of `"JSON"`, `"CSV"` · example: `"json"`

## Code samples

### cf CLI

```cf
cf radar cves get <cve-id>
```

### curl

```bash
curl https://api.cloudflare.com/client/v4/radar/cves/$CVE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Successful response.

#### Example

```json
{
  "result": {
    "cve": {
      "affected": [
        {
          "collectionURL": "string",
          "product": "string",
          "vendor": "string",
          "versions": [
            {
              "lessThan": "string",
              "lessThanOrEqual": "string",
              "status": "affected",
              "version": "string"
            }
          ]
        }
      ],
      "assigner": {
        "id": "security@apache.org",
        "name": "Apache Software Foundation"
      },
      "cna": "apache",
      "cpes": [
        {
          "criteria": "cpe:2.3:a:apache:log4j:*:*:*:*:*:*:*:*",
          "versionEndExcluding": "string",
          "versionEndIncluding": "string",
          "versionStartExcluding": "string",
          "versionStartIncluding": "string"
        }
      ],
      "cvss": [
        {
          "score": 10,
          "severity": "CRITICAL",
          "source": {
            "id": "security@apache.org",
            "name": "Apache Software Foundation"
          },
          "type": "PRIMARY",
          "vector": "CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H",
          "version": "4.0"
        }
      ],
      "cvssVersion": "4.0",
      "description": "string",
      "epss": {
        "date": "2019-08-24",
        "percentile": 1,
        "score": 1
      },
      "fixAvailable": true,
      "id": "CVE-2021-44228",
      "kev": {
        "dateAdded": "2019-08-24",
        "dueDate": "2019-08-24",
        "forensicTriage": true,
        "name": "string",
        "ransomware": true,
        "requiredAction": "string"
      },
      "published": "2021-12-10T10:15:09.143Z",
      "references": [
        {
          "tags": [
            "string"
          ],
          "url": "string"
        }
      ],
      "score": 10,
      "severity": "CRITICAL",
      "solutions": [
        "string"
      ],
      "sources": {
        "cvelist": {
          "dateUpdated": "string"
        },
        "nvd": {
          "lastModified": "string",
          "status": "string"
        }
      },
      "ssvc": {
        "assessed": "string",
        "automatable": true,
        "exploitation": "NONE",
        "technicalImpact": "PARTIAL"
      },
      "state": "PUBLISHED",
      "title": "string",
      "updated": "2025-02-04T14:25:34.416Z",
      "weaknesses": [
        {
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
            {
              "id": "CAPEC-586",
              "likelihood": "string",
              "name": "string",
              "severity": "string"
            }
          ],
          "consequences": [
            {
              "impacts": [
                null
              ],
              "likelihood": "string",
              "note": "string",
              "scopes": [
                null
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
          "likelihoodOfExploit": "string",
          "mappingUsage": "string",
          "mitigations": [
            {
              "description": "string",
              "effectiveness": "string",
              "effectivenessNotes": "string",
              "phases": [
                null
              ],
              "strategy": "string"
            }
          ],
          "modified": "2025-04-03T00:00:00Z",
          "name": "Deserialization of Untrusted Data",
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
              {}
            ],
            "languages": [
              {}
            ],
            "operatingSystems": [
              {}
            ],
            "technologies": [
              {}
            ]
          },
          "relatedWeaknesses": [
            {
              "id": "CWE-913",
              "nature": "string",
              "view": "string"
            }
          ],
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
      ],
      "workarounds": [
        "string"
      ]
    }
  },
  "success": true
}
```

- `result` (`radar-get-cve.response.200.result`; object, required)
  - `cve` (`radar-get-cve.response.200.result.cve`; object, required) — The CVE.
    - `affected` (`radar-get-cve.response.200.result.cve.affected`; array of object, required) — Products the CNA lists as affected.
      - `product` (`radar-get-cve.response.200.result.cve.affected.product`; string, required) — The product, or the package name for ecosystem packages.
      - `versions` (`radar-get-cve.response.200.result.cve.affected.versions`; array of object, required) — Versions and ranges the CNA lists, with their status.
        - `status` (`radar-get-cve.response.200.result.cve.affected.versions.status`; string, required) — As in the CVE record format.
          - one of `"affected"`, `"unaffected"`, `"unknown"`
        - `version` (`radar-get-cve.response.200.result.cve.affected.versions.version`; string, required) — A version, or the first of a range.
        - `lessThan` (`radar-get-cve.response.200.result.cve.affected.versions.lessThan`; string, optional) — The end of the range, exclusive.
        - `lessThanOrEqual` (`radar-get-cve.response.200.result.cve.affected.versions.lessThanOrEqual`; string, optional) — The end of the range, inclusive.
      - `collectionURL` (`radar-get-cve.response.200.result.cve.affected.collectionURL`; string, optional) — The package registry, for ecosystem packages, e.g. `https://pypi.org`.
      - `vendor` (`radar-get-cve.response.200.result.cve.affected.vendor`; string, optional) — Missing for ecosystem packages, which have `collectionURL` instead.
    - `cpes` (`radar-get-cve.response.200.result.cve.cpes`; array of object, required) — Vulnerable CPE matches from NVD's analysis; empty until NVD analyzes it.
      - `criteria` (`radar-get-cve.response.200.result.cve.cpes.criteria`; string, required) — The CPE 2.3 name matched.
        - example: `"cpe:2.3:a:apache:log4j:*:*:*:*:*:*:*:*"`
      - `versionEndExcluding` (`radar-get-cve.response.200.result.cve.cpes.versionEndExcluding`; string, optional) — The first version not vulnerable: usually the fix.
      - `versionEndIncluding` (`radar-get-cve.response.200.result.cve.cpes.versionEndIncluding`; string, optional) — The last vulnerable version, inclusive.
      - `versionStartExcluding` (`radar-get-cve.response.200.result.cve.cpes.versionStartExcluding`; string, optional) — The version vulnerable ones come after, exclusive.
      - `versionStartIncluding` (`radar-get-cve.response.200.result.cve.cpes.versionStartIncluding`; string, optional) — The first vulnerable version, inclusive.
    - `cvss` (`radar-get-cve.response.200.result.cve.cvss`; array of object, required) — CVSS scores, best first: newest version, then primary before secondary.
      - `score` (`radar-get-cve.response.200.result.cve.cvss.score`; number, required) — The CVSS base score, 0 to 10.
        - maximum: `10` · minimum: `0`
      - `severity` (`radar-get-cve.response.200.result.cve.cvss.severity`; string, required) — The score's severity.
        - one of `"NONE"`, `"LOW"`, `"MEDIUM"`, `"HIGH"`, `"CRITICAL"` · example: `"CRITICAL"`
      - `source` (`radar-get-cve.response.200.result.cve.cvss.source`; object, required) — Who scored it.
        - `id` (`radar-get-cve.response.200.result.cve.cvss.source.id`; string, required) — An email or UUID, as NVD cites it.
          - example: `"security@apache.org"`
        - `name` (`radar-get-cve.response.200.result.cve.cvss.source.name`; string, optional) — NVD's name for it.
          - example: `"Apache Software Foundation"`
      - `type` (`radar-get-cve.response.200.result.cve.cvss.type`; string, required) — `PRIMARY` is the scorer of record.
        - one of `"PRIMARY"`, `"SECONDARY"`
      - `vector` (`radar-get-cve.response.200.result.cve.cvss.vector`; string, required) — The CVSS vector string.
        - example: `"CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H"`
      - `version` (`radar-get-cve.response.200.result.cve.cvss.version`; string, required) — The CVSS version.
        - one of `"4.0"`, `"3.1"`, `"3.0"`, `"2.0"`
    - `description` (`radar-get-cve.response.200.result.cve.description`; string, required) — The CNA's description, in English.
    - `id` (`radar-get-cve.response.200.result.cve.id`; string, required) — The CVE ID.
      - example: `"CVE-2021-44228"`
    - `published` (`radar-get-cve.response.200.result.cve.published`; string, required) — When the CVE was published.
      - format: `date-time` · example: `"2021-12-10T10:15:09.143Z"`
    - `references` (`radar-get-cve.response.200.result.cve.references`; array of object, required) — Advisories, patches and other links about the CVE.
      - `url` (`radar-get-cve.response.200.result.cve.references.url`; string, required) — The reference URL.
      - `tags` (`radar-get-cve.response.200.result.cve.references.tags`; array of string, optional) — NVD's tags, e.g. `Patch`, `Vendor Advisory`; the CNA's, lowercase, until NVD analyzes it.
    - `sources` (`radar-get-cve.response.200.result.cve.sources`; object, required) — The record's sources: NVD and the CVE List.
      - `cvelist` (`radar-get-cve.response.200.result.cve.sources.cvelist`; object, optional) — The CVE List's record; left out when it wasn't read.
        - `dateUpdated` (`radar-get-cve.response.200.result.cve.sources.cvelist.dateUpdated`; string, required) — When its CNA last updated it in the CVE List.
      - `nvd` (`radar-get-cve.response.200.result.cve.sources.nvd`; object, optional) — NVD's entry; left out until NVD has it.
        - `lastModified` (`radar-get-cve.response.200.result.cve.sources.nvd.lastModified`; string, required) — When NVD last changed it.
        - `status` (`radar-get-cve.response.200.result.cve.sources.nvd.status`; string, required) — NVD's analysis status, e.g. `Analyzed` or `Awaiting Analysis`.
    - `state` (`radar-get-cve.response.200.result.cve.state`; string, required) — CVE state.
      - one of `"PUBLISHED"`, `"REJECTED"`
    - `updated` (`radar-get-cve.response.200.result.cve.updated`; string, required) — When the CVE was last updated.
      - format: `date-time` · example: `"2025-02-04T14:25:34.416Z"`
    - `weaknesses` (`radar-get-cve.response.200.result.cve.weaknesses`; array of object, required) — The CWEs the CVE cites, in NVD's order.
      - `id` (`radar-get-cve.response.200.result.cve.weaknesses.id`; string, required) — The CWE ID, or NVD's `NVD-CWE-noinfo` and `NVD-CWE-Other`.
        - example: `"CWE-502"`
      - `abstraction` (`radar-get-cve.response.200.result.cve.weaknesses.abstraction`; string, optional) — MITRE's value, e.g. `Pillar`, `Class`, `Base`, `Variant`, `Compound`.
      - `affectedResources` (`radar-get-cve.response.200.result.cve.weaknesses.affectedResources`; array of string, optional) — Resources it affects, e.g. `Memory`.
      - `alternateTerms` (`radar-get-cve.response.200.result.cve.weaknesses.alternateTerms`; array of object, optional) — Other names for it.
        - `term` (`radar-get-cve.response.200.result.cve.weaknesses.alternateTerms.term`; string, required) — Another name for it.
        - `description` (`radar-get-cve.response.200.result.cve.weaknesses.alternateTerms.description`; string, optional) — Where the name is used.
      - `attackPatterns` (`radar-get-cve.response.200.result.cve.weaknesses.attackPatterns`; array of object, optional) — CAPEC attack patterns that exploit it, most severe first (unknown severity last), then by ID.
        - `id` (`radar-get-cve.response.200.result.cve.weaknesses.attackPatterns.id`; string, required) — The CAPEC ID.
          - example: `"CAPEC-586"`
        - `likelihood` (`radar-get-cve.response.200.result.cve.weaknesses.attackPatterns.likelihood`; string, optional) — Likelihood of attack.
        - `name` (`radar-get-cve.response.200.result.cve.weaknesses.attackPatterns.name`; string, optional) — MITRE's name; left out for IDs its catalog doesn't list.
        - `severity` (`radar-get-cve.response.200.result.cve.weaknesses.attackPatterns.severity`; string, optional) — Typical severity.
      - `consequences` (`radar-get-cve.response.200.result.cve.weaknesses.consequences`; array of object, optional) — What exploiting it can lead to.
        - `impacts` (`radar-get-cve.response.200.result.cve.weaknesses.consequences.impacts`; array of string, required) — How, e.g. `Read Memory`.
        - `scopes` (`radar-get-cve.response.200.result.cve.weaknesses.consequences.scopes`; array of string, required) — What it hits, e.g. `Confidentiality`.
        - `likelihood` (`radar-get-cve.response.200.result.cve.weaknesses.consequences.likelihood`; string, optional) — MITRE's value, e.g. `High`, `Medium`, `Low`.
        - `note` (`radar-get-cve.response.200.result.cve.weaknesses.consequences.note`; string, optional) — More about the consequence.
      - `description` (`radar-get-cve.response.200.result.cve.weaknesses.description`; string, optional) — MITRE's description.
      - `detectionMethods` (`radar-get-cve.response.200.result.cve.weaknesses.detectionMethods`; array of object, optional) — Ways to detect it.
        - `method` (`radar-get-cve.response.200.result.cve.weaknesses.detectionMethods.method`; string, required) — The method, e.g. `Automated Static Analysis`.
        - `description` (`radar-get-cve.response.200.result.cve.weaknesses.detectionMethods.description`; string, optional) — How it detects the weakness.
        - `effectiveness` (`radar-get-cve.response.200.result.cve.weaknesses.detectionMethods.effectiveness`; string, optional) — MITRE's rating, e.g. `High`.
        - `effectivenessNotes` (`radar-get-cve.response.200.result.cve.weaknesses.detectionMethods.effectivenessNotes`; string, optional) — More about how effective it is.
      - `extendedDescription` (`radar-get-cve.response.200.result.cve.weaknesses.extendedDescription`; string, optional) — MITRE's longer description.
      - `functionalAreas` (`radar-get-cve.response.200.result.cve.weaknesses.functionalAreas`; array of string, optional) — Functional areas it shows up in, e.g. `Authentication`.
      - `introduction` (`radar-get-cve.response.200.result.cve.weaknesses.introduction`; array of object, optional) — When in the lifecycle it gets introduced.
        - `phase` (`radar-get-cve.response.200.result.cve.weaknesses.introduction.phase`; string, required) — The phase, e.g. `Implementation`.
        - `note` (`radar-get-cve.response.200.result.cve.weaknesses.introduction.note`; string, optional) — How it gets introduced then.
      - `likelihoodOfExploit` (`radar-get-cve.response.200.result.cve.weaknesses.likelihoodOfExploit`; string, optional) — MITRE's value, e.g. `High`, `Medium`, `Low`.
      - `mappingUsage` (`radar-get-cve.response.200.result.cve.weaknesses.mappingUsage`; string, optional) — Whether CVEs should cite it.
      - `mitigations` (`radar-get-cve.response.200.result.cve.weaknesses.mitigations`; array of object, optional) — Ways to prevent it or limit its impact.
        - `description` (`radar-get-cve.response.200.result.cve.weaknesses.mitigations.description`; string, required) — What to do.
        - `phases` (`radar-get-cve.response.200.result.cve.weaknesses.mitigations.phases`; array of string, required) — When to apply it, e.g. `Implementation`.
        - `effectiveness` (`radar-get-cve.response.200.result.cve.weaknesses.mitigations.effectiveness`; string, optional) — MITRE's rating, e.g. `High`.
        - `effectivenessNotes` (`radar-get-cve.response.200.result.cve.weaknesses.mitigations.effectivenessNotes`; string, optional) — More about how effective it is.
        - `strategy` (`radar-get-cve.response.200.result.cve.weaknesses.mitigations.strategy`; string, optional) — The strategy, e.g. `Input Validation`.
      - `modified` (`radar-get-cve.response.200.result.cve.weaknesses.modified`; string, optional) — When MITRE last changed it, `YYYY-MM-DD`.
        - example: `"2025-04-03T00:00:00Z"`
      - `name` (`radar-get-cve.response.200.result.cve.weaknesses.name`; string, optional) — MITRE's name; left out for IDs its catalog doesn't list.
        - example: `"Deserialization of Untrusted Data"`
      - `observedExamples` (`radar-get-cve.response.200.result.cve.weaknesses.observedExamples`; array of object, optional) — Real vulnerabilities that show it.
        - `description` (`radar-get-cve.response.200.result.cve.weaknesses.observedExamples.description`; string, required) — How it shows the weakness.
        - `reference` (`radar-get-cve.response.200.result.cve.weaknesses.observedExamples.reference`; string, required) — The example, usually a CVE ID.
      - `ordinalities` (`radar-get-cve.response.200.result.cve.weaknesses.ordinalities`; array of object, optional) — Whether it occurs on its own or results from another weakness.
        - `ordinality` (`radar-get-cve.response.200.result.cve.weaknesses.ordinalities.ordinality`; string, required) — `Primary`, `Resultant` or `Indirect`.
        - `description` (`radar-get-cve.response.200.result.cve.weaknesses.ordinalities.description`; string, optional) — When it applies.
      - `parents` (`radar-get-cve.response.200.result.cve.weaknesses.parents`; array of object, optional) — The CWEs it's a child of in the Research Concepts view (CWE-1000), else in any view, primary first.
        - `id` (`radar-get-cve.response.200.result.cve.weaknesses.parents.id`; string, required) — The parent's CWE ID.
          - example: `"CWE-913"`
        - `name` (`radar-get-cve.response.200.result.cve.weaknesses.parents.name`; string, optional) — The parent's name.
      - `platforms` (`radar-get-cve.response.200.result.cve.weaknesses.platforms`; object, optional) — Where it shows up, and how often.
        - `architectures` (`radar-get-cve.response.200.result.cve.weaknesses.platforms.architectures`; array of object, optional) — Hardware architectures.
          - `name` (`radar-get-cve.response.200.result.cve.weaknesses.platforms.architectures.name`; string, required) — MITRE's name, e.g. `Java`, or class, e.g. `Not Language-Specific`.
          - `prevalence` (`radar-get-cve.response.200.result.cve.weaknesses.platforms.architectures.prevalence`; string, optional) — MITRE's value, e.g. `Often`, `Sometimes`, `Rarely`, `Undetermined`.
        - `languages` (`radar-get-cve.response.200.result.cve.weaknesses.platforms.languages`; array of object, optional) — Programming languages.
          - `name` (`radar-get-cve.response.200.result.cve.weaknesses.platforms.languages.name`; string, required) — MITRE's name, e.g. `Java`, or class, e.g. `Not Language-Specific`.
          - `prevalence` (`radar-get-cve.response.200.result.cve.weaknesses.platforms.languages.prevalence`; string, optional) — MITRE's value, e.g. `Often`, `Sometimes`, `Rarely`, `Undetermined`.
        - `operatingSystems` (`radar-get-cve.response.200.result.cve.weaknesses.platforms.operatingSystems`; array of object, optional) — Operating systems.
          - `name` (`radar-get-cve.response.200.result.cve.weaknesses.platforms.operatingSystems.name`; string, required) — MITRE's name, e.g. `Java`, or class, e.g. `Not Language-Specific`.
          - `prevalence` (`radar-get-cve.response.200.result.cve.weaknesses.platforms.operatingSystems.prevalence`; string, optional) — MITRE's value, e.g. `Often`, `Sometimes`, `Rarely`, `Undetermined`.
        - `technologies` (`radar-get-cve.response.200.result.cve.weaknesses.platforms.technologies`; array of object, optional) — Technologies, e.g. `Web Server`.
          - `name` (`radar-get-cve.response.200.result.cve.weaknesses.platforms.technologies.name`; string, required) — MITRE's name, e.g. `Java`, or class, e.g. `Not Language-Specific`.
          - `prevalence` (`radar-get-cve.response.200.result.cve.weaknesses.platforms.technologies.prevalence`; string, optional) — MITRE's value, e.g. `Often`, `Sometimes`, `Rarely`, `Undetermined`.
      - `relatedWeaknesses` (`radar-get-cve.response.200.result.cve.weaknesses.relatedWeaknesses`; array of object, optional) — How it relates to other CWEs.
        - `id` (`radar-get-cve.response.200.result.cve.weaknesses.relatedWeaknesses.id`; string, required) — The related CWE's ID.
          - example: `"CWE-913"`
        - `nature` (`radar-get-cve.response.200.result.cve.weaknesses.relatedWeaknesses.nature`; string, required) — e.g. `ChildOf`, `CanPrecede`.
        - `view` (`radar-get-cve.response.200.result.cve.weaknesses.relatedWeaknesses.view`; string, optional) — The view the relationship is in, e.g. `1000`.
      - `submitted` (`radar-get-cve.response.200.result.cve.weaknesses.submitted`; string, optional) — When MITRE added it, `YYYY-MM-DD`.
        - example: `"2006-07-19T00:00:00Z"`
      - `taxonomyMappings` (`radar-get-cve.response.200.result.cve.weaknesses.taxonomyMappings`; array of object, optional) — Entries in other taxonomies it maps to.
        - `taxonomy` (`radar-get-cve.response.200.result.cve.weaknesses.taxonomyMappings.taxonomy`; string, required) — The taxonomy.
          - example: `"OWASP Top Ten 2004"`
        - `fit` (`radar-get-cve.response.200.result.cve.weaknesses.taxonomyMappings.fit`; string, optional) — How well it fits, e.g. `Exact`, `CWE More Specific`.
        - `id` (`radar-get-cve.response.200.result.cve.weaknesses.taxonomyMappings.id`; string, optional) — The entry's ID in it.
          - example: `"A1"`
        - `name` (`radar-get-cve.response.200.result.cve.weaknesses.taxonomyMappings.name`; string, optional) — The entry's name in it.
    - `assigner` (`radar-get-cve.response.200.result.cve.assigner`; object, optional) — Who assigned the ID; left out when NVD doesn't say.
      - `id` (`radar-get-cve.response.200.result.cve.assigner.id`; string, required) — An email or UUID, as NVD cites it.
        - example: `"security@apache.org"`
      - `name` (`radar-get-cve.response.200.result.cve.assigner.name`; string, optional) — NVD's name for it.
        - example: `"Apache Software Foundation"`
    - `cna` (`radar-get-cve.response.200.result.cve.cna`; string, optional) — Short name of the CNA that assigned the ID.
      - example: `"apache"`
    - `cvssVersion` (`radar-get-cve.response.200.result.cve.cvssVersion`; string, optional) — The lead score's CVSS version.
      - one of `"4.0"`, `"3.1"`, `"3.0"`, `"2.0"`
    - `epss` (`radar-get-cve.response.200.result.cve.epss`; object, optional) — FIRST's EPSS score, updated daily.
      - `date` (`radar-get-cve.response.200.result.cve.epss.date`; string, required) — The score date.
        - format: `date`
      - `percentile` (`radar-get-cve.response.200.result.cve.epss.percentile`; number, required) — Share of scored CVEs with a lower score.
        - maximum: `1` · minimum: `0`
      - `score` (`radar-get-cve.response.200.result.cve.epss.score`; number, required) — Probability of exploitation in the next 30 days.
        - maximum: `1` · minimum: `0`
    - `fixAvailable` (`radar-get-cve.response.200.result.cve.fixAvailable`; boolean, optional) — `true` when NVD's analysis shows a fix: a reference tagged `Patch`, or a vulnerable range ending before a fixed version. Left out otherwise.
      - one of `true`
    - `kev` (`radar-get-cve.response.200.result.cve.kev`; object, optional) — CISA's Known Exploited Vulnerabilities entry.
      - `dateAdded` (`radar-get-cve.response.200.result.cve.kev.dateAdded`; string, required) — When CISA added it to the catalog.
        - format: `date`
      - `name` (`radar-get-cve.response.200.result.cve.kev.name`; string, required) — CISA's name for the vulnerability.
      - `dueDate` (`radar-get-cve.response.200.result.cve.kev.dueDate`; string, optional) — When US federal agencies must have acted on it.
        - format: `date`
      - `forensicTriage` (`radar-get-cve.response.200.result.cve.kev.forensicTriage`; boolean, optional) — Whether CISA asks agencies to check for compromise, not only patch.
      - `ransomware` (`radar-get-cve.response.200.result.cve.kev.ransomware`; boolean, optional) — Whether CISA knows of ransomware campaigns using it.
      - `requiredAction` (`radar-get-cve.response.200.result.cve.kev.requiredAction`; string, optional) — What CISA requires agencies to do.
    - `score` (`radar-get-cve.response.200.result.cve.score`; number, optional) — The lead CVSS score.
      - maximum: `10` · minimum: `0` · example: `10`
    - `severity` (`radar-get-cve.response.200.result.cve.severity`; string, optional) — Severity of the CVE's lead CVSS score: the best Primary score, else the best. Left out when unscored.
      - one of `"NONE"`, `"LOW"`, `"MEDIUM"`, `"HIGH"`, `"CRITICAL"` · example: `"CRITICAL"`
    - `solutions` (`radar-get-cve.response.200.result.cve.solutions`; array of string, optional) — The CNA's fixes.
    - `ssvc` (`radar-get-cve.response.200.result.cve.ssvc`; object, optional) — CISA's Stakeholder-Specific Vulnerability Categorization, from its Vulnrichment.
      - `automatable` (`radar-get-cve.response.200.result.cve.ssvc.automatable`; boolean, required) — Whether an attacker can automate exploiting it.
      - `exploitation` (`radar-get-cve.response.200.result.cve.ssvc.exploitation`; string, required) — `POC`: a public proof of concept exists; `ACTIVE`: exploited in the wild.
        - one of `"NONE"`, `"POC"`, `"ACTIVE"`
      - `technicalImpact` (`radar-get-cve.response.200.result.cve.ssvc.technicalImpact`; string, required) — `TOTAL`: the attacker gets full control of the affected system.
        - one of `"PARTIAL"`, `"TOTAL"`
      - `assessed` (`radar-get-cve.response.200.result.cve.ssvc.assessed`; string, optional) — When CISA assessed it.
    - `title` (`radar-get-cve.response.200.result.cve.title`; string, optional) — The CNA's title; many CVEs have none.
    - `workarounds` (`radar-get-cve.response.200.result.cve.workarounds`; array of string, optional) — The CNA's workarounds.
- `success` (`radar-get-cve.response.200.success`; boolean, required)
  - example: `true`

### 404

The CVE isn't published here.

#### Example

```json
{
  "errors": [
    {
      "code": 0,
      "message": "string",
      "state": "RESERVED"
    }
  ],
  "success": false
}
```

- `errors` (`radar-get-cve.response.404.errors`; array of object, required)
  - `code` (`radar-get-cve.response.404.errors.code`; integer, required) — `7003`, as other not found errors.
  - `message` (`radar-get-cve.response.404.errors.message`; string, required) — What went wrong.
  - `state` (`radar-get-cve.response.404.errors.state`; string, optional) — The CVE Program's state for the ID; left out when it isn't assigned or the lookup fails.
    - one of `"RESERVED"`, `"PUBLISHED"`, `"REJECTED"`
- `success` (`radar-get-cve.response.404.success`; boolean, required)
  - one of `false`


Source: https://docs.cf-api-docs.workers.dev/api/radar/cves/methods/get/index.md
