---
agent:
  instructions: "Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown."
  endpoint: "https://developers.cloudflare.com/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://developers.cloudflare.com/ai-search/how-to/search-for-agents/"
title: Get CWE details
---

[Skip to content](#_top)

[API Reference](https://developers.cloudflare.com/api)

[Radar](https://developers.cloudflare.com/api/resources/radar)

[Cves](https://developers.cloudflare.com/api/resources/radar/subresources/cves)

[Cwes](https://developers.cloudflare.com/api/resources/radar/subresources/cves/subresources/cwes)

Copy Markdown

Open in **Claude**Open in **ChatGPT**Open in **Cursor**

---

**Copy MarkdownView as Markdown**

# Get CWE details

GET/radar/cves/cwes/{cwe\_id}

Retrieves everything MITRE’s CWE catalog keeps about a weakness, category, grouping or view, synced weekly: what CVE details show, plus background details, technical nuance, notes, references and every observed example. Fields MITRE gives nothing for are left out.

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

cwe\_id: string

CWE ID, with or without its `CWE-` prefix.

[Link to this property](#)%20radar.cves.cwes%20%3E%20(method)%20get%20%3E%20(params)%20default%20%3E%20(param)%20cwe_id%20%3E%20(schema)>)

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

[Link to this property](#)%20radar.cves.cwes%20%3E%20(method)%20get%20%3E%20(params)%20default%20%3E%20(param)%20format%20%3E%20(schema)>)

##### ReturnsExpand Collapse

<details>

<summary>

result: object { cwe }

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

[Link to this property](#)%20radar.cves.cwes%20%3E%20(method)%20get%20%3E%20(network%20schema)%20%3E%20(property)%20result>)

success: boolean

[Link to this property](#)%20radar.cves.cwes%20%3E%20(method)%20get%20%3E%20(network%20schema)%20%3E%20(property)%20success>)

### Get CWE details

HTTP

HTTPTypeScriptPythonGoTerraform

```
curl https://api.cloudflare.com/client/v4/radar/cves/cwes/$CWE_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

200 example

```
{
  "result": {
    "cwe": {
      "id": "CWE-502",
      "kind": "WEAKNESS",
      "name": "Deserialization of Untrusted Data",
      "status": "status",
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
      "notes": [
        {
          "text": "text",
          "type": "type"
        }
      ],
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
      "references": [
        {
          "id": "REF-6",
          "title": "title",
          "authors": [
            "string"
          ],
          "publication": "publication",
          "publisher": "publisher",
          "section": "section",
          "url": "url",
          "year": "year"
        }
      ],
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
      ],
      "technicalNuance": "technicalNuance"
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
    "cwe": {
      "id": "CWE-502",
      "kind": "WEAKNESS",
      "name": "Deserialization of Untrusted Data",
      "status": "status",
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
      "notes": [
        {
          "text": "text",
          "type": "type"
        }
      ],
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
      "references": [
        {
          "id": "REF-6",
          "title": "title",
          "authors": [
            "string"
          ],
          "publication": "publication",
          "publisher": "publisher",
          "section": "section",
          "url": "url",
          "year": "year"
        }
      ],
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
      ],
      "technicalNuance": "technicalNuance"
    }
  },
  "success": true
}
```