---
agent:
  instructions: "Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown."
  endpoint: "https://developers.cloudflare.com/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://developers.cloudflare.com/ai-search/how-to/search-for-agents/"
title: MTLS
---

[Skip to content](#_top)

[API Reference](https://developers.cloudflare.com/api)

[Hyperdrive](https://developers.cloudflare.com/api/resources/hyperdrive)

Copy Markdown

Open in **Claude**Open in **ChatGPT**Open in **Cursor**

---

**Copy MarkdownView as Markdown**

# MTLS

##### [Bind mTLS Certificate](https://developers.cloudflare.com/api/resources/hyperdrive/subresources/mtls/methods/bind)

POST/accounts/{account\_id}/hyperdrive/mtls/bind

##### ModelsExpand Collapse

<details>

<summary>

MTLSBindResponse object { id, binding\_status, mtls\_certificate\_id }

</summary>

id: string

Defines the ID of the certificate.

<a href="#">Link to this property</a>

<details>

<summary>

binding\_status: "active" or "inactive" or "pending\_deployment" or 2 more

Defines the deployment status of the certificate for Hyperdrive.

</summary>

One of the following:

"active"

<a href="#">Link to this property</a>

"inactive"

<a href="#">Link to this property</a>

"pending\_deployment"

<a href="#">Link to this property</a>

"pending\_deletion"

<a href="#">Link to this property</a>

"deleted"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

mtls\_certificate\_id: string

Defines the ID of the certificate.

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20hyperdrive.mtls%20%3E%20(model)%20mtls_bind_response%20%3E%20(schema)>)