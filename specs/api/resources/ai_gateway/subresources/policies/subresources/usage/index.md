---
agent:
  instructions: "Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown."
  endpoint: "https://developers.cloudflare.com/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://developers.cloudflare.com/ai-search/how-to/search-for-agents/"
title: Usage
---

[Skip to content](#_top)

[API Reference](https://developers.cloudflare.com/api)

[AI Gateway](https://developers.cloudflare.com/api/resources/ai_gateway)

[Policies](https://developers.cloudflare.com/api/resources/ai_gateway/subresources/policies)

Copy Markdown

Open in **Claude**Open in **ChatGPT**Open in **Cursor**

---

**Copy MarkdownView as Markdown**

# Usage

##### [Get policy usage](https://developers.cloudflare.com/api/resources/ai_gateway/subresources/policies/subresources/usage/methods/get)

GET/accounts/{account\_id}/ai-gateway/gateways/{gateway\_id}/policies/{id}/usage

##### ModelsExpand Collapse

<details>

<summary>

UsageGetResponse object { end, start, total\_cost, 2 more }

The policy’s usage.

</summary>

end: string

The end of the range used.

formatdate-time

<a href="#">Link to this property</a>

start: string

The start of the range used.

formatdate-time

<a href="#">Link to this property</a>

total\_cost: number

The total spend in USD.

<a href="#">Link to this property</a>

total\_requests: number

The total requests matched.

<a href="#">Link to this property</a>

<details>

<summary>

usage\_by\_dimension: map\[array of object { cost, requests, value } ]

Usage per value, keyed by each dimension in the policy’s actor.

</summary>

cost: number

The spend in USD for this value.

<a href="#">Link to this property</a>

requests: number

The requests matched for this value.

<a href="#">Link to this property</a>

value: string

A value of the actor’s dimension.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_gateway.policies.usage%20%3E%20(model)%20usage_get_response%20%3E%20(schema)>)