---
agent:
  instructions: "Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown."
  endpoint: "https://developers.cloudflare.com/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://developers.cloudflare.com/ai-search/how-to/search-for-agents/"
title: Get CVE details
---

[Skip to content](#_top)

[API Reference](https://developers.cloudflare.com/api)

[Radar](https://developers.cloudflare.com/api/resources/radar)

[Cves](https://developers.cloudflare.com/api/resources/radar/subresources/cves)

Copy Markdown

Open in **Claude**Open in **ChatGPT**Open in **Cursor**

---

**Copy MarkdownView as Markdown**

# Get CVE details

GET/radar/cves/{cve\_id}

Retrieves a CVE from the CVE List and NVD, with its CVSS scores, CWE weaknesses and their CAPEC attack patterns, affected products, references, CISA’s KEV entry and SSVC decision, and FIRST’s EPSS score. A CVE that isn’t published here yet is a 404, whose `errors[0].state` is the CVE Program’s state for the ID when known: `RESERVED` until its CNA publishes it, `PUBLISHED` until it is ingested, or `REJECTED`.

##### Security

<details>

<summary>API Token</summary>



The preferred authorization scheme for interacting with the Cloudflare API. <a href="https://developers.cloudflare.com/fundamentals/api/get-started/create-token/">Create a token</a>.

**Example:**<code>Authorization: Bearer Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY</code>

</details>

<details>

<summary>API Email + API Key</summary>



The previous authorization scheme for interacting with the Cloudflare API, used in conjunction with a Global API key.

**Example:**<code>X-Auth-Email: user@example.com</code>

The previous authorization scheme for interacting with the Cloudflare API. When possible, use API tokens instead of Global API keys.

**Example:**<code>X-Auth-Key: 144c9defac04969c7bfad8efaa8ea194</code>

</details>

##### Accepted Permissions (at least one required)

`User Details Write` `User Details Read`

##### P ath ParametersExpand Collapse

cve\_id: string

CVE ID, in any case.

[Link to this property](#)%20radar.cves%20%3E%20(method)%20get%20%3E%20(params)%20default%20%3E%20(param)%20cve_id%20%3E%20(schema)>)

##### Q uery ParametersExpand Collapse

<details>

<summary>

format: optional "JSON" or "CSV"

Format in which results will be returned.

</summary>

One of the following:

"JSON"

<a href="#">Link to this property</a>

"CSV"

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20radar.cves%20%3E%20(method)%20get%20%3E%20(params)%20default%20%3E%20(param)%20format%20%3E%20(schema)>)

##### ReturnsExpand Collapse

<details>

<summary>

result: object { cve }

</summary>

<details>

<summary>

cve: object { id, affected, cpes, 20 more }

The CVE.

</summary>

id: string

The CVE ID.

<a href="#">Link to this property</a>

<details>

<summary>

affected: array of object { product, versions, collectionURL, vendor }

Products the CNA lists as affected.

</summary>

product: string

The product, or the package name for ecosystem packages.

<a href="#">Link to this property</a>

<details>

<summary>

versions: array of object { status, version, lessThan, lessThanOrEqual }

Versions and ranges the CNA lists, with their status.

</summary>

<details>

<summary>

status: "affected" or "unaffected" or "unknown"

As in the CVE record format.

</summary>

One of the following:

"affected"

<a href="#">Link to this property</a>

"unaffected"

<a href="#">Link to this property</a>

"unknown"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

version: string

A version, or the first of a range.

<a href="#">Link to this property</a>

lessThan: optional string

The end of the range, exclusive.

<a href="#">Link to this property</a>

lessThanOrEqual: optional string

The end of the range, inclusive.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

collectionURL: optional string

The package registry, for ecosystem packages, e.g. <code>https://pypi.org</code>.

<a href="#">Link to this property</a>

vendor: optional string

Missing for ecosystem packages, which have <code>collectionURL</code> instead.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

cpes: array of object { criteria, versionEndExcluding, versionEndIncluding, 2 more }

Vulnerable CPE matches from NVD’s analysis; empty until NVD analyzes it.

</summary>

criteria: string

The CPE 2.3 name matched.

<a href="#">Link to this property</a>

versionEndExcluding: optional string

The first version not vulnerable: usually the fix.

<a href="#">Link to this property</a>

versionEndIncluding: optional string

The last vulnerable version, inclusive.

<a href="#">Link to this property</a>

versionStartExcluding: optional string

The version vulnerable ones come after, exclusive.

<a href="#">Link to this property</a>

versionStartIncluding: optional string

The first vulnerable version, inclusive.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

cvss: array of object { score, severity, source, 3 more }

CVSS scores, best first: newest version, then primary before secondary.

</summary>

score: number

The CVSS base score, 0 to 10.

maximum10

minimum0

<a href="#">Link to this property</a>

<details>

<summary>

severity: "NONE" or "LOW" or "MEDIUM" or 2 more

The score’s severity.

</summary>

One of the following:

"NONE"

<a href="#">Link to this property</a>

"LOW"

<a href="#">Link to this property</a>

"MEDIUM"

<a href="#">Link to this property</a>

"HIGH"

<a href="#">Link to this property</a>

"CRITICAL"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

source: object { id, name }

Who scored it.

</summary>

id: string

An email or UUID, as NVD cites it.

<a href="#">Link to this property</a>

name: optional string

NVD’s name for it.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

type: "PRIMARY" or "SECONDARY"

<code>PRIMARY</code> is the scorer of record.

</summary>

One of the following:

"PRIMARY"

<a href="#">Link to this property</a>

"SECONDARY"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

vector: string

The CVSS vector string.

<a href="#">Link to this property</a>

<details>

<summary>

version: "4.0" or "3.1" or "3.0" or "2.0"

The CVSS version.

</summary>

One of the following:

"4.0"

<a href="#">Link to this property</a>

"3.1"

<a href="#">Link to this property</a>

"3.0"

<a href="#">Link to this property</a>

"2.0"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

description: string

The CNA’s description, in English.

<a href="#">Link to this property</a>

published: string

When the CVE was published.

formatdate-time

<a href="#">Link to this property</a>

<details>

<summary>

references: array of object { url, tags }

Advisories, patches and other links about the CVE.

</summary>

url: string

The reference URL.

<a href="#">Link to this property</a>

tags: optional array of string

NVD’s tags, e.g. <code>Patch</code>, <code>Vendor Advisory</code>; the CNA’s, lowercase, until NVD analyzes it.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

sources: object { cvelist, nvd }

The record’s sources: NVD and the CVE List.

</summary>

<details>

<summary>

cvelist: optional object { dateUpdated }

The CVE List’s record; left out when it wasn’t read.

</summary>

dateUpdated: string

When its CNA last updated it in the CVE List.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

nvd: optional object { lastModified, status }

NVD’s entry; left out until NVD has it.

</summary>

lastModified: string

When NVD last changed it.

<a href="#">Link to this property</a>

status: string

NVD’s analysis status, e.g. <code>Analyzed</code> or <code>Awaiting Analysis</code>.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

state: "PUBLISHED" or "REJECTED"

CVE state.

</summary>

One of the following:

"PUBLISHED"

<a href="#">Link to this property</a>

"REJECTED"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

updated: string

When the CVE was last updated.

formatdate-time

<a href="#">Link to this property</a>

<details>

<summary>

weaknesses: array of object { id, abstraction, affectedResources, 20 more }

The CWEs the CVE cites, in NVD’s order.

</summary>

id: string

The CWE ID, or NVD’s <code>NVD-CWE-noinfo</code> and <code>NVD-CWE-Other</code>.

<a href="#">Link to this property</a>

abstraction: optional string

MITRE’s value, e.g. <code>Pillar</code>, <code>Class</code>, <code>Base</code>, <code>Variant</code>, <code>Compound</code>.

<a href="#">Link to this property</a>

affectedResources: optional array of string

Resources it affects, e.g. <code>Memory</code>.

<a href="#">Link to this property</a>

<details>

<summary>

alternateTerms: optional array of object { term, description }

Other names for it.

</summary>

term: string

Another name for it.

<a href="#">Link to this property</a>

description: optional string

Where the name is used.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

attackPatterns: optional array of object { id, likelihood, name, severity }

CAPEC attack patterns that exploit it, most severe first (unknown severity last), then by ID.

</summary>

id: string

The CAPEC ID.

<a href="#">Link to this property</a>

likelihood: optional string

Likelihood of attack.

<a href="#">Link to this property</a>

name: optional string

MITRE’s name; left out for IDs its catalog doesn’t list.

<a href="#">Link to this property</a>

severity: optional string

Typical severity.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

consequences: optional array of object { impacts, scopes, likelihood, note }

What exploiting it can lead to.

</summary>

impacts: array of string

How, e.g. <code>Read Memory</code>.

<a href="#">Link to this property</a>

scopes: array of string

What it hits, e.g. <code>Confidentiality</code>.

<a href="#">Link to this property</a>

likelihood: optional string

MITRE’s value, e.g. <code>High</code>, <code>Medium</code>, <code>Low</code>.

<a href="#">Link to this property</a>

note: optional string

More about the consequence.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

description: optional string

MITRE’s description.

<a href="#">Link to this property</a>

<details>

<summary>

detectionMethods: optional array of object { method, description, effectiveness, effectivenessNotes }

Ways to detect it.

</summary>

method: string

The method, e.g. <code>Automated Static Analysis</code>.

<a href="#">Link to this property</a>

description: optional string

How it detects the weakness.

<a href="#">Link to this property</a>

effectiveness: optional string

MITRE’s rating, e.g. <code>High</code>.

<a href="#">Link to this property</a>

effectivenessNotes: optional string

More about how effective it is.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

extendedDescription: optional string

MITRE’s longer description.

<a href="#">Link to this property</a>

functionalAreas: optional array of string

Functional areas it shows up in, e.g. <code>Authentication</code>.

<a href="#">Link to this property</a>

<details>

<summary>

introduction: optional array of object { phase, note }

When in the lifecycle it gets introduced.

</summary>

phase: string

The phase, e.g. <code>Implementation</code>.

<a href="#">Link to this property</a>

note: optional string

How it gets introduced then.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

likelihoodOfExploit: optional string

MITRE’s value, e.g. <code>High</code>, <code>Medium</code>, <code>Low</code>.

<a href="#">Link to this property</a>

mappingUsage: optional string

Whether CVEs should cite it.

<a href="#">Link to this property</a>

<details>

<summary>

mitigations: optional array of object { description, phases, effectiveness, 2 more }

Ways to prevent it or limit its impact.

</summary>

description: string

What to do.

<a href="#">Link to this property</a>

phases: array of string

When to apply it, e.g. <code>Implementation</code>.

<a href="#">Link to this property</a>

effectiveness: optional string

MITRE’s rating, e.g. <code>High</code>.

<a href="#">Link to this property</a>

effectivenessNotes: optional string

More about how effective it is.

<a href="#">Link to this property</a>

strategy: optional string

The strategy, e.g. <code>Input Validation</code>.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

modified: optional string

When MITRE last changed it, <code>YYYY-MM-DD</code>.

<a href="#">Link to this property</a>

name: optional string

MITRE’s name; left out for IDs its catalog doesn’t list.

<a href="#">Link to this property</a>

<details>

<summary>

observedExamples: optional array of object { description, reference }

Real vulnerabilities that show it.

</summary>

description: string

How it shows the weakness.

<a href="#">Link to this property</a>

reference: string

The example, usually a CVE ID.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

ordinalities: optional array of object { ordinality, description }

Whether it occurs on its own or results from another weakness.

</summary>

ordinality: string

<code>Primary</code>, <code>Resultant</code> or <code>Indirect</code>.

<a href="#">Link to this property</a>

description: optional string

When it applies.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

parents: optional array of object { id, name }

The CWEs it’s a child of in the Research Concepts view (CWE-1000), else in any view, primary first.

</summary>

id: string

The parent’s CWE ID.

<a href="#">Link to this property</a>

name: optional string

The parent’s name.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

platforms: optional object { architectures, languages, operatingSystems, technologies }

Where it shows up, and how often.

</summary>

<details>

<summary>

architectures: optional array of object { name, prevalence }

Hardware architectures.

</summary>

name: string

MITRE’s name, e.g. <code>Java</code>, or class, e.g. <code>Not Language-Specific</code>.

<a href="#">Link to this property</a>

prevalence: optional string

MITRE’s value, e.g. <code>Often</code>, <code>Sometimes</code>, <code>Rarely</code>, <code>Undetermined</code>.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

languages: optional array of object { name, prevalence }

Programming languages.

</summary>

name: string

MITRE’s name, e.g. <code>Java</code>, or class, e.g. <code>Not Language-Specific</code>.

<a href="#">Link to this property</a>

prevalence: optional string

MITRE’s value, e.g. <code>Often</code>, <code>Sometimes</code>, <code>Rarely</code>, <code>Undetermined</code>.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

operatingSystems: optional array of object { name, prevalence }

Operating systems.

</summary>

name: string

MITRE’s name, e.g. <code>Java</code>, or class, e.g. <code>Not Language-Specific</code>.

<a href="#">Link to this property</a>

prevalence: optional string

MITRE’s value, e.g. <code>Often</code>, <code>Sometimes</code>, <code>Rarely</code>, <code>Undetermined</code>.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

technologies: optional array of object { name, prevalence }

Technologies, e.g. <code>Web Server</code>.

</summary>

name: string

MITRE’s name, e.g. <code>Java</code>, or class, e.g. <code>Not Language-Specific</code>.

<a href="#">Link to this property</a>

prevalence: optional string

MITRE’s value, e.g. <code>Often</code>, <code>Sometimes</code>, <code>Rarely</code>, <code>Undetermined</code>.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

relatedWeaknesses: optional array of object { id, nature, view }

How it relates to other CWEs.

</summary>

id: string

The related CWE’s ID.

<a href="#">Link to this property</a>

nature: string

e.g. <code>ChildOf</code>, <code>CanPrecede</code>.

<a href="#">Link to this property</a>

view: optional string

The view the relationship is in, e.g. <code>1000</code>.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

submitted: optional string

When MITRE added it, <code>YYYY-MM-DD</code>.

<a href="#">Link to this property</a>

<details>

<summary>

taxonomyMappings: optional array of object { taxonomy, id, fit, name }

Entries in other taxonomies it maps to.

</summary>

taxonomy: string

The taxonomy.

<a href="#">Link to this property</a>

id: optional string

The entry’s ID in it.

<a href="#">Link to this property</a>

fit: optional string

How well it fits, e.g. <code>Exact</code>, <code>CWE More Specific</code>.

<a href="#">Link to this property</a>

name: optional string

The entry’s name in it.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

assigner: optional object { id, name }

Who assigned the ID; left out when NVD doesn’t say.

</summary>

id: string

An email or UUID, as NVD cites it.

<a href="#">Link to this property</a>

name: optional string

NVD’s name for it.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

cna: optional string

Short name of the CNA that assigned the ID.

<a href="#">Link to this property</a>

<details>

<summary>

cvssVersion: optional "4.0" or "3.1" or "3.0" or "2.0"

The lead score’s CVSS version.

</summary>

One of the following:

"4.0"

<a href="#">Link to this property</a>

"3.1"

<a href="#">Link to this property</a>

"3.0"

<a href="#">Link to this property</a>

"2.0"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

epss: optional object { date, percentile, score }

FIRST’s EPSS score, updated daily.

</summary>

date: string

The score date.

formatdate

<a href="#">Link to this property</a>

percentile: number

Share of scored CVEs with a lower score.

maximum1

minimum0

<a href="#">Link to this property</a>

score: number

Probability of exploitation in the next 30 days.

maximum1

minimum0

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

fixAvailable: optional true

<code>true</code> when NVD’s analysis shows a fix: a reference tagged <code>Patch</code>, or a vulnerable range ending before a fixed version. Left out otherwise.

<a href="#">Link to this property</a>

<details>

<summary>

kev: optional object { dateAdded, name, dueDate, 3 more }

CISA’s Known Exploited Vulnerabilities entry.

</summary>

dateAdded: string

When CISA added it to the catalog.

formatdate

<a href="#">Link to this property</a>

name: string

CISA’s name for the vulnerability.

<a href="#">Link to this property</a>

dueDate: optional string

When US federal agencies must have acted on it.

formatdate

<a href="#">Link to this property</a>

forensicTriage: optional boolean

Whether CISA asks agencies to check for compromise, not only patch.

<a href="#">Link to this property</a>

ransomware: optional boolean

Whether CISA knows of ransomware campaigns using it.

<a href="#">Link to this property</a>

requiredAction: optional string

What CISA requires agencies to do.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

score: optional number

The lead CVSS score.

maximum10

minimum0

<a href="#">Link to this property</a>

<details>

<summary>

severity: optional "NONE" or "LOW" or "MEDIUM" or 2 more

Severity of the CVE’s lead CVSS score: the best Primary score, else the best. Left out when unscored.

</summary>

One of the following:

"NONE"

<a href="#">Link to this property</a>

"LOW"

<a href="#">Link to this property</a>

"MEDIUM"

<a href="#">Link to this property</a>

"HIGH"

<a href="#">Link to this property</a>

"CRITICAL"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

solutions: optional array of string

The CNA’s fixes.

<a href="#">Link to this property</a>

<details>

<summary>

ssvc: optional object { automatable, exploitation, technicalImpact, assessed }

CISA’s Stakeholder-Specific Vulnerability Categorization, from its Vulnrichment.

</summary>

automatable: boolean

Whether an attacker can automate exploiting it.

<a href="#">Link to this property</a>

<details>

<summary>

exploitation: "NONE" or "POC" or "ACTIVE"

<code>POC</code>: a public proof of concept exists; <code>ACTIVE</code>: exploited in the wild.

</summary>

One of the following:

"NONE"

<a href="#">Link to this property</a>

"POC"

<a href="#">Link to this property</a>

"ACTIVE"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

technicalImpact: "PARTIAL" or "TOTAL"

<code>TOTAL</code>: the attacker gets full control of the affected system.

</summary>

One of the following:

"PARTIAL"

<a href="#">Link to this property</a>

"TOTAL"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

assessed: optional string

When CISA assessed it.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

title: optional string

The CNA’s title; many CVEs have none.

<a href="#">Link to this property</a>

workarounds: optional array of string

The CNA’s workarounds.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20radar.cves%20%3E%20(method)%20get%20%3E%20(network%20schema)%20%3E%20(property)%20result>)

success: boolean

[Link to this property](#)%20radar.cves%20%3E%20(method)%20get%20%3E%20(network%20schema)%20%3E%20(property)%20success>)

### Get CVE details

HTTP

HTTPTypeScriptPythonGoTerraform

```
curl https://api.cloudflare.com/client/v4/radar/cves/$CVE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

200 example

```
{
  "result": {
    "cve": {
      "id": "CVE-2021-44228",
      "affected": [
        {
          "product": "product",
          "versions": [
            {
              "status": "affected",
              "version": "version",
              "lessThan": "lessThan",
              "lessThanOrEqual": "lessThanOrEqual"
            }
          ],
          "collectionURL": "collectionURL",
          "vendor": "vendor"
        }
      ],
      "cpes": [
        {
          "criteria": "cpe:2.3:a:apache:log4j:*:*:*:*:*:*:*:*",
          "versionEndExcluding": "versionEndExcluding",
          "versionEndIncluding": "versionEndIncluding",
          "versionStartExcluding": "versionStartExcluding",
          "versionStartIncluding": "versionStartIncluding"
        }
      ],
      "cvss": [
        {
          "score": 0,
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
      "description": "description",
      "published": "2021-12-10T10:15:09.143Z",
      "references": [
        {
          "url": "url",
          "tags": [
            "string"
          ]
        }
      ],
      "sources": {
        "cvelist": {
          "dateUpdated": "dateUpdated"
        },
        "nvd": {
          "lastModified": "lastModified",
          "status": "status"
        }
      },
      "state": "PUBLISHED",
      "updated": "2025-02-04T14:25:34.416Z",
      "weaknesses": [
        {
          "id": "CWE-502",
          "abstraction": "abstraction",
          "affectedResources": [
            "string"
          ],
          "alternateTerms": [
            {
              "term": "term",
              "description": "description"
            }
          ],
          "attackPatterns": [
            {
              "id": "CAPEC-586",
              "likelihood": "likelihood",
              "name": "name",
              "severity": "severity"
            }
          ],
          "consequences": [
            {
              "impacts": [
                "string"
              ],
              "scopes": [
                "string"
              ],
              "likelihood": "likelihood",
              "note": "note"
            }
          ],
          "description": "description",
          "detectionMethods": [
            {
              "method": "method",
              "description": "description",
              "effectiveness": "effectiveness",
              "effectivenessNotes": "effectivenessNotes"
            }
          ],
          "extendedDescription": "extendedDescription",
          "functionalAreas": [
            "string"
          ],
          "introduction": [
            {
              "phase": "phase",
              "note": "note"
            }
          ],
          "likelihoodOfExploit": "likelihoodOfExploit",
          "mappingUsage": "mappingUsage",
          "mitigations": [
            {
              "description": "description",
              "phases": [
                "string"
              ],
              "effectiveness": "effectiveness",
              "effectivenessNotes": "effectivenessNotes",
              "strategy": "strategy"
            }
          ],
          "modified": "2025-04-03T00:00:00Z",
          "name": "Deserialization of Untrusted Data",
          "observedExamples": [
            {
              "description": "description",
              "reference": "reference"
            }
          ],
          "ordinalities": [
            {
              "ordinality": "ordinality",
              "description": "description"
            }
          ],
          "parents": [
            {
              "id": "CWE-913",
              "name": "name"
            }
          ],
          "platforms": {
            "architectures": [
              {
                "name": "name",
                "prevalence": "prevalence"
              }
            ],
            "languages": [
              {
                "name": "name",
                "prevalence": "prevalence"
              }
            ],
            "operatingSystems": [
              {
                "name": "name",
                "prevalence": "prevalence"
              }
            ],
            "technologies": [
              {
                "name": "name",
                "prevalence": "prevalence"
              }
            ]
          },
          "relatedWeaknesses": [
            {
              "id": "CWE-913",
              "nature": "nature",
              "view": "view"
            }
          ],
          "submitted": "2006-07-19T00:00:00Z",
          "taxonomyMappings": [
            {
              "taxonomy": "OWASP Top Ten 2004",
              "id": "A1",
              "fit": "fit",
              "name": "name"
            }
          ]
        }
      ],
      "assigner": {
        "id": "security@apache.org",
        "name": "Apache Software Foundation"
      },
      "cna": "apache",
      "cvssVersion": "4.0",
      "epss": {
        "date": "2019-12-27",
        "percentile": 0,
        "score": 0
      },
      "fixAvailable": true,
      "kev": {
        "dateAdded": "2019-12-27",
        "name": "name",
        "dueDate": "2019-12-27",
        "forensicTriage": true,
        "ransomware": true,
        "requiredAction": "requiredAction"
      },
      "score": 10,
      "severity": "CRITICAL",
      "solutions": [
        "string"
      ],
      "ssvc": {
        "automatable": true,
        "exploitation": "NONE",
        "technicalImpact": "PARTIAL",
        "assessed": "assessed"
      },
      "title": "title",
      "workarounds": [
        "string"
      ]
    }
  },
  "success": true
}
```

##### Returns Examples

200 example

```
{
  "result": {
    "cve": {
      "id": "CVE-2021-44228",
      "affected": [
        {
          "product": "product",
          "versions": [
            {
              "status": "affected",
              "version": "version",
              "lessThan": "lessThan",
              "lessThanOrEqual": "lessThanOrEqual"
            }
          ],
          "collectionURL": "collectionURL",
          "vendor": "vendor"
        }
      ],
      "cpes": [
        {
          "criteria": "cpe:2.3:a:apache:log4j:*:*:*:*:*:*:*:*",
          "versionEndExcluding": "versionEndExcluding",
          "versionEndIncluding": "versionEndIncluding",
          "versionStartExcluding": "versionStartExcluding",
          "versionStartIncluding": "versionStartIncluding"
        }
      ],
      "cvss": [
        {
          "score": 0,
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
      "description": "description",
      "published": "2021-12-10T10:15:09.143Z",
      "references": [
        {
          "url": "url",
          "tags": [
            "string"
          ]
        }
      ],
      "sources": {
        "cvelist": {
          "dateUpdated": "dateUpdated"
        },
        "nvd": {
          "lastModified": "lastModified",
          "status": "status"
        }
      },
      "state": "PUBLISHED",
      "updated": "2025-02-04T14:25:34.416Z",
      "weaknesses": [
        {
          "id": "CWE-502",
          "abstraction": "abstraction",
          "affectedResources": [
            "string"
          ],
          "alternateTerms": [
            {
              "term": "term",
              "description": "description"
            }
          ],
          "attackPatterns": [
            {
              "id": "CAPEC-586",
              "likelihood": "likelihood",
              "name": "name",
              "severity": "severity"
            }
          ],
          "consequences": [
            {
              "impacts": [
                "string"
              ],
              "scopes": [
                "string"
              ],
              "likelihood": "likelihood",
              "note": "note"
            }
          ],
          "description": "description",
          "detectionMethods": [
            {
              "method": "method",
              "description": "description",
              "effectiveness": "effectiveness",
              "effectivenessNotes": "effectivenessNotes"
            }
          ],
          "extendedDescription": "extendedDescription",
          "functionalAreas": [
            "string"
          ],
          "introduction": [
            {
              "phase": "phase",
              "note": "note"
            }
          ],
          "likelihoodOfExploit": "likelihoodOfExploit",
          "mappingUsage": "mappingUsage",
          "mitigations": [
            {
              "description": "description",
              "phases": [
                "string"
              ],
              "effectiveness": "effectiveness",
              "effectivenessNotes": "effectivenessNotes",
              "strategy": "strategy"
            }
          ],
          "modified": "2025-04-03T00:00:00Z",
          "name": "Deserialization of Untrusted Data",
          "observedExamples": [
            {
              "description": "description",
              "reference": "reference"
            }
          ],
          "ordinalities": [
            {
              "ordinality": "ordinality",
              "description": "description"
            }
          ],
          "parents": [
            {
              "id": "CWE-913",
              "name": "name"
            }
          ],
          "platforms": {
            "architectures": [
              {
                "name": "name",
                "prevalence": "prevalence"
              }
            ],
            "languages": [
              {
                "name": "name",
                "prevalence": "prevalence"
              }
            ],
            "operatingSystems": [
              {
                "name": "name",
                "prevalence": "prevalence"
              }
            ],
            "technologies": [
              {
                "name": "name",
                "prevalence": "prevalence"
              }
            ]
          },
          "relatedWeaknesses": [
            {
              "id": "CWE-913",
              "nature": "nature",
              "view": "view"
            }
          ],
          "submitted": "2006-07-19T00:00:00Z",
          "taxonomyMappings": [
            {
              "taxonomy": "OWASP Top Ten 2004",
              "id": "A1",
              "fit": "fit",
              "name": "name"
            }
          ]
        }
      ],
      "assigner": {
        "id": "security@apache.org",
        "name": "Apache Software Foundation"
      },
      "cna": "apache",
      "cvssVersion": "4.0",
      "epss": {
        "date": "2019-12-27",
        "percentile": 0,
        "score": 0
      },
      "fixAvailable": true,
      "kev": {
        "dateAdded": "2019-12-27",
        "name": "name",
        "dueDate": "2019-12-27",
        "forensicTriage": true,
        "ransomware": true,
        "requiredAction": "requiredAction"
      },
      "score": 10,
      "severity": "CRITICAL",
      "solutions": [
        "string"
      ],
      "ssvc": {
        "automatable": true,
        "exploitation": "NONE",
        "technicalImpact": "PARTIAL",
        "assessed": "assessed"
      },
      "title": "title",
      "workarounds": [
        "string"
      ]
    }
  },
  "success": true
}
```