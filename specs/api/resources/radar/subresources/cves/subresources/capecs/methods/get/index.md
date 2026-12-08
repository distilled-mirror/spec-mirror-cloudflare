---
agent:
  instructions: "Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown."
  endpoint: "https://developers.cloudflare.com/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://developers.cloudflare.com/ai-search/how-to/search-for-agents/"
title: Get CAPEC attack pattern details
---

[Skip to content](#_top)

[API Reference](https://developers.cloudflare.com/api)

[Radar](https://developers.cloudflare.com/api/resources/radar)

[Cves](https://developers.cloudflare.com/api/resources/radar/subresources/cves)

[Capecs](https://developers.cloudflare.com/api/resources/radar/subresources/cves/subresources/capecs)

Copy Markdown

Open in **Claude**Open in **ChatGPT**Open in **Cursor**

---

**Copy MarkdownView as Markdown**

# Get CAPEC attack pattern details

GET/radar/cves/capecs/{capec\_id}

Retrieves everything MITRE’s CAPEC catalog says about an attack pattern, synced weekly. Fields MITRE gives nothing for are left out.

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

capec\_id: string

CAPEC ID, with or without its `CAPEC-` prefix.

[Link to this property](#)%20radar.cves.capecs%20%3E%20(method)%20get%20%3E%20(params)%20default%20%3E%20(param)%20capec_id%20%3E%20(schema)>)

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

[Link to this property](#)%20radar.cves.capecs%20%3E%20(method)%20get%20%3E%20(params)%20default%20%3E%20(param)%20format%20%3E%20(schema)>)

##### ReturnsExpand Collapse

<details>

<summary>

result: object { capec }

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

[Link to this property](#)%20radar.cves.capecs%20%3E%20(method)%20get%20%3E%20(network%20schema)%20%3E%20(property)%20result>)

success: boolean

[Link to this property](#)%20radar.cves.capecs%20%3E%20(method)%20get%20%3E%20(network%20schema)%20%3E%20(property)%20success>)

### Get CAPEC attack pattern details

HTTP

HTTPTypeScriptPythonGoTerraform

```
curl https://api.cloudflare.com/client/v4/radar/cves/capecs/$CAPEC_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

200 example

```
{
  "result": {
    "capec": {
      "id": "CAPEC-586",
      "name": "Object Injection",
      "status": "status",
      "alternateTerms": [
        {
          "term": "term",
          "description": "description"
        }
      ],
      "attackTechniques": [
        {
          "id": "T1574.010",
          "name": "name"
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
      "examples": [
        "string"
      ],
      "executionFlow": [
        {
          "description": "description",
          "phase": "phase",
          "step": 0,
          "techniques": [
            "string"
          ]
        }
      ],
      "extendedDescription": "extendedDescription",
      "indicators": [
        "string"
      ],
      "likelihood": "likelihood",
      "mitigations": [
        "string"
      ],
      "modified": "2025-04-03T00:00:00Z",
      "notes": [
        {
          "text": "text",
          "type": "type"
        }
      ],
      "prerequisites": [
        "string"
      ],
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
      "relatedPatterns": [
        {
          "id": "CAPEC-248",
          "nature": "nature"
        }
      ],
      "relatedWeaknesses": [
        "string"
      ],
      "resources": [
        "string"
      ],
      "severity": "severity",
      "skills": [
        {
          "description": "description",
          "level": "level"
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
  },
  "success": true
}
```

##### Returns Examples

200 example

```
{
  "result": {
    "capec": {
      "id": "CAPEC-586",
      "name": "Object Injection",
      "status": "status",
      "alternateTerms": [
        {
          "term": "term",
          "description": "description"
        }
      ],
      "attackTechniques": [
        {
          "id": "T1574.010",
          "name": "name"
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
      "examples": [
        "string"
      ],
      "executionFlow": [
        {
          "description": "description",
          "phase": "phase",
          "step": 0,
          "techniques": [
            "string"
          ]
        }
      ],
      "extendedDescription": "extendedDescription",
      "indicators": [
        "string"
      ],
      "likelihood": "likelihood",
      "mitigations": [
        "string"
      ],
      "modified": "2025-04-03T00:00:00Z",
      "notes": [
        {
          "text": "text",
          "type": "type"
        }
      ],
      "prerequisites": [
        "string"
      ],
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
      "relatedPatterns": [
        {
          "id": "CAPEC-248",
          "nature": "nature"
        }
      ],
      "relatedWeaknesses": [
        "string"
      ],
      "resources": [
        "string"
      ],
      "severity": "severity",
      "skills": [
        {
          "description": "description",
          "level": "level"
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
  },
  "success": true
}
```