---
agent:
  instructions: "Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown."
  endpoint: "https://developers.cloudflare.com/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://developers.cloudflare.com/ai-search/how-to/search-for-agents/"
title: Capecs
---

[Skip to content](#_top)

[API Reference](https://developers.cloudflare.com/api)

[Radar](https://developers.cloudflare.com/api/resources/radar)

[Cves](https://developers.cloudflare.com/api/resources/radar/subresources/cves)

Copy Markdown

Open in **Claude**Open in **ChatGPT**Open in **Cursor**

---

**Copy MarkdownView as Markdown**

# Capecs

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