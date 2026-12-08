---
agent:
  instructions: "Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown."
  endpoint: "https://developers.cloudflare.com/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://developers.cloudflare.com/ai-search/how-to/search-for-agents/"
title: Cves
---

[Skip to content](#_top)

[API Reference](https://developers.cloudflare.com/api)

[Radar](https://developers.cloudflare.com/api/resources/radar)

Copy Markdown

Open in **Claude**Open in **ChatGPT**Open in **Cursor**

---

**Copy MarkdownView as Markdown**

# Cves

##### [List CVEs](https://developers.cloudflare.com/api/resources/radar/subresources/cves/methods/list)

GET/radar/cves

##### [Get CVE details](https://developers.cloudflare.com/api/resources/radar/subresources/cves/methods/get)

GET/radar/cves/{cve\_id}

##### [Get CVE EPSS history](https://developers.cloudflare.com/api/resources/radar/subresources/cves/methods/epss)

GET/radar/cves/{cve\_id}/epss

##### [Get CVEs summary](https://developers.cloudflare.com/api/resources/radar/subresources/cves/methods/summary)

GET/radar/cves/summary/{dimension}

##### [Get CVEs time series](https://developers.cloudflare.com/api/resources/radar/subresources/cves/methods/timeseries)

GET/radar/cves/timeseries

##### [Get CVEs time series grouped by dimension](https://developers.cloudflare.com/api/resources/radar/subresources/cves/methods/timeseries_groups)

GET/radar/cves/timeseries\_groups/{dimension}

##### ModelsExpand Collapse

<details>

<summary>

CveListResponse object { cves, totalCount }

</summary>

<details>

<summary>

cves: array of object { id, description, published, 8 more }

A page of CVEs, sorted as requested.

</summary>

id: string

The CVE ID.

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

fixAvailable: optional true

<code>true</code> when NVD’s analysis shows a fix: a reference tagged <code>Patch</code>, or a vulnerable range ending before a fixed version. Left out otherwise.

<a href="#">Link to this property</a>

<details>

<summary>

kev: optional object { dateAdded }

CISA’s Known Exploited Vulnerabilities entry, when it lists the CVE: the details have the rest.

</summary>

dateAdded: string

When CISA added it to the catalog.

formatdate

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

title: optional string

The CNA’s title; many CVEs have none.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

totalCount: number

CVEs matching the query and filters, read with the page in one snapshot. With the same filters and dates, it matches the CVE stats.

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20radar.cves%20%3E%20(model)%20cve_list_response%20%3E%20(schema)>)

<details>

<summary>

CveGetResponse object { cve }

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

[Link to this property](#)%20radar.cves%20%3E%20(model)%20cve_get_response%20%3E%20(schema)>)

<details>

<summary>

CveEpssResponse object { cveId, events, scores, until }

</summary>

cveId: string

The CVE ID.

<a href="#">Link to this property</a>

<details>

<summary>

events: array of object { date, type, changed, model }

Days in the range when FIRST changed all scores at once, oldest first.

</summary>

date: string

The day, <code>YYYY-MM-DD</code>.

<a href="#">Link to this property</a>

<details>

<summary>

type: "MODEL" or "SHIFT"

<code>MODEL</code>: FIRST released a new model. <code>SHIFT</code>: at least a quarter of all scores changed that day.

</summary>

One of the following:

"MODEL"

<a href="#">Link to this property</a>

"SHIFT"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

changed: optional number

The share of scored CVEs whose score changed from the day before, 0 to 1; <code>SHIFT</code> only.

<a href="#">Link to this property</a>

model: optional string

The new model’s version, as FIRST names it; <code>MODEL</code> only.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

scores: array of object { date, percentile, score }

Points where the score or percentile changed, oldest first. Each holds from its <code>date</code> until the next point, or <code>until</code> for the last, so draw them as steps. The first is the one in effect at <code>dateStart</code>, dated <code>dateStart</code>. Empty for CVEs FIRST never scored.

</summary>

date: string

The day the score and percentile took effect, <code>YYYY-MM-DD</code>.

<a href="#">Link to this property</a>

percentile: number

Share of scored CVEs with the same score or lower, 0 to 1, within 0.01 until the next point. <code>null</code> before FIRST published percentiles, or with a <code>null</code> score.

maximum1

minimum0

<a href="#">Link to this property</a>

score: number

Probability of exploitation in the next 30 days, 0 to 1. <code>null</code> from a day FIRST stopped scoring the CVE.

maximum1

minimum0

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

until: string

The last day the history covers, <code>YYYY-MM-DD</code>: FIRST’s latest file applied in the range. <code>null</code> before the history starts.

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20radar.cves%20%3E%20(model)%20cve_epss_response%20%3E%20(schema)>)

<details>

<summary>

CveSummaryResponse object { meta }

</summary>

<details>

<summary>

meta: object { confidenceInfo, dateRange, lastUpdated, 4 more }

</summary>

<details>

<summary>

confidenceInfo: object { annotations, level }

</summary>

<details>

<summary>

annotations: array of object { dataSource, description, endDate, 5 more }

</summary>

<details>

<summary>

dataSource: "ALL" or "AI\_BOTS" or "AI\_GATEWAY" or 22 more

Data source for annotations.

</summary>

One of the following:

"ALL"

<a href="#">Link to this property</a>

"AI\_BOTS"

<a href="#">Link to this property</a>

"AI\_GATEWAY"

<a href="#">Link to this property</a>

"BGP"

<a href="#">Link to this property</a>

"BOTS"

<a href="#">Link to this property</a>

"CONNECTION\_ANOMALY"

<a href="#">Link to this property</a>

"CT"

<a href="#">Link to this property</a>

"DNS"

<a href="#">Link to this property</a>

"DNS\_MAGNITUDE"

<a href="#">Link to this property</a>

"DNS\_AS112"

<a href="#">Link to this property</a>

"DOS"

<a href="#">Link to this property</a>

"EMAIL\_ROUTING"

<a href="#">Link to this property</a>

"EMAIL\_SECURITY"

<a href="#">Link to this property</a>

"FW"

<a href="#">Link to this property</a>

"FW\_PG"

<a href="#">Link to this property</a>

"HTTP"

<a href="#">Link to this property</a>

"HTTP\_CONTROL"

<a href="#">Link to this property</a>

"HTTP\_CRAWLER\_REFERER"

<a href="#">Link to this property</a>

"HTTP\_ORIGINS"

<a href="#">Link to this property</a>

"IQI"

<a href="#">Link to this property</a>

"LEAKED\_CREDENTIALS"

<a href="#">Link to this property</a>

"NET"

<a href="#">Link to this property</a>

"ROBOTS\_TXT"

<a href="#">Link to this property</a>

"SPEED"

<a href="#">Link to this property</a>

"WORKERS\_AI"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

description: string

<a href="#">Link to this property</a>

endDate: string

formatdate-time

<a href="#">Link to this property</a>

<details>

<summary>

eventType: "GENERAL" or "OUTAGE" or "PARTIAL\_PROJECTION" or 2 more

Event type for annotations.

</summary>

One of the following:

"GENERAL"

<a href="#">Link to this property</a>

"OUTAGE"

<a href="#">Link to this property</a>

"PARTIAL\_PROJECTION"

<a href="#">Link to this property</a>

"PIPELINE"

<a href="#">Link to this property</a>

"TRAFFIC\_ANOMALY"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

isInstantaneous: boolean

Whether event is a single point in time or a time range.

<a href="#">Link to this property</a>

linkedUrl: string

formaturi

<a href="#">Link to this property</a>

startDate: string

formatdate-time

<a href="#">Link to this property</a>

tags: optional array of string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

level: number

Provides an indication of how much confidence Cloudflare has in the data.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

dateRange: array of object { endTime, startTime }

</summary>

endTime: string

Adjusted end of date range.

formatdate-time

<a href="#">Link to this property</a>

startTime: string

Adjusted start of date range.

formatdate-time

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

lastUpdated: string

Timestamp of the last dataset update.

formatdate-time

<a href="#">Link to this property</a>

<details>

<summary>

normalization: "PERCENTAGE" or "MIN0\_MAX" or "MIN\_MAX" or 5 more

Normalization method applied to the results. Refer to <a href="https://developers.cloudflare.com/radar/concepts/normalization/">Normalization methods</a>.

</summary>

One of the following:

"PERCENTAGE"

<a href="#">Link to this property</a>

"MIN0\_MAX"

<a href="#">Link to this property</a>

"MIN\_MAX"

<a href="#">Link to this property</a>

"RAW\_VALUES"

<a href="#">Link to this property</a>

"PERCENTAGE\_CHANGE"

<a href="#">Link to this property</a>

"ROLLING\_AVERAGE"

<a href="#">Link to this property</a>

"OVERLAPPED\_PERCENTAGE"

<a href="#">Link to this property</a>

"RATIO"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

totals: map\[string]

CVEs matching the filters, by series.

<a href="#">Link to this property</a>

<details>

<summary>

units: array of object { name, value }

Measurement units for the results.

</summary>

name: string

<a href="#">Link to this property</a>

value: string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

labels: optional map\[string]

Names of the series’ keys, for dimensions keyed by ID: MITRE’s CWE names, and vendors’ names.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20radar.cves%20%3E%20(model)%20cve_summary_response%20%3E%20(schema)>)

<details>

<summary>

CveTimeseriesResponse object { meta }

</summary>

<details>

<summary>

meta: object { aggInterval, confidenceInfo, dateRange, 3 more }

</summary>

<details>

<summary>

aggInterval: "ONE\_HOUR" or "ONE\_DAY" or "ONE\_WEEK" or 2 more

Aggregation interval of the results.

</summary>

One of the following:

"ONE\_HOUR"

<a href="#">Link to this property</a>

"ONE\_DAY"

<a href="#">Link to this property</a>

"ONE\_WEEK"

<a href="#">Link to this property</a>

"ONE\_MONTH"

<a href="#">Link to this property</a>

"ONE\_YEAR"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

confidenceInfo: object { annotations, level }

</summary>

<details>

<summary>

annotations: array of object { dataSource, description, endDate, 5 more }

</summary>

<details>

<summary>

dataSource: "ALL" or "AI\_BOTS" or "AI\_GATEWAY" or 22 more

Data source for annotations.

</summary>

One of the following:

"ALL"

<a href="#">Link to this property</a>

"AI\_BOTS"

<a href="#">Link to this property</a>

"AI\_GATEWAY"

<a href="#">Link to this property</a>

"BGP"

<a href="#">Link to this property</a>

"BOTS"

<a href="#">Link to this property</a>

"CONNECTION\_ANOMALY"

<a href="#">Link to this property</a>

"CT"

<a href="#">Link to this property</a>

"DNS"

<a href="#">Link to this property</a>

"DNS\_MAGNITUDE"

<a href="#">Link to this property</a>

"DNS\_AS112"

<a href="#">Link to this property</a>

"DOS"

<a href="#">Link to this property</a>

"EMAIL\_ROUTING"

<a href="#">Link to this property</a>

"EMAIL\_SECURITY"

<a href="#">Link to this property</a>

"FW"

<a href="#">Link to this property</a>

"FW\_PG"

<a href="#">Link to this property</a>

"HTTP"

<a href="#">Link to this property</a>

"HTTP\_CONTROL"

<a href="#">Link to this property</a>

"HTTP\_CRAWLER\_REFERER"

<a href="#">Link to this property</a>

"HTTP\_ORIGINS"

<a href="#">Link to this property</a>

"IQI"

<a href="#">Link to this property</a>

"LEAKED\_CREDENTIALS"

<a href="#">Link to this property</a>

"NET"

<a href="#">Link to this property</a>

"ROBOTS\_TXT"

<a href="#">Link to this property</a>

"SPEED"

<a href="#">Link to this property</a>

"WORKERS\_AI"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

description: string

<a href="#">Link to this property</a>

endDate: string

formatdate-time

<a href="#">Link to this property</a>

<details>

<summary>

eventType: "GENERAL" or "OUTAGE" or "PARTIAL\_PROJECTION" or 2 more

Event type for annotations.

</summary>

One of the following:

"GENERAL"

<a href="#">Link to this property</a>

"OUTAGE"

<a href="#">Link to this property</a>

"PARTIAL\_PROJECTION"

<a href="#">Link to this property</a>

"PIPELINE"

<a href="#">Link to this property</a>

"TRAFFIC\_ANOMALY"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

isInstantaneous: boolean

Whether event is a single point in time or a time range.

<a href="#">Link to this property</a>

linkedUrl: string

formaturi

<a href="#">Link to this property</a>

startDate: string

formatdate-time

<a href="#">Link to this property</a>

tags: optional array of string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

level: number

Provides an indication of how much confidence Cloudflare has in the data.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

dateRange: array of object { endTime, startTime }

</summary>

endTime: string

Adjusted end of date range.

formatdate-time

<a href="#">Link to this property</a>

startTime: string

Adjusted start of date range.

formatdate-time

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

lastUpdated: string

Timestamp of the last dataset update.

formatdate-time

<a href="#">Link to this property</a>

<details>

<summary>

normalization: "PERCENTAGE" or "MIN0\_MAX" or "MIN\_MAX" or 5 more

Normalization method applied to the results. Refer to <a href="https://developers.cloudflare.com/radar/concepts/normalization/">Normalization methods</a>.

</summary>

One of the following:

"PERCENTAGE"

<a href="#">Link to this property</a>

"MIN0\_MAX"

<a href="#">Link to this property</a>

"MIN\_MAX"

<a href="#">Link to this property</a>

"RAW\_VALUES"

<a href="#">Link to this property</a>

"PERCENTAGE\_CHANGE"

<a href="#">Link to this property</a>

"ROLLING\_AVERAGE"

<a href="#">Link to this property</a>

"OVERLAPPED\_PERCENTAGE"

<a href="#">Link to this property</a>

"RATIO"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

units: array of object { name, value }

Measurement units for the results.

</summary>

name: string

<a href="#">Link to this property</a>

value: string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20radar.cves%20%3E%20(model)%20cve_timeseries_response%20%3E%20(schema)>)

<details>

<summary>

CveTimeseriesGroupsResponse object { meta }

</summary>

<details>

<summary>

meta: object { aggInterval, confidenceInfo, dateRange, 4 more }

</summary>

<details>

<summary>

aggInterval: "ONE\_HOUR" or "ONE\_DAY" or "ONE\_WEEK" or 2 more

Aggregation interval of the results.

</summary>

One of the following:

"ONE\_HOUR"

<a href="#">Link to this property</a>

"ONE\_DAY"

<a href="#">Link to this property</a>

"ONE\_WEEK"

<a href="#">Link to this property</a>

"ONE\_MONTH"

<a href="#">Link to this property</a>

"ONE\_YEAR"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

confidenceInfo: object { annotations, level }

</summary>

<details>

<summary>

annotations: array of object { dataSource, description, endDate, 5 more }

</summary>

<details>

<summary>

dataSource: "ALL" or "AI\_BOTS" or "AI\_GATEWAY" or 22 more

Data source for annotations.

</summary>

One of the following:

"ALL"

<a href="#">Link to this property</a>

"AI\_BOTS"

<a href="#">Link to this property</a>

"AI\_GATEWAY"

<a href="#">Link to this property</a>

"BGP"

<a href="#">Link to this property</a>

"BOTS"

<a href="#">Link to this property</a>

"CONNECTION\_ANOMALY"

<a href="#">Link to this property</a>

"CT"

<a href="#">Link to this property</a>

"DNS"

<a href="#">Link to this property</a>

"DNS\_MAGNITUDE"

<a href="#">Link to this property</a>

"DNS\_AS112"

<a href="#">Link to this property</a>

"DOS"

<a href="#">Link to this property</a>

"EMAIL\_ROUTING"

<a href="#">Link to this property</a>

"EMAIL\_SECURITY"

<a href="#">Link to this property</a>

"FW"

<a href="#">Link to this property</a>

"FW\_PG"

<a href="#">Link to this property</a>

"HTTP"

<a href="#">Link to this property</a>

"HTTP\_CONTROL"

<a href="#">Link to this property</a>

"HTTP\_CRAWLER\_REFERER"

<a href="#">Link to this property</a>

"HTTP\_ORIGINS"

<a href="#">Link to this property</a>

"IQI"

<a href="#">Link to this property</a>

"LEAKED\_CREDENTIALS"

<a href="#">Link to this property</a>

"NET"

<a href="#">Link to this property</a>

"ROBOTS\_TXT"

<a href="#">Link to this property</a>

"SPEED"

<a href="#">Link to this property</a>

"WORKERS\_AI"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

description: string

<a href="#">Link to this property</a>

endDate: string

formatdate-time

<a href="#">Link to this property</a>

<details>

<summary>

eventType: "GENERAL" or "OUTAGE" or "PARTIAL\_PROJECTION" or 2 more

Event type for annotations.

</summary>

One of the following:

"GENERAL"

<a href="#">Link to this property</a>

"OUTAGE"

<a href="#">Link to this property</a>

"PARTIAL\_PROJECTION"

<a href="#">Link to this property</a>

"PIPELINE"

<a href="#">Link to this property</a>

"TRAFFIC\_ANOMALY"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

isInstantaneous: boolean

Whether event is a single point in time or a time range.

<a href="#">Link to this property</a>

linkedUrl: string

formaturi

<a href="#">Link to this property</a>

startDate: string

formatdate-time

<a href="#">Link to this property</a>

tags: optional array of string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

level: number

Provides an indication of how much confidence Cloudflare has in the data.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

dateRange: array of object { endTime, startTime }

</summary>

endTime: string

Adjusted end of date range.

formatdate-time

<a href="#">Link to this property</a>

startTime: string

Adjusted start of date range.

formatdate-time

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

lastUpdated: string

Timestamp of the last dataset update.

formatdate-time

<a href="#">Link to this property</a>

<details>

<summary>

normalization: "PERCENTAGE" or "MIN0\_MAX" or "MIN\_MAX" or 5 more

Normalization method applied to the results. Refer to <a href="https://developers.cloudflare.com/radar/concepts/normalization/">Normalization methods</a>.

</summary>

One of the following:

"PERCENTAGE"

<a href="#">Link to this property</a>

"MIN0\_MAX"

<a href="#">Link to this property</a>

"MIN\_MAX"

<a href="#">Link to this property</a>

"RAW\_VALUES"

<a href="#">Link to this property</a>

"PERCENTAGE\_CHANGE"

<a href="#">Link to this property</a>

"ROLLING\_AVERAGE"

<a href="#">Link to this property</a>

"OVERLAPPED\_PERCENTAGE"

<a href="#">Link to this property</a>

"RATIO"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

units: array of object { name, value }

Measurement units for the results.

</summary>

name: string

<a href="#">Link to this property</a>

value: string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

labels: optional map\[string]

Names of the series’ keys, for dimensions keyed by ID: MITRE’s CWE names, and vendors’ names.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20radar.cves%20%3E%20(model)%20cve_timeseries_groups_response%20%3E%20(schema)>)

#### CvesCwes

##### [Get CWE details](https://developers.cloudflare.com/api/resources/radar/subresources/cves/subresources/cwes/methods/get)

GET/radar/cves/cwes/{cwe\_id}

##### ModelsExpand Collapse

<details>

<summary>

CweGetResponse object { cwe }

</summary>

<details>

<summary>

cwe: object { id, kind, name, 26 more }

MITRE’s CWE entry.

</summary>

id: string

The CWE ID.

<a href="#">Link to this property</a>

<details>

<summary>

kind: "WEAKNESS" or "CATEGORY" or "GROUPING" or "VIEW"

What the entry is in MITRE’s catalog.

</summary>

One of the following:

"WEAKNESS"

<a href="#">Link to this property</a>

"CATEGORY"

<a href="#">Link to this property</a>

"GROUPING"

<a href="#">Link to this property</a>

"VIEW"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

name: string

MITRE’s name.

<a href="#">Link to this property</a>

status: string

MITRE’s status, e.g. <code>Draft</code>.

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

attackPatterns: optional array of string

IDs of CAPEC attack patterns that exploit it.

<a href="#">Link to this property</a>

backgroundDetails: optional array of string

Background to understand it.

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

<details>

<summary>

notes: optional array of object { text, type }

MITRE’s notes.

</summary>

text: string

The note.

<a href="#">Link to this property</a>

type: optional string

e.g. <code>Relationship</code>, <code>Terminology</code>.

<a href="#">Link to this property</a>

</details>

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

references: optional array of object { id, title, authors, 5 more }

Sources MITRE cites.

</summary>

id: string

MITRE’s reference ID.

<a href="#">Link to this property</a>

title: string

The title.

<a href="#">Link to this property</a>

authors: optional array of string

The authors.

<a href="#">Link to this property</a>

publication: optional string

Where it was published.

<a href="#">Link to this property</a>

publisher: optional string

The publisher.

<a href="#">Link to this property</a>

section: optional string

Where in the source, e.g. <code>Chapter 10</code>.

<a href="#">Link to this property</a>

url: optional string

Where to read it.

<a href="#">Link to this property</a>

year: optional string

The year it was published.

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

technicalNuance: optional string

Technical subtleties of it.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20radar.cves.cwes%20%3E%20(model)%20cwe_get_response%20%3E%20(schema)>)

#### CvesCapecs

##### [Get CAPEC attack pattern details](https://developers.cloudflare.com/api/resources/radar/subresources/cves/subresources/capecs/methods/get)

GET/radar/cves/capecs/{capec\_id}

##### ModelsExpand Collapse

<details>

<summary>

CapecGetResponse object { capec }

</summary>

<details>

<summary>

capec: object { id, name, status, 21 more }

MITRE’s CAPEC entry.

</summary>

id: string

The CAPEC ID.

<a href="#">Link to this property</a>

name: string

MITRE’s name.

<a href="#">Link to this property</a>

status: string

MITRE’s status, e.g. <code>Draft</code>.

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

attackTechniques: optional array of object { id, name }

MITRE ATT&amp;CK techniques it maps to.

</summary>

id: string

The ATT&amp;CK technique ID.

<a href="#">Link to this property</a>

name: optional string

The technique’s name.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

consequences: optional array of object { impacts, scopes, likelihood, note }

What a successful attack leads to.

</summary>

impacts: array of string

How, e.g. <code>Modify Data</code>.

<a href="#">Link to this property</a>

scopes: array of string

What it hits, e.g. <code>Confidentiality</code>.

<a href="#">Link to this property</a>

likelihood: optional string

MITRE’s likelihood, e.g. <code>High</code>.

<a href="#">Link to this property</a>

note: optional string

More about the consequence.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

description: optional string

MITRE’s description.

<a href="#">Link to this property</a>

examples: optional array of string

Example attacks.

<a href="#">Link to this property</a>

<details>

<summary>

executionFlow: optional array of object { description, phase, step, techniques }

The steps of the attack, in order.

</summary>

description: optional string

What the attacker does.

<a href="#">Link to this property</a>

phase: optional string

<code>Explore</code>, <code>Experiment</code> or <code>Exploit</code>.

<a href="#">Link to this property</a>

step: optional number

The step number.

<a href="#">Link to this property</a>

techniques: optional array of string

Ways to do it.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

extendedDescription: optional string

MITRE’s longer description.

<a href="#">Link to this property</a>

indicators: optional array of string

Signs an attack is under way.

<a href="#">Link to this property</a>

likelihood: optional string

Likelihood of attack.

<a href="#">Link to this property</a>

mitigations: optional array of string

Ways to prevent it.

<a href="#">Link to this property</a>

modified: optional string

When MITRE last changed it, <code>YYYY-MM-DD</code>.

<a href="#">Link to this property</a>

<details>

<summary>

notes: optional array of object { text, type }

MITRE’s notes.

</summary>

text: string

The note.

<a href="#">Link to this property</a>

type: optional string

e.g. <code>Relationship</code>, <code>Terminology</code>.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

prerequisites: optional array of string

What must be true for the attack to work.

<a href="#">Link to this property</a>

<details>

<summary>

references: optional array of object { id, title, authors, 5 more }

Sources MITRE cites.

</summary>

id: string

MITRE’s reference ID.

<a href="#">Link to this property</a>

title: string

The title.

<a href="#">Link to this property</a>

authors: optional array of string

The authors.

<a href="#">Link to this property</a>

publication: optional string

Where it was published.

<a href="#">Link to this property</a>

publisher: optional string

The publisher.

<a href="#">Link to this property</a>

section: optional string

Where in the source, e.g. <code>Chapter 10</code>.

<a href="#">Link to this property</a>

url: optional string

Where to read it.

<a href="#">Link to this property</a>

year: optional string

The year it was published.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

relatedPatterns: optional array of object { id, nature }

How it relates to other attack patterns.

</summary>

id: string

The related pattern’s CAPEC ID.

<a href="#">Link to this property</a>

nature: string

e.g. <code>ChildOf</code>.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

relatedWeaknesses: optional array of string

CWEs it exploits.

<a href="#">Link to this property</a>

resources: optional array of string

What an attacker needs to have.

<a href="#">Link to this property</a>

severity: optional string

Typical severity.

<a href="#">Link to this property</a>

<details>

<summary>

skills: optional array of object { description, level }

What an attacker needs to know, and how well.

</summary>

description: optional string

The skill.

<a href="#">Link to this property</a>

level: optional string

MITRE’s level, e.g. <code>High</code>, <code>Medium</code>, <code>Low</code>.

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

</details>

[Link to this property](#)%20radar.cves.capecs%20%3E%20(model)%20capec_get_response%20%3E%20(schema)>)