---
agent:
  instructions: "Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown."
  endpoint: "https://developers.cloudflare.com/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://developers.cloudflare.com/ai-search/how-to/search-for-agents/"
title: Network Quality
---

[Skip to content](#_top)

[API Reference](https://developers.cloudflare.com/api)

Copy Markdown

Open in **Claude**Open in **ChatGPT**Open in **Cursor**

---

**Copy MarkdownView as Markdown**

# Network Quality

#### Network QualitySettings

##### [Get account Network Quality Test settings](https://developers.cloudflare.com/api/resources/network_quality/subresources/settings/methods/get)

GET/accounts/{account\_id}/networkquality/settings

##### [Update account Network Quality Test settings](https://developers.cloudflare.com/api/resources/network_quality/subresources/settings/methods/update)

PUT/accounts/{account\_id}/networkquality/settings

##### ModelsExpand Collapse

<details>

<summary>

SettingGetResponse object { enabled, updated\_at }

</summary>

enabled: boolean

<a href="#">Link to this property</a>

updated\_at: optional string

formatdate-time

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20network_quality.settings%20%3E%20(model)%20setting_get_response%20%3E%20(schema)>)

<details>

<summary>

SettingUpdateResponse object { enabled, updated\_at }

</summary>

enabled: boolean

<a href="#">Link to this property</a>

updated\_at: optional string

formatdate-time

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20network_quality.settings%20%3E%20(model)%20setting_update_response%20%3E%20(schema)>)

#### Network QualityTokens

##### [Create a Network Quality Test authorization token](https://developers.cloudflare.com/api/resources/network_quality/subresources/tokens/methods/create)

POST/accounts/{account\_id}/networkquality/token

##### ModelsExpand Collapse

<details>

<summary>

TokenCreateResponse object { token }

</summary>

token: string

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20network_quality.tokens%20%3E%20(model)%20token_create_response%20%3E%20(schema)>)