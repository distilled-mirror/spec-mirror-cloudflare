---
agent:
  instructions: "Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown."
  endpoint: "https://developers.cloudflare.com/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://developers.cloudflare.com/ai-search/how-to/search-for-agents/"
title: Model Aliases
---

[Skip to content](#_top)

[API Reference](https://developers.cloudflare.com/api)

[AI Gateway](https://developers.cloudflare.com/api/resources/ai_gateway)

Copy Markdown

Open in **Claude**Open in **ChatGPT**Open in **Cursor**

---

**Copy MarkdownView as Markdown**

# Model Aliases

##### [List model aliases](https://developers.cloudflare.com/api/resources/ai_gateway/subresources/model_aliases/methods/list)

GET/accounts/{account\_id}/ai-gateway/gateways/{gateway\_id}/model\_aliases

##### [Get a model alias](https://developers.cloudflare.com/api/resources/ai_gateway/subresources/model_aliases/methods/get)

GET/accounts/{account\_id}/ai-gateway/gateways/{gateway\_id}/model\_aliases/{id}

##### [Create a model alias](https://developers.cloudflare.com/api/resources/ai_gateway/subresources/model_aliases/methods/create)

POST/accounts/{account\_id}/ai-gateway/gateways/{gateway\_id}/model\_aliases

##### [Update a model alias](https://developers.cloudflare.com/api/resources/ai_gateway/subresources/model_aliases/methods/update)

PUT/accounts/{account\_id}/ai-gateway/gateways/{gateway\_id}/model\_aliases/{id}

##### [Delete a model alias](https://developers.cloudflare.com/api/resources/ai_gateway/subresources/model_aliases/methods/delete)

DELETE/accounts/{account\_id}/ai-gateway/gateways/{gateway\_id}/model\_aliases/{id}

##### ModelsExpand Collapse

<details>

<summary>

ModelAliasListResponse object { id, created\_at, gateway\_id, 4 more }

</summary>

id: string

<a href="#">Link to this property</a>

created\_at: number

<a href="#">Link to this property</a>

gateway\_id: string

<a href="#">Link to this property</a>

<details>

<summary>

models: array of object { model, providers }

</summary>

model: string

maxLength256

minLength1

<a href="#">Link to this property</a>

providers: optional array of string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

name: string

maxLength64

minLength1

<a href="#">Link to this property</a>

updated\_at: number

<a href="#">Link to this property</a>

<details>

<summary>

routing: optional object { algorithm, mode }

</summary>

<details>

<summary>

algorithm: optional "preferred" or "smart"

</summary>

One of the following:

"preferred"

<a href="#">Link to this property</a>

"smart"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

mode: optional "cost" or "best"

</summary>

One of the following:

"cost"

<a href="#">Link to this property</a>

"best"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_gateway.model_aliases%20%3E%20(model)%20model_alias_list_response%20%3E%20(schema)>)

<details>

<summary>

ModelAliasGetResponse object { id, created\_at, gateway\_id, 4 more }

</summary>

id: string

<a href="#">Link to this property</a>

created\_at: number

<a href="#">Link to this property</a>

gateway\_id: string

<a href="#">Link to this property</a>

<details>

<summary>

models: array of object { model, providers }

</summary>

model: string

maxLength256

minLength1

<a href="#">Link to this property</a>

providers: optional array of string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

name: string

maxLength64

minLength1

<a href="#">Link to this property</a>

updated\_at: number

<a href="#">Link to this property</a>

<details>

<summary>

routing: optional object { algorithm, mode }

</summary>

<details>

<summary>

algorithm: optional "preferred" or "smart"

</summary>

One of the following:

"preferred"

<a href="#">Link to this property</a>

"smart"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

mode: optional "cost" or "best"

</summary>

One of the following:

"cost"

<a href="#">Link to this property</a>

"best"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_gateway.model_aliases%20%3E%20(model)%20model_alias_get_response%20%3E%20(schema)>)

<details>

<summary>

ModelAliasCreateResponse object { id, created\_at, gateway\_id, 4 more }

</summary>

id: string

<a href="#">Link to this property</a>

created\_at: number

<a href="#">Link to this property</a>

gateway\_id: string

<a href="#">Link to this property</a>

<details>

<summary>

models: array of object { model, providers }

</summary>

model: string

maxLength256

minLength1

<a href="#">Link to this property</a>

providers: optional array of string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

name: string

maxLength64

minLength1

<a href="#">Link to this property</a>

updated\_at: number

<a href="#">Link to this property</a>

<details>

<summary>

routing: optional object { algorithm, mode }

</summary>

<details>

<summary>

algorithm: optional "preferred" or "smart"

</summary>

One of the following:

"preferred"

<a href="#">Link to this property</a>

"smart"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

mode: optional "cost" or "best"

</summary>

One of the following:

"cost"

<a href="#">Link to this property</a>

"best"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_gateway.model_aliases%20%3E%20(model)%20model_alias_create_response%20%3E%20(schema)>)

<details>

<summary>

ModelAliasUpdateResponse object { id, created\_at, gateway\_id, 4 more }

</summary>

id: string

<a href="#">Link to this property</a>

created\_at: number

<a href="#">Link to this property</a>

gateway\_id: string

<a href="#">Link to this property</a>

<details>

<summary>

models: array of object { model, providers }

</summary>

model: string

maxLength256

minLength1

<a href="#">Link to this property</a>

providers: optional array of string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

name: string

maxLength64

minLength1

<a href="#">Link to this property</a>

updated\_at: number

<a href="#">Link to this property</a>

<details>

<summary>

routing: optional object { algorithm, mode }

</summary>

<details>

<summary>

algorithm: optional "preferred" or "smart"

</summary>

One of the following:

"preferred"

<a href="#">Link to this property</a>

"smart"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

mode: optional "cost" or "best"

</summary>

One of the following:

"cost"

<a href="#">Link to this property</a>

"best"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_gateway.model_aliases%20%3E%20(model)%20model_alias_update_response%20%3E%20(schema)>)

<details>

<summary>

ModelAliasDeleteResponse object { id, created\_at, gateway\_id, 4 more }

</summary>

id: string

<a href="#">Link to this property</a>

created\_at: number

<a href="#">Link to this property</a>

gateway\_id: string

<a href="#">Link to this property</a>

<details>

<summary>

models: array of object { model, providers }

</summary>

model: string

maxLength256

minLength1

<a href="#">Link to this property</a>

providers: optional array of string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

name: string

maxLength64

minLength1

<a href="#">Link to this property</a>

updated\_at: number

<a href="#">Link to this property</a>

<details>

<summary>

routing: optional object { algorithm, mode }

</summary>

<details>

<summary>

algorithm: optional "preferred" or "smart"

</summary>

One of the following:

"preferred"

<a href="#">Link to this property</a>

"smart"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

mode: optional "cost" or "best"

</summary>

One of the following:

"cost"

<a href="#">Link to this property</a>

"best"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_gateway.model_aliases%20%3E%20(model)%20model_alias_delete_response%20%3E%20(schema)>)