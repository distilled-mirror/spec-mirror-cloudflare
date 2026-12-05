---
agent:
  instructions: "Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown."
  endpoint: "https://developers.cloudflare.com/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://developers.cloudflare.com/ai-search/how-to/search-for-agents/"
title: AI Search
---

[Skip to content](#_top)

[API Reference](https://developers.cloudflare.com/api)

Copy Markdown

Open in **Claude**Open in **ChatGPT**Open in **Cursor**

---

**Copy MarkdownView as Markdown**

# AI Search

#### AI SearchNamespaces

##### [List namespaces](https://developers.cloudflare.com/api/resources/ai_search/subresources/namespaces/methods/list)

GET/accounts/{account\_id}/ai-search/namespaces

##### [Create a namespace](https://developers.cloudflare.com/api/resources/ai_search/subresources/namespaces/methods/create)

POST/accounts/{account\_id}/ai-search/namespaces

##### [Get a namespace](https://developers.cloudflare.com/api/resources/ai_search/subresources/namespaces/methods/read)

GET/accounts/{account\_id}/ai-search/namespaces/{name}

##### [Update a namespace](https://developers.cloudflare.com/api/resources/ai_search/subresources/namespaces/methods/update)

PUT/accounts/{account\_id}/ai-search/namespaces/{name}

##### [Delete a namespace](https://developers.cloudflare.com/api/resources/ai_search/subresources/namespaces/methods/delete)

DELETE/accounts/{account\_id}/ai-search/namespaces/{name}

##### [Multi-Instance Search](https://developers.cloudflare.com/api/resources/ai_search/subresources/namespaces/methods/search)

POST/accounts/{account\_id}/ai-search/namespaces/{name}/search

##### [Multi-Instance Chat Completions](https://developers.cloudflare.com/api/resources/ai_search/subresources/namespaces/methods/chat_completions)

POST/accounts/{account\_id}/ai-search/namespaces/{name}/chat/completions

##### ModelsExpand Collapse

<details>

<summary>

NamespaceListResponse object { created\_at, name, description, 2 more }

</summary>

created\_at: string

formatdate-time

<a href="#">Link to this property</a>

name: string

<a href="#">Link to this property</a>

description: optional string

Optional description for the namespace. Max 256 characters.

maxLength256

<a href="#">Link to this property</a>

public\_endpoint\_id: optional string

<a href="#">Link to this property</a>

<details>

<summary>

public\_endpoint\_params: optional object { authorized\_hosts, chat\_completions\_endpoint, custom\_domains, 6 more }

</summary>

authorized\_hosts: optional array of string

<a href="#">Link to this property</a>

<details>

<summary>

chat\_completions\_endpoint: optional object { disabled }

</summary>

disabled: optional boolean

Disable chat completions endpoint for this public endpoint.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

custom\_domains: optional array of string

Custom domain hostnames that alias this public endpoint. GET and create responses return the current set; on update (PUT) this field is only echoed back when supplied in the request body, otherwise it is null (omit it to leave domains unchanged).

<a href="#">Link to this property</a>

default\_domain\_enabled: optional boolean

When false, the instance is reachable only via a registered custom domain and the default &lt;public\_endpoint\_id&gt;.search.ai.cloudflare.com host returns 404. Requires at least one custom domain. Defaults to true. public\_endpoint\_params is replaced wholesale on update, so resend default\_domain\_enabled on every update to keep the default host off — omitting it resets to true.

<a href="#">Link to this property</a>

enabled: optional boolean

<a href="#">Link to this property</a>

instances\_allowed: optional array of string

Instance IDs exposed through the namespace public endpoint. Empty means nothing is searchable. Every ID must reference an existing instance in this namespace, and the list must stay within the account’s multi-instance search limit.

<a href="#">Link to this property</a>

<details>

<summary>

mcp: optional object { description, disabled }

</summary>

description: optional string

<a href="#">Link to this property</a>

disabled: optional boolean

Disable MCP endpoint for this public endpoint.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

rate\_limit: optional object { period\_ms, requests, technique }

</summary>

period\_ms: optional number

maximum3600000

minimum60000

<a href="#">Link to this property</a>

requests: optional number

minimum1

<a href="#">Link to this property</a>

<details>

<summary>

technique: optional "fixed" or "sliding"

</summary>

One of the following:

"fixed"

<a href="#">Link to this property</a>

"sliding"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

search\_endpoint: optional object { disabled }

</summary>

disabled: optional boolean

Disable search endpoint for this public endpoint.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.namespaces%20%3E%20(model)%20namespace_list_response%20%3E%20(schema)>)

<details>

<summary>

NamespaceCreateResponse object { created\_at, name, description, 2 more }

</summary>

created\_at: string

formatdate-time

<a href="#">Link to this property</a>

name: string

<a href="#">Link to this property</a>

description: optional string

Optional description for the namespace. Max 256 characters.

maxLength256

<a href="#">Link to this property</a>

public\_endpoint\_id: optional string

<a href="#">Link to this property</a>

<details>

<summary>

public\_endpoint\_params: optional object { authorized\_hosts, chat\_completions\_endpoint, custom\_domains, 6 more }

</summary>

authorized\_hosts: optional array of string

<a href="#">Link to this property</a>

<details>

<summary>

chat\_completions\_endpoint: optional object { disabled }

</summary>

disabled: optional boolean

Disable chat completions endpoint for this public endpoint.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

custom\_domains: optional array of string

Custom domain hostnames that alias this public endpoint. GET and create responses return the current set; on update (PUT) this field is only echoed back when supplied in the request body, otherwise it is null (omit it to leave domains unchanged).

<a href="#">Link to this property</a>

default\_domain\_enabled: optional boolean

When false, the instance is reachable only via a registered custom domain and the default &lt;public\_endpoint\_id&gt;.search.ai.cloudflare.com host returns 404. Requires at least one custom domain. Defaults to true. public\_endpoint\_params is replaced wholesale on update, so resend default\_domain\_enabled on every update to keep the default host off — omitting it resets to true.

<a href="#">Link to this property</a>

enabled: optional boolean

<a href="#">Link to this property</a>

instances\_allowed: optional array of string

Instance IDs exposed through the namespace public endpoint. Empty means nothing is searchable. Every ID must reference an existing instance in this namespace, and the list must stay within the account’s multi-instance search limit.

<a href="#">Link to this property</a>

<details>

<summary>

mcp: optional object { description, disabled }

</summary>

description: optional string

<a href="#">Link to this property</a>

disabled: optional boolean

Disable MCP endpoint for this public endpoint.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

rate\_limit: optional object { period\_ms, requests, technique }

</summary>

period\_ms: optional number

maximum3600000

minimum60000

<a href="#">Link to this property</a>

requests: optional number

minimum1

<a href="#">Link to this property</a>

<details>

<summary>

technique: optional "fixed" or "sliding"

</summary>

One of the following:

"fixed"

<a href="#">Link to this property</a>

"sliding"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

search\_endpoint: optional object { disabled }

</summary>

disabled: optional boolean

Disable search endpoint for this public endpoint.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.namespaces%20%3E%20(model)%20namespace_create_response%20%3E%20(schema)>)

<details>

<summary>

NamespaceReadResponse object { created\_at, name, description, 2 more }

</summary>

created\_at: string

formatdate-time

<a href="#">Link to this property</a>

name: string

<a href="#">Link to this property</a>

description: optional string

Optional description for the namespace. Max 256 characters.

maxLength256

<a href="#">Link to this property</a>

public\_endpoint\_id: optional string

<a href="#">Link to this property</a>

<details>

<summary>

public\_endpoint\_params: optional object { authorized\_hosts, chat\_completions\_endpoint, custom\_domains, 6 more }

</summary>

authorized\_hosts: optional array of string

<a href="#">Link to this property</a>

<details>

<summary>

chat\_completions\_endpoint: optional object { disabled }

</summary>

disabled: optional boolean

Disable chat completions endpoint for this public endpoint.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

custom\_domains: optional array of string

Custom domain hostnames that alias this public endpoint. GET and create responses return the current set; on update (PUT) this field is only echoed back when supplied in the request body, otherwise it is null (omit it to leave domains unchanged).

<a href="#">Link to this property</a>

default\_domain\_enabled: optional boolean

When false, the instance is reachable only via a registered custom domain and the default &lt;public\_endpoint\_id&gt;.search.ai.cloudflare.com host returns 404. Requires at least one custom domain. Defaults to true. public\_endpoint\_params is replaced wholesale on update, so resend default\_domain\_enabled on every update to keep the default host off — omitting it resets to true.

<a href="#">Link to this property</a>

enabled: optional boolean

<a href="#">Link to this property</a>

instances\_allowed: optional array of string

Instance IDs exposed through the namespace public endpoint. Empty means nothing is searchable. Every ID must reference an existing instance in this namespace, and the list must stay within the account’s multi-instance search limit.

<a href="#">Link to this property</a>

<details>

<summary>

mcp: optional object { description, disabled }

</summary>

description: optional string

<a href="#">Link to this property</a>

disabled: optional boolean

Disable MCP endpoint for this public endpoint.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

rate\_limit: optional object { period\_ms, requests, technique }

</summary>

period\_ms: optional number

maximum3600000

minimum60000

<a href="#">Link to this property</a>

requests: optional number

minimum1

<a href="#">Link to this property</a>

<details>

<summary>

technique: optional "fixed" or "sliding"

</summary>

One of the following:

"fixed"

<a href="#">Link to this property</a>

"sliding"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

search\_endpoint: optional object { disabled }

</summary>

disabled: optional boolean

Disable search endpoint for this public endpoint.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.namespaces%20%3E%20(model)%20namespace_read_response%20%3E%20(schema)>)

<details>

<summary>

NamespaceUpdateResponse object { created\_at, name, description, 2 more }

</summary>

created\_at: string

formatdate-time

<a href="#">Link to this property</a>

name: string

<a href="#">Link to this property</a>

description: optional string

Optional description for the namespace. Max 256 characters.

maxLength256

<a href="#">Link to this property</a>

public\_endpoint\_id: optional string

<a href="#">Link to this property</a>

<details>

<summary>

public\_endpoint\_params: optional object { authorized\_hosts, chat\_completions\_endpoint, custom\_domains, 6 more }

</summary>

authorized\_hosts: optional array of string

<a href="#">Link to this property</a>

<details>

<summary>

chat\_completions\_endpoint: optional object { disabled }

</summary>

disabled: optional boolean

Disable chat completions endpoint for this public endpoint.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

custom\_domains: optional array of string

Custom domain hostnames that alias this public endpoint. GET and create responses return the current set; on update (PUT) this field is only echoed back when supplied in the request body, otherwise it is null (omit it to leave domains unchanged).

<a href="#">Link to this property</a>

default\_domain\_enabled: optional boolean

When false, the instance is reachable only via a registered custom domain and the default &lt;public\_endpoint\_id&gt;.search.ai.cloudflare.com host returns 404. Requires at least one custom domain. Defaults to true. public\_endpoint\_params is replaced wholesale on update, so resend default\_domain\_enabled on every update to keep the default host off — omitting it resets to true.

<a href="#">Link to this property</a>

enabled: optional boolean

<a href="#">Link to this property</a>

instances\_allowed: optional array of string

Instance IDs exposed through the namespace public endpoint. Empty means nothing is searchable. Every ID must reference an existing instance in this namespace, and the list must stay within the account’s multi-instance search limit.

<a href="#">Link to this property</a>

<details>

<summary>

mcp: optional object { description, disabled }

</summary>

description: optional string

<a href="#">Link to this property</a>

disabled: optional boolean

Disable MCP endpoint for this public endpoint.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

rate\_limit: optional object { period\_ms, requests, technique }

</summary>

period\_ms: optional number

maximum3600000

minimum60000

<a href="#">Link to this property</a>

requests: optional number

minimum1

<a href="#">Link to this property</a>

<details>

<summary>

technique: optional "fixed" or "sliding"

</summary>

One of the following:

"fixed"

<a href="#">Link to this property</a>

"sliding"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

search\_endpoint: optional object { disabled }

</summary>

disabled: optional boolean

Disable search endpoint for this public endpoint.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.namespaces%20%3E%20(model)%20namespace_update_response%20%3E%20(schema)>)

NamespaceDeleteResponse = unknown

[Link to this property](#)%20ai_search.namespaces%20%3E%20(model)%20namespace_delete_response%20%3E%20(schema)>)

<details>

<summary>

NamespaceSearchResponse object { chunks, query\_kind, errors, search\_query }

</summary>

<details>

<summary>

chunks: array of object { id, instance\_id, score, 7 more }

</summary>

id: string

<a href="#">Link to this property</a>

instance\_id: string

<a href="#">Link to this property</a>

score: number

maximum1

minimum0

<a href="#">Link to this property</a>

text: string

<a href="#">Link to this property</a>

type: string

<a href="#">Link to this property</a>

<details>

<summary>

item: optional object { key, metadata, timestamp }

</summary>

key: string

<a href="#">Link to this property</a>

metadata: optional map\[unknown]

<a href="#">Link to this property</a>

timestamp: optional number

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

media\_end\_ms: optional number

Audio/video transcript chunks only: end, in milliseconds from the start of the media (whole seconds), of the last transcript section the matched chunk covers. Describes the matched chunk before any context expansion, not the expanded <code>text</code>.

minimum0

<a href="#">Link to this property</a>

media\_start\_ms: optional number

Audio/video transcript chunks only: start, in milliseconds from the start of the media (whole seconds), of the transcript section the matched chunk begins in. Describes the matched chunk before any context expansion, not the expanded <code>text</code>.

minimum0

<a href="#">Link to this property</a>

<details>

<summary>

scoring\_details: optional object { fusion\_method, keyword\_rank, keyword\_score, 3 more }

</summary>

<details>

<summary>

fusion\_method: optional "rrf" or "max"

</summary>

One of the following:

"rrf"

<a href="#">Link to this property</a>

"max"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

keyword\_rank: optional number

<a href="#">Link to this property</a>

keyword\_score: optional number

minimum0

<a href="#">Link to this property</a>

reranking\_score: optional number

maximum1

minimum0

<a href="#">Link to this property</a>

vector\_rank: optional number

<a href="#">Link to this property</a>

vector\_score: optional number

maximum1

minimum0

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

source\_media\_type: optional "audio" or "video"

Audio/video transcript chunks only: type of the source media file. Omitted for all other chunks.

</summary>

One of the following:

"audio"

<a href="#">Link to this property</a>

"video"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

query\_kind: "text" or "image" or "multimodal"

</summary>

One of the following:

"text"

<a href="#">Link to this property</a>

"image"

<a href="#">Link to this property</a>

"multimodal"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

errors: optional array of object { instance\_id, message }

</summary>

instance\_id: string

<a href="#">Link to this property</a>

message: string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

search\_query: optional string

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.namespaces%20%3E%20(model)%20namespace_search_response%20%3E%20(schema)>)

<details>

<summary>

NamespaceChatCompletionsResponse object { choices, chunks, id, 3 more }

</summary>

<details>

<summary>

choices: array of object { message, index }

</summary>

<details>

<summary>

message: object { content, role }

</summary>

<details>

<summary>

content: string or array of object { text, type } or object { image\_url, type } or object { file, type } or string

</summary>

One of the following:

string

<a href="#">Link to this property</a>

<details>

<summary>

array of object { text, type } or object { image\_url, type } or object { file, type }

</summary>

One of the following:

<details>

<summary>

object { text, type }

</summary>

text: string

minLength1

<a href="#">Link to this property</a>

type: "text"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

object { image\_url, type }

</summary>

<details>

<summary>

image\_url: object { url }

</summary>

url: string

maxLength20971520

minLength1

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

type: "image\_url"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

object { file, type }

</summary>

<details>

<summary>

file: object { filename, file\_data, file\_id }

</summary>

filename: string

maxLength255

minLength1

<a href="#">Link to this property</a>

file\_data: optional string

maxLength13981144

minLength1

<a href="#">Link to this property</a>

file\_id: optional string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

type: "file"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

role: "system" or "developer" or "user" or 2 more

</summary>

One of the following:

"system"

<a href="#">Link to this property</a>

"developer"

<a href="#">Link to this property</a>

"user"

<a href="#">Link to this property</a>

"assistant"

<a href="#">Link to this property</a>

"tool"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

index: optional number

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

chunks: array of object { id, instance\_id, score, 7 more }

</summary>

id: string

<a href="#">Link to this property</a>

instance\_id: string

<a href="#">Link to this property</a>

score: number

maximum1

minimum0

<a href="#">Link to this property</a>

text: string

<a href="#">Link to this property</a>

type: string

<a href="#">Link to this property</a>

<details>

<summary>

item: optional object { key, metadata, timestamp }

</summary>

key: string

<a href="#">Link to this property</a>

metadata: optional map\[unknown]

<a href="#">Link to this property</a>

timestamp: optional number

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

media\_end\_ms: optional number

Audio/video transcript chunks only: end, in milliseconds from the start of the media (whole seconds), of the last transcript section the matched chunk covers. Describes the matched chunk before any context expansion, not the expanded <code>text</code>.

minimum0

<a href="#">Link to this property</a>

media\_start\_ms: optional number

Audio/video transcript chunks only: start, in milliseconds from the start of the media (whole seconds), of the transcript section the matched chunk begins in. Describes the matched chunk before any context expansion, not the expanded <code>text</code>.

minimum0

<a href="#">Link to this property</a>

<details>

<summary>

scoring\_details: optional object { fusion\_method, keyword\_rank, keyword\_score, 3 more }

</summary>

<details>

<summary>

fusion\_method: optional "rrf" or "max"

</summary>

One of the following:

"rrf"

<a href="#">Link to this property</a>

"max"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

keyword\_rank: optional number

<a href="#">Link to this property</a>

keyword\_score: optional number

minimum0

<a href="#">Link to this property</a>

reranking\_score: optional number

maximum1

minimum0

<a href="#">Link to this property</a>

vector\_rank: optional number

<a href="#">Link to this property</a>

vector\_score: optional number

maximum1

minimum0

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

source\_media\_type: optional "audio" or "video"

Audio/video transcript chunks only: type of the source media file. Omitted for all other chunks.

</summary>

One of the following:

"audio"

<a href="#">Link to this property</a>

"video"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

id: optional string

<a href="#">Link to this property</a>

<details>

<summary>

errors: optional array of object { instance\_id, message }

</summary>

instance\_id: string

<a href="#">Link to this property</a>

message: string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

model: optional string

<a href="#">Link to this property</a>

object: optional string

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.namespaces%20%3E%20(model)%20namespace_chat_completions_response%20%3E%20(schema)>)

#### AI SearchNamespacesInstances

##### [List AI Search instances.](https://developers.cloudflare.com/api/resources/ai_search/subresources/namespaces/subresources/instances/methods/list)

GET/accounts/{account\_id}/ai-search/namespaces/{namespace}/instances

##### [Create an AI Search instance.](https://developers.cloudflare.com/api/resources/ai_search/subresources/namespaces/subresources/instances/methods/create)

POST/accounts/{account\_id}/ai-search/namespaces/{namespace}/instances

##### [Get an AI Search instance.](https://developers.cloudflare.com/api/resources/ai_search/subresources/namespaces/subresources/instances/methods/read)

GET/accounts/{account\_id}/ai-search/namespaces/{namespace}/instances/{id}

##### [Update an AI Search instance.](https://developers.cloudflare.com/api/resources/ai_search/subresources/namespaces/subresources/instances/methods/update)

PUT/accounts/{account\_id}/ai-search/namespaces/{namespace}/instances/{id}

##### [Delete an AI Search instance.](https://developers.cloudflare.com/api/resources/ai_search/subresources/namespaces/subresources/instances/methods/delete)

DELETE/accounts/{account\_id}/ai-search/namespaces/{namespace}/instances/{id}

##### [Move an instance to a different namespace.](https://developers.cloudflare.com/api/resources/ai_search/subresources/namespaces/subresources/instances/methods/move)

PATCH/accounts/{account\_id}/ai-search/namespaces/{namespace}/instances/{id}

##### [Get instance statistics.](https://developers.cloudflare.com/api/resources/ai_search/subresources/namespaces/subresources/instances/methods/stats)

GET/accounts/{account\_id}/ai-search/namespaces/{namespace}/instances/{id}/stats

##### [Search](https://developers.cloudflare.com/api/resources/ai_search/subresources/namespaces/subresources/instances/methods/search)

POST/accounts/{account\_id}/ai-search/namespaces/{namespace}/instances/{id}/search

##### [Chat Completions](https://developers.cloudflare.com/api/resources/ai_search/subresources/namespaces/subresources/instances/methods/chat_completions)

POST/accounts/{account\_id}/ai-search/namespaces/{namespace}/instances/{id}/chat/completions

##### ModelsExpand Collapse

<details>

<summary>

InstanceListResponse object { id, ai\_gateway\_id, ai\_search\_model, 42 more }

</summary>

id: string

<a href="#">Link to this property</a>

ai\_gateway\_id: string

<a href="#">Link to this property</a>

ai\_search\_model: string

<a href="#">Link to this property</a>

cache: boolean

<a href="#">Link to this property</a>

<details>

<summary>

cache\_threshold: "super\_strict\_match" or "close\_enough" or "flexible\_friend" or "anything\_goes"

</summary>

One of the following:

"super\_strict\_match"

<a href="#">Link to this property</a>

"close\_enough"

<a href="#">Link to this property</a>

"flexible\_friend"

<a href="#">Link to this property</a>

"anything\_goes"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

cache\_ttl: 600 or 1800 or 3600 or 7 more

</summary>

One of the following:

600

<a href="#">Link to this property</a>

1800

<a href="#">Link to this property</a>

3600

<a href="#">Link to this property</a>

7200

<a href="#">Link to this property</a>

21600

<a href="#">Link to this property</a>

43200

<a href="#">Link to this property</a>

86400

<a href="#">Link to this property</a>

172800

<a href="#">Link to this property</a>

259200

<a href="#">Link to this property</a>

518400

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

chunk: boolean

<a href="#">Link to this property</a>

chunk\_overlap: number

<a href="#">Link to this property</a>

chunk\_size: number

<a href="#">Link to this property</a>

created\_at: string

formatdate-time

<a href="#">Link to this property</a>

created\_by: string

<a href="#">Link to this property</a>

<details>

<summary>

custom\_metadata: array of object { data\_type, field\_name }

</summary>

<details>

<summary>

data\_type: "text" or "number" or "boolean" or "datetime"

</summary>

One of the following:

"text"

<a href="#">Link to this property</a>

"number"

<a href="#">Link to this property</a>

"boolean"

<a href="#">Link to this property</a>

"datetime"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

field\_name: string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

embedding\_model: string

<a href="#">Link to this property</a>

enable: boolean

<a href="#">Link to this property</a>

engine\_version: number

<a href="#">Link to this property</a>

<details>

<summary>

fusion\_method: "max" or "rrf"

</summary>

One of the following:

"max"

<a href="#">Link to this property</a>

"rrf"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

hybrid\_search\_enabled: boolean

<a href="#">Link to this property</a>

<details>

<summary>

index\_method: object { keyword, vector }

</summary>

keyword: boolean

<a href="#">Link to this property</a>

vector: boolean

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

indexing\_options: object { file\_summary, keyword\_tokenizer, use\_ocr }

</summary>

file\_summary: optional boolean

Generates a per-file summary, topics, and keywords during indexing for text files and media transcripts of at least three chunks. The summary and keywords are stored as the item’s context metadata (a context you set is kept), and the topics are added to chunk context headers where they fit. Best effort: a file whose summary fails is indexed without one. The model calls are billed to your account through the instance’s AI Gateway. Changing this triggers a full re-index. Defaults to false.

<a href="#">Link to this property</a>

<details>

<summary>

keyword\_tokenizer: optional "porter" or "trigram"

</summary>

One of the following:

"porter"

<a href="#">Link to this property</a>

"trigram"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

use\_ocr: optional boolean

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

last\_activity: string

formatdate-time

<a href="#">Link to this property</a>

max\_num\_results: number

<a href="#">Link to this property</a>

<details>

<summary>

metadata: object { created\_from\_aisearch\_wizard, created\_from\_emdash\_plugin, worker\_domain }

</summary>

created\_from\_aisearch\_wizard: optional boolean

<a href="#">Link to this property</a>

<details>

<summary>

created\_from\_emdash\_plugin: optional object { type, version }

</summary>

<details>

<summary>

type: "native" or "rest"

</summary>

One of the following:

"native"

<a href="#">Link to this property</a>

"rest"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

version: string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

worker\_domain: optional string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

modified\_at: string

formatdate-time

<a href="#">Link to this property</a>

modified\_by: string

<a href="#">Link to this property</a>

namespace: string

<a href="#">Link to this property</a>

paused: boolean

<a href="#">Link to this property</a>

public\_endpoint\_id: string

<a href="#">Link to this property</a>

<details>

<summary>

public\_endpoint\_params: object { authorized\_hosts, chat\_completions\_endpoint, custom\_domains, 5 more }

</summary>

authorized\_hosts: optional array of string

<a href="#">Link to this property</a>

<details>

<summary>

chat\_completions\_endpoint: optional object { disabled }

</summary>

disabled: optional boolean

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

custom\_domains: optional array of string

<a href="#">Link to this property</a>

default\_domain\_enabled: optional boolean

<a href="#">Link to this property</a>

enabled: optional boolean

<a href="#">Link to this property</a>

<details>

<summary>

mcp: optional object { description, disabled }

</summary>

description: optional string

<a href="#">Link to this property</a>

disabled: optional boolean

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

rate\_limit: optional object { period\_ms, requests, technique }

</summary>

period\_ms: optional number

maximum3600000

minimum60000

<a href="#">Link to this property</a>

requests: optional number

minimum1

<a href="#">Link to this property</a>

<details>

<summary>

technique: optional "fixed" or "sliding"

</summary>

One of the following:

"fixed"

<a href="#">Link to this property</a>

"sliding"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

search\_endpoint: optional object { disabled }

</summary>

disabled: optional boolean

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

reranking: boolean

<a href="#">Link to this property</a>

reranking\_model: string

<a href="#">Link to this property</a>

<details>

<summary>

retrieval\_options: object { boost\_by, keyword\_match\_mode }

</summary>

<details>

<summary>

boost\_by: optional array of object { field, dataType, direction }

</summary>

field: string

maxLength64

minLength1

<a href="#">Link to this property</a>

<details>

<summary>

dataType: optional "number" or "datetime" or "text" or "boolean"

</summary>

One of the following:

"number"

<a href="#">Link to this property</a>

"datetime"

<a href="#">Link to this property</a>

"text"

<a href="#">Link to this property</a>

"boolean"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

direction: optional "asc" or "desc" or "exists" or "not\_exists"

</summary>

One of the following:

"asc"

<a href="#">Link to this property</a>

"desc"

<a href="#">Link to this property</a>

"exists"

<a href="#">Link to this property</a>

"not\_exists"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

keyword\_match\_mode: optional "and" or "or"

</summary>

One of the following:

"and"

<a href="#">Link to this property</a>

"or"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

rewrite\_model: string

<a href="#">Link to this property</a>

rewrite\_query: boolean

<a href="#">Link to this property</a>

score\_threshold: number

<a href="#">Link to this property</a>

source: string

<a href="#">Link to this property</a>

<details>

<summary>

source\_params: object { d1, exclude\_items, include\_items, 3 more }

</summary>

<details>

<summary>

d1: optional object { query, template }

D1 source configuration of a d1 instance.

</summary>

query: optional string

Read-only SELECT query run against the D1 database. It must return an <code>id</code> column that uniquely identifies each row. Columns named <code>title</code> and <code>content</code> set the document title and body, and up to 5 <code>meta_*</code> columns become filterable custom metadata; any other column is indexed as a labelled field. Every sync reads the full result, up to 100,000 rows, with the instance’s token, and those reads count against your D1 usage. Leading and trailing whitespace is trimmed before the query is stored.

<a href="#">Link to this property</a>

template: optional string

How each row is rendered into the indexed document: labelled renders the title, the labelled fields, then the content; content\_only renders the title and content (labelled fields only when there is no content); key\_value renders every column as name: value; json renders every column as a JSON object.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

exclude\_items: optional array of string

<a href="#">Link to this property</a>

include\_items: optional array of string

<a href="#">Link to this property</a>

prefix: optional string

<a href="#">Link to this property</a>

r2\_jurisdiction: optional string

<a href="#">Link to this property</a>

<details>

<summary>

web\_crawler: optional object { discover\_options, parse\_options, parse\_type }

</summary>

<details>

<summary>

discover\_options: optional object { depth, include\_external\_links, include\_subdomains, 3 more }

</summary>

depth: optional number

maximum100000

minimum1

<a href="#">Link to this property</a>

include\_external\_links: optional boolean

<a href="#">Link to this property</a>

include\_subdomains: optional boolean

<a href="#">Link to this property</a>

limit: optional number

Maximum number of pages to crawl. New values have a maximum of 100000; instances configured before that cap may report a higher stored value, which the crawler clamps at run time.

maximum100000

minimum1

<a href="#">Link to this property</a>

max\_age: optional number

maximum604800

minimum0

<a href="#">Link to this property</a>

<details>

<summary>

source: optional "all" or "sitemaps" or "links"

</summary>

One of the following:

"all"

<a href="#">Link to this property</a>

"sitemaps"

<a href="#">Link to this property</a>

"links"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

parse\_options: optional object { browser\_rendering\_wait\_until, content\_selector, include\_headers, 3 more }

</summary>

<details>

<summary>

browser\_rendering\_wait\_until: optional "load" or "domcontentloaded" or "networkidle0" or "networkidle2"

</summary>

One of the following:

"load"

<a href="#">Link to this property</a>

"domcontentloaded"

<a href="#">Link to this property</a>

"networkidle0"

<a href="#">Link to this property</a>

"networkidle2"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

content\_selector: optional array of object { path, selector }

</summary>

path: string

maxLength200

minLength1

<a href="#">Link to this property</a>

selector: string

maxLength200

minLength1

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

include\_headers: optional map\[string]

<a href="#">Link to this property</a>

include\_images: optional boolean

<a href="#">Link to this property</a>

specific\_sitemaps: optional array of string

<a href="#">Link to this property</a>

use\_browser\_rendering: optional boolean

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

parse\_type: optional "sitemap" or "discover"

</summary>

One of the following:

"sitemap"

<a href="#">Link to this property</a>

"discover"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

status: string

<a href="#">Link to this property</a>

Deprecatedsummarization: boolean

Deprecated and ignored during indexing and search; changing it still re-indexes existing files on the next sync. Use indexing\_options.file\_summary instead.

<a href="#">Link to this property</a>

Deprecatedsummarization\_model: string

Deprecated and ignored during indexing and search; changing it still re-indexes existing files on the next sync. Use indexing\_options.file\_summary instead.

<a href="#">Link to this property</a>

<details>

<summary>

sync\_interval: 900 or 1800 or 3600 or 5 more

</summary>

One of the following:

900

<a href="#">Link to this property</a>

1800

<a href="#">Link to this property</a>

3600

<a href="#">Link to this property</a>

7200

<a href="#">Link to this property</a>

14400

<a href="#">Link to this property</a>

21600

<a href="#">Link to this property</a>

43200

<a href="#">Link to this property</a>

86400

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

system\_prompt\_ai\_search: string

<a href="#">Link to this property</a>

Deprecatedsystem\_prompt\_index\_summarization: string

Deprecated and has no effect. Use indexing\_options.file\_summary instead.

<a href="#">Link to this property</a>

system\_prompt\_rewrite\_query: string

<a href="#">Link to this property</a>

token\_id: string

<a href="#">Link to this property</a>

<details>

<summary>

type: "r2" or "web-crawler" or "d1"

</summary>

One of the following:

"r2"

<a href="#">Link to this property</a>

"web-crawler"

<a href="#">Link to this property</a>

"d1"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.namespaces.instances%20%3E%20(model)%20instance_list_response%20%3E%20(schema)>)

<details>

<summary>

InstanceCreateResponse object { id, created\_at, modified\_at, 36 more }

</summary>

id: string

AI Search instance ID. Lowercase alphanumeric, hyphens, and underscores.

maxLength64

minLength1

<a href="#">Link to this property</a>

created\_at: string

formatdate-time

<a href="#">Link to this property</a>

modified\_at: string

formatdate-time

<a href="#">Link to this property</a>

ai\_gateway\_id: optional string

<a href="#">Link to this property</a>

ai\_search\_model: optional string

A Workers AI model ID or an AI Gateway model ID compatible with the OpenAI Chat Completions API. An empty string uses the configured or default model.

<a href="#">Link to this property</a>

cache: optional boolean

<a href="#">Link to this property</a>

<details>

<summary>

cache\_threshold: optional "super\_strict\_match" or "close\_enough" or "flexible\_friend" or "anything\_goes"

</summary>

One of the following:

"super\_strict\_match"

<a href="#">Link to this property</a>

"close\_enough"

<a href="#">Link to this property</a>

"flexible\_friend"

<a href="#">Link to this property</a>

"anything\_goes"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

cache\_ttl: optional 600 or 1800 or 3600 or 7 more

Cache entry TTL in seconds. Allowed values: 600 (10min), 1800 (30min), 3600 (1h), 7200 (2h), 21600 (6h), 43200 (12h), 86400 (24h), 172800 (48h), 259200 (72h), 518400 (6d).

</summary>

One of the following:

600

<a href="#">Link to this property</a>

1800

<a href="#">Link to this property</a>

3600

<a href="#">Link to this property</a>

7200

<a href="#">Link to this property</a>

21600

<a href="#">Link to this property</a>

43200

<a href="#">Link to this property</a>

86400

<a href="#">Link to this property</a>

172800

<a href="#">Link to this property</a>

259200

<a href="#">Link to this property</a>

518400

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

chunk\_overlap: optional number

maximum30

minimum0

<a href="#">Link to this property</a>

chunk\_size: optional number

minimum64

<a href="#">Link to this property</a>

created\_by: optional string

<a href="#">Link to this property</a>

<details>

<summary>

custom\_metadata: optional array of object { data\_type, field\_name }

</summary>

<details>

<summary>

data\_type: "text" or "number" or "boolean" or "datetime"

</summary>

One of the following:

"text"

<a href="#">Link to this property</a>

"number"

<a href="#">Link to this property</a>

"boolean"

<a href="#">Link to this property</a>

"datetime"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

field\_name: string

maxLength64

minLength1

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

embedding\_model: optional string

<a href="#">Link to this property</a>

enable: optional boolean

<a href="#">Link to this property</a>

engine\_version: optional number

<a href="#">Link to this property</a>

<details>

<summary>

fusion\_method: optional "max" or "rrf"

</summary>

One of the following:

"max"

<a href="#">Link to this property</a>

"rrf"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

Deprecatedhybrid\_search\_enabled: optional boolean

Deprecated — use index\_method instead. Defaults to true for new instances; set false to create a vector-only instance.

<a href="#">Link to this property</a>

<details>

<summary>

index\_method: optional object { keyword, vector }

Controls which storage backends indexing uses. Defaults to vector and keyword indexing for new instances. When set, both vector and keyword are required.

</summary>

keyword: boolean

Enable keyword (BM25) storage backend.

<a href="#">Link to this property</a>

vector: boolean

Enable vector (embedding) storage backend.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

indexing\_options: optional object { file\_summary, keyword\_tokenizer, use\_ocr }

</summary>

file\_summary: optional boolean

Generates a per-file summary, topics, and keywords during indexing for text files and media transcripts of at least three chunks. The summary and keywords are stored as the item’s context metadata (a context you set is kept), and the topics are added to chunk context headers where they fit. Best effort: a file whose summary fails is indexed without one. The model calls are billed to your account through the instance’s AI Gateway. Changing this triggers a full re-index. Defaults to false.

<a href="#">Link to this property</a>

<details>

<summary>

keyword\_tokenizer: optional "porter" or "trigram"

Tokenizer used for keyword search indexing. porter provides word-level tokenization with Porter stemming (good for natural language queries). trigram enables character-level substring matching (good for partial matches, code, identifiers). Changing this rebuilds the keyword index and triggers a full re-index. Defaults to porter on create; on update, omitting it keeps the current tokenizer.

</summary>

One of the following:

"porter"

<a href="#">Link to this property</a>

"trigram"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

use\_ocr: optional boolean

Enables OCR ingestion for PDFs and images. Changing this triggers a full re-index. Defaults to false.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

last\_activity: optional string

formatdate-time

<a href="#">Link to this property</a>

max\_num\_results: optional number

maximum50

minimum1

<a href="#">Link to this property</a>

<details>

<summary>

metadata: optional object { created\_from\_aisearch\_wizard, created\_from\_emdash\_plugin, worker\_domain }

</summary>

created\_from\_aisearch\_wizard: optional boolean

<a href="#">Link to this property</a>

<details>

<summary>

created\_from\_emdash\_plugin: optional object { type, version }

</summary>

<details>

<summary>

type: "native" or "rest"

</summary>

One of the following:

"native"

<a href="#">Link to this property</a>

"rest"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

version: string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

worker\_domain: optional string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

modified\_by: optional string

<a href="#">Link to this property</a>

namespace: optional string

<a href="#">Link to this property</a>

paused: optional boolean

<a href="#">Link to this property</a>

public\_endpoint\_id: optional string

<a href="#">Link to this property</a>

<details>

<summary>

public\_endpoint\_params: optional object { authorized\_hosts, chat\_completions\_endpoint, custom\_domains, 5 more }

</summary>

authorized\_hosts: optional array of string

<a href="#">Link to this property</a>

<details>

<summary>

chat\_completions\_endpoint: optional object { disabled }

</summary>

disabled: optional boolean

Disable chat completions endpoint for this public endpoint.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

custom\_domains: optional array of string

Custom domain hostnames that alias this public endpoint. GET and create responses return the current set; on update (PUT) this field is only echoed back when supplied in the request body, otherwise it is null (omit it to leave domains unchanged).

<a href="#">Link to this property</a>

default\_domain\_enabled: optional boolean

When false, the instance is reachable only via a registered custom domain and the default &lt;public\_endpoint\_id&gt;.search.ai.cloudflare.com host returns 404. Requires at least one custom domain. Defaults to true. public\_endpoint\_params is replaced wholesale on update, so resend default\_domain\_enabled on every update to keep the default host off — omitting it resets to true.

<a href="#">Link to this property</a>

enabled: optional boolean

<a href="#">Link to this property</a>

<details>

<summary>

mcp: optional object { description, disabled }

</summary>

description: optional string

<a href="#">Link to this property</a>

disabled: optional boolean

Disable MCP endpoint for this public endpoint.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

rate\_limit: optional object { period\_ms, requests, technique }

</summary>

period\_ms: optional number

maximum3600000

minimum60000

<a href="#">Link to this property</a>

requests: optional number

minimum1

<a href="#">Link to this property</a>

<details>

<summary>

technique: optional "fixed" or "sliding"

</summary>

One of the following:

"fixed"

<a href="#">Link to this property</a>

"sliding"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

search\_endpoint: optional object { disabled }

</summary>

disabled: optional boolean

Disable search endpoint for this public endpoint.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

reranking: optional boolean

<a href="#">Link to this property</a>

reranking\_model: optional string

<a href="#">Link to this property</a>

<details>

<summary>

retrieval\_options: optional object { boost\_by, keyword\_match\_mode }

</summary>

<details>

<summary>

boost\_by: optional array of object { field, direction }

Metadata fields to boost search results by. Each entry specifies a metadata field and an optional direction. Direction defaults to ‘asc’ for numeric/datetime fields and ‘exists’ for text/boolean fields. Fields must match ‘timestamp’ or a defined custom\_metadata field.

</summary>

field: string

Metadata field name to boost by. Use ‘timestamp’ for document freshness, or any custom\_metadata field. Numeric and datetime fields support all four directions (asc, desc, exists, not\_exists); text/boolean fields only support exists/not\_exists.

maxLength64

minLength1

<a href="#">Link to this property</a>

<details>

<summary>

direction: optional "asc" or "desc" or "exists" or "not\_exists"

Boost direction. ‘desc’ = higher values rank higher (e.g. newer timestamps). ‘asc’ = lower values rank higher. ‘exists’ = boost chunks that have the field. ‘not\_exists’ = boost chunks that lack the field. Optional — defaults to ‘asc’ for numeric/datetime fields, ‘exists’ for text/boolean fields.

</summary>

One of the following:

"asc"

<a href="#">Link to this property</a>

"desc"

<a href="#">Link to this property</a>

"exists"

<a href="#">Link to this property</a>

"not\_exists"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

keyword\_match\_mode: optional "and" or "or"

Controls which documents become candidates for BM25 scoring. ‘and’ restricts candidates to documents containing all query terms; ‘or’ includes any document containing at least one term and ranks results according to BM25 relevance. When omitted on an update, the existing stored value stays unchanged; when never set, search falls back to ‘and’.

</summary>

One of the following:

"and"

<a href="#">Link to this property</a>

"or"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

rewrite\_model: optional string

A Workers AI model ID or an AI Gateway model ID compatible with the OpenAI Chat Completions API. An empty string uses the configured or default model.

<a href="#">Link to this property</a>

rewrite\_query: optional boolean

<a href="#">Link to this property</a>

score\_threshold: optional number

Minimum similarity score a chunk must reach to be returned. Defaults to 0.4.

maximum1

minimum0

<a href="#">Link to this property</a>

source: optional string

The R2 bucket name for r2, the website URL for web-crawler, or the D1 database ID (UUID) for d1. A d1 instance also requires token\_id, and the token needs D1 Read permission. The d1 database cannot be changed after creation.

<a href="#">Link to this property</a>

<details>

<summary>

source\_params: optional object { d1, exclude\_items, include\_items, 3 more }

</summary>

<details>

<summary>

d1: optional object { query, template }

D1 source configuration. Required when creating a d1 instance and ignored for other types. For d1, include\_items and exclude\_items match each row’s item key, <code>&lt;id&gt;.md</code>; a submitted source\_params replaces both lists (an omitted list is cleared), so omit source\_params to keep them.

</summary>

query: string

Read-only SELECT query run against the D1 database. It must return an <code>id</code> column that uniquely identifies each row. Columns named <code>title</code> and <code>content</code> set the document title and body, and up to 5 <code>meta_*</code> columns become filterable custom metadata; any other column is indexed as a labelled field. Every sync reads the full result, up to 100,000 rows, with the instance’s token, and those reads count against your D1 usage. Leading and trailing whitespace is trimmed before the query is stored.

maxLength10000

minLength1

<a href="#">Link to this property</a>

<details>

<summary>

template: optional "labelled" or "content\_only" or "key\_value" or "json"

How each row is rendered into the indexed document: labelled renders the title, the labelled fields, then the content; content\_only renders the title and content (labelled fields only when there is no content); key\_value renders every column as name: value; json renders every column as a JSON object.

</summary>

One of the following:

"labelled"

<a href="#">Link to this property</a>

"content\_only"

<a href="#">Link to this property</a>

"key\_value"

<a href="#">Link to this property</a>

"json"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

exclude\_items: optional array of string

List of path patterns to exclude. Uses micromatch glob syntax: \* matches within a path segment, \*\* matches across path segments (e.g., /admin/\*\* matches /admin/users and /admin/settings/advanced). Most accounts have a limit of 10 rules; contact support to raise it.

<a href="#">Link to this property</a>

include\_items: optional array of string

List of path patterns to include. Uses micromatch glob syntax: \* matches within a path segment, \*\* matches across path segments (e.g., /blog/\*\* matches /blog/post and /blog/2024/post). Most accounts have a limit of 10 rules; contact support to raise it.

<a href="#">Link to this property</a>

prefix: optional string

<a href="#">Link to this property</a>

r2\_jurisdiction: optional string

<a href="#">Link to this property</a>

<details>

<summary>

web\_crawler: optional object { discover\_options, parse\_options, parse\_type }

</summary>

<details>

<summary>

discover\_options: optional object { depth, include\_external\_links, include\_subdomains, 3 more }

Options for parse\_type ‘discover’, where Browser Run discovers URLs through link following and sitemaps. Ignored for ‘sitemap’.

</summary>

depth: optional number

Maximum link-follow depth from the seed URL.

maximum100000

minimum1

<a href="#">Link to this property</a>

include\_external\_links: optional boolean

Follow links that point outside the source domain. Must stay <code>false</code> because discover crawls only cover the zone you own.

<a href="#">Link to this property</a>

include\_subdomains: optional boolean

Follow links to subdomains of the source host.

<a href="#">Link to this property</a>

limit: optional number

Maximum number of pages to crawl (1-100000).

maximum100000

minimum1

<a href="#">Link to this property</a>

max\_age: optional number

Maximum content age in seconds to accept (0–604800).

maximum604800

minimum0

<a href="#">Link to this property</a>

<details>

<summary>

source: optional "all" or "sitemaps" or "links"

Where the crawler looks for URLs: ‘sitemaps’ reads sitemap XML only, ‘links’ follows page links only, ‘all’ does both.

</summary>

One of the following:

"all"

<a href="#">Link to this property</a>

"sitemaps"

<a href="#">Link to this property</a>

"links"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

parse\_options: optional object { browser\_rendering\_wait\_until, content\_selector, include\_headers, 3 more }

</summary>

<details>

<summary>

browser\_rendering\_wait\_until: optional "load" or "domcontentloaded" or "networkidle0" or "networkidle2"

Page load event Browser Rendering waits for before capturing content. New web-crawler instances created with <code>parse_options</code> default to <code>networkidle0</code> when this is omitted. When unset, per-page rendering uses <code>networkidle2</code> and discover-mode <code>/crawl</code> uses Browser Rendering’s default. An update that omits <code>source_params</code> keeps the stored value, while one that replaces <code>source_params</code> without it clears it. Use <code>load</code> or <code>domcontentloaded</code> for pages that keep network connections open and never reach network idle. Ignored when <code>use_browser_rendering</code> is false.

</summary>

One of the following:

"load"

<a href="#">Link to this property</a>

"domcontentloaded"

<a href="#">Link to this property</a>

"networkidle0"

<a href="#">Link to this property</a>

"networkidle2"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

content\_selector: optional array of object { path, selector }

List of path-to-selector mappings for extracting specific content from crawled pages. Each entry pairs a URL glob pattern with a CSS selector. The first matching path wins. The crawler stores and indexes only the matched HTML fragment. Omit the field to disable content selection; the API rejects empty arrays.

</summary>

path: string

Glob pattern to match against the page URL path. Uses standard glob syntax: \* matches within a segment, \*\* crosses directories.

maxLength200

minLength1

<a href="#">Link to this property</a>

selector: string

CSS selector to extract content from pages matching the path pattern. Disallowed characters: ;, \`, $, {, }, . Must target a single element; if multiple elements match, the crawler ignores the selector and uses the full page.

maxLength200

minLength1

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

include\_headers: optional map\[string]

Up to 5 custom HTTP headers sent with each crawl request. Names must use RFC-7230 token characters, excluding spaces, colons, and control characters. Values must use HTAB and printable ASCII only, excluding CR and LF.

<a href="#">Link to this property</a>

include\_images: optional boolean

<a href="#">Link to this property</a>

specific\_sitemaps: optional array of string

List of specific sitemap URLs to use for crawling. Only valid when parse\_type is ‘sitemap’.

<a href="#">Link to this property</a>

use\_browser\_rendering: optional boolean

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

parse\_type: optional "sitemap" or "discover"

How the crawler finds URLs. ‘sitemap’ reads XML sitemaps; ‘discover’ follows links recursively and requires the source to belong to a Verified zone on this account.

</summary>

One of the following:

"sitemap"

<a href="#">Link to this property</a>

"discover"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

status: optional string

<a href="#">Link to this property</a>

<details>

<summary>

sync\_interval: optional 900 or 1800 or 3600 or 5 more

Interval between automatic syncs, in seconds. Allowed values: 900 (15min), 1800 (30min), 3600 (1h), 7200 (2h), 14400 (4h), 21600 (6h), 43200 (12h), 86400 (24h). Defaults to 86400 (24h).

</summary>

One of the following:

900

<a href="#">Link to this property</a>

1800

<a href="#">Link to this property</a>

3600

<a href="#">Link to this property</a>

7200

<a href="#">Link to this property</a>

14400

<a href="#">Link to this property</a>

21600

<a href="#">Link to this property</a>

43200

<a href="#">Link to this property</a>

86400

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

token\_id: optional string

formatuuid

<a href="#">Link to this property</a>

<details>

<summary>

type: optional "r2" or "web-crawler" or "d1"

Source type. When omitted or null with a non-blank source, HTTP(S) URLs infer web-crawler and existing R2 bucket names infer r2. A missing or blank source without a type uses managed upload-only storage. d1 is never inferred; it indexes the rows returned by source\_params.d1.query.

</summary>

One of the following:

"r2"

<a href="#">Link to this property</a>

"web-crawler"

<a href="#">Link to this property</a>

"d1"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.namespaces.instances%20%3E%20(model)%20instance_create_response%20%3E%20(schema)>)

<details>

<summary>

InstanceReadResponse object { id, created\_at, modified\_at, 36 more }

</summary>

id: string

AI Search instance ID. Lowercase alphanumeric, hyphens, and underscores.

maxLength64

minLength1

<a href="#">Link to this property</a>

created\_at: string

formatdate-time

<a href="#">Link to this property</a>

modified\_at: string

formatdate-time

<a href="#">Link to this property</a>

ai\_gateway\_id: optional string

<a href="#">Link to this property</a>

ai\_search\_model: optional string

A Workers AI model ID or an AI Gateway model ID compatible with the OpenAI Chat Completions API. An empty string uses the configured or default model.

<a href="#">Link to this property</a>

cache: optional boolean

<a href="#">Link to this property</a>

<details>

<summary>

cache\_threshold: optional "super\_strict\_match" or "close\_enough" or "flexible\_friend" or "anything\_goes"

</summary>

One of the following:

"super\_strict\_match"

<a href="#">Link to this property</a>

"close\_enough"

<a href="#">Link to this property</a>

"flexible\_friend"

<a href="#">Link to this property</a>

"anything\_goes"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

cache\_ttl: optional 600 or 1800 or 3600 or 7 more

Cache entry TTL in seconds. Allowed values: 600 (10min), 1800 (30min), 3600 (1h), 7200 (2h), 21600 (6h), 43200 (12h), 86400 (24h), 172800 (48h), 259200 (72h), 518400 (6d).

</summary>

One of the following:

600

<a href="#">Link to this property</a>

1800

<a href="#">Link to this property</a>

3600

<a href="#">Link to this property</a>

7200

<a href="#">Link to this property</a>

21600

<a href="#">Link to this property</a>

43200

<a href="#">Link to this property</a>

86400

<a href="#">Link to this property</a>

172800

<a href="#">Link to this property</a>

259200

<a href="#">Link to this property</a>

518400

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

chunk\_overlap: optional number

maximum30

minimum0

<a href="#">Link to this property</a>

chunk\_size: optional number

minimum64

<a href="#">Link to this property</a>

created\_by: optional string

<a href="#">Link to this property</a>

<details>

<summary>

custom\_metadata: optional array of object { data\_type, field\_name }

</summary>

<details>

<summary>

data\_type: "text" or "number" or "boolean" or "datetime"

</summary>

One of the following:

"text"

<a href="#">Link to this property</a>

"number"

<a href="#">Link to this property</a>

"boolean"

<a href="#">Link to this property</a>

"datetime"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

field\_name: string

maxLength64

minLength1

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

embedding\_model: optional string

<a href="#">Link to this property</a>

enable: optional boolean

<a href="#">Link to this property</a>

engine\_version: optional number

<a href="#">Link to this property</a>

<details>

<summary>

fusion\_method: optional "max" or "rrf"

</summary>

One of the following:

"max"

<a href="#">Link to this property</a>

"rrf"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

Deprecatedhybrid\_search\_enabled: optional boolean

Deprecated — use index\_method instead. Defaults to true for new instances; set false to create a vector-only instance.

<a href="#">Link to this property</a>

<details>

<summary>

index\_method: optional object { keyword, vector }

Controls which storage backends indexing uses. Defaults to vector and keyword indexing for new instances. When set, both vector and keyword are required.

</summary>

keyword: boolean

Enable keyword (BM25) storage backend.

<a href="#">Link to this property</a>

vector: boolean

Enable vector (embedding) storage backend.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

indexing\_options: optional object { file\_summary, keyword\_tokenizer, use\_ocr }

</summary>

file\_summary: optional boolean

Generates a per-file summary, topics, and keywords during indexing for text files and media transcripts of at least three chunks. The summary and keywords are stored as the item’s context metadata (a context you set is kept), and the topics are added to chunk context headers where they fit. Best effort: a file whose summary fails is indexed without one. The model calls are billed to your account through the instance’s AI Gateway. Changing this triggers a full re-index. Defaults to false.

<a href="#">Link to this property</a>

<details>

<summary>

keyword\_tokenizer: optional "porter" or "trigram"

Tokenizer used for keyword search indexing. porter provides word-level tokenization with Porter stemming (good for natural language queries). trigram enables character-level substring matching (good for partial matches, code, identifiers). Changing this rebuilds the keyword index and triggers a full re-index. Defaults to porter on create; on update, omitting it keeps the current tokenizer.

</summary>

One of the following:

"porter"

<a href="#">Link to this property</a>

"trigram"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

use\_ocr: optional boolean

Enables OCR ingestion for PDFs and images. Changing this triggers a full re-index. Defaults to false.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

last\_activity: optional string

formatdate-time

<a href="#">Link to this property</a>

max\_num\_results: optional number

maximum50

minimum1

<a href="#">Link to this property</a>

<details>

<summary>

metadata: optional object { created\_from\_aisearch\_wizard, created\_from\_emdash\_plugin, worker\_domain }

</summary>

created\_from\_aisearch\_wizard: optional boolean

<a href="#">Link to this property</a>

<details>

<summary>

created\_from\_emdash\_plugin: optional object { type, version }

</summary>

<details>

<summary>

type: "native" or "rest"

</summary>

One of the following:

"native"

<a href="#">Link to this property</a>

"rest"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

version: string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

worker\_domain: optional string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

modified\_by: optional string

<a href="#">Link to this property</a>

namespace: optional string

<a href="#">Link to this property</a>

paused: optional boolean

<a href="#">Link to this property</a>

public\_endpoint\_id: optional string

<a href="#">Link to this property</a>

<details>

<summary>

public\_endpoint\_params: optional object { authorized\_hosts, chat\_completions\_endpoint, custom\_domains, 5 more }

</summary>

authorized\_hosts: optional array of string

<a href="#">Link to this property</a>

<details>

<summary>

chat\_completions\_endpoint: optional object { disabled }

</summary>

disabled: optional boolean

Disable chat completions endpoint for this public endpoint.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

custom\_domains: optional array of string

Custom domain hostnames that alias this public endpoint. GET and create responses return the current set; on update (PUT) this field is only echoed back when supplied in the request body, otherwise it is null (omit it to leave domains unchanged).

<a href="#">Link to this property</a>

default\_domain\_enabled: optional boolean

When false, the instance is reachable only via a registered custom domain and the default &lt;public\_endpoint\_id&gt;.search.ai.cloudflare.com host returns 404. Requires at least one custom domain. Defaults to true. public\_endpoint\_params is replaced wholesale on update, so resend default\_domain\_enabled on every update to keep the default host off — omitting it resets to true.

<a href="#">Link to this property</a>

enabled: optional boolean

<a href="#">Link to this property</a>

<details>

<summary>

mcp: optional object { description, disabled }

</summary>

description: optional string

<a href="#">Link to this property</a>

disabled: optional boolean

Disable MCP endpoint for this public endpoint.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

rate\_limit: optional object { period\_ms, requests, technique }

</summary>

period\_ms: optional number

maximum3600000

minimum60000

<a href="#">Link to this property</a>

requests: optional number

minimum1

<a href="#">Link to this property</a>

<details>

<summary>

technique: optional "fixed" or "sliding"

</summary>

One of the following:

"fixed"

<a href="#">Link to this property</a>

"sliding"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

search\_endpoint: optional object { disabled }

</summary>

disabled: optional boolean

Disable search endpoint for this public endpoint.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

reranking: optional boolean

<a href="#">Link to this property</a>

reranking\_model: optional string

<a href="#">Link to this property</a>

<details>

<summary>

retrieval\_options: optional object { boost\_by, keyword\_match\_mode }

</summary>

<details>

<summary>

boost\_by: optional array of object { field, direction }

Metadata fields to boost search results by. Each entry specifies a metadata field and an optional direction. Direction defaults to ‘asc’ for numeric/datetime fields and ‘exists’ for text/boolean fields. Fields must match ‘timestamp’ or a defined custom\_metadata field.

</summary>

field: string

Metadata field name to boost by. Use ‘timestamp’ for document freshness, or any custom\_metadata field. Numeric and datetime fields support all four directions (asc, desc, exists, not\_exists); text/boolean fields only support exists/not\_exists.

maxLength64

minLength1

<a href="#">Link to this property</a>

<details>

<summary>

direction: optional "asc" or "desc" or "exists" or "not\_exists"

Boost direction. ‘desc’ = higher values rank higher (e.g. newer timestamps). ‘asc’ = lower values rank higher. ‘exists’ = boost chunks that have the field. ‘not\_exists’ = boost chunks that lack the field. Optional — defaults to ‘asc’ for numeric/datetime fields, ‘exists’ for text/boolean fields.

</summary>

One of the following:

"asc"

<a href="#">Link to this property</a>

"desc"

<a href="#">Link to this property</a>

"exists"

<a href="#">Link to this property</a>

"not\_exists"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

keyword\_match\_mode: optional "and" or "or"

Controls which documents become candidates for BM25 scoring. ‘and’ restricts candidates to documents containing all query terms; ‘or’ includes any document containing at least one term and ranks results according to BM25 relevance. When omitted on an update, the existing stored value stays unchanged; when never set, search falls back to ‘and’.

</summary>

One of the following:

"and"

<a href="#">Link to this property</a>

"or"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

rewrite\_model: optional string

A Workers AI model ID or an AI Gateway model ID compatible with the OpenAI Chat Completions API. An empty string uses the configured or default model.

<a href="#">Link to this property</a>

rewrite\_query: optional boolean

<a href="#">Link to this property</a>

score\_threshold: optional number

Minimum similarity score a chunk must reach to be returned. Defaults to 0.4.

maximum1

minimum0

<a href="#">Link to this property</a>

source: optional string

The R2 bucket name for r2, the website URL for web-crawler, or the D1 database ID (UUID) for d1. A d1 instance also requires token\_id, and the token needs D1 Read permission. The d1 database cannot be changed after creation.

<a href="#">Link to this property</a>

<details>

<summary>

source\_params: optional object { d1, exclude\_items, include\_items, 3 more }

</summary>

<details>

<summary>

d1: optional object { query, template }

D1 source configuration. Required when creating a d1 instance and ignored for other types. For d1, include\_items and exclude\_items match each row’s item key, <code>&lt;id&gt;.md</code>; a submitted source\_params replaces both lists (an omitted list is cleared), so omit source\_params to keep them.

</summary>

query: string

Read-only SELECT query run against the D1 database. It must return an <code>id</code> column that uniquely identifies each row. Columns named <code>title</code> and <code>content</code> set the document title and body, and up to 5 <code>meta_*</code> columns become filterable custom metadata; any other column is indexed as a labelled field. Every sync reads the full result, up to 100,000 rows, with the instance’s token, and those reads count against your D1 usage. Leading and trailing whitespace is trimmed before the query is stored.

maxLength10000

minLength1

<a href="#">Link to this property</a>

<details>

<summary>

template: optional "labelled" or "content\_only" or "key\_value" or "json"

How each row is rendered into the indexed document: labelled renders the title, the labelled fields, then the content; content\_only renders the title and content (labelled fields only when there is no content); key\_value renders every column as name: value; json renders every column as a JSON object.

</summary>

One of the following:

"labelled"

<a href="#">Link to this property</a>

"content\_only"

<a href="#">Link to this property</a>

"key\_value"

<a href="#">Link to this property</a>

"json"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

exclude\_items: optional array of string

List of path patterns to exclude. Uses micromatch glob syntax: \* matches within a path segment, \*\* matches across path segments (e.g., /admin/\*\* matches /admin/users and /admin/settings/advanced). Most accounts have a limit of 10 rules; contact support to raise it.

<a href="#">Link to this property</a>

include\_items: optional array of string

List of path patterns to include. Uses micromatch glob syntax: \* matches within a path segment, \*\* matches across path segments (e.g., /blog/\*\* matches /blog/post and /blog/2024/post). Most accounts have a limit of 10 rules; contact support to raise it.

<a href="#">Link to this property</a>

prefix: optional string

<a href="#">Link to this property</a>

r2\_jurisdiction: optional string

<a href="#">Link to this property</a>

<details>

<summary>

web\_crawler: optional object { discover\_options, parse\_options, parse\_type }

</summary>

<details>

<summary>

discover\_options: optional object { depth, include\_external\_links, include\_subdomains, 3 more }

Options for parse\_type ‘discover’, where Browser Run discovers URLs through link following and sitemaps. Ignored for ‘sitemap’.

</summary>

depth: optional number

Maximum link-follow depth from the seed URL.

maximum100000

minimum1

<a href="#">Link to this property</a>

include\_external\_links: optional boolean

Follow links that point outside the source domain. Must stay <code>false</code> because discover crawls only cover the zone you own.

<a href="#">Link to this property</a>

include\_subdomains: optional boolean

Follow links to subdomains of the source host.

<a href="#">Link to this property</a>

limit: optional number

Maximum number of pages to crawl (1-100000).

maximum100000

minimum1

<a href="#">Link to this property</a>

max\_age: optional number

Maximum content age in seconds to accept (0–604800).

maximum604800

minimum0

<a href="#">Link to this property</a>

<details>

<summary>

source: optional "all" or "sitemaps" or "links"

Where the crawler looks for URLs: ‘sitemaps’ reads sitemap XML only, ‘links’ follows page links only, ‘all’ does both.

</summary>

One of the following:

"all"

<a href="#">Link to this property</a>

"sitemaps"

<a href="#">Link to this property</a>

"links"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

parse\_options: optional object { browser\_rendering\_wait\_until, content\_selector, include\_headers, 3 more }

</summary>

<details>

<summary>

browser\_rendering\_wait\_until: optional "load" or "domcontentloaded" or "networkidle0" or "networkidle2"

Page load event Browser Rendering waits for before capturing content. New web-crawler instances created with <code>parse_options</code> default to <code>networkidle0</code> when this is omitted. When unset, per-page rendering uses <code>networkidle2</code> and discover-mode <code>/crawl</code> uses Browser Rendering’s default. An update that omits <code>source_params</code> keeps the stored value, while one that replaces <code>source_params</code> without it clears it. Use <code>load</code> or <code>domcontentloaded</code> for pages that keep network connections open and never reach network idle. Ignored when <code>use_browser_rendering</code> is false.

</summary>

One of the following:

"load"

<a href="#">Link to this property</a>

"domcontentloaded"

<a href="#">Link to this property</a>

"networkidle0"

<a href="#">Link to this property</a>

"networkidle2"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

content\_selector: optional array of object { path, selector }

List of path-to-selector mappings for extracting specific content from crawled pages. Each entry pairs a URL glob pattern with a CSS selector. The first matching path wins. The crawler stores and indexes only the matched HTML fragment. Omit the field to disable content selection; the API rejects empty arrays.

</summary>

path: string

Glob pattern to match against the page URL path. Uses standard glob syntax: \* matches within a segment, \*\* crosses directories.

maxLength200

minLength1

<a href="#">Link to this property</a>

selector: string

CSS selector to extract content from pages matching the path pattern. Disallowed characters: ;, \`, $, {, }, . Must target a single element; if multiple elements match, the crawler ignores the selector and uses the full page.

maxLength200

minLength1

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

include\_headers: optional map\[string]

Up to 5 custom HTTP headers sent with each crawl request. Names must use RFC-7230 token characters, excluding spaces, colons, and control characters. Values must use HTAB and printable ASCII only, excluding CR and LF.

<a href="#">Link to this property</a>

include\_images: optional boolean

<a href="#">Link to this property</a>

specific\_sitemaps: optional array of string

List of specific sitemap URLs to use for crawling. Only valid when parse\_type is ‘sitemap’.

<a href="#">Link to this property</a>

use\_browser\_rendering: optional boolean

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

parse\_type: optional "sitemap" or "discover"

How the crawler finds URLs. ‘sitemap’ reads XML sitemaps; ‘discover’ follows links recursively and requires the source to belong to a Verified zone on this account.

</summary>

One of the following:

"sitemap"

<a href="#">Link to this property</a>

"discover"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

status: optional string

<a href="#">Link to this property</a>

<details>

<summary>

sync\_interval: optional 900 or 1800 or 3600 or 5 more

Interval between automatic syncs, in seconds. Allowed values: 900 (15min), 1800 (30min), 3600 (1h), 7200 (2h), 14400 (4h), 21600 (6h), 43200 (12h), 86400 (24h). Defaults to 86400 (24h).

</summary>

One of the following:

900

<a href="#">Link to this property</a>

1800

<a href="#">Link to this property</a>

3600

<a href="#">Link to this property</a>

7200

<a href="#">Link to this property</a>

14400

<a href="#">Link to this property</a>

21600

<a href="#">Link to this property</a>

43200

<a href="#">Link to this property</a>

86400

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

token\_id: optional string

formatuuid

<a href="#">Link to this property</a>

<details>

<summary>

type: optional "r2" or "web-crawler" or "d1"

Source type. When omitted or null with a non-blank source, HTTP(S) URLs infer web-crawler and existing R2 bucket names infer r2. A missing or blank source without a type uses managed upload-only storage. d1 is never inferred; it indexes the rows returned by source\_params.d1.query.

</summary>

One of the following:

"r2"

<a href="#">Link to this property</a>

"web-crawler"

<a href="#">Link to this property</a>

"d1"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.namespaces.instances%20%3E%20(model)%20instance_read_response%20%3E%20(schema)>)

<details>

<summary>

InstanceUpdateResponse object { id, created\_at, modified\_at, 36 more }

</summary>

id: string

AI Search instance ID. Lowercase alphanumeric, hyphens, and underscores.

maxLength64

minLength1

<a href="#">Link to this property</a>

created\_at: string

formatdate-time

<a href="#">Link to this property</a>

modified\_at: string

formatdate-time

<a href="#">Link to this property</a>

ai\_gateway\_id: optional string

<a href="#">Link to this property</a>

ai\_search\_model: optional string

A Workers AI model ID or an AI Gateway model ID compatible with the OpenAI Chat Completions API. An empty string uses the configured or default model.

<a href="#">Link to this property</a>

cache: optional boolean

<a href="#">Link to this property</a>

<details>

<summary>

cache\_threshold: optional "super\_strict\_match" or "close\_enough" or "flexible\_friend" or "anything\_goes"

</summary>

One of the following:

"super\_strict\_match"

<a href="#">Link to this property</a>

"close\_enough"

<a href="#">Link to this property</a>

"flexible\_friend"

<a href="#">Link to this property</a>

"anything\_goes"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

cache\_ttl: optional 600 or 1800 or 3600 or 7 more

Cache entry TTL in seconds. Allowed values: 600 (10min), 1800 (30min), 3600 (1h), 7200 (2h), 21600 (6h), 43200 (12h), 86400 (24h), 172800 (48h), 259200 (72h), 518400 (6d).

</summary>

One of the following:

600

<a href="#">Link to this property</a>

1800

<a href="#">Link to this property</a>

3600

<a href="#">Link to this property</a>

7200

<a href="#">Link to this property</a>

21600

<a href="#">Link to this property</a>

43200

<a href="#">Link to this property</a>

86400

<a href="#">Link to this property</a>

172800

<a href="#">Link to this property</a>

259200

<a href="#">Link to this property</a>

518400

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

chunk\_overlap: optional number

maximum30

minimum0

<a href="#">Link to this property</a>

chunk\_size: optional number

minimum64

<a href="#">Link to this property</a>

created\_by: optional string

<a href="#">Link to this property</a>

<details>

<summary>

custom\_metadata: optional array of object { data\_type, field\_name }

</summary>

<details>

<summary>

data\_type: "text" or "number" or "boolean" or "datetime"

</summary>

One of the following:

"text"

<a href="#">Link to this property</a>

"number"

<a href="#">Link to this property</a>

"boolean"

<a href="#">Link to this property</a>

"datetime"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

field\_name: string

maxLength64

minLength1

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

embedding\_model: optional string

<a href="#">Link to this property</a>

enable: optional boolean

<a href="#">Link to this property</a>

engine\_version: optional number

<a href="#">Link to this property</a>

<details>

<summary>

fusion\_method: optional "max" or "rrf"

</summary>

One of the following:

"max"

<a href="#">Link to this property</a>

"rrf"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

Deprecatedhybrid\_search\_enabled: optional boolean

Deprecated — use index\_method instead. Defaults to true for new instances; set false to create a vector-only instance.

<a href="#">Link to this property</a>

<details>

<summary>

index\_method: optional object { keyword, vector }

Controls which storage backends indexing uses. Defaults to vector and keyword indexing for new instances. When set, both vector and keyword are required.

</summary>

keyword: boolean

Enable keyword (BM25) storage backend.

<a href="#">Link to this property</a>

vector: boolean

Enable vector (embedding) storage backend.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

indexing\_options: optional object { file\_summary, keyword\_tokenizer, use\_ocr }

</summary>

file\_summary: optional boolean

Generates a per-file summary, topics, and keywords during indexing for text files and media transcripts of at least three chunks. The summary and keywords are stored as the item’s context metadata (a context you set is kept), and the topics are added to chunk context headers where they fit. Best effort: a file whose summary fails is indexed without one. The model calls are billed to your account through the instance’s AI Gateway. Changing this triggers a full re-index. Defaults to false.

<a href="#">Link to this property</a>

<details>

<summary>

keyword\_tokenizer: optional "porter" or "trigram"

Tokenizer used for keyword search indexing. porter provides word-level tokenization with Porter stemming (good for natural language queries). trigram enables character-level substring matching (good for partial matches, code, identifiers). Changing this rebuilds the keyword index and triggers a full re-index. Defaults to porter on create; on update, omitting it keeps the current tokenizer.

</summary>

One of the following:

"porter"

<a href="#">Link to this property</a>

"trigram"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

use\_ocr: optional boolean

Enables OCR ingestion for PDFs and images. Changing this triggers a full re-index. Defaults to false.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

last\_activity: optional string

formatdate-time

<a href="#">Link to this property</a>

max\_num\_results: optional number

maximum50

minimum1

<a href="#">Link to this property</a>

<details>

<summary>

metadata: optional object { created\_from\_aisearch\_wizard, created\_from\_emdash\_plugin, worker\_domain }

</summary>

created\_from\_aisearch\_wizard: optional boolean

<a href="#">Link to this property</a>

<details>

<summary>

created\_from\_emdash\_plugin: optional object { type, version }

</summary>

<details>

<summary>

type: "native" or "rest"

</summary>

One of the following:

"native"

<a href="#">Link to this property</a>

"rest"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

version: string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

worker\_domain: optional string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

modified\_by: optional string

<a href="#">Link to this property</a>

namespace: optional string

<a href="#">Link to this property</a>

paused: optional boolean

<a href="#">Link to this property</a>

public\_endpoint\_id: optional string

<a href="#">Link to this property</a>

<details>

<summary>

public\_endpoint\_params: optional object { authorized\_hosts, chat\_completions\_endpoint, custom\_domains, 5 more }

</summary>

authorized\_hosts: optional array of string

<a href="#">Link to this property</a>

<details>

<summary>

chat\_completions\_endpoint: optional object { disabled }

</summary>

disabled: optional boolean

Disable chat completions endpoint for this public endpoint.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

custom\_domains: optional array of string

Custom domain hostnames that alias this public endpoint. GET and create responses return the current set; on update (PUT) this field is only echoed back when supplied in the request body, otherwise it is null (omit it to leave domains unchanged).

<a href="#">Link to this property</a>

default\_domain\_enabled: optional boolean

When false, the instance is reachable only via a registered custom domain and the default &lt;public\_endpoint\_id&gt;.search.ai.cloudflare.com host returns 404. Requires at least one custom domain. Defaults to true. public\_endpoint\_params is replaced wholesale on update, so resend default\_domain\_enabled on every update to keep the default host off — omitting it resets to true.

<a href="#">Link to this property</a>

enabled: optional boolean

<a href="#">Link to this property</a>

<details>

<summary>

mcp: optional object { description, disabled }

</summary>

description: optional string

<a href="#">Link to this property</a>

disabled: optional boolean

Disable MCP endpoint for this public endpoint.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

rate\_limit: optional object { period\_ms, requests, technique }

</summary>

period\_ms: optional number

maximum3600000

minimum60000

<a href="#">Link to this property</a>

requests: optional number

minimum1

<a href="#">Link to this property</a>

<details>

<summary>

technique: optional "fixed" or "sliding"

</summary>

One of the following:

"fixed"

<a href="#">Link to this property</a>

"sliding"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

search\_endpoint: optional object { disabled }

</summary>

disabled: optional boolean

Disable search endpoint for this public endpoint.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

reranking: optional boolean

<a href="#">Link to this property</a>

reranking\_model: optional string

<a href="#">Link to this property</a>

<details>

<summary>

retrieval\_options: optional object { boost\_by, keyword\_match\_mode }

</summary>

<details>

<summary>

boost\_by: optional array of object { field, direction }

Metadata fields to boost search results by. Each entry specifies a metadata field and an optional direction. Direction defaults to ‘asc’ for numeric/datetime fields and ‘exists’ for text/boolean fields. Fields must match ‘timestamp’ or a defined custom\_metadata field.

</summary>

field: string

Metadata field name to boost by. Use ‘timestamp’ for document freshness, or any custom\_metadata field. Numeric and datetime fields support all four directions (asc, desc, exists, not\_exists); text/boolean fields only support exists/not\_exists.

maxLength64

minLength1

<a href="#">Link to this property</a>

<details>

<summary>

direction: optional "asc" or "desc" or "exists" or "not\_exists"

Boost direction. ‘desc’ = higher values rank higher (e.g. newer timestamps). ‘asc’ = lower values rank higher. ‘exists’ = boost chunks that have the field. ‘not\_exists’ = boost chunks that lack the field. Optional — defaults to ‘asc’ for numeric/datetime fields, ‘exists’ for text/boolean fields.

</summary>

One of the following:

"asc"

<a href="#">Link to this property</a>

"desc"

<a href="#">Link to this property</a>

"exists"

<a href="#">Link to this property</a>

"not\_exists"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

keyword\_match\_mode: optional "and" or "or"

Controls which documents become candidates for BM25 scoring. ‘and’ restricts candidates to documents containing all query terms; ‘or’ includes any document containing at least one term and ranks results according to BM25 relevance. When omitted on an update, the existing stored value stays unchanged; when never set, search falls back to ‘and’.

</summary>

One of the following:

"and"

<a href="#">Link to this property</a>

"or"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

rewrite\_model: optional string

A Workers AI model ID or an AI Gateway model ID compatible with the OpenAI Chat Completions API. An empty string uses the configured or default model.

<a href="#">Link to this property</a>

rewrite\_query: optional boolean

<a href="#">Link to this property</a>

score\_threshold: optional number

Minimum similarity score a chunk must reach to be returned. Defaults to 0.4.

maximum1

minimum0

<a href="#">Link to this property</a>

source: optional string

The R2 bucket name for r2, the website URL for web-crawler, or the D1 database ID (UUID) for d1. A d1 instance also requires token\_id, and the token needs D1 Read permission. The d1 database cannot be changed after creation.

<a href="#">Link to this property</a>

<details>

<summary>

source\_params: optional object { d1, exclude\_items, include\_items, 3 more }

</summary>

<details>

<summary>

d1: optional object { query, template }

D1 source configuration. Required when creating a d1 instance and ignored for other types. For d1, include\_items and exclude\_items match each row’s item key, <code>&lt;id&gt;.md</code>; a submitted source\_params replaces both lists (an omitted list is cleared), so omit source\_params to keep them.

</summary>

query: string

Read-only SELECT query run against the D1 database. It must return an <code>id</code> column that uniquely identifies each row. Columns named <code>title</code> and <code>content</code> set the document title and body, and up to 5 <code>meta_*</code> columns become filterable custom metadata; any other column is indexed as a labelled field. Every sync reads the full result, up to 100,000 rows, with the instance’s token, and those reads count against your D1 usage. Leading and trailing whitespace is trimmed before the query is stored.

maxLength10000

minLength1

<a href="#">Link to this property</a>

<details>

<summary>

template: optional "labelled" or "content\_only" or "key\_value" or "json"

How each row is rendered into the indexed document: labelled renders the title, the labelled fields, then the content; content\_only renders the title and content (labelled fields only when there is no content); key\_value renders every column as name: value; json renders every column as a JSON object.

</summary>

One of the following:

"labelled"

<a href="#">Link to this property</a>

"content\_only"

<a href="#">Link to this property</a>

"key\_value"

<a href="#">Link to this property</a>

"json"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

exclude\_items: optional array of string

List of path patterns to exclude. Uses micromatch glob syntax: \* matches within a path segment, \*\* matches across path segments (e.g., /admin/\*\* matches /admin/users and /admin/settings/advanced). Most accounts have a limit of 10 rules; contact support to raise it.

<a href="#">Link to this property</a>

include\_items: optional array of string

List of path patterns to include. Uses micromatch glob syntax: \* matches within a path segment, \*\* matches across path segments (e.g., /blog/\*\* matches /blog/post and /blog/2024/post). Most accounts have a limit of 10 rules; contact support to raise it.

<a href="#">Link to this property</a>

prefix: optional string

<a href="#">Link to this property</a>

r2\_jurisdiction: optional string

<a href="#">Link to this property</a>

<details>

<summary>

web\_crawler: optional object { discover\_options, parse\_options, parse\_type }

</summary>

<details>

<summary>

discover\_options: optional object { depth, include\_external\_links, include\_subdomains, 3 more }

Options for parse\_type ‘discover’, where Browser Run discovers URLs through link following and sitemaps. Ignored for ‘sitemap’.

</summary>

depth: optional number

Maximum link-follow depth from the seed URL.

maximum100000

minimum1

<a href="#">Link to this property</a>

include\_external\_links: optional boolean

Follow links that point outside the source domain. Must stay <code>false</code> because discover crawls only cover the zone you own.

<a href="#">Link to this property</a>

include\_subdomains: optional boolean

Follow links to subdomains of the source host.

<a href="#">Link to this property</a>

limit: optional number

Maximum number of pages to crawl (1-100000).

maximum100000

minimum1

<a href="#">Link to this property</a>

max\_age: optional number

Maximum content age in seconds to accept (0–604800).

maximum604800

minimum0

<a href="#">Link to this property</a>

<details>

<summary>

source: optional "all" or "sitemaps" or "links"

Where the crawler looks for URLs: ‘sitemaps’ reads sitemap XML only, ‘links’ follows page links only, ‘all’ does both.

</summary>

One of the following:

"all"

<a href="#">Link to this property</a>

"sitemaps"

<a href="#">Link to this property</a>

"links"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

parse\_options: optional object { browser\_rendering\_wait\_until, content\_selector, include\_headers, 3 more }

</summary>

<details>

<summary>

browser\_rendering\_wait\_until: optional "load" or "domcontentloaded" or "networkidle0" or "networkidle2"

Page load event Browser Rendering waits for before capturing content. New web-crawler instances created with <code>parse_options</code> default to <code>networkidle0</code> when this is omitted. When unset, per-page rendering uses <code>networkidle2</code> and discover-mode <code>/crawl</code> uses Browser Rendering’s default. An update that omits <code>source_params</code> keeps the stored value, while one that replaces <code>source_params</code> without it clears it. Use <code>load</code> or <code>domcontentloaded</code> for pages that keep network connections open and never reach network idle. Ignored when <code>use_browser_rendering</code> is false.

</summary>

One of the following:

"load"

<a href="#">Link to this property</a>

"domcontentloaded"

<a href="#">Link to this property</a>

"networkidle0"

<a href="#">Link to this property</a>

"networkidle2"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

content\_selector: optional array of object { path, selector }

List of path-to-selector mappings for extracting specific content from crawled pages. Each entry pairs a URL glob pattern with a CSS selector. The first matching path wins. The crawler stores and indexes only the matched HTML fragment. Omit the field to disable content selection; the API rejects empty arrays.

</summary>

path: string

Glob pattern to match against the page URL path. Uses standard glob syntax: \* matches within a segment, \*\* crosses directories.

maxLength200

minLength1

<a href="#">Link to this property</a>

selector: string

CSS selector to extract content from pages matching the path pattern. Disallowed characters: ;, \`, $, {, }, . Must target a single element; if multiple elements match, the crawler ignores the selector and uses the full page.

maxLength200

minLength1

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

include\_headers: optional map\[string]

Up to 5 custom HTTP headers sent with each crawl request. Names must use RFC-7230 token characters, excluding spaces, colons, and control characters. Values must use HTAB and printable ASCII only, excluding CR and LF.

<a href="#">Link to this property</a>

include\_images: optional boolean

<a href="#">Link to this property</a>

specific\_sitemaps: optional array of string

List of specific sitemap URLs to use for crawling. Only valid when parse\_type is ‘sitemap’.

<a href="#">Link to this property</a>

use\_browser\_rendering: optional boolean

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

parse\_type: optional "sitemap" or "discover"

How the crawler finds URLs. ‘sitemap’ reads XML sitemaps; ‘discover’ follows links recursively and requires the source to belong to a Verified zone on this account.

</summary>

One of the following:

"sitemap"

<a href="#">Link to this property</a>

"discover"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

status: optional string

<a href="#">Link to this property</a>

<details>

<summary>

sync\_interval: optional 900 or 1800 or 3600 or 5 more

Interval between automatic syncs, in seconds. Allowed values: 900 (15min), 1800 (30min), 3600 (1h), 7200 (2h), 14400 (4h), 21600 (6h), 43200 (12h), 86400 (24h). Defaults to 86400 (24h).

</summary>

One of the following:

900

<a href="#">Link to this property</a>

1800

<a href="#">Link to this property</a>

3600

<a href="#">Link to this property</a>

7200

<a href="#">Link to this property</a>

14400

<a href="#">Link to this property</a>

21600

<a href="#">Link to this property</a>

43200

<a href="#">Link to this property</a>

86400

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

token\_id: optional string

formatuuid

<a href="#">Link to this property</a>

<details>

<summary>

type: optional "r2" or "web-crawler" or "d1"

Source type. When omitted or null with a non-blank source, HTTP(S) URLs infer web-crawler and existing R2 bucket names infer r2. A missing or blank source without a type uses managed upload-only storage. d1 is never inferred; it indexes the rows returned by source\_params.d1.query.

</summary>

One of the following:

"r2"

<a href="#">Link to this property</a>

"web-crawler"

<a href="#">Link to this property</a>

"d1"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.namespaces.instances%20%3E%20(model)%20instance_update_response%20%3E%20(schema)>)

<details>

<summary>

InstanceDeleteResponse object { id, created\_at, modified\_at, 36 more }

</summary>

id: string

AI Search instance ID. Lowercase alphanumeric, hyphens, and underscores.

maxLength64

minLength1

<a href="#">Link to this property</a>

created\_at: string

formatdate-time

<a href="#">Link to this property</a>

modified\_at: string

formatdate-time

<a href="#">Link to this property</a>

ai\_gateway\_id: optional string

<a href="#">Link to this property</a>

ai\_search\_model: optional string

A Workers AI model ID or an AI Gateway model ID compatible with the OpenAI Chat Completions API. An empty string uses the configured or default model.

<a href="#">Link to this property</a>

cache: optional boolean

<a href="#">Link to this property</a>

<details>

<summary>

cache\_threshold: optional "super\_strict\_match" or "close\_enough" or "flexible\_friend" or "anything\_goes"

</summary>

One of the following:

"super\_strict\_match"

<a href="#">Link to this property</a>

"close\_enough"

<a href="#">Link to this property</a>

"flexible\_friend"

<a href="#">Link to this property</a>

"anything\_goes"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

cache\_ttl: optional 600 or 1800 or 3600 or 7 more

Cache entry TTL in seconds. Allowed values: 600 (10min), 1800 (30min), 3600 (1h), 7200 (2h), 21600 (6h), 43200 (12h), 86400 (24h), 172800 (48h), 259200 (72h), 518400 (6d).

</summary>

One of the following:

600

<a href="#">Link to this property</a>

1800

<a href="#">Link to this property</a>

3600

<a href="#">Link to this property</a>

7200

<a href="#">Link to this property</a>

21600

<a href="#">Link to this property</a>

43200

<a href="#">Link to this property</a>

86400

<a href="#">Link to this property</a>

172800

<a href="#">Link to this property</a>

259200

<a href="#">Link to this property</a>

518400

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

chunk\_overlap: optional number

maximum30

minimum0

<a href="#">Link to this property</a>

chunk\_size: optional number

minimum64

<a href="#">Link to this property</a>

created\_by: optional string

<a href="#">Link to this property</a>

<details>

<summary>

custom\_metadata: optional array of object { data\_type, field\_name }

</summary>

<details>

<summary>

data\_type: "text" or "number" or "boolean" or "datetime"

</summary>

One of the following:

"text"

<a href="#">Link to this property</a>

"number"

<a href="#">Link to this property</a>

"boolean"

<a href="#">Link to this property</a>

"datetime"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

field\_name: string

maxLength64

minLength1

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

embedding\_model: optional string

<a href="#">Link to this property</a>

enable: optional boolean

<a href="#">Link to this property</a>

engine\_version: optional number

<a href="#">Link to this property</a>

<details>

<summary>

fusion\_method: optional "max" or "rrf"

</summary>

One of the following:

"max"

<a href="#">Link to this property</a>

"rrf"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

Deprecatedhybrid\_search\_enabled: optional boolean

Deprecated — use index\_method instead. Defaults to true for new instances; set false to create a vector-only instance.

<a href="#">Link to this property</a>

<details>

<summary>

index\_method: optional object { keyword, vector }

Controls which storage backends indexing uses. Defaults to vector and keyword indexing for new instances. When set, both vector and keyword are required.

</summary>

keyword: boolean

Enable keyword (BM25) storage backend.

<a href="#">Link to this property</a>

vector: boolean

Enable vector (embedding) storage backend.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

indexing\_options: optional object { file\_summary, keyword\_tokenizer, use\_ocr }

</summary>

file\_summary: optional boolean

Generates a per-file summary, topics, and keywords during indexing for text files and media transcripts of at least three chunks. The summary and keywords are stored as the item’s context metadata (a context you set is kept), and the topics are added to chunk context headers where they fit. Best effort: a file whose summary fails is indexed without one. The model calls are billed to your account through the instance’s AI Gateway. Changing this triggers a full re-index. Defaults to false.

<a href="#">Link to this property</a>

<details>

<summary>

keyword\_tokenizer: optional "porter" or "trigram"

Tokenizer used for keyword search indexing. porter provides word-level tokenization with Porter stemming (good for natural language queries). trigram enables character-level substring matching (good for partial matches, code, identifiers). Changing this rebuilds the keyword index and triggers a full re-index. Defaults to porter on create; on update, omitting it keeps the current tokenizer.

</summary>

One of the following:

"porter"

<a href="#">Link to this property</a>

"trigram"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

use\_ocr: optional boolean

Enables OCR ingestion for PDFs and images. Changing this triggers a full re-index. Defaults to false.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

last\_activity: optional string

formatdate-time

<a href="#">Link to this property</a>

max\_num\_results: optional number

maximum50

minimum1

<a href="#">Link to this property</a>

<details>

<summary>

metadata: optional object { created\_from\_aisearch\_wizard, created\_from\_emdash\_plugin, worker\_domain }

</summary>

created\_from\_aisearch\_wizard: optional boolean

<a href="#">Link to this property</a>

<details>

<summary>

created\_from\_emdash\_plugin: optional object { type, version }

</summary>

<details>

<summary>

type: "native" or "rest"

</summary>

One of the following:

"native"

<a href="#">Link to this property</a>

"rest"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

version: string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

worker\_domain: optional string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

modified\_by: optional string

<a href="#">Link to this property</a>

namespace: optional string

<a href="#">Link to this property</a>

paused: optional boolean

<a href="#">Link to this property</a>

public\_endpoint\_id: optional string

<a href="#">Link to this property</a>

<details>

<summary>

public\_endpoint\_params: optional object { authorized\_hosts, chat\_completions\_endpoint, custom\_domains, 5 more }

</summary>

authorized\_hosts: optional array of string

<a href="#">Link to this property</a>

<details>

<summary>

chat\_completions\_endpoint: optional object { disabled }

</summary>

disabled: optional boolean

Disable chat completions endpoint for this public endpoint.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

custom\_domains: optional array of string

Custom domain hostnames that alias this public endpoint. GET and create responses return the current set; on update (PUT) this field is only echoed back when supplied in the request body, otherwise it is null (omit it to leave domains unchanged).

<a href="#">Link to this property</a>

default\_domain\_enabled: optional boolean

When false, the instance is reachable only via a registered custom domain and the default &lt;public\_endpoint\_id&gt;.search.ai.cloudflare.com host returns 404. Requires at least one custom domain. Defaults to true. public\_endpoint\_params is replaced wholesale on update, so resend default\_domain\_enabled on every update to keep the default host off — omitting it resets to true.

<a href="#">Link to this property</a>

enabled: optional boolean

<a href="#">Link to this property</a>

<details>

<summary>

mcp: optional object { description, disabled }

</summary>

description: optional string

<a href="#">Link to this property</a>

disabled: optional boolean

Disable MCP endpoint for this public endpoint.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

rate\_limit: optional object { period\_ms, requests, technique }

</summary>

period\_ms: optional number

maximum3600000

minimum60000

<a href="#">Link to this property</a>

requests: optional number

minimum1

<a href="#">Link to this property</a>

<details>

<summary>

technique: optional "fixed" or "sliding"

</summary>

One of the following:

"fixed"

<a href="#">Link to this property</a>

"sliding"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

search\_endpoint: optional object { disabled }

</summary>

disabled: optional boolean

Disable search endpoint for this public endpoint.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

reranking: optional boolean

<a href="#">Link to this property</a>

reranking\_model: optional string

<a href="#">Link to this property</a>

<details>

<summary>

retrieval\_options: optional object { boost\_by, keyword\_match\_mode }

</summary>

<details>

<summary>

boost\_by: optional array of object { field, direction }

Metadata fields to boost search results by. Each entry specifies a metadata field and an optional direction. Direction defaults to ‘asc’ for numeric/datetime fields and ‘exists’ for text/boolean fields. Fields must match ‘timestamp’ or a defined custom\_metadata field.

</summary>

field: string

Metadata field name to boost by. Use ‘timestamp’ for document freshness, or any custom\_metadata field. Numeric and datetime fields support all four directions (asc, desc, exists, not\_exists); text/boolean fields only support exists/not\_exists.

maxLength64

minLength1

<a href="#">Link to this property</a>

<details>

<summary>

direction: optional "asc" or "desc" or "exists" or "not\_exists"

Boost direction. ‘desc’ = higher values rank higher (e.g. newer timestamps). ‘asc’ = lower values rank higher. ‘exists’ = boost chunks that have the field. ‘not\_exists’ = boost chunks that lack the field. Optional — defaults to ‘asc’ for numeric/datetime fields, ‘exists’ for text/boolean fields.

</summary>

One of the following:

"asc"

<a href="#">Link to this property</a>

"desc"

<a href="#">Link to this property</a>

"exists"

<a href="#">Link to this property</a>

"not\_exists"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

keyword\_match\_mode: optional "and" or "or"

Controls which documents become candidates for BM25 scoring. ‘and’ restricts candidates to documents containing all query terms; ‘or’ includes any document containing at least one term and ranks results according to BM25 relevance. When omitted on an update, the existing stored value stays unchanged; when never set, search falls back to ‘and’.

</summary>

One of the following:

"and"

<a href="#">Link to this property</a>

"or"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

rewrite\_model: optional string

A Workers AI model ID or an AI Gateway model ID compatible with the OpenAI Chat Completions API. An empty string uses the configured or default model.

<a href="#">Link to this property</a>

rewrite\_query: optional boolean

<a href="#">Link to this property</a>

score\_threshold: optional number

Minimum similarity score a chunk must reach to be returned. Defaults to 0.4.

maximum1

minimum0

<a href="#">Link to this property</a>

source: optional string

The R2 bucket name for r2, the website URL for web-crawler, or the D1 database ID (UUID) for d1. A d1 instance also requires token\_id, and the token needs D1 Read permission. The d1 database cannot be changed after creation.

<a href="#">Link to this property</a>

<details>

<summary>

source\_params: optional object { d1, exclude\_items, include\_items, 3 more }

</summary>

<details>

<summary>

d1: optional object { query, template }

D1 source configuration. Required when creating a d1 instance and ignored for other types. For d1, include\_items and exclude\_items match each row’s item key, <code>&lt;id&gt;.md</code>; a submitted source\_params replaces both lists (an omitted list is cleared), so omit source\_params to keep them.

</summary>

query: string

Read-only SELECT query run against the D1 database. It must return an <code>id</code> column that uniquely identifies each row. Columns named <code>title</code> and <code>content</code> set the document title and body, and up to 5 <code>meta_*</code> columns become filterable custom metadata; any other column is indexed as a labelled field. Every sync reads the full result, up to 100,000 rows, with the instance’s token, and those reads count against your D1 usage. Leading and trailing whitespace is trimmed before the query is stored.

maxLength10000

minLength1

<a href="#">Link to this property</a>

<details>

<summary>

template: optional "labelled" or "content\_only" or "key\_value" or "json"

How each row is rendered into the indexed document: labelled renders the title, the labelled fields, then the content; content\_only renders the title and content (labelled fields only when there is no content); key\_value renders every column as name: value; json renders every column as a JSON object.

</summary>

One of the following:

"labelled"

<a href="#">Link to this property</a>

"content\_only"

<a href="#">Link to this property</a>

"key\_value"

<a href="#">Link to this property</a>

"json"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

exclude\_items: optional array of string

List of path patterns to exclude. Uses micromatch glob syntax: \* matches within a path segment, \*\* matches across path segments (e.g., /admin/\*\* matches /admin/users and /admin/settings/advanced). Most accounts have a limit of 10 rules; contact support to raise it.

<a href="#">Link to this property</a>

include\_items: optional array of string

List of path patterns to include. Uses micromatch glob syntax: \* matches within a path segment, \*\* matches across path segments (e.g., /blog/\*\* matches /blog/post and /blog/2024/post). Most accounts have a limit of 10 rules; contact support to raise it.

<a href="#">Link to this property</a>

prefix: optional string

<a href="#">Link to this property</a>

r2\_jurisdiction: optional string

<a href="#">Link to this property</a>

<details>

<summary>

web\_crawler: optional object { discover\_options, parse\_options, parse\_type }

</summary>

<details>

<summary>

discover\_options: optional object { depth, include\_external\_links, include\_subdomains, 3 more }

Options for parse\_type ‘discover’, where Browser Run discovers URLs through link following and sitemaps. Ignored for ‘sitemap’.

</summary>

depth: optional number

Maximum link-follow depth from the seed URL.

maximum100000

minimum1

<a href="#">Link to this property</a>

include\_external\_links: optional boolean

Follow links that point outside the source domain. Must stay <code>false</code> because discover crawls only cover the zone you own.

<a href="#">Link to this property</a>

include\_subdomains: optional boolean

Follow links to subdomains of the source host.

<a href="#">Link to this property</a>

limit: optional number

Maximum number of pages to crawl (1-100000).

maximum100000

minimum1

<a href="#">Link to this property</a>

max\_age: optional number

Maximum content age in seconds to accept (0–604800).

maximum604800

minimum0

<a href="#">Link to this property</a>

<details>

<summary>

source: optional "all" or "sitemaps" or "links"

Where the crawler looks for URLs: ‘sitemaps’ reads sitemap XML only, ‘links’ follows page links only, ‘all’ does both.

</summary>

One of the following:

"all"

<a href="#">Link to this property</a>

"sitemaps"

<a href="#">Link to this property</a>

"links"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

parse\_options: optional object { browser\_rendering\_wait\_until, content\_selector, include\_headers, 3 more }

</summary>

<details>

<summary>

browser\_rendering\_wait\_until: optional "load" or "domcontentloaded" or "networkidle0" or "networkidle2"

Page load event Browser Rendering waits for before capturing content. New web-crawler instances created with <code>parse_options</code> default to <code>networkidle0</code> when this is omitted. When unset, per-page rendering uses <code>networkidle2</code> and discover-mode <code>/crawl</code> uses Browser Rendering’s default. An update that omits <code>source_params</code> keeps the stored value, while one that replaces <code>source_params</code> without it clears it. Use <code>load</code> or <code>domcontentloaded</code> for pages that keep network connections open and never reach network idle. Ignored when <code>use_browser_rendering</code> is false.

</summary>

One of the following:

"load"

<a href="#">Link to this property</a>

"domcontentloaded"

<a href="#">Link to this property</a>

"networkidle0"

<a href="#">Link to this property</a>

"networkidle2"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

content\_selector: optional array of object { path, selector }

List of path-to-selector mappings for extracting specific content from crawled pages. Each entry pairs a URL glob pattern with a CSS selector. The first matching path wins. The crawler stores and indexes only the matched HTML fragment. Omit the field to disable content selection; the API rejects empty arrays.

</summary>

path: string

Glob pattern to match against the page URL path. Uses standard glob syntax: \* matches within a segment, \*\* crosses directories.

maxLength200

minLength1

<a href="#">Link to this property</a>

selector: string

CSS selector to extract content from pages matching the path pattern. Disallowed characters: ;, \`, $, {, }, . Must target a single element; if multiple elements match, the crawler ignores the selector and uses the full page.

maxLength200

minLength1

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

include\_headers: optional map\[string]

Up to 5 custom HTTP headers sent with each crawl request. Names must use RFC-7230 token characters, excluding spaces, colons, and control characters. Values must use HTAB and printable ASCII only, excluding CR and LF.

<a href="#">Link to this property</a>

include\_images: optional boolean

<a href="#">Link to this property</a>

specific\_sitemaps: optional array of string

List of specific sitemap URLs to use for crawling. Only valid when parse\_type is ‘sitemap’.

<a href="#">Link to this property</a>

use\_browser\_rendering: optional boolean

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

parse\_type: optional "sitemap" or "discover"

How the crawler finds URLs. ‘sitemap’ reads XML sitemaps; ‘discover’ follows links recursively and requires the source to belong to a Verified zone on this account.

</summary>

One of the following:

"sitemap"

<a href="#">Link to this property</a>

"discover"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

status: optional string

<a href="#">Link to this property</a>

<details>

<summary>

sync\_interval: optional 900 or 1800 or 3600 or 5 more

Interval between automatic syncs, in seconds. Allowed values: 900 (15min), 1800 (30min), 3600 (1h), 7200 (2h), 14400 (4h), 21600 (6h), 43200 (12h), 86400 (24h). Defaults to 86400 (24h).

</summary>

One of the following:

900

<a href="#">Link to this property</a>

1800

<a href="#">Link to this property</a>

3600

<a href="#">Link to this property</a>

7200

<a href="#">Link to this property</a>

14400

<a href="#">Link to this property</a>

21600

<a href="#">Link to this property</a>

43200

<a href="#">Link to this property</a>

86400

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

token\_id: optional string

formatuuid

<a href="#">Link to this property</a>

<details>

<summary>

type: optional "r2" or "web-crawler" or "d1"

Source type. When omitted or null with a non-blank source, HTTP(S) URLs infer web-crawler and existing R2 bucket names infer r2. A missing or blank source without a type uses managed upload-only storage. d1 is never inferred; it indexes the rows returned by source\_params.d1.query.

</summary>

One of the following:

"r2"

<a href="#">Link to this property</a>

"web-crawler"

<a href="#">Link to this property</a>

"d1"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.namespaces.instances%20%3E%20(model)%20instance_delete_response%20%3E%20(schema)>)

InstanceMoveResponse = unknown

[Link to this property](#)%20ai_search.namespaces.instances%20%3E%20(model)%20instance_move_response%20%3E%20(schema)>)

<details>

<summary>

InstanceStatsResponse object { completed, degraded, engine, 8 more }

</summary>

completed: optional number

<a href="#">Link to this property</a>

degraded: optional boolean

True when the API cannot compute status counts (e.g. the legacy stats query exceeded the D1 statement-size limit). The response omits counts in this case.

<a href="#">Link to this property</a>

<details>

<summary>

engine: optional object { r2, vectorize }

Engine-specific metadata. Present only for managed (v3) instances.

</summary>

<details>

<summary>

r2: optional object { metadataSizeBytes, objectCount, payloadSizeBytes }

R2 bucket storage usage in bytes.

</summary>

metadataSizeBytes: number

<a href="#">Link to this property</a>

objectCount: number

<a href="#">Link to this property</a>

payloadSizeBytes: number

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

vectorize: optional object { dimensions, vectorsCount }

Vectorize index metadata (dimensions, vector count).

</summary>

dimensions: number

<a href="#">Link to this property</a>

vectorsCount: number

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

error: optional number

<a href="#">Link to this property</a>

file\_embed\_errors: optional map\[unknown]

<a href="#">Link to this property</a>

index\_source\_errors: optional map\[unknown]

<a href="#">Link to this property</a>

last\_activity: optional string

formatdate-time

<a href="#">Link to this property</a>

outdated: optional number

<a href="#">Link to this property</a>

queued: optional number

<a href="#">Link to this property</a>

running: optional number

<a href="#">Link to this property</a>

skipped: optional number

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.namespaces.instances%20%3E%20(model)%20instance_stats_response%20%3E%20(schema)>)

<details>

<summary>

InstanceSearchResponse object { chunks, query\_kind, search\_query }

</summary>

<details>

<summary>

chunks: array of object { id, score, text, 6 more }

</summary>

id: string

<a href="#">Link to this property</a>

score: number

maximum1

minimum0

<a href="#">Link to this property</a>

text: string

<a href="#">Link to this property</a>

type: string

<a href="#">Link to this property</a>

<details>

<summary>

item: optional object { key, metadata, timestamp }

</summary>

key: string

<a href="#">Link to this property</a>

metadata: optional map\[unknown]

<a href="#">Link to this property</a>

timestamp: optional number

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

media\_end\_ms: optional number

Audio/video transcript chunks only: end, in milliseconds from the start of the media (whole seconds), of the last transcript section the matched chunk covers. Describes the matched chunk before any context expansion, not the expanded <code>text</code>.

minimum0

<a href="#">Link to this property</a>

media\_start\_ms: optional number

Audio/video transcript chunks only: start, in milliseconds from the start of the media (whole seconds), of the transcript section the matched chunk begins in. Describes the matched chunk before any context expansion, not the expanded <code>text</code>.

minimum0

<a href="#">Link to this property</a>

<details>

<summary>

scoring\_details: optional object { fusion\_method, keyword\_rank, keyword\_score, 3 more }

</summary>

<details>

<summary>

fusion\_method: optional "rrf" or "max"

</summary>

One of the following:

"rrf"

<a href="#">Link to this property</a>

"max"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

keyword\_rank: optional number

<a href="#">Link to this property</a>

keyword\_score: optional number

minimum0

<a href="#">Link to this property</a>

reranking\_score: optional number

maximum1

minimum0

<a href="#">Link to this property</a>

vector\_rank: optional number

<a href="#">Link to this property</a>

vector\_score: optional number

maximum1

minimum0

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

source\_media\_type: optional "audio" or "video"

Audio/video transcript chunks only: type of the source media file. Omitted for all other chunks.

</summary>

One of the following:

"audio"

<a href="#">Link to this property</a>

"video"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

query\_kind: "text" or "image" or "multimodal"

</summary>

One of the following:

"text"

<a href="#">Link to this property</a>

"image"

<a href="#">Link to this property</a>

"multimodal"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

search\_query: optional string

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.namespaces.instances%20%3E%20(model)%20instance_search_response%20%3E%20(schema)>)

<details>

<summary>

InstanceChatCompletionsResponse object { choices, chunks, id, 2 more }

</summary>

<details>

<summary>

choices: array of object { message, index }

</summary>

<details>

<summary>

message: object { content, role }

</summary>

<details>

<summary>

content: string or array of object { text, type } or object { image\_url, type } or object { file, type } or string

</summary>

One of the following:

string

<a href="#">Link to this property</a>

<details>

<summary>

array of object { text, type } or object { image\_url, type } or object { file, type }

</summary>

One of the following:

<details>

<summary>

object { text, type }

</summary>

text: string

minLength1

<a href="#">Link to this property</a>

type: "text"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

object { image\_url, type }

</summary>

<details>

<summary>

image\_url: object { url }

</summary>

url: string

maxLength20971520

minLength1

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

type: "image\_url"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

object { file, type }

</summary>

<details>

<summary>

file: object { filename, file\_data, file\_id }

</summary>

filename: string

maxLength255

minLength1

<a href="#">Link to this property</a>

file\_data: optional string

maxLength13981144

minLength1

<a href="#">Link to this property</a>

file\_id: optional string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

type: "file"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

role: "system" or "developer" or "user" or 2 more

</summary>

One of the following:

"system"

<a href="#">Link to this property</a>

"developer"

<a href="#">Link to this property</a>

"user"

<a href="#">Link to this property</a>

"assistant"

<a href="#">Link to this property</a>

"tool"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

index: optional number

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

chunks: array of object { id, score, text, 6 more }

</summary>

id: string

<a href="#">Link to this property</a>

score: number

maximum1

minimum0

<a href="#">Link to this property</a>

text: string

<a href="#">Link to this property</a>

type: string

<a href="#">Link to this property</a>

<details>

<summary>

item: optional object { key, metadata, timestamp }

</summary>

key: string

<a href="#">Link to this property</a>

metadata: optional map\[unknown]

<a href="#">Link to this property</a>

timestamp: optional number

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

media\_end\_ms: optional number

Audio/video transcript chunks only: end, in milliseconds from the start of the media (whole seconds), of the last transcript section the matched chunk covers. Describes the matched chunk before any context expansion, not the expanded <code>text</code>.

minimum0

<a href="#">Link to this property</a>

media\_start\_ms: optional number

Audio/video transcript chunks only: start, in milliseconds from the start of the media (whole seconds), of the transcript section the matched chunk begins in. Describes the matched chunk before any context expansion, not the expanded <code>text</code>.

minimum0

<a href="#">Link to this property</a>

<details>

<summary>

scoring\_details: optional object { fusion\_method, keyword\_rank, keyword\_score, 3 more }

</summary>

<details>

<summary>

fusion\_method: optional "rrf" or "max"

</summary>

One of the following:

"rrf"

<a href="#">Link to this property</a>

"max"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

keyword\_rank: optional number

<a href="#">Link to this property</a>

keyword\_score: optional number

minimum0

<a href="#">Link to this property</a>

reranking\_score: optional number

maximum1

minimum0

<a href="#">Link to this property</a>

vector\_rank: optional number

<a href="#">Link to this property</a>

vector\_score: optional number

maximum1

minimum0

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

source\_media\_type: optional "audio" or "video"

Audio/video transcript chunks only: type of the source media file. Omitted for all other chunks.

</summary>

One of the following:

"audio"

<a href="#">Link to this property</a>

"video"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

id: optional string

<a href="#">Link to this property</a>

model: optional string

<a href="#">Link to this property</a>

object: optional string

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.namespaces.instances%20%3E%20(model)%20instance_chat_completions_response%20%3E%20(schema)>)

#### AI SearchNamespacesInstancesJobs

##### [List Jobs](https://developers.cloudflare.com/api/resources/ai_search/subresources/namespaces/subresources/instances/subresources/jobs/methods/list)

GET/accounts/{account\_id}/ai-search/namespaces/{namespace}/instances/{id}/jobs

##### [Create new job](https://developers.cloudflare.com/api/resources/ai_search/subresources/namespaces/subresources/instances/subresources/jobs/methods/create)

POST/accounts/{account\_id}/ai-search/namespaces/{namespace}/instances/{id}/jobs

##### [Get a Job Details](https://developers.cloudflare.com/api/resources/ai_search/subresources/namespaces/subresources/instances/subresources/jobs/methods/get)

GET/accounts/{account\_id}/ai-search/namespaces/{namespace}/instances/{id}/jobs/{job\_id}

##### [Cancel an indexing job.](https://developers.cloudflare.com/api/resources/ai_search/subresources/namespaces/subresources/instances/subresources/jobs/methods/update)

PATCH/accounts/{account\_id}/ai-search/namespaces/{namespace}/instances/{id}/jobs/{job\_id}

##### [List Job Logs](https://developers.cloudflare.com/api/resources/ai_search/subresources/namespaces/subresources/instances/subresources/jobs/methods/logs)

GET/accounts/{account\_id}/ai-search/namespaces/{namespace}/instances/{id}/jobs/{job\_id}/logs

##### ModelsExpand Collapse

<details>

<summary>

JobListResponse object { id, source, description, 4 more }

</summary>

id: string

<a href="#">Link to this property</a>

<details>

<summary>

source: "user" or "schedule"

</summary>

One of the following:

"user"

<a href="#">Link to this property</a>

"schedule"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

description: optional string

<a href="#">Link to this property</a>

end\_reason: optional string

<a href="#">Link to this property</a>

ended\_at: optional string

<a href="#">Link to this property</a>

last\_seen\_at: optional string

<a href="#">Link to this property</a>

started\_at: optional string

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.namespaces.instances.jobs%20%3E%20(model)%20job_list_response%20%3E%20(schema)>)

<details>

<summary>

JobCreateResponse object { id, source, description, 4 more }

</summary>

id: string

<a href="#">Link to this property</a>

<details>

<summary>

source: "user" or "schedule"

</summary>

One of the following:

"user"

<a href="#">Link to this property</a>

"schedule"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

description: optional string

<a href="#">Link to this property</a>

end\_reason: optional string

<a href="#">Link to this property</a>

ended\_at: optional string

<a href="#">Link to this property</a>

last\_seen\_at: optional string

<a href="#">Link to this property</a>

started\_at: optional string

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.namespaces.instances.jobs%20%3E%20(model)%20job_create_response%20%3E%20(schema)>)

<details>

<summary>

JobGetResponse object { id, source, description, 4 more }

</summary>

id: string

<a href="#">Link to this property</a>

<details>

<summary>

source: "user" or "schedule"

</summary>

One of the following:

"user"

<a href="#">Link to this property</a>

"schedule"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

description: optional string

<a href="#">Link to this property</a>

end\_reason: optional string

<a href="#">Link to this property</a>

ended\_at: optional string

<a href="#">Link to this property</a>

last\_seen\_at: optional string

<a href="#">Link to this property</a>

started\_at: optional string

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.namespaces.instances.jobs%20%3E%20(model)%20job_get_response%20%3E%20(schema)>)

<details>

<summary>

JobUpdateResponse object { id, source, description, 4 more }

</summary>

id: string

<a href="#">Link to this property</a>

<details>

<summary>

source: "user" or "schedule"

</summary>

One of the following:

"user"

<a href="#">Link to this property</a>

"schedule"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

description: optional string

<a href="#">Link to this property</a>

end\_reason: optional string

<a href="#">Link to this property</a>

ended\_at: optional string

<a href="#">Link to this property</a>

last\_seen\_at: optional string

<a href="#">Link to this property</a>

started\_at: optional string

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.namespaces.instances.jobs%20%3E%20(model)%20job_update_response%20%3E%20(schema)>)

<details>

<summary>

JobLogsResponse = array of object { id, created\_at, message, message\_type }

</summary>

id: number

<a href="#">Link to this property</a>

created\_at: number

<a href="#">Link to this property</a>

message: string

<a href="#">Link to this property</a>

message\_type: number

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.namespaces.instances.jobs%20%3E%20(model)%20job_logs_response%20%3E%20(schema)>)

#### AI SearchNamespacesInstancesItems

##### [Items List.](https://developers.cloudflare.com/api/resources/ai_search/subresources/namespaces/subresources/instances/subresources/items/methods/list)

GET/accounts/{account\_id}/ai-search/namespaces/{namespace}/instances/{id}/items

##### [Upload Item.](https://developers.cloudflare.com/api/resources/ai_search/subresources/namespaces/subresources/instances/subresources/items/methods/upload)

POST/accounts/{account\_id}/ai-search/namespaces/{namespace}/instances/{id}/items

##### [Create or Update Item.](https://developers.cloudflare.com/api/resources/ai_search/subresources/namespaces/subresources/instances/subresources/items/methods/create_or_update)

PUT/accounts/{account\_id}/ai-search/namespaces/{namespace}/instances/{id}/items

##### [Get Item.](https://developers.cloudflare.com/api/resources/ai_search/subresources/namespaces/subresources/instances/subresources/items/methods/get)

GET/accounts/{account\_id}/ai-search/namespaces/{namespace}/instances/{id}/items/{item\_id}

##### [Sync Item.](https://developers.cloudflare.com/api/resources/ai_search/subresources/namespaces/subresources/instances/subresources/items/methods/sync)

PATCH/accounts/{account\_id}/ai-search/namespaces/{namespace}/instances/{id}/items/{item\_id}

##### [Delete Item.](https://developers.cloudflare.com/api/resources/ai_search/subresources/namespaces/subresources/instances/subresources/items/methods/delete)

DELETE/accounts/{account\_id}/ai-search/namespaces/{namespace}/instances/{id}/items/{item\_id}

##### [Download Item Content.](https://developers.cloudflare.com/api/resources/ai_search/subresources/namespaces/subresources/instances/subresources/items/methods/download)

GET/accounts/{account\_id}/ai-search/namespaces/{namespace}/instances/{id}/items/{item\_id}/download

##### [Item Logs.](https://developers.cloudflare.com/api/resources/ai_search/subresources/namespaces/subresources/instances/subresources/items/methods/logs)

GET/accounts/{account\_id}/ai-search/namespaces/{namespace}/instances/{id}/items/{item\_id}/logs

##### [List Item Chunks.](https://developers.cloudflare.com/api/resources/ai_search/subresources/namespaces/subresources/instances/subresources/items/methods/chunks)

GET/accounts/{account\_id}/ai-search/namespaces/{namespace}/instances/{id}/items/{item\_id}/chunks

##### ModelsExpand Collapse

<details>

<summary>

ItemListResponse object { id, checksum, chunks\_count, 10 more }

</summary>

id: string

<a href="#">Link to this property</a>

checksum: string

<a href="#">Link to this property</a>

chunks\_count: number

<a href="#">Link to this property</a>

created\_at: string

formatdate-time

<a href="#">Link to this property</a>

file\_size: number

<a href="#">Link to this property</a>

key: string

<a href="#">Link to this property</a>

last\_seen\_at: string

formatdate-time

<a href="#">Link to this property</a>

<details>

<summary>

metadata: map\[string or number or boolean]

Built-in, configured filterable, and retained source metadata for the item.

</summary>

One of the following:

string

<a href="#">Link to this property</a>

number

<a href="#">Link to this property</a>

boolean

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

namespace: string

<a href="#">Link to this property</a>

<details>

<summary>

next\_action: "INDEX" or "DELETE"

</summary>

One of the following:

"INDEX"

<a href="#">Link to this property</a>

"DELETE"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

source\_id: string

Identifies which data source this item belongs to. “builtin” for uploaded files, “{type}:{source}” for external sources, null for legacy items.

<a href="#">Link to this property</a>

<details>

<summary>

status: "queued" or "running" or "completed" or 3 more

</summary>

One of the following:

"queued"

<a href="#">Link to this property</a>

"running"

<a href="#">Link to this property</a>

"completed"

<a href="#">Link to this property</a>

"error"

<a href="#">Link to this property</a>

"skipped"

<a href="#">Link to this property</a>

"outdated"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

error: optional string

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.namespaces.instances.items%20%3E%20(model)%20item_list_response%20%3E%20(schema)>)

<details>

<summary>

ItemUploadResponse object { id, checksum, chunks\_count, 11 more }

</summary>

id: string

<a href="#">Link to this property</a>

checksum: string

<a href="#">Link to this property</a>

chunks\_count: number

<a href="#">Link to this property</a>

created\_at: string

formatdate-time

<a href="#">Link to this property</a>

file\_size: number

<a href="#">Link to this property</a>

key: string

<a href="#">Link to this property</a>

last\_seen\_at: string

formatdate-time

<a href="#">Link to this property</a>

<details>

<summary>

metadata: map\[string or number or boolean]

Built-in, configured filterable, and retained source metadata for the item.

</summary>

One of the following:

string

<a href="#">Link to this property</a>

number

<a href="#">Link to this property</a>

boolean

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

namespace: string

<a href="#">Link to this property</a>

<details>

<summary>

next\_action: "INDEX" or "DELETE"

</summary>

One of the following:

"INDEX"

<a href="#">Link to this property</a>

"DELETE"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

source\_id: string

Identifies which data source this item belongs to. “builtin” for uploaded files, “{type}:{source}” for external sources, null for legacy items.

<a href="#">Link to this property</a>

<details>

<summary>

status: "queued" or "running" or "completed" or 3 more

</summary>

One of the following:

"queued"

<a href="#">Link to this property</a>

"running"

<a href="#">Link to this property</a>

"completed"

<a href="#">Link to this property</a>

"error"

<a href="#">Link to this property</a>

"skipped"

<a href="#">Link to this property</a>

"outdated"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

error: optional string

<a href="#">Link to this property</a>

<details>

<summary>

warnings: optional array of object { code, expected\_type, field } or object { code, field }

</summary>

One of the following:

<details>

<summary>

object { code, expected\_type, field }

</summary>

code: "custom\_metadata\_value\_not\_indexed"

<a href="#">Link to this property</a>

<details>

<summary>

expected\_type: "text" or "number" or "boolean" or "datetime"

</summary>

One of the following:

"text"

<a href="#">Link to this property</a>

"number"

<a href="#">Link to this property</a>

"boolean"

<a href="#">Link to this property</a>

"datetime"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

field: string

maxLength512

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

object { code, field }

</summary>

code: "custom\_metadata\_field\_not\_filterable"

<a href="#">Link to this property</a>

field: string

maxLength512

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.namespaces.instances.items%20%3E%20(model)%20item_upload_response%20%3E%20(schema)>)

<details>

<summary>

ItemCreateOrUpdateResponse object { id, checksum, chunks\_count, 10 more }

</summary>

id: string

<a href="#">Link to this property</a>

checksum: string

<a href="#">Link to this property</a>

chunks\_count: number

<a href="#">Link to this property</a>

created\_at: string

formatdate-time

<a href="#">Link to this property</a>

file\_size: number

<a href="#">Link to this property</a>

key: string

<a href="#">Link to this property</a>

last\_seen\_at: string

formatdate-time

<a href="#">Link to this property</a>

<details>

<summary>

metadata: map\[string or number or boolean]

Built-in, configured filterable, and retained source metadata for the item.

</summary>

One of the following:

string

<a href="#">Link to this property</a>

number

<a href="#">Link to this property</a>

boolean

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

namespace: string

<a href="#">Link to this property</a>

<details>

<summary>

next\_action: "INDEX" or "DELETE"

</summary>

One of the following:

"INDEX"

<a href="#">Link to this property</a>

"DELETE"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

source\_id: string

Identifies which data source this item belongs to. “builtin” for uploaded files, “{type}:{source}” for external sources, null for legacy items.

<a href="#">Link to this property</a>

<details>

<summary>

status: "queued" or "running" or "completed" or 3 more

</summary>

One of the following:

"queued"

<a href="#">Link to this property</a>

"running"

<a href="#">Link to this property</a>

"completed"

<a href="#">Link to this property</a>

"error"

<a href="#">Link to this property</a>

"skipped"

<a href="#">Link to this property</a>

"outdated"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

error: optional string

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.namespaces.instances.items%20%3E%20(model)%20item_create_or_update_response%20%3E%20(schema)>)

<details>

<summary>

ItemGetResponse object { id, checksum, chunks\_count, 10 more }

</summary>

id: string

<a href="#">Link to this property</a>

checksum: string

<a href="#">Link to this property</a>

chunks\_count: number

<a href="#">Link to this property</a>

created\_at: string

formatdate-time

<a href="#">Link to this property</a>

file\_size: number

<a href="#">Link to this property</a>

key: string

<a href="#">Link to this property</a>

last\_seen\_at: string

formatdate-time

<a href="#">Link to this property</a>

<details>

<summary>

metadata: map\[string or number or boolean]

Built-in, configured filterable, and retained source metadata for the item.

</summary>

One of the following:

string

<a href="#">Link to this property</a>

number

<a href="#">Link to this property</a>

boolean

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

namespace: string

<a href="#">Link to this property</a>

<details>

<summary>

next\_action: "INDEX" or "DELETE"

</summary>

One of the following:

"INDEX"

<a href="#">Link to this property</a>

"DELETE"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

source\_id: string

Identifies which data source this item belongs to. “builtin” for uploaded files, “{type}:{source}” for external sources, null for legacy items.

<a href="#">Link to this property</a>

<details>

<summary>

status: "queued" or "running" or "completed" or 3 more

</summary>

One of the following:

"queued"

<a href="#">Link to this property</a>

"running"

<a href="#">Link to this property</a>

"completed"

<a href="#">Link to this property</a>

"error"

<a href="#">Link to this property</a>

"skipped"

<a href="#">Link to this property</a>

"outdated"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

error: optional string

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.namespaces.instances.items%20%3E%20(model)%20item_get_response%20%3E%20(schema)>)

<details>

<summary>

ItemSyncResponse object { id, checksum, chunks\_count, 10 more }

</summary>

id: string

<a href="#">Link to this property</a>

checksum: string

<a href="#">Link to this property</a>

chunks\_count: number

<a href="#">Link to this property</a>

created\_at: string

formatdate-time

<a href="#">Link to this property</a>

file\_size: number

<a href="#">Link to this property</a>

key: string

<a href="#">Link to this property</a>

last\_seen\_at: string

formatdate-time

<a href="#">Link to this property</a>

<details>

<summary>

metadata: map\[string or number or boolean]

Built-in, configured filterable, and retained source metadata for the item.

</summary>

One of the following:

string

<a href="#">Link to this property</a>

number

<a href="#">Link to this property</a>

boolean

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

namespace: string

<a href="#">Link to this property</a>

<details>

<summary>

next\_action: "INDEX" or "DELETE"

</summary>

One of the following:

"INDEX"

<a href="#">Link to this property</a>

"DELETE"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

source\_id: string

Identifies which data source this item belongs to. “builtin” for uploaded files, “{type}:{source}” for external sources, null for legacy items.

<a href="#">Link to this property</a>

<details>

<summary>

status: "queued" or "running" or "completed" or 3 more

</summary>

One of the following:

"queued"

<a href="#">Link to this property</a>

"running"

<a href="#">Link to this property</a>

"completed"

<a href="#">Link to this property</a>

"error"

<a href="#">Link to this property</a>

"skipped"

<a href="#">Link to this property</a>

"outdated"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

error: optional string

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.namespaces.instances.items%20%3E%20(model)%20item_sync_response%20%3E%20(schema)>)

<details>

<summary>

ItemDeleteResponse object { key }

</summary>

key: string

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.namespaces.instances.items%20%3E%20(model)%20item_delete_response%20%3E%20(schema)>)

<details>

<summary>

ItemLogsResponse = array of object { action, chunkCount, errorType, 4 more }

</summary>

action: string

<a href="#">Link to this property</a>

chunkCount: number

<a href="#">Link to this property</a>

errorType: string

<a href="#">Link to this property</a>

fileKey: string

<a href="#">Link to this property</a>

message: string

<a href="#">Link to this property</a>

processingTimeMs: number

<a href="#">Link to this property</a>

timestamp: string

formatdate-time

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.namespaces.instances.items%20%3E%20(model)%20item_logs_response%20%3E%20(schema)>)

<details>

<summary>

ItemChunksResponse = array of object { id, item, text, 5 more }

</summary>

id: string

<a href="#">Link to this property</a>

<details>

<summary>

item: object { key, metadata, timestamp }

</summary>

key: string

<a href="#">Link to this property</a>

metadata: optional map\[unknown]

<a href="#">Link to this property</a>

timestamp: optional number

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

text: string

<a href="#">Link to this property</a>

end\_byte: optional number

<a href="#">Link to this property</a>

media\_end\_ms: optional number

Audio/video transcript chunks only: end, in milliseconds from the start of the media (whole seconds), of the last transcript section the chunk covers.

minimum0

<a href="#">Link to this property</a>

media\_start\_ms: optional number

Audio/video transcript chunks only: start, in milliseconds from the start of the media (whole seconds), of the transcript section the chunk begins in.

minimum0

<a href="#">Link to this property</a>

<details>

<summary>

source\_media\_type: optional "audio" or "video"

Audio/video transcript chunks only: type of the source media file. Omitted for all other chunks.

</summary>

One of the following:

"audio"

<a href="#">Link to this property</a>

"video"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

start\_byte: optional number

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.namespaces.instances.items%20%3E%20(model)%20item_chunks_response%20%3E%20(schema)>)

#### AI SearchInstances

##### [List AI Search instances.](https://developers.cloudflare.com/api/resources/ai_search/subresources/instances/methods/list)

Deprecated

GET/accounts/{account\_id}/ai-search/instances

##### [Create an AI Search instance.](https://developers.cloudflare.com/api/resources/ai_search/subresources/instances/methods/create)

Deprecated

POST/accounts/{account\_id}/ai-search/instances

##### [Get an AI Search instance.](https://developers.cloudflare.com/api/resources/ai_search/subresources/instances/methods/read)

Deprecated

GET/accounts/{account\_id}/ai-search/instances/{id}

##### [Update an AI Search instance.](https://developers.cloudflare.com/api/resources/ai_search/subresources/instances/methods/update)

Deprecated

PUT/accounts/{account\_id}/ai-search/instances/{id}

##### [Delete an AI Search instance.](https://developers.cloudflare.com/api/resources/ai_search/subresources/instances/methods/delete)

Deprecated

DELETE/accounts/{account\_id}/ai-search/instances/{id}

##### [Get instance statistics.](https://developers.cloudflare.com/api/resources/ai_search/subresources/instances/methods/stats)

Deprecated

GET/accounts/{account\_id}/ai-search/instances/{id}/stats

##### [Search](https://developers.cloudflare.com/api/resources/ai_search/subresources/instances/methods/search)

Deprecated

POST/accounts/{account\_id}/ai-search/instances/{id}/search

##### [Chat Completions](https://developers.cloudflare.com/api/resources/ai_search/subresources/instances/methods/chat_completions)

Deprecated

POST/accounts/{account\_id}/ai-search/instances/{id}/chat/completions

##### ModelsExpand Collapse

<details>

<summary>

InstanceListResponse object { id, ai\_gateway\_id, ai\_search\_model, 42 more }

</summary>

id: string

<a href="#">Link to this property</a>

ai\_gateway\_id: string

<a href="#">Link to this property</a>

ai\_search\_model: string

<a href="#">Link to this property</a>

cache: boolean

<a href="#">Link to this property</a>

<details>

<summary>

cache\_threshold: "super\_strict\_match" or "close\_enough" or "flexible\_friend" or "anything\_goes"

</summary>

One of the following:

"super\_strict\_match"

<a href="#">Link to this property</a>

"close\_enough"

<a href="#">Link to this property</a>

"flexible\_friend"

<a href="#">Link to this property</a>

"anything\_goes"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

cache\_ttl: 600 or 1800 or 3600 or 7 more

</summary>

One of the following:

600

<a href="#">Link to this property</a>

1800

<a href="#">Link to this property</a>

3600

<a href="#">Link to this property</a>

7200

<a href="#">Link to this property</a>

21600

<a href="#">Link to this property</a>

43200

<a href="#">Link to this property</a>

86400

<a href="#">Link to this property</a>

172800

<a href="#">Link to this property</a>

259200

<a href="#">Link to this property</a>

518400

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

chunk: boolean

<a href="#">Link to this property</a>

chunk\_overlap: number

<a href="#">Link to this property</a>

chunk\_size: number

<a href="#">Link to this property</a>

created\_at: string

formatdate-time

<a href="#">Link to this property</a>

created\_by: string

<a href="#">Link to this property</a>

<details>

<summary>

custom\_metadata: array of object { data\_type, field\_name }

</summary>

<details>

<summary>

data\_type: "text" or "number" or "boolean" or "datetime"

</summary>

One of the following:

"text"

<a href="#">Link to this property</a>

"number"

<a href="#">Link to this property</a>

"boolean"

<a href="#">Link to this property</a>

"datetime"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

field\_name: string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

embedding\_model: string

<a href="#">Link to this property</a>

enable: boolean

<a href="#">Link to this property</a>

engine\_version: number

<a href="#">Link to this property</a>

<details>

<summary>

fusion\_method: "max" or "rrf"

</summary>

One of the following:

"max"

<a href="#">Link to this property</a>

"rrf"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

hybrid\_search\_enabled: boolean

<a href="#">Link to this property</a>

<details>

<summary>

index\_method: object { keyword, vector }

</summary>

keyword: boolean

<a href="#">Link to this property</a>

vector: boolean

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

indexing\_options: object { file\_summary, keyword\_tokenizer, use\_ocr }

</summary>

file\_summary: optional boolean

Generates a per-file summary, topics, and keywords during indexing for text files and media transcripts of at least three chunks. The summary and keywords are stored as the item’s context metadata (a context you set is kept), and the topics are added to chunk context headers where they fit. Best effort: a file whose summary fails is indexed without one. The model calls are billed to your account through the instance’s AI Gateway. Changing this triggers a full re-index. Defaults to false.

<a href="#">Link to this property</a>

<details>

<summary>

keyword\_tokenizer: optional "porter" or "trigram"

</summary>

One of the following:

"porter"

<a href="#">Link to this property</a>

"trigram"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

use\_ocr: optional boolean

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

last\_activity: string

formatdate-time

<a href="#">Link to this property</a>

max\_num\_results: number

<a href="#">Link to this property</a>

<details>

<summary>

metadata: object { created\_from\_aisearch\_wizard, created\_from\_emdash\_plugin, worker\_domain }

</summary>

created\_from\_aisearch\_wizard: optional boolean

<a href="#">Link to this property</a>

<details>

<summary>

created\_from\_emdash\_plugin: optional object { type, version }

</summary>

<details>

<summary>

type: "native" or "rest"

</summary>

One of the following:

"native"

<a href="#">Link to this property</a>

"rest"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

version: string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

worker\_domain: optional string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

modified\_at: string

formatdate-time

<a href="#">Link to this property</a>

modified\_by: string

<a href="#">Link to this property</a>

namespace: string

<a href="#">Link to this property</a>

paused: boolean

<a href="#">Link to this property</a>

public\_endpoint\_id: string

<a href="#">Link to this property</a>

<details>

<summary>

public\_endpoint\_params: object { authorized\_hosts, chat\_completions\_endpoint, custom\_domains, 5 more }

</summary>

authorized\_hosts: optional array of string

<a href="#">Link to this property</a>

<details>

<summary>

chat\_completions\_endpoint: optional object { disabled }

</summary>

disabled: optional boolean

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

custom\_domains: optional array of string

<a href="#">Link to this property</a>

default\_domain\_enabled: optional boolean

<a href="#">Link to this property</a>

enabled: optional boolean

<a href="#">Link to this property</a>

<details>

<summary>

mcp: optional object { description, disabled }

</summary>

description: optional string

<a href="#">Link to this property</a>

disabled: optional boolean

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

rate\_limit: optional object { period\_ms, requests, technique }

</summary>

period\_ms: optional number

maximum3600000

minimum60000

<a href="#">Link to this property</a>

requests: optional number

minimum1

<a href="#">Link to this property</a>

<details>

<summary>

technique: optional "fixed" or "sliding"

</summary>

One of the following:

"fixed"

<a href="#">Link to this property</a>

"sliding"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

search\_endpoint: optional object { disabled }

</summary>

disabled: optional boolean

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

reranking: boolean

<a href="#">Link to this property</a>

reranking\_model: string

<a href="#">Link to this property</a>

<details>

<summary>

retrieval\_options: object { boost\_by, keyword\_match\_mode }

</summary>

<details>

<summary>

boost\_by: optional array of object { field, dataType, direction }

</summary>

field: string

maxLength64

minLength1

<a href="#">Link to this property</a>

<details>

<summary>

dataType: optional "number" or "datetime" or "text" or "boolean"

</summary>

One of the following:

"number"

<a href="#">Link to this property</a>

"datetime"

<a href="#">Link to this property</a>

"text"

<a href="#">Link to this property</a>

"boolean"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

direction: optional "asc" or "desc" or "exists" or "not\_exists"

</summary>

One of the following:

"asc"

<a href="#">Link to this property</a>

"desc"

<a href="#">Link to this property</a>

"exists"

<a href="#">Link to this property</a>

"not\_exists"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

keyword\_match\_mode: optional "and" or "or"

</summary>

One of the following:

"and"

<a href="#">Link to this property</a>

"or"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

rewrite\_model: string

<a href="#">Link to this property</a>

rewrite\_query: boolean

<a href="#">Link to this property</a>

score\_threshold: number

<a href="#">Link to this property</a>

source: string

<a href="#">Link to this property</a>

<details>

<summary>

source\_params: object { d1, exclude\_items, include\_items, 3 more }

</summary>

<details>

<summary>

d1: optional object { query, template }

D1 source configuration of a d1 instance.

</summary>

query: optional string

Read-only SELECT query run against the D1 database. It must return an <code>id</code> column that uniquely identifies each row. Columns named <code>title</code> and <code>content</code> set the document title and body, and up to 5 <code>meta_*</code> columns become filterable custom metadata; any other column is indexed as a labelled field. Every sync reads the full result, up to 100,000 rows, with the instance’s token, and those reads count against your D1 usage. Leading and trailing whitespace is trimmed before the query is stored.

<a href="#">Link to this property</a>

template: optional string

How each row is rendered into the indexed document: labelled renders the title, the labelled fields, then the content; content\_only renders the title and content (labelled fields only when there is no content); key\_value renders every column as name: value; json renders every column as a JSON object.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

exclude\_items: optional array of string

<a href="#">Link to this property</a>

include\_items: optional array of string

<a href="#">Link to this property</a>

prefix: optional string

<a href="#">Link to this property</a>

r2\_jurisdiction: optional string

<a href="#">Link to this property</a>

<details>

<summary>

web\_crawler: optional object { discover\_options, parse\_options, parse\_type }

</summary>

<details>

<summary>

discover\_options: optional object { depth, include\_external\_links, include\_subdomains, 3 more }

</summary>

depth: optional number

maximum100000

minimum1

<a href="#">Link to this property</a>

include\_external\_links: optional boolean

<a href="#">Link to this property</a>

include\_subdomains: optional boolean

<a href="#">Link to this property</a>

limit: optional number

Maximum number of pages to crawl. New values have a maximum of 100000; instances configured before that cap may report a higher stored value, which the crawler clamps at run time.

maximum100000

minimum1

<a href="#">Link to this property</a>

max\_age: optional number

maximum604800

minimum0

<a href="#">Link to this property</a>

<details>

<summary>

source: optional "all" or "sitemaps" or "links"

</summary>

One of the following:

"all"

<a href="#">Link to this property</a>

"sitemaps"

<a href="#">Link to this property</a>

"links"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

parse\_options: optional object { browser\_rendering\_wait\_until, content\_selector, include\_headers, 3 more }

</summary>

<details>

<summary>

browser\_rendering\_wait\_until: optional "load" or "domcontentloaded" or "networkidle0" or "networkidle2"

</summary>

One of the following:

"load"

<a href="#">Link to this property</a>

"domcontentloaded"

<a href="#">Link to this property</a>

"networkidle0"

<a href="#">Link to this property</a>

"networkidle2"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

content\_selector: optional array of object { path, selector }

</summary>

path: string

maxLength200

minLength1

<a href="#">Link to this property</a>

selector: string

maxLength200

minLength1

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

include\_headers: optional map\[string]

<a href="#">Link to this property</a>

include\_images: optional boolean

<a href="#">Link to this property</a>

specific\_sitemaps: optional array of string

<a href="#">Link to this property</a>

use\_browser\_rendering: optional boolean

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

parse\_type: optional "sitemap" or "discover"

</summary>

One of the following:

"sitemap"

<a href="#">Link to this property</a>

"discover"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

status: string

<a href="#">Link to this property</a>

Deprecatedsummarization: boolean

Deprecated and ignored during indexing and search; changing it still re-indexes existing files on the next sync. Use indexing\_options.file\_summary instead.

<a href="#">Link to this property</a>

Deprecatedsummarization\_model: string

Deprecated and ignored during indexing and search; changing it still re-indexes existing files on the next sync. Use indexing\_options.file\_summary instead.

<a href="#">Link to this property</a>

<details>

<summary>

sync\_interval: 900 or 1800 or 3600 or 5 more

</summary>

One of the following:

900

<a href="#">Link to this property</a>

1800

<a href="#">Link to this property</a>

3600

<a href="#">Link to this property</a>

7200

<a href="#">Link to this property</a>

14400

<a href="#">Link to this property</a>

21600

<a href="#">Link to this property</a>

43200

<a href="#">Link to this property</a>

86400

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

system\_prompt\_ai\_search: string

<a href="#">Link to this property</a>

Deprecatedsystem\_prompt\_index\_summarization: string

Deprecated and has no effect. Use indexing\_options.file\_summary instead.

<a href="#">Link to this property</a>

system\_prompt\_rewrite\_query: string

<a href="#">Link to this property</a>

token\_id: string

<a href="#">Link to this property</a>

<details>

<summary>

type: "r2" or "web-crawler" or "d1"

</summary>

One of the following:

"r2"

<a href="#">Link to this property</a>

"web-crawler"

<a href="#">Link to this property</a>

"d1"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.instances%20%3E%20(model)%20instance_list_response%20%3E%20(schema)>)

<details>

<summary>

InstanceCreateResponse object { id, created\_at, modified\_at, 36 more }

</summary>

id: string

AI Search instance ID. Lowercase alphanumeric, hyphens, and underscores.

maxLength64

minLength1

<a href="#">Link to this property</a>

created\_at: string

formatdate-time

<a href="#">Link to this property</a>

modified\_at: string

formatdate-time

<a href="#">Link to this property</a>

ai\_gateway\_id: optional string

<a href="#">Link to this property</a>

ai\_search\_model: optional string

A Workers AI model ID or an AI Gateway model ID compatible with the OpenAI Chat Completions API. An empty string uses the configured or default model.

<a href="#">Link to this property</a>

cache: optional boolean

<a href="#">Link to this property</a>

<details>

<summary>

cache\_threshold: optional "super\_strict\_match" or "close\_enough" or "flexible\_friend" or "anything\_goes"

</summary>

One of the following:

"super\_strict\_match"

<a href="#">Link to this property</a>

"close\_enough"

<a href="#">Link to this property</a>

"flexible\_friend"

<a href="#">Link to this property</a>

"anything\_goes"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

cache\_ttl: optional 600 or 1800 or 3600 or 7 more

Cache entry TTL in seconds. Allowed values: 600 (10min), 1800 (30min), 3600 (1h), 7200 (2h), 21600 (6h), 43200 (12h), 86400 (24h), 172800 (48h), 259200 (72h), 518400 (6d).

</summary>

One of the following:

600

<a href="#">Link to this property</a>

1800

<a href="#">Link to this property</a>

3600

<a href="#">Link to this property</a>

7200

<a href="#">Link to this property</a>

21600

<a href="#">Link to this property</a>

43200

<a href="#">Link to this property</a>

86400

<a href="#">Link to this property</a>

172800

<a href="#">Link to this property</a>

259200

<a href="#">Link to this property</a>

518400

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

chunk\_overlap: optional number

maximum30

minimum0

<a href="#">Link to this property</a>

chunk\_size: optional number

minimum64

<a href="#">Link to this property</a>

created\_by: optional string

<a href="#">Link to this property</a>

<details>

<summary>

custom\_metadata: optional array of object { data\_type, field\_name }

</summary>

<details>

<summary>

data\_type: "text" or "number" or "boolean" or "datetime"

</summary>

One of the following:

"text"

<a href="#">Link to this property</a>

"number"

<a href="#">Link to this property</a>

"boolean"

<a href="#">Link to this property</a>

"datetime"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

field\_name: string

maxLength64

minLength1

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

embedding\_model: optional string

<a href="#">Link to this property</a>

enable: optional boolean

<a href="#">Link to this property</a>

engine\_version: optional number

<a href="#">Link to this property</a>

<details>

<summary>

fusion\_method: optional "max" or "rrf"

</summary>

One of the following:

"max"

<a href="#">Link to this property</a>

"rrf"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

Deprecatedhybrid\_search\_enabled: optional boolean

Deprecated — use index\_method instead. Defaults to true for new instances; set false to create a vector-only instance.

<a href="#">Link to this property</a>

<details>

<summary>

index\_method: optional object { keyword, vector }

Controls which storage backends indexing uses. Defaults to vector and keyword indexing for new instances. When set, both vector and keyword are required.

</summary>

keyword: boolean

Enable keyword (BM25) storage backend.

<a href="#">Link to this property</a>

vector: boolean

Enable vector (embedding) storage backend.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

indexing\_options: optional object { file\_summary, keyword\_tokenizer, use\_ocr }

</summary>

file\_summary: optional boolean

Generates a per-file summary, topics, and keywords during indexing for text files and media transcripts of at least three chunks. The summary and keywords are stored as the item’s context metadata (a context you set is kept), and the topics are added to chunk context headers where they fit. Best effort: a file whose summary fails is indexed without one. The model calls are billed to your account through the instance’s AI Gateway. Changing this triggers a full re-index. Defaults to false.

<a href="#">Link to this property</a>

<details>

<summary>

keyword\_tokenizer: optional "porter" or "trigram"

Tokenizer used for keyword search indexing. porter provides word-level tokenization with Porter stemming (good for natural language queries). trigram enables character-level substring matching (good for partial matches, code, identifiers). Changing this rebuilds the keyword index and triggers a full re-index. Defaults to porter on create; on update, omitting it keeps the current tokenizer.

</summary>

One of the following:

"porter"

<a href="#">Link to this property</a>

"trigram"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

use\_ocr: optional boolean

Enables OCR ingestion for PDFs and images. Changing this triggers a full re-index. Defaults to false.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

last\_activity: optional string

formatdate-time

<a href="#">Link to this property</a>

max\_num\_results: optional number

maximum50

minimum1

<a href="#">Link to this property</a>

<details>

<summary>

metadata: optional object { created\_from\_aisearch\_wizard, created\_from\_emdash\_plugin, worker\_domain }

</summary>

created\_from\_aisearch\_wizard: optional boolean

<a href="#">Link to this property</a>

<details>

<summary>

created\_from\_emdash\_plugin: optional object { type, version }

</summary>

<details>

<summary>

type: "native" or "rest"

</summary>

One of the following:

"native"

<a href="#">Link to this property</a>

"rest"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

version: string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

worker\_domain: optional string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

modified\_by: optional string

<a href="#">Link to this property</a>

namespace: optional string

<a href="#">Link to this property</a>

paused: optional boolean

<a href="#">Link to this property</a>

public\_endpoint\_id: optional string

<a href="#">Link to this property</a>

<details>

<summary>

public\_endpoint\_params: optional object { authorized\_hosts, chat\_completions\_endpoint, custom\_domains, 5 more }

</summary>

authorized\_hosts: optional array of string

<a href="#">Link to this property</a>

<details>

<summary>

chat\_completions\_endpoint: optional object { disabled }

</summary>

disabled: optional boolean

Disable chat completions endpoint for this public endpoint.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

custom\_domains: optional array of string

Custom domain hostnames that alias this public endpoint. GET and create responses return the current set; on update (PUT) this field is only echoed back when supplied in the request body, otherwise it is null (omit it to leave domains unchanged).

<a href="#">Link to this property</a>

default\_domain\_enabled: optional boolean

When false, the instance is reachable only via a registered custom domain and the default &lt;public\_endpoint\_id&gt;.search.ai.cloudflare.com host returns 404. Requires at least one custom domain. Defaults to true. public\_endpoint\_params is replaced wholesale on update, so resend default\_domain\_enabled on every update to keep the default host off — omitting it resets to true.

<a href="#">Link to this property</a>

enabled: optional boolean

<a href="#">Link to this property</a>

<details>

<summary>

mcp: optional object { description, disabled }

</summary>

description: optional string

<a href="#">Link to this property</a>

disabled: optional boolean

Disable MCP endpoint for this public endpoint.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

rate\_limit: optional object { period\_ms, requests, technique }

</summary>

period\_ms: optional number

maximum3600000

minimum60000

<a href="#">Link to this property</a>

requests: optional number

minimum1

<a href="#">Link to this property</a>

<details>

<summary>

technique: optional "fixed" or "sliding"

</summary>

One of the following:

"fixed"

<a href="#">Link to this property</a>

"sliding"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

search\_endpoint: optional object { disabled }

</summary>

disabled: optional boolean

Disable search endpoint for this public endpoint.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

reranking: optional boolean

<a href="#">Link to this property</a>

reranking\_model: optional string

<a href="#">Link to this property</a>

<details>

<summary>

retrieval\_options: optional object { boost\_by, keyword\_match\_mode }

</summary>

<details>

<summary>

boost\_by: optional array of object { field, direction }

Metadata fields to boost search results by. Each entry specifies a metadata field and an optional direction. Direction defaults to ‘asc’ for numeric/datetime fields and ‘exists’ for text/boolean fields. Fields must match ‘timestamp’ or a defined custom\_metadata field.

</summary>

field: string

Metadata field name to boost by. Use ‘timestamp’ for document freshness, or any custom\_metadata field. Numeric and datetime fields support all four directions (asc, desc, exists, not\_exists); text/boolean fields only support exists/not\_exists.

maxLength64

minLength1

<a href="#">Link to this property</a>

<details>

<summary>

direction: optional "asc" or "desc" or "exists" or "not\_exists"

Boost direction. ‘desc’ = higher values rank higher (e.g. newer timestamps). ‘asc’ = lower values rank higher. ‘exists’ = boost chunks that have the field. ‘not\_exists’ = boost chunks that lack the field. Optional — defaults to ‘asc’ for numeric/datetime fields, ‘exists’ for text/boolean fields.

</summary>

One of the following:

"asc"

<a href="#">Link to this property</a>

"desc"

<a href="#">Link to this property</a>

"exists"

<a href="#">Link to this property</a>

"not\_exists"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

keyword\_match\_mode: optional "and" or "or"

Controls which documents become candidates for BM25 scoring. ‘and’ restricts candidates to documents containing all query terms; ‘or’ includes any document containing at least one term and ranks results according to BM25 relevance. When omitted on an update, the existing stored value stays unchanged; when never set, search falls back to ‘and’.

</summary>

One of the following:

"and"

<a href="#">Link to this property</a>

"or"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

rewrite\_model: optional string

A Workers AI model ID or an AI Gateway model ID compatible with the OpenAI Chat Completions API. An empty string uses the configured or default model.

<a href="#">Link to this property</a>

rewrite\_query: optional boolean

<a href="#">Link to this property</a>

score\_threshold: optional number

Minimum similarity score a chunk must reach to be returned. Defaults to 0.4.

maximum1

minimum0

<a href="#">Link to this property</a>

source: optional string

The R2 bucket name for r2, the website URL for web-crawler, or the D1 database ID (UUID) for d1. A d1 instance also requires token\_id, and the token needs D1 Read permission. The d1 database cannot be changed after creation.

<a href="#">Link to this property</a>

<details>

<summary>

source\_params: optional object { d1, exclude\_items, include\_items, 3 more }

</summary>

<details>

<summary>

d1: optional object { query, template }

D1 source configuration. Required when creating a d1 instance and ignored for other types. For d1, include\_items and exclude\_items match each row’s item key, <code>&lt;id&gt;.md</code>; a submitted source\_params replaces both lists (an omitted list is cleared), so omit source\_params to keep them.

</summary>

query: string

Read-only SELECT query run against the D1 database. It must return an <code>id</code> column that uniquely identifies each row. Columns named <code>title</code> and <code>content</code> set the document title and body, and up to 5 <code>meta_*</code> columns become filterable custom metadata; any other column is indexed as a labelled field. Every sync reads the full result, up to 100,000 rows, with the instance’s token, and those reads count against your D1 usage. Leading and trailing whitespace is trimmed before the query is stored.

maxLength10000

minLength1

<a href="#">Link to this property</a>

<details>

<summary>

template: optional "labelled" or "content\_only" or "key\_value" or "json"

How each row is rendered into the indexed document: labelled renders the title, the labelled fields, then the content; content\_only renders the title and content (labelled fields only when there is no content); key\_value renders every column as name: value; json renders every column as a JSON object.

</summary>

One of the following:

"labelled"

<a href="#">Link to this property</a>

"content\_only"

<a href="#">Link to this property</a>

"key\_value"

<a href="#">Link to this property</a>

"json"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

exclude\_items: optional array of string

List of path patterns to exclude. Uses micromatch glob syntax: \* matches within a path segment, \*\* matches across path segments (e.g., /admin/\*\* matches /admin/users and /admin/settings/advanced). Most accounts have a limit of 10 rules; contact support to raise it.

<a href="#">Link to this property</a>

include\_items: optional array of string

List of path patterns to include. Uses micromatch glob syntax: \* matches within a path segment, \*\* matches across path segments (e.g., /blog/\*\* matches /blog/post and /blog/2024/post). Most accounts have a limit of 10 rules; contact support to raise it.

<a href="#">Link to this property</a>

prefix: optional string

<a href="#">Link to this property</a>

r2\_jurisdiction: optional string

<a href="#">Link to this property</a>

<details>

<summary>

web\_crawler: optional object { discover\_options, parse\_options, parse\_type }

</summary>

<details>

<summary>

discover\_options: optional object { depth, include\_external\_links, include\_subdomains, 3 more }

Options for parse\_type ‘discover’, where Browser Run discovers URLs through link following and sitemaps. Ignored for ‘sitemap’.

</summary>

depth: optional number

Maximum link-follow depth from the seed URL.

maximum100000

minimum1

<a href="#">Link to this property</a>

include\_external\_links: optional boolean

Follow links that point outside the source domain. Must stay <code>false</code> because discover crawls only cover the zone you own.

<a href="#">Link to this property</a>

include\_subdomains: optional boolean

Follow links to subdomains of the source host.

<a href="#">Link to this property</a>

limit: optional number

Maximum number of pages to crawl (1-100000).

maximum100000

minimum1

<a href="#">Link to this property</a>

max\_age: optional number

Maximum content age in seconds to accept (0–604800).

maximum604800

minimum0

<a href="#">Link to this property</a>

<details>

<summary>

source: optional "all" or "sitemaps" or "links"

Where the crawler looks for URLs: ‘sitemaps’ reads sitemap XML only, ‘links’ follows page links only, ‘all’ does both.

</summary>

One of the following:

"all"

<a href="#">Link to this property</a>

"sitemaps"

<a href="#">Link to this property</a>

"links"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

parse\_options: optional object { browser\_rendering\_wait\_until, content\_selector, include\_headers, 3 more }

</summary>

<details>

<summary>

browser\_rendering\_wait\_until: optional "load" or "domcontentloaded" or "networkidle0" or "networkidle2"

Page load event Browser Rendering waits for before capturing content. New web-crawler instances created with <code>parse_options</code> default to <code>networkidle0</code> when this is omitted. When unset, per-page rendering uses <code>networkidle2</code> and discover-mode <code>/crawl</code> uses Browser Rendering’s default. An update that omits <code>source_params</code> keeps the stored value, while one that replaces <code>source_params</code> without it clears it. Use <code>load</code> or <code>domcontentloaded</code> for pages that keep network connections open and never reach network idle. Ignored when <code>use_browser_rendering</code> is false.

</summary>

One of the following:

"load"

<a href="#">Link to this property</a>

"domcontentloaded"

<a href="#">Link to this property</a>

"networkidle0"

<a href="#">Link to this property</a>

"networkidle2"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

content\_selector: optional array of object { path, selector }

List of path-to-selector mappings for extracting specific content from crawled pages. Each entry pairs a URL glob pattern with a CSS selector. The first matching path wins. The crawler stores and indexes only the matched HTML fragment. Omit the field to disable content selection; the API rejects empty arrays.

</summary>

path: string

Glob pattern to match against the page URL path. Uses standard glob syntax: \* matches within a segment, \*\* crosses directories.

maxLength200

minLength1

<a href="#">Link to this property</a>

selector: string

CSS selector to extract content from pages matching the path pattern. Disallowed characters: ;, \`, $, {, }, . Must target a single element; if multiple elements match, the crawler ignores the selector and uses the full page.

maxLength200

minLength1

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

include\_headers: optional map\[string]

Up to 5 custom HTTP headers sent with each crawl request. Names must use RFC-7230 token characters, excluding spaces, colons, and control characters. Values must use HTAB and printable ASCII only, excluding CR and LF.

<a href="#">Link to this property</a>

include\_images: optional boolean

<a href="#">Link to this property</a>

specific\_sitemaps: optional array of string

List of specific sitemap URLs to use for crawling. Only valid when parse\_type is ‘sitemap’.

<a href="#">Link to this property</a>

use\_browser\_rendering: optional boolean

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

parse\_type: optional "sitemap" or "discover"

How the crawler finds URLs. ‘sitemap’ reads XML sitemaps; ‘discover’ follows links recursively and requires the source to belong to a Verified zone on this account.

</summary>

One of the following:

"sitemap"

<a href="#">Link to this property</a>

"discover"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

status: optional string

<a href="#">Link to this property</a>

<details>

<summary>

sync\_interval: optional 900 or 1800 or 3600 or 5 more

Interval between automatic syncs, in seconds. Allowed values: 900 (15min), 1800 (30min), 3600 (1h), 7200 (2h), 14400 (4h), 21600 (6h), 43200 (12h), 86400 (24h). Defaults to 86400 (24h).

</summary>

One of the following:

900

<a href="#">Link to this property</a>

1800

<a href="#">Link to this property</a>

3600

<a href="#">Link to this property</a>

7200

<a href="#">Link to this property</a>

14400

<a href="#">Link to this property</a>

21600

<a href="#">Link to this property</a>

43200

<a href="#">Link to this property</a>

86400

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

token\_id: optional string

formatuuid

<a href="#">Link to this property</a>

<details>

<summary>

type: optional "r2" or "web-crawler" or "d1"

Source type. When omitted or null with a non-blank source, HTTP(S) URLs infer web-crawler and existing R2 bucket names infer r2. A missing or blank source without a type uses managed upload-only storage. d1 is never inferred; it indexes the rows returned by source\_params.d1.query.

</summary>

One of the following:

"r2"

<a href="#">Link to this property</a>

"web-crawler"

<a href="#">Link to this property</a>

"d1"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.instances%20%3E%20(model)%20instance_create_response%20%3E%20(schema)>)

<details>

<summary>

InstanceReadResponse object { id, created\_at, modified\_at, 36 more }

</summary>

id: string

AI Search instance ID. Lowercase alphanumeric, hyphens, and underscores.

maxLength64

minLength1

<a href="#">Link to this property</a>

created\_at: string

formatdate-time

<a href="#">Link to this property</a>

modified\_at: string

formatdate-time

<a href="#">Link to this property</a>

ai\_gateway\_id: optional string

<a href="#">Link to this property</a>

ai\_search\_model: optional string

A Workers AI model ID or an AI Gateway model ID compatible with the OpenAI Chat Completions API. An empty string uses the configured or default model.

<a href="#">Link to this property</a>

cache: optional boolean

<a href="#">Link to this property</a>

<details>

<summary>

cache\_threshold: optional "super\_strict\_match" or "close\_enough" or "flexible\_friend" or "anything\_goes"

</summary>

One of the following:

"super\_strict\_match"

<a href="#">Link to this property</a>

"close\_enough"

<a href="#">Link to this property</a>

"flexible\_friend"

<a href="#">Link to this property</a>

"anything\_goes"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

cache\_ttl: optional 600 or 1800 or 3600 or 7 more

Cache entry TTL in seconds. Allowed values: 600 (10min), 1800 (30min), 3600 (1h), 7200 (2h), 21600 (6h), 43200 (12h), 86400 (24h), 172800 (48h), 259200 (72h), 518400 (6d).

</summary>

One of the following:

600

<a href="#">Link to this property</a>

1800

<a href="#">Link to this property</a>

3600

<a href="#">Link to this property</a>

7200

<a href="#">Link to this property</a>

21600

<a href="#">Link to this property</a>

43200

<a href="#">Link to this property</a>

86400

<a href="#">Link to this property</a>

172800

<a href="#">Link to this property</a>

259200

<a href="#">Link to this property</a>

518400

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

chunk\_overlap: optional number

maximum30

minimum0

<a href="#">Link to this property</a>

chunk\_size: optional number

minimum64

<a href="#">Link to this property</a>

created\_by: optional string

<a href="#">Link to this property</a>

<details>

<summary>

custom\_metadata: optional array of object { data\_type, field\_name }

</summary>

<details>

<summary>

data\_type: "text" or "number" or "boolean" or "datetime"

</summary>

One of the following:

"text"

<a href="#">Link to this property</a>

"number"

<a href="#">Link to this property</a>

"boolean"

<a href="#">Link to this property</a>

"datetime"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

field\_name: string

maxLength64

minLength1

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

embedding\_model: optional string

<a href="#">Link to this property</a>

enable: optional boolean

<a href="#">Link to this property</a>

engine\_version: optional number

<a href="#">Link to this property</a>

<details>

<summary>

fusion\_method: optional "max" or "rrf"

</summary>

One of the following:

"max"

<a href="#">Link to this property</a>

"rrf"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

Deprecatedhybrid\_search\_enabled: optional boolean

Deprecated — use index\_method instead. Defaults to true for new instances; set false to create a vector-only instance.

<a href="#">Link to this property</a>

<details>

<summary>

index\_method: optional object { keyword, vector }

Controls which storage backends indexing uses. Defaults to vector and keyword indexing for new instances. When set, both vector and keyword are required.

</summary>

keyword: boolean

Enable keyword (BM25) storage backend.

<a href="#">Link to this property</a>

vector: boolean

Enable vector (embedding) storage backend.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

indexing\_options: optional object { file\_summary, keyword\_tokenizer, use\_ocr }

</summary>

file\_summary: optional boolean

Generates a per-file summary, topics, and keywords during indexing for text files and media transcripts of at least three chunks. The summary and keywords are stored as the item’s context metadata (a context you set is kept), and the topics are added to chunk context headers where they fit. Best effort: a file whose summary fails is indexed without one. The model calls are billed to your account through the instance’s AI Gateway. Changing this triggers a full re-index. Defaults to false.

<a href="#">Link to this property</a>

<details>

<summary>

keyword\_tokenizer: optional "porter" or "trigram"

Tokenizer used for keyword search indexing. porter provides word-level tokenization with Porter stemming (good for natural language queries). trigram enables character-level substring matching (good for partial matches, code, identifiers). Changing this rebuilds the keyword index and triggers a full re-index. Defaults to porter on create; on update, omitting it keeps the current tokenizer.

</summary>

One of the following:

"porter"

<a href="#">Link to this property</a>

"trigram"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

use\_ocr: optional boolean

Enables OCR ingestion for PDFs and images. Changing this triggers a full re-index. Defaults to false.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

last\_activity: optional string

formatdate-time

<a href="#">Link to this property</a>

max\_num\_results: optional number

maximum50

minimum1

<a href="#">Link to this property</a>

<details>

<summary>

metadata: optional object { created\_from\_aisearch\_wizard, created\_from\_emdash\_plugin, worker\_domain }

</summary>

created\_from\_aisearch\_wizard: optional boolean

<a href="#">Link to this property</a>

<details>

<summary>

created\_from\_emdash\_plugin: optional object { type, version }

</summary>

<details>

<summary>

type: "native" or "rest"

</summary>

One of the following:

"native"

<a href="#">Link to this property</a>

"rest"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

version: string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

worker\_domain: optional string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

modified\_by: optional string

<a href="#">Link to this property</a>

namespace: optional string

<a href="#">Link to this property</a>

paused: optional boolean

<a href="#">Link to this property</a>

public\_endpoint\_id: optional string

<a href="#">Link to this property</a>

<details>

<summary>

public\_endpoint\_params: optional object { authorized\_hosts, chat\_completions\_endpoint, custom\_domains, 5 more }

</summary>

authorized\_hosts: optional array of string

<a href="#">Link to this property</a>

<details>

<summary>

chat\_completions\_endpoint: optional object { disabled }

</summary>

disabled: optional boolean

Disable chat completions endpoint for this public endpoint.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

custom\_domains: optional array of string

Custom domain hostnames that alias this public endpoint. GET and create responses return the current set; on update (PUT) this field is only echoed back when supplied in the request body, otherwise it is null (omit it to leave domains unchanged).

<a href="#">Link to this property</a>

default\_domain\_enabled: optional boolean

When false, the instance is reachable only via a registered custom domain and the default &lt;public\_endpoint\_id&gt;.search.ai.cloudflare.com host returns 404. Requires at least one custom domain. Defaults to true. public\_endpoint\_params is replaced wholesale on update, so resend default\_domain\_enabled on every update to keep the default host off — omitting it resets to true.

<a href="#">Link to this property</a>

enabled: optional boolean

<a href="#">Link to this property</a>

<details>

<summary>

mcp: optional object { description, disabled }

</summary>

description: optional string

<a href="#">Link to this property</a>

disabled: optional boolean

Disable MCP endpoint for this public endpoint.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

rate\_limit: optional object { period\_ms, requests, technique }

</summary>

period\_ms: optional number

maximum3600000

minimum60000

<a href="#">Link to this property</a>

requests: optional number

minimum1

<a href="#">Link to this property</a>

<details>

<summary>

technique: optional "fixed" or "sliding"

</summary>

One of the following:

"fixed"

<a href="#">Link to this property</a>

"sliding"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

search\_endpoint: optional object { disabled }

</summary>

disabled: optional boolean

Disable search endpoint for this public endpoint.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

reranking: optional boolean

<a href="#">Link to this property</a>

reranking\_model: optional string

<a href="#">Link to this property</a>

<details>

<summary>

retrieval\_options: optional object { boost\_by, keyword\_match\_mode }

</summary>

<details>

<summary>

boost\_by: optional array of object { field, direction }

Metadata fields to boost search results by. Each entry specifies a metadata field and an optional direction. Direction defaults to ‘asc’ for numeric/datetime fields and ‘exists’ for text/boolean fields. Fields must match ‘timestamp’ or a defined custom\_metadata field.

</summary>

field: string

Metadata field name to boost by. Use ‘timestamp’ for document freshness, or any custom\_metadata field. Numeric and datetime fields support all four directions (asc, desc, exists, not\_exists); text/boolean fields only support exists/not\_exists.

maxLength64

minLength1

<a href="#">Link to this property</a>

<details>

<summary>

direction: optional "asc" or "desc" or "exists" or "not\_exists"

Boost direction. ‘desc’ = higher values rank higher (e.g. newer timestamps). ‘asc’ = lower values rank higher. ‘exists’ = boost chunks that have the field. ‘not\_exists’ = boost chunks that lack the field. Optional — defaults to ‘asc’ for numeric/datetime fields, ‘exists’ for text/boolean fields.

</summary>

One of the following:

"asc"

<a href="#">Link to this property</a>

"desc"

<a href="#">Link to this property</a>

"exists"

<a href="#">Link to this property</a>

"not\_exists"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

keyword\_match\_mode: optional "and" or "or"

Controls which documents become candidates for BM25 scoring. ‘and’ restricts candidates to documents containing all query terms; ‘or’ includes any document containing at least one term and ranks results according to BM25 relevance. When omitted on an update, the existing stored value stays unchanged; when never set, search falls back to ‘and’.

</summary>

One of the following:

"and"

<a href="#">Link to this property</a>

"or"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

rewrite\_model: optional string

A Workers AI model ID or an AI Gateway model ID compatible with the OpenAI Chat Completions API. An empty string uses the configured or default model.

<a href="#">Link to this property</a>

rewrite\_query: optional boolean

<a href="#">Link to this property</a>

score\_threshold: optional number

Minimum similarity score a chunk must reach to be returned. Defaults to 0.4.

maximum1

minimum0

<a href="#">Link to this property</a>

source: optional string

The R2 bucket name for r2, the website URL for web-crawler, or the D1 database ID (UUID) for d1. A d1 instance also requires token\_id, and the token needs D1 Read permission. The d1 database cannot be changed after creation.

<a href="#">Link to this property</a>

<details>

<summary>

source\_params: optional object { d1, exclude\_items, include\_items, 3 more }

</summary>

<details>

<summary>

d1: optional object { query, template }

D1 source configuration. Required when creating a d1 instance and ignored for other types. For d1, include\_items and exclude\_items match each row’s item key, <code>&lt;id&gt;.md</code>; a submitted source\_params replaces both lists (an omitted list is cleared), so omit source\_params to keep them.

</summary>

query: string

Read-only SELECT query run against the D1 database. It must return an <code>id</code> column that uniquely identifies each row. Columns named <code>title</code> and <code>content</code> set the document title and body, and up to 5 <code>meta_*</code> columns become filterable custom metadata; any other column is indexed as a labelled field. Every sync reads the full result, up to 100,000 rows, with the instance’s token, and those reads count against your D1 usage. Leading and trailing whitespace is trimmed before the query is stored.

maxLength10000

minLength1

<a href="#">Link to this property</a>

<details>

<summary>

template: optional "labelled" or "content\_only" or "key\_value" or "json"

How each row is rendered into the indexed document: labelled renders the title, the labelled fields, then the content; content\_only renders the title and content (labelled fields only when there is no content); key\_value renders every column as name: value; json renders every column as a JSON object.

</summary>

One of the following:

"labelled"

<a href="#">Link to this property</a>

"content\_only"

<a href="#">Link to this property</a>

"key\_value"

<a href="#">Link to this property</a>

"json"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

exclude\_items: optional array of string

List of path patterns to exclude. Uses micromatch glob syntax: \* matches within a path segment, \*\* matches across path segments (e.g., /admin/\*\* matches /admin/users and /admin/settings/advanced). Most accounts have a limit of 10 rules; contact support to raise it.

<a href="#">Link to this property</a>

include\_items: optional array of string

List of path patterns to include. Uses micromatch glob syntax: \* matches within a path segment, \*\* matches across path segments (e.g., /blog/\*\* matches /blog/post and /blog/2024/post). Most accounts have a limit of 10 rules; contact support to raise it.

<a href="#">Link to this property</a>

prefix: optional string

<a href="#">Link to this property</a>

r2\_jurisdiction: optional string

<a href="#">Link to this property</a>

<details>

<summary>

web\_crawler: optional object { discover\_options, parse\_options, parse\_type }

</summary>

<details>

<summary>

discover\_options: optional object { depth, include\_external\_links, include\_subdomains, 3 more }

Options for parse\_type ‘discover’, where Browser Run discovers URLs through link following and sitemaps. Ignored for ‘sitemap’.

</summary>

depth: optional number

Maximum link-follow depth from the seed URL.

maximum100000

minimum1

<a href="#">Link to this property</a>

include\_external\_links: optional boolean

Follow links that point outside the source domain. Must stay <code>false</code> because discover crawls only cover the zone you own.

<a href="#">Link to this property</a>

include\_subdomains: optional boolean

Follow links to subdomains of the source host.

<a href="#">Link to this property</a>

limit: optional number

Maximum number of pages to crawl (1-100000).

maximum100000

minimum1

<a href="#">Link to this property</a>

max\_age: optional number

Maximum content age in seconds to accept (0–604800).

maximum604800

minimum0

<a href="#">Link to this property</a>

<details>

<summary>

source: optional "all" or "sitemaps" or "links"

Where the crawler looks for URLs: ‘sitemaps’ reads sitemap XML only, ‘links’ follows page links only, ‘all’ does both.

</summary>

One of the following:

"all"

<a href="#">Link to this property</a>

"sitemaps"

<a href="#">Link to this property</a>

"links"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

parse\_options: optional object { browser\_rendering\_wait\_until, content\_selector, include\_headers, 3 more }

</summary>

<details>

<summary>

browser\_rendering\_wait\_until: optional "load" or "domcontentloaded" or "networkidle0" or "networkidle2"

Page load event Browser Rendering waits for before capturing content. New web-crawler instances created with <code>parse_options</code> default to <code>networkidle0</code> when this is omitted. When unset, per-page rendering uses <code>networkidle2</code> and discover-mode <code>/crawl</code> uses Browser Rendering’s default. An update that omits <code>source_params</code> keeps the stored value, while one that replaces <code>source_params</code> without it clears it. Use <code>load</code> or <code>domcontentloaded</code> for pages that keep network connections open and never reach network idle. Ignored when <code>use_browser_rendering</code> is false.

</summary>

One of the following:

"load"

<a href="#">Link to this property</a>

"domcontentloaded"

<a href="#">Link to this property</a>

"networkidle0"

<a href="#">Link to this property</a>

"networkidle2"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

content\_selector: optional array of object { path, selector }

List of path-to-selector mappings for extracting specific content from crawled pages. Each entry pairs a URL glob pattern with a CSS selector. The first matching path wins. The crawler stores and indexes only the matched HTML fragment. Omit the field to disable content selection; the API rejects empty arrays.

</summary>

path: string

Glob pattern to match against the page URL path. Uses standard glob syntax: \* matches within a segment, \*\* crosses directories.

maxLength200

minLength1

<a href="#">Link to this property</a>

selector: string

CSS selector to extract content from pages matching the path pattern. Disallowed characters: ;, \`, $, {, }, . Must target a single element; if multiple elements match, the crawler ignores the selector and uses the full page.

maxLength200

minLength1

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

include\_headers: optional map\[string]

Up to 5 custom HTTP headers sent with each crawl request. Names must use RFC-7230 token characters, excluding spaces, colons, and control characters. Values must use HTAB and printable ASCII only, excluding CR and LF.

<a href="#">Link to this property</a>

include\_images: optional boolean

<a href="#">Link to this property</a>

specific\_sitemaps: optional array of string

List of specific sitemap URLs to use for crawling. Only valid when parse\_type is ‘sitemap’.

<a href="#">Link to this property</a>

use\_browser\_rendering: optional boolean

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

parse\_type: optional "sitemap" or "discover"

How the crawler finds URLs. ‘sitemap’ reads XML sitemaps; ‘discover’ follows links recursively and requires the source to belong to a Verified zone on this account.

</summary>

One of the following:

"sitemap"

<a href="#">Link to this property</a>

"discover"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

status: optional string

<a href="#">Link to this property</a>

<details>

<summary>

sync\_interval: optional 900 or 1800 or 3600 or 5 more

Interval between automatic syncs, in seconds. Allowed values: 900 (15min), 1800 (30min), 3600 (1h), 7200 (2h), 14400 (4h), 21600 (6h), 43200 (12h), 86400 (24h). Defaults to 86400 (24h).

</summary>

One of the following:

900

<a href="#">Link to this property</a>

1800

<a href="#">Link to this property</a>

3600

<a href="#">Link to this property</a>

7200

<a href="#">Link to this property</a>

14400

<a href="#">Link to this property</a>

21600

<a href="#">Link to this property</a>

43200

<a href="#">Link to this property</a>

86400

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

token\_id: optional string

formatuuid

<a href="#">Link to this property</a>

<details>

<summary>

type: optional "r2" or "web-crawler" or "d1"

Source type. When omitted or null with a non-blank source, HTTP(S) URLs infer web-crawler and existing R2 bucket names infer r2. A missing or blank source without a type uses managed upload-only storage. d1 is never inferred; it indexes the rows returned by source\_params.d1.query.

</summary>

One of the following:

"r2"

<a href="#">Link to this property</a>

"web-crawler"

<a href="#">Link to this property</a>

"d1"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.instances%20%3E%20(model)%20instance_read_response%20%3E%20(schema)>)

<details>

<summary>

InstanceUpdateResponse object { id, created\_at, modified\_at, 36 more }

</summary>

id: string

AI Search instance ID. Lowercase alphanumeric, hyphens, and underscores.

maxLength64

minLength1

<a href="#">Link to this property</a>

created\_at: string

formatdate-time

<a href="#">Link to this property</a>

modified\_at: string

formatdate-time

<a href="#">Link to this property</a>

ai\_gateway\_id: optional string

<a href="#">Link to this property</a>

ai\_search\_model: optional string

A Workers AI model ID or an AI Gateway model ID compatible with the OpenAI Chat Completions API. An empty string uses the configured or default model.

<a href="#">Link to this property</a>

cache: optional boolean

<a href="#">Link to this property</a>

<details>

<summary>

cache\_threshold: optional "super\_strict\_match" or "close\_enough" or "flexible\_friend" or "anything\_goes"

</summary>

One of the following:

"super\_strict\_match"

<a href="#">Link to this property</a>

"close\_enough"

<a href="#">Link to this property</a>

"flexible\_friend"

<a href="#">Link to this property</a>

"anything\_goes"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

cache\_ttl: optional 600 or 1800 or 3600 or 7 more

Cache entry TTL in seconds. Allowed values: 600 (10min), 1800 (30min), 3600 (1h), 7200 (2h), 21600 (6h), 43200 (12h), 86400 (24h), 172800 (48h), 259200 (72h), 518400 (6d).

</summary>

One of the following:

600

<a href="#">Link to this property</a>

1800

<a href="#">Link to this property</a>

3600

<a href="#">Link to this property</a>

7200

<a href="#">Link to this property</a>

21600

<a href="#">Link to this property</a>

43200

<a href="#">Link to this property</a>

86400

<a href="#">Link to this property</a>

172800

<a href="#">Link to this property</a>

259200

<a href="#">Link to this property</a>

518400

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

chunk\_overlap: optional number

maximum30

minimum0

<a href="#">Link to this property</a>

chunk\_size: optional number

minimum64

<a href="#">Link to this property</a>

created\_by: optional string

<a href="#">Link to this property</a>

<details>

<summary>

custom\_metadata: optional array of object { data\_type, field\_name }

</summary>

<details>

<summary>

data\_type: "text" or "number" or "boolean" or "datetime"

</summary>

One of the following:

"text"

<a href="#">Link to this property</a>

"number"

<a href="#">Link to this property</a>

"boolean"

<a href="#">Link to this property</a>

"datetime"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

field\_name: string

maxLength64

minLength1

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

embedding\_model: optional string

<a href="#">Link to this property</a>

enable: optional boolean

<a href="#">Link to this property</a>

engine\_version: optional number

<a href="#">Link to this property</a>

<details>

<summary>

fusion\_method: optional "max" or "rrf"

</summary>

One of the following:

"max"

<a href="#">Link to this property</a>

"rrf"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

Deprecatedhybrid\_search\_enabled: optional boolean

Deprecated — use index\_method instead. Defaults to true for new instances; set false to create a vector-only instance.

<a href="#">Link to this property</a>

<details>

<summary>

index\_method: optional object { keyword, vector }

Controls which storage backends indexing uses. Defaults to vector and keyword indexing for new instances. When set, both vector and keyword are required.

</summary>

keyword: boolean

Enable keyword (BM25) storage backend.

<a href="#">Link to this property</a>

vector: boolean

Enable vector (embedding) storage backend.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

indexing\_options: optional object { file\_summary, keyword\_tokenizer, use\_ocr }

</summary>

file\_summary: optional boolean

Generates a per-file summary, topics, and keywords during indexing for text files and media transcripts of at least three chunks. The summary and keywords are stored as the item’s context metadata (a context you set is kept), and the topics are added to chunk context headers where they fit. Best effort: a file whose summary fails is indexed without one. The model calls are billed to your account through the instance’s AI Gateway. Changing this triggers a full re-index. Defaults to false.

<a href="#">Link to this property</a>

<details>

<summary>

keyword\_tokenizer: optional "porter" or "trigram"

Tokenizer used for keyword search indexing. porter provides word-level tokenization with Porter stemming (good for natural language queries). trigram enables character-level substring matching (good for partial matches, code, identifiers). Changing this rebuilds the keyword index and triggers a full re-index. Defaults to porter on create; on update, omitting it keeps the current tokenizer.

</summary>

One of the following:

"porter"

<a href="#">Link to this property</a>

"trigram"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

use\_ocr: optional boolean

Enables OCR ingestion for PDFs and images. Changing this triggers a full re-index. Defaults to false.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

last\_activity: optional string

formatdate-time

<a href="#">Link to this property</a>

max\_num\_results: optional number

maximum50

minimum1

<a href="#">Link to this property</a>

<details>

<summary>

metadata: optional object { created\_from\_aisearch\_wizard, created\_from\_emdash\_plugin, worker\_domain }

</summary>

created\_from\_aisearch\_wizard: optional boolean

<a href="#">Link to this property</a>

<details>

<summary>

created\_from\_emdash\_plugin: optional object { type, version }

</summary>

<details>

<summary>

type: "native" or "rest"

</summary>

One of the following:

"native"

<a href="#">Link to this property</a>

"rest"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

version: string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

worker\_domain: optional string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

modified\_by: optional string

<a href="#">Link to this property</a>

namespace: optional string

<a href="#">Link to this property</a>

paused: optional boolean

<a href="#">Link to this property</a>

public\_endpoint\_id: optional string

<a href="#">Link to this property</a>

<details>

<summary>

public\_endpoint\_params: optional object { authorized\_hosts, chat\_completions\_endpoint, custom\_domains, 5 more }

</summary>

authorized\_hosts: optional array of string

<a href="#">Link to this property</a>

<details>

<summary>

chat\_completions\_endpoint: optional object { disabled }

</summary>

disabled: optional boolean

Disable chat completions endpoint for this public endpoint.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

custom\_domains: optional array of string

Custom domain hostnames that alias this public endpoint. GET and create responses return the current set; on update (PUT) this field is only echoed back when supplied in the request body, otherwise it is null (omit it to leave domains unchanged).

<a href="#">Link to this property</a>

default\_domain\_enabled: optional boolean

When false, the instance is reachable only via a registered custom domain and the default &lt;public\_endpoint\_id&gt;.search.ai.cloudflare.com host returns 404. Requires at least one custom domain. Defaults to true. public\_endpoint\_params is replaced wholesale on update, so resend default\_domain\_enabled on every update to keep the default host off — omitting it resets to true.

<a href="#">Link to this property</a>

enabled: optional boolean

<a href="#">Link to this property</a>

<details>

<summary>

mcp: optional object { description, disabled }

</summary>

description: optional string

<a href="#">Link to this property</a>

disabled: optional boolean

Disable MCP endpoint for this public endpoint.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

rate\_limit: optional object { period\_ms, requests, technique }

</summary>

period\_ms: optional number

maximum3600000

minimum60000

<a href="#">Link to this property</a>

requests: optional number

minimum1

<a href="#">Link to this property</a>

<details>

<summary>

technique: optional "fixed" or "sliding"

</summary>

One of the following:

"fixed"

<a href="#">Link to this property</a>

"sliding"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

search\_endpoint: optional object { disabled }

</summary>

disabled: optional boolean

Disable search endpoint for this public endpoint.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

reranking: optional boolean

<a href="#">Link to this property</a>

reranking\_model: optional string

<a href="#">Link to this property</a>

<details>

<summary>

retrieval\_options: optional object { boost\_by, keyword\_match\_mode }

</summary>

<details>

<summary>

boost\_by: optional array of object { field, direction }

Metadata fields to boost search results by. Each entry specifies a metadata field and an optional direction. Direction defaults to ‘asc’ for numeric/datetime fields and ‘exists’ for text/boolean fields. Fields must match ‘timestamp’ or a defined custom\_metadata field.

</summary>

field: string

Metadata field name to boost by. Use ‘timestamp’ for document freshness, or any custom\_metadata field. Numeric and datetime fields support all four directions (asc, desc, exists, not\_exists); text/boolean fields only support exists/not\_exists.

maxLength64

minLength1

<a href="#">Link to this property</a>

<details>

<summary>

direction: optional "asc" or "desc" or "exists" or "not\_exists"

Boost direction. ‘desc’ = higher values rank higher (e.g. newer timestamps). ‘asc’ = lower values rank higher. ‘exists’ = boost chunks that have the field. ‘not\_exists’ = boost chunks that lack the field. Optional — defaults to ‘asc’ for numeric/datetime fields, ‘exists’ for text/boolean fields.

</summary>

One of the following:

"asc"

<a href="#">Link to this property</a>

"desc"

<a href="#">Link to this property</a>

"exists"

<a href="#">Link to this property</a>

"not\_exists"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

keyword\_match\_mode: optional "and" or "or"

Controls which documents become candidates for BM25 scoring. ‘and’ restricts candidates to documents containing all query terms; ‘or’ includes any document containing at least one term and ranks results according to BM25 relevance. When omitted on an update, the existing stored value stays unchanged; when never set, search falls back to ‘and’.

</summary>

One of the following:

"and"

<a href="#">Link to this property</a>

"or"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

rewrite\_model: optional string

A Workers AI model ID or an AI Gateway model ID compatible with the OpenAI Chat Completions API. An empty string uses the configured or default model.

<a href="#">Link to this property</a>

rewrite\_query: optional boolean

<a href="#">Link to this property</a>

score\_threshold: optional number

Minimum similarity score a chunk must reach to be returned. Defaults to 0.4.

maximum1

minimum0

<a href="#">Link to this property</a>

source: optional string

The R2 bucket name for r2, the website URL for web-crawler, or the D1 database ID (UUID) for d1. A d1 instance also requires token\_id, and the token needs D1 Read permission. The d1 database cannot be changed after creation.

<a href="#">Link to this property</a>

<details>

<summary>

source\_params: optional object { d1, exclude\_items, include\_items, 3 more }

</summary>

<details>

<summary>

d1: optional object { query, template }

D1 source configuration. Required when creating a d1 instance and ignored for other types. For d1, include\_items and exclude\_items match each row’s item key, <code>&lt;id&gt;.md</code>; a submitted source\_params replaces both lists (an omitted list is cleared), so omit source\_params to keep them.

</summary>

query: string

Read-only SELECT query run against the D1 database. It must return an <code>id</code> column that uniquely identifies each row. Columns named <code>title</code> and <code>content</code> set the document title and body, and up to 5 <code>meta_*</code> columns become filterable custom metadata; any other column is indexed as a labelled field. Every sync reads the full result, up to 100,000 rows, with the instance’s token, and those reads count against your D1 usage. Leading and trailing whitespace is trimmed before the query is stored.

maxLength10000

minLength1

<a href="#">Link to this property</a>

<details>

<summary>

template: optional "labelled" or "content\_only" or "key\_value" or "json"

How each row is rendered into the indexed document: labelled renders the title, the labelled fields, then the content; content\_only renders the title and content (labelled fields only when there is no content); key\_value renders every column as name: value; json renders every column as a JSON object.

</summary>

One of the following:

"labelled"

<a href="#">Link to this property</a>

"content\_only"

<a href="#">Link to this property</a>

"key\_value"

<a href="#">Link to this property</a>

"json"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

exclude\_items: optional array of string

List of path patterns to exclude. Uses micromatch glob syntax: \* matches within a path segment, \*\* matches across path segments (e.g., /admin/\*\* matches /admin/users and /admin/settings/advanced). Most accounts have a limit of 10 rules; contact support to raise it.

<a href="#">Link to this property</a>

include\_items: optional array of string

List of path patterns to include. Uses micromatch glob syntax: \* matches within a path segment, \*\* matches across path segments (e.g., /blog/\*\* matches /blog/post and /blog/2024/post). Most accounts have a limit of 10 rules; contact support to raise it.

<a href="#">Link to this property</a>

prefix: optional string

<a href="#">Link to this property</a>

r2\_jurisdiction: optional string

<a href="#">Link to this property</a>

<details>

<summary>

web\_crawler: optional object { discover\_options, parse\_options, parse\_type }

</summary>

<details>

<summary>

discover\_options: optional object { depth, include\_external\_links, include\_subdomains, 3 more }

Options for parse\_type ‘discover’, where Browser Run discovers URLs through link following and sitemaps. Ignored for ‘sitemap’.

</summary>

depth: optional number

Maximum link-follow depth from the seed URL.

maximum100000

minimum1

<a href="#">Link to this property</a>

include\_external\_links: optional boolean

Follow links that point outside the source domain. Must stay <code>false</code> because discover crawls only cover the zone you own.

<a href="#">Link to this property</a>

include\_subdomains: optional boolean

Follow links to subdomains of the source host.

<a href="#">Link to this property</a>

limit: optional number

Maximum number of pages to crawl (1-100000).

maximum100000

minimum1

<a href="#">Link to this property</a>

max\_age: optional number

Maximum content age in seconds to accept (0–604800).

maximum604800

minimum0

<a href="#">Link to this property</a>

<details>

<summary>

source: optional "all" or "sitemaps" or "links"

Where the crawler looks for URLs: ‘sitemaps’ reads sitemap XML only, ‘links’ follows page links only, ‘all’ does both.

</summary>

One of the following:

"all"

<a href="#">Link to this property</a>

"sitemaps"

<a href="#">Link to this property</a>

"links"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

parse\_options: optional object { browser\_rendering\_wait\_until, content\_selector, include\_headers, 3 more }

</summary>

<details>

<summary>

browser\_rendering\_wait\_until: optional "load" or "domcontentloaded" or "networkidle0" or "networkidle2"

Page load event Browser Rendering waits for before capturing content. New web-crawler instances created with <code>parse_options</code> default to <code>networkidle0</code> when this is omitted. When unset, per-page rendering uses <code>networkidle2</code> and discover-mode <code>/crawl</code> uses Browser Rendering’s default. An update that omits <code>source_params</code> keeps the stored value, while one that replaces <code>source_params</code> without it clears it. Use <code>load</code> or <code>domcontentloaded</code> for pages that keep network connections open and never reach network idle. Ignored when <code>use_browser_rendering</code> is false.

</summary>

One of the following:

"load"

<a href="#">Link to this property</a>

"domcontentloaded"

<a href="#">Link to this property</a>

"networkidle0"

<a href="#">Link to this property</a>

"networkidle2"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

content\_selector: optional array of object { path, selector }

List of path-to-selector mappings for extracting specific content from crawled pages. Each entry pairs a URL glob pattern with a CSS selector. The first matching path wins. The crawler stores and indexes only the matched HTML fragment. Omit the field to disable content selection; the API rejects empty arrays.

</summary>

path: string

Glob pattern to match against the page URL path. Uses standard glob syntax: \* matches within a segment, \*\* crosses directories.

maxLength200

minLength1

<a href="#">Link to this property</a>

selector: string

CSS selector to extract content from pages matching the path pattern. Disallowed characters: ;, \`, $, {, }, . Must target a single element; if multiple elements match, the crawler ignores the selector and uses the full page.

maxLength200

minLength1

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

include\_headers: optional map\[string]

Up to 5 custom HTTP headers sent with each crawl request. Names must use RFC-7230 token characters, excluding spaces, colons, and control characters. Values must use HTAB and printable ASCII only, excluding CR and LF.

<a href="#">Link to this property</a>

include\_images: optional boolean

<a href="#">Link to this property</a>

specific\_sitemaps: optional array of string

List of specific sitemap URLs to use for crawling. Only valid when parse\_type is ‘sitemap’.

<a href="#">Link to this property</a>

use\_browser\_rendering: optional boolean

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

parse\_type: optional "sitemap" or "discover"

How the crawler finds URLs. ‘sitemap’ reads XML sitemaps; ‘discover’ follows links recursively and requires the source to belong to a Verified zone on this account.

</summary>

One of the following:

"sitemap"

<a href="#">Link to this property</a>

"discover"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

status: optional string

<a href="#">Link to this property</a>

<details>

<summary>

sync\_interval: optional 900 or 1800 or 3600 or 5 more

Interval between automatic syncs, in seconds. Allowed values: 900 (15min), 1800 (30min), 3600 (1h), 7200 (2h), 14400 (4h), 21600 (6h), 43200 (12h), 86400 (24h). Defaults to 86400 (24h).

</summary>

One of the following:

900

<a href="#">Link to this property</a>

1800

<a href="#">Link to this property</a>

3600

<a href="#">Link to this property</a>

7200

<a href="#">Link to this property</a>

14400

<a href="#">Link to this property</a>

21600

<a href="#">Link to this property</a>

43200

<a href="#">Link to this property</a>

86400

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

token\_id: optional string

formatuuid

<a href="#">Link to this property</a>

<details>

<summary>

type: optional "r2" or "web-crawler" or "d1"

Source type. When omitted or null with a non-blank source, HTTP(S) URLs infer web-crawler and existing R2 bucket names infer r2. A missing or blank source without a type uses managed upload-only storage. d1 is never inferred; it indexes the rows returned by source\_params.d1.query.

</summary>

One of the following:

"r2"

<a href="#">Link to this property</a>

"web-crawler"

<a href="#">Link to this property</a>

"d1"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.instances%20%3E%20(model)%20instance_update_response%20%3E%20(schema)>)

<details>

<summary>

InstanceDeleteResponse object { id, created\_at, modified\_at, 36 more }

</summary>

id: string

AI Search instance ID. Lowercase alphanumeric, hyphens, and underscores.

maxLength64

minLength1

<a href="#">Link to this property</a>

created\_at: string

formatdate-time

<a href="#">Link to this property</a>

modified\_at: string

formatdate-time

<a href="#">Link to this property</a>

ai\_gateway\_id: optional string

<a href="#">Link to this property</a>

ai\_search\_model: optional string

A Workers AI model ID or an AI Gateway model ID compatible with the OpenAI Chat Completions API. An empty string uses the configured or default model.

<a href="#">Link to this property</a>

cache: optional boolean

<a href="#">Link to this property</a>

<details>

<summary>

cache\_threshold: optional "super\_strict\_match" or "close\_enough" or "flexible\_friend" or "anything\_goes"

</summary>

One of the following:

"super\_strict\_match"

<a href="#">Link to this property</a>

"close\_enough"

<a href="#">Link to this property</a>

"flexible\_friend"

<a href="#">Link to this property</a>

"anything\_goes"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

cache\_ttl: optional 600 or 1800 or 3600 or 7 more

Cache entry TTL in seconds. Allowed values: 600 (10min), 1800 (30min), 3600 (1h), 7200 (2h), 21600 (6h), 43200 (12h), 86400 (24h), 172800 (48h), 259200 (72h), 518400 (6d).

</summary>

One of the following:

600

<a href="#">Link to this property</a>

1800

<a href="#">Link to this property</a>

3600

<a href="#">Link to this property</a>

7200

<a href="#">Link to this property</a>

21600

<a href="#">Link to this property</a>

43200

<a href="#">Link to this property</a>

86400

<a href="#">Link to this property</a>

172800

<a href="#">Link to this property</a>

259200

<a href="#">Link to this property</a>

518400

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

chunk\_overlap: optional number

maximum30

minimum0

<a href="#">Link to this property</a>

chunk\_size: optional number

minimum64

<a href="#">Link to this property</a>

created\_by: optional string

<a href="#">Link to this property</a>

<details>

<summary>

custom\_metadata: optional array of object { data\_type, field\_name }

</summary>

<details>

<summary>

data\_type: "text" or "number" or "boolean" or "datetime"

</summary>

One of the following:

"text"

<a href="#">Link to this property</a>

"number"

<a href="#">Link to this property</a>

"boolean"

<a href="#">Link to this property</a>

"datetime"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

field\_name: string

maxLength64

minLength1

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

embedding\_model: optional string

<a href="#">Link to this property</a>

enable: optional boolean

<a href="#">Link to this property</a>

engine\_version: optional number

<a href="#">Link to this property</a>

<details>

<summary>

fusion\_method: optional "max" or "rrf"

</summary>

One of the following:

"max"

<a href="#">Link to this property</a>

"rrf"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

Deprecatedhybrid\_search\_enabled: optional boolean

Deprecated — use index\_method instead. Defaults to true for new instances; set false to create a vector-only instance.

<a href="#">Link to this property</a>

<details>

<summary>

index\_method: optional object { keyword, vector }

Controls which storage backends indexing uses. Defaults to vector and keyword indexing for new instances. When set, both vector and keyword are required.

</summary>

keyword: boolean

Enable keyword (BM25) storage backend.

<a href="#">Link to this property</a>

vector: boolean

Enable vector (embedding) storage backend.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

indexing\_options: optional object { file\_summary, keyword\_tokenizer, use\_ocr }

</summary>

file\_summary: optional boolean

Generates a per-file summary, topics, and keywords during indexing for text files and media transcripts of at least three chunks. The summary and keywords are stored as the item’s context metadata (a context you set is kept), and the topics are added to chunk context headers where they fit. Best effort: a file whose summary fails is indexed without one. The model calls are billed to your account through the instance’s AI Gateway. Changing this triggers a full re-index. Defaults to false.

<a href="#">Link to this property</a>

<details>

<summary>

keyword\_tokenizer: optional "porter" or "trigram"

Tokenizer used for keyword search indexing. porter provides word-level tokenization with Porter stemming (good for natural language queries). trigram enables character-level substring matching (good for partial matches, code, identifiers). Changing this rebuilds the keyword index and triggers a full re-index. Defaults to porter on create; on update, omitting it keeps the current tokenizer.

</summary>

One of the following:

"porter"

<a href="#">Link to this property</a>

"trigram"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

use\_ocr: optional boolean

Enables OCR ingestion for PDFs and images. Changing this triggers a full re-index. Defaults to false.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

last\_activity: optional string

formatdate-time

<a href="#">Link to this property</a>

max\_num\_results: optional number

maximum50

minimum1

<a href="#">Link to this property</a>

<details>

<summary>

metadata: optional object { created\_from\_aisearch\_wizard, created\_from\_emdash\_plugin, worker\_domain }

</summary>

created\_from\_aisearch\_wizard: optional boolean

<a href="#">Link to this property</a>

<details>

<summary>

created\_from\_emdash\_plugin: optional object { type, version }

</summary>

<details>

<summary>

type: "native" or "rest"

</summary>

One of the following:

"native"

<a href="#">Link to this property</a>

"rest"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

version: string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

worker\_domain: optional string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

modified\_by: optional string

<a href="#">Link to this property</a>

namespace: optional string

<a href="#">Link to this property</a>

paused: optional boolean

<a href="#">Link to this property</a>

public\_endpoint\_id: optional string

<a href="#">Link to this property</a>

<details>

<summary>

public\_endpoint\_params: optional object { authorized\_hosts, chat\_completions\_endpoint, custom\_domains, 5 more }

</summary>

authorized\_hosts: optional array of string

<a href="#">Link to this property</a>

<details>

<summary>

chat\_completions\_endpoint: optional object { disabled }

</summary>

disabled: optional boolean

Disable chat completions endpoint for this public endpoint.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

custom\_domains: optional array of string

Custom domain hostnames that alias this public endpoint. GET and create responses return the current set; on update (PUT) this field is only echoed back when supplied in the request body, otherwise it is null (omit it to leave domains unchanged).

<a href="#">Link to this property</a>

default\_domain\_enabled: optional boolean

When false, the instance is reachable only via a registered custom domain and the default &lt;public\_endpoint\_id&gt;.search.ai.cloudflare.com host returns 404. Requires at least one custom domain. Defaults to true. public\_endpoint\_params is replaced wholesale on update, so resend default\_domain\_enabled on every update to keep the default host off — omitting it resets to true.

<a href="#">Link to this property</a>

enabled: optional boolean

<a href="#">Link to this property</a>

<details>

<summary>

mcp: optional object { description, disabled }

</summary>

description: optional string

<a href="#">Link to this property</a>

disabled: optional boolean

Disable MCP endpoint for this public endpoint.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

rate\_limit: optional object { period\_ms, requests, technique }

</summary>

period\_ms: optional number

maximum3600000

minimum60000

<a href="#">Link to this property</a>

requests: optional number

minimum1

<a href="#">Link to this property</a>

<details>

<summary>

technique: optional "fixed" or "sliding"

</summary>

One of the following:

"fixed"

<a href="#">Link to this property</a>

"sliding"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

search\_endpoint: optional object { disabled }

</summary>

disabled: optional boolean

Disable search endpoint for this public endpoint.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

reranking: optional boolean

<a href="#">Link to this property</a>

reranking\_model: optional string

<a href="#">Link to this property</a>

<details>

<summary>

retrieval\_options: optional object { boost\_by, keyword\_match\_mode }

</summary>

<details>

<summary>

boost\_by: optional array of object { field, direction }

Metadata fields to boost search results by. Each entry specifies a metadata field and an optional direction. Direction defaults to ‘asc’ for numeric/datetime fields and ‘exists’ for text/boolean fields. Fields must match ‘timestamp’ or a defined custom\_metadata field.

</summary>

field: string

Metadata field name to boost by. Use ‘timestamp’ for document freshness, or any custom\_metadata field. Numeric and datetime fields support all four directions (asc, desc, exists, not\_exists); text/boolean fields only support exists/not\_exists.

maxLength64

minLength1

<a href="#">Link to this property</a>

<details>

<summary>

direction: optional "asc" or "desc" or "exists" or "not\_exists"

Boost direction. ‘desc’ = higher values rank higher (e.g. newer timestamps). ‘asc’ = lower values rank higher. ‘exists’ = boost chunks that have the field. ‘not\_exists’ = boost chunks that lack the field. Optional — defaults to ‘asc’ for numeric/datetime fields, ‘exists’ for text/boolean fields.

</summary>

One of the following:

"asc"

<a href="#">Link to this property</a>

"desc"

<a href="#">Link to this property</a>

"exists"

<a href="#">Link to this property</a>

"not\_exists"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

keyword\_match\_mode: optional "and" or "or"

Controls which documents become candidates for BM25 scoring. ‘and’ restricts candidates to documents containing all query terms; ‘or’ includes any document containing at least one term and ranks results according to BM25 relevance. When omitted on an update, the existing stored value stays unchanged; when never set, search falls back to ‘and’.

</summary>

One of the following:

"and"

<a href="#">Link to this property</a>

"or"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

rewrite\_model: optional string

A Workers AI model ID or an AI Gateway model ID compatible with the OpenAI Chat Completions API. An empty string uses the configured or default model.

<a href="#">Link to this property</a>

rewrite\_query: optional boolean

<a href="#">Link to this property</a>

score\_threshold: optional number

Minimum similarity score a chunk must reach to be returned. Defaults to 0.4.

maximum1

minimum0

<a href="#">Link to this property</a>

source: optional string

The R2 bucket name for r2, the website URL for web-crawler, or the D1 database ID (UUID) for d1. A d1 instance also requires token\_id, and the token needs D1 Read permission. The d1 database cannot be changed after creation.

<a href="#">Link to this property</a>

<details>

<summary>

source\_params: optional object { d1, exclude\_items, include\_items, 3 more }

</summary>

<details>

<summary>

d1: optional object { query, template }

D1 source configuration. Required when creating a d1 instance and ignored for other types. For d1, include\_items and exclude\_items match each row’s item key, <code>&lt;id&gt;.md</code>; a submitted source\_params replaces both lists (an omitted list is cleared), so omit source\_params to keep them.

</summary>

query: string

Read-only SELECT query run against the D1 database. It must return an <code>id</code> column that uniquely identifies each row. Columns named <code>title</code> and <code>content</code> set the document title and body, and up to 5 <code>meta_*</code> columns become filterable custom metadata; any other column is indexed as a labelled field. Every sync reads the full result, up to 100,000 rows, with the instance’s token, and those reads count against your D1 usage. Leading and trailing whitespace is trimmed before the query is stored.

maxLength10000

minLength1

<a href="#">Link to this property</a>

<details>

<summary>

template: optional "labelled" or "content\_only" or "key\_value" or "json"

How each row is rendered into the indexed document: labelled renders the title, the labelled fields, then the content; content\_only renders the title and content (labelled fields only when there is no content); key\_value renders every column as name: value; json renders every column as a JSON object.

</summary>

One of the following:

"labelled"

<a href="#">Link to this property</a>

"content\_only"

<a href="#">Link to this property</a>

"key\_value"

<a href="#">Link to this property</a>

"json"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

exclude\_items: optional array of string

List of path patterns to exclude. Uses micromatch glob syntax: \* matches within a path segment, \*\* matches across path segments (e.g., /admin/\*\* matches /admin/users and /admin/settings/advanced). Most accounts have a limit of 10 rules; contact support to raise it.

<a href="#">Link to this property</a>

include\_items: optional array of string

List of path patterns to include. Uses micromatch glob syntax: \* matches within a path segment, \*\* matches across path segments (e.g., /blog/\*\* matches /blog/post and /blog/2024/post). Most accounts have a limit of 10 rules; contact support to raise it.

<a href="#">Link to this property</a>

prefix: optional string

<a href="#">Link to this property</a>

r2\_jurisdiction: optional string

<a href="#">Link to this property</a>

<details>

<summary>

web\_crawler: optional object { discover\_options, parse\_options, parse\_type }

</summary>

<details>

<summary>

discover\_options: optional object { depth, include\_external\_links, include\_subdomains, 3 more }

Options for parse\_type ‘discover’, where Browser Run discovers URLs through link following and sitemaps. Ignored for ‘sitemap’.

</summary>

depth: optional number

Maximum link-follow depth from the seed URL.

maximum100000

minimum1

<a href="#">Link to this property</a>

include\_external\_links: optional boolean

Follow links that point outside the source domain. Must stay <code>false</code> because discover crawls only cover the zone you own.

<a href="#">Link to this property</a>

include\_subdomains: optional boolean

Follow links to subdomains of the source host.

<a href="#">Link to this property</a>

limit: optional number

Maximum number of pages to crawl (1-100000).

maximum100000

minimum1

<a href="#">Link to this property</a>

max\_age: optional number

Maximum content age in seconds to accept (0–604800).

maximum604800

minimum0

<a href="#">Link to this property</a>

<details>

<summary>

source: optional "all" or "sitemaps" or "links"

Where the crawler looks for URLs: ‘sitemaps’ reads sitemap XML only, ‘links’ follows page links only, ‘all’ does both.

</summary>

One of the following:

"all"

<a href="#">Link to this property</a>

"sitemaps"

<a href="#">Link to this property</a>

"links"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

parse\_options: optional object { browser\_rendering\_wait\_until, content\_selector, include\_headers, 3 more }

</summary>

<details>

<summary>

browser\_rendering\_wait\_until: optional "load" or "domcontentloaded" or "networkidle0" or "networkidle2"

Page load event Browser Rendering waits for before capturing content. New web-crawler instances created with <code>parse_options</code> default to <code>networkidle0</code> when this is omitted. When unset, per-page rendering uses <code>networkidle2</code> and discover-mode <code>/crawl</code> uses Browser Rendering’s default. An update that omits <code>source_params</code> keeps the stored value, while one that replaces <code>source_params</code> without it clears it. Use <code>load</code> or <code>domcontentloaded</code> for pages that keep network connections open and never reach network idle. Ignored when <code>use_browser_rendering</code> is false.

</summary>

One of the following:

"load"

<a href="#">Link to this property</a>

"domcontentloaded"

<a href="#">Link to this property</a>

"networkidle0"

<a href="#">Link to this property</a>

"networkidle2"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

content\_selector: optional array of object { path, selector }

List of path-to-selector mappings for extracting specific content from crawled pages. Each entry pairs a URL glob pattern with a CSS selector. The first matching path wins. The crawler stores and indexes only the matched HTML fragment. Omit the field to disable content selection; the API rejects empty arrays.

</summary>

path: string

Glob pattern to match against the page URL path. Uses standard glob syntax: \* matches within a segment, \*\* crosses directories.

maxLength200

minLength1

<a href="#">Link to this property</a>

selector: string

CSS selector to extract content from pages matching the path pattern. Disallowed characters: ;, \`, $, {, }, . Must target a single element; if multiple elements match, the crawler ignores the selector and uses the full page.

maxLength200

minLength1

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

include\_headers: optional map\[string]

Up to 5 custom HTTP headers sent with each crawl request. Names must use RFC-7230 token characters, excluding spaces, colons, and control characters. Values must use HTAB and printable ASCII only, excluding CR and LF.

<a href="#">Link to this property</a>

include\_images: optional boolean

<a href="#">Link to this property</a>

specific\_sitemaps: optional array of string

List of specific sitemap URLs to use for crawling. Only valid when parse\_type is ‘sitemap’.

<a href="#">Link to this property</a>

use\_browser\_rendering: optional boolean

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

parse\_type: optional "sitemap" or "discover"

How the crawler finds URLs. ‘sitemap’ reads XML sitemaps; ‘discover’ follows links recursively and requires the source to belong to a Verified zone on this account.

</summary>

One of the following:

"sitemap"

<a href="#">Link to this property</a>

"discover"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

status: optional string

<a href="#">Link to this property</a>

<details>

<summary>

sync\_interval: optional 900 or 1800 or 3600 or 5 more

Interval between automatic syncs, in seconds. Allowed values: 900 (15min), 1800 (30min), 3600 (1h), 7200 (2h), 14400 (4h), 21600 (6h), 43200 (12h), 86400 (24h). Defaults to 86400 (24h).

</summary>

One of the following:

900

<a href="#">Link to this property</a>

1800

<a href="#">Link to this property</a>

3600

<a href="#">Link to this property</a>

7200

<a href="#">Link to this property</a>

14400

<a href="#">Link to this property</a>

21600

<a href="#">Link to this property</a>

43200

<a href="#">Link to this property</a>

86400

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

token\_id: optional string

formatuuid

<a href="#">Link to this property</a>

<details>

<summary>

type: optional "r2" or "web-crawler" or "d1"

Source type. When omitted or null with a non-blank source, HTTP(S) URLs infer web-crawler and existing R2 bucket names infer r2. A missing or blank source without a type uses managed upload-only storage. d1 is never inferred; it indexes the rows returned by source\_params.d1.query.

</summary>

One of the following:

"r2"

<a href="#">Link to this property</a>

"web-crawler"

<a href="#">Link to this property</a>

"d1"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.instances%20%3E%20(model)%20instance_delete_response%20%3E%20(schema)>)

<details>

<summary>

InstanceStatsResponse object { completed, degraded, engine, 8 more }

</summary>

completed: optional number

<a href="#">Link to this property</a>

degraded: optional boolean

True when the API cannot compute status counts (e.g. the legacy stats query exceeded the D1 statement-size limit). The response omits counts in this case.

<a href="#">Link to this property</a>

<details>

<summary>

engine: optional object { r2, vectorize }

Engine-specific metadata. Present only for managed (v3) instances.

</summary>

<details>

<summary>

r2: optional object { metadataSizeBytes, objectCount, payloadSizeBytes }

R2 bucket storage usage in bytes.

</summary>

metadataSizeBytes: number

<a href="#">Link to this property</a>

objectCount: number

<a href="#">Link to this property</a>

payloadSizeBytes: number

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

vectorize: optional object { dimensions, vectorsCount }

Vectorize index metadata (dimensions, vector count).

</summary>

dimensions: number

<a href="#">Link to this property</a>

vectorsCount: number

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

error: optional number

<a href="#">Link to this property</a>

file\_embed\_errors: optional map\[unknown]

<a href="#">Link to this property</a>

index\_source\_errors: optional map\[unknown]

<a href="#">Link to this property</a>

last\_activity: optional string

formatdate-time

<a href="#">Link to this property</a>

outdated: optional number

<a href="#">Link to this property</a>

queued: optional number

<a href="#">Link to this property</a>

running: optional number

<a href="#">Link to this property</a>

skipped: optional number

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.instances%20%3E%20(model)%20instance_stats_response%20%3E%20(schema)>)

<details>

<summary>

InstanceSearchResponse object { chunks, query\_kind, search\_query }

</summary>

<details>

<summary>

chunks: array of object { id, score, text, 6 more }

</summary>

id: string

<a href="#">Link to this property</a>

score: number

maximum1

minimum0

<a href="#">Link to this property</a>

text: string

<a href="#">Link to this property</a>

type: string

<a href="#">Link to this property</a>

<details>

<summary>

item: optional object { key, metadata, timestamp }

</summary>

key: string

<a href="#">Link to this property</a>

metadata: optional map\[unknown]

<a href="#">Link to this property</a>

timestamp: optional number

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

media\_end\_ms: optional number

Audio/video transcript chunks only: end, in milliseconds from the start of the media (whole seconds), of the last transcript section the matched chunk covers. Describes the matched chunk before any context expansion, not the expanded <code>text</code>.

minimum0

<a href="#">Link to this property</a>

media\_start\_ms: optional number

Audio/video transcript chunks only: start, in milliseconds from the start of the media (whole seconds), of the transcript section the matched chunk begins in. Describes the matched chunk before any context expansion, not the expanded <code>text</code>.

minimum0

<a href="#">Link to this property</a>

<details>

<summary>

scoring\_details: optional object { fusion\_method, keyword\_rank, keyword\_score, 3 more }

</summary>

<details>

<summary>

fusion\_method: optional "rrf" or "max"

</summary>

One of the following:

"rrf"

<a href="#">Link to this property</a>

"max"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

keyword\_rank: optional number

<a href="#">Link to this property</a>

keyword\_score: optional number

minimum0

<a href="#">Link to this property</a>

reranking\_score: optional number

maximum1

minimum0

<a href="#">Link to this property</a>

vector\_rank: optional number

<a href="#">Link to this property</a>

vector\_score: optional number

maximum1

minimum0

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

source\_media\_type: optional "audio" or "video"

Audio/video transcript chunks only: type of the source media file. Omitted for all other chunks.

</summary>

One of the following:

"audio"

<a href="#">Link to this property</a>

"video"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

query\_kind: "text" or "image" or "multimodal"

</summary>

One of the following:

"text"

<a href="#">Link to this property</a>

"image"

<a href="#">Link to this property</a>

"multimodal"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

search\_query: optional string

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.instances%20%3E%20(model)%20instance_search_response%20%3E%20(schema)>)

<details>

<summary>

InstanceChatCompletionsResponse object { choices, chunks, id, 2 more }

</summary>

<details>

<summary>

choices: array of object { message, index }

</summary>

<details>

<summary>

message: object { content, role }

</summary>

<details>

<summary>

content: string or array of object { text, type } or object { image\_url, type } or object { file, type } or string

</summary>

One of the following:

string

<a href="#">Link to this property</a>

<details>

<summary>

array of object { text, type } or object { image\_url, type } or object { file, type }

</summary>

One of the following:

<details>

<summary>

object { text, type }

</summary>

text: string

minLength1

<a href="#">Link to this property</a>

type: "text"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

object { image\_url, type }

</summary>

<details>

<summary>

image\_url: object { url }

</summary>

url: string

maxLength20971520

minLength1

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

type: "image\_url"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

object { file, type }

</summary>

<details>

<summary>

file: object { filename, file\_data, file\_id }

</summary>

filename: string

maxLength255

minLength1

<a href="#">Link to this property</a>

file\_data: optional string

maxLength13981144

minLength1

<a href="#">Link to this property</a>

file\_id: optional string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

type: "file"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

role: "system" or "developer" or "user" or 2 more

</summary>

One of the following:

"system"

<a href="#">Link to this property</a>

"developer"

<a href="#">Link to this property</a>

"user"

<a href="#">Link to this property</a>

"assistant"

<a href="#">Link to this property</a>

"tool"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

index: optional number

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

chunks: array of object { id, score, text, 6 more }

</summary>

id: string

<a href="#">Link to this property</a>

score: number

maximum1

minimum0

<a href="#">Link to this property</a>

text: string

<a href="#">Link to this property</a>

type: string

<a href="#">Link to this property</a>

<details>

<summary>

item: optional object { key, metadata, timestamp }

</summary>

key: string

<a href="#">Link to this property</a>

metadata: optional map\[unknown]

<a href="#">Link to this property</a>

timestamp: optional number

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

media\_end\_ms: optional number

Audio/video transcript chunks only: end, in milliseconds from the start of the media (whole seconds), of the last transcript section the matched chunk covers. Describes the matched chunk before any context expansion, not the expanded <code>text</code>.

minimum0

<a href="#">Link to this property</a>

media\_start\_ms: optional number

Audio/video transcript chunks only: start, in milliseconds from the start of the media (whole seconds), of the transcript section the matched chunk begins in. Describes the matched chunk before any context expansion, not the expanded <code>text</code>.

minimum0

<a href="#">Link to this property</a>

<details>

<summary>

scoring\_details: optional object { fusion\_method, keyword\_rank, keyword\_score, 3 more }

</summary>

<details>

<summary>

fusion\_method: optional "rrf" or "max"

</summary>

One of the following:

"rrf"

<a href="#">Link to this property</a>

"max"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

keyword\_rank: optional number

<a href="#">Link to this property</a>

keyword\_score: optional number

minimum0

<a href="#">Link to this property</a>

reranking\_score: optional number

maximum1

minimum0

<a href="#">Link to this property</a>

vector\_rank: optional number

<a href="#">Link to this property</a>

vector\_score: optional number

maximum1

minimum0

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

source\_media\_type: optional "audio" or "video"

Audio/video transcript chunks only: type of the source media file. Omitted for all other chunks.

</summary>

One of the following:

"audio"

<a href="#">Link to this property</a>

"video"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

id: optional string

<a href="#">Link to this property</a>

model: optional string

<a href="#">Link to this property</a>

object: optional string

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.instances%20%3E%20(model)%20instance_chat_completions_response%20%3E%20(schema)>)

#### AI SearchInstancesJobs

##### [List Jobs](https://developers.cloudflare.com/api/resources/ai_search/subresources/instances/subresources/jobs/methods/list)

Deprecated

GET/accounts/{account\_id}/ai-search/instances/{id}/jobs

##### [Create new job](https://developers.cloudflare.com/api/resources/ai_search/subresources/instances/subresources/jobs/methods/create)

Deprecated

POST/accounts/{account\_id}/ai-search/instances/{id}/jobs

##### [Get a Job Details](https://developers.cloudflare.com/api/resources/ai_search/subresources/instances/subresources/jobs/methods/get)

Deprecated

GET/accounts/{account\_id}/ai-search/instances/{id}/jobs/{job\_id}

##### [List Job Logs](https://developers.cloudflare.com/api/resources/ai_search/subresources/instances/subresources/jobs/methods/logs)

Deprecated

GET/accounts/{account\_id}/ai-search/instances/{id}/jobs/{job\_id}/logs

##### ModelsExpand Collapse

<details>

<summary>

JobListResponse object { id, source, description, 4 more }

</summary>

id: string

<a href="#">Link to this property</a>

<details>

<summary>

source: "user" or "schedule"

</summary>

One of the following:

"user"

<a href="#">Link to this property</a>

"schedule"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

description: optional string

<a href="#">Link to this property</a>

end\_reason: optional string

<a href="#">Link to this property</a>

ended\_at: optional string

<a href="#">Link to this property</a>

last\_seen\_at: optional string

<a href="#">Link to this property</a>

started\_at: optional string

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.instances.jobs%20%3E%20(model)%20job_list_response%20%3E%20(schema)>)

<details>

<summary>

JobCreateResponse object { id, source, description, 4 more }

</summary>

id: string

<a href="#">Link to this property</a>

<details>

<summary>

source: "user" or "schedule"

</summary>

One of the following:

"user"

<a href="#">Link to this property</a>

"schedule"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

description: optional string

<a href="#">Link to this property</a>

end\_reason: optional string

<a href="#">Link to this property</a>

ended\_at: optional string

<a href="#">Link to this property</a>

last\_seen\_at: optional string

<a href="#">Link to this property</a>

started\_at: optional string

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.instances.jobs%20%3E%20(model)%20job_create_response%20%3E%20(schema)>)

<details>

<summary>

JobGetResponse object { id, source, description, 4 more }

</summary>

id: string

<a href="#">Link to this property</a>

<details>

<summary>

source: "user" or "schedule"

</summary>

One of the following:

"user"

<a href="#">Link to this property</a>

"schedule"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

description: optional string

<a href="#">Link to this property</a>

end\_reason: optional string

<a href="#">Link to this property</a>

ended\_at: optional string

<a href="#">Link to this property</a>

last\_seen\_at: optional string

<a href="#">Link to this property</a>

started\_at: optional string

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.instances.jobs%20%3E%20(model)%20job_get_response%20%3E%20(schema)>)

<details>

<summary>

JobLogsResponse = array of object { id, created\_at, message, message\_type }

</summary>

id: number

<a href="#">Link to this property</a>

created\_at: number

<a href="#">Link to this property</a>

message: string

<a href="#">Link to this property</a>

message\_type: number

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.instances.jobs%20%3E%20(model)%20job_logs_response%20%3E%20(schema)>)

#### AI SearchTokens

##### [List tokens](https://developers.cloudflare.com/api/resources/ai_search/subresources/tokens/methods/list)

GET/accounts/{account\_id}/ai-search/tokens

##### [Create a token](https://developers.cloudflare.com/api/resources/ai_search/subresources/tokens/methods/create)

POST/accounts/{account\_id}/ai-search/tokens

##### [Get a token](https://developers.cloudflare.com/api/resources/ai_search/subresources/tokens/methods/read)

GET/accounts/{account\_id}/ai-search/tokens/{id}

##### [Update a token](https://developers.cloudflare.com/api/resources/ai_search/subresources/tokens/methods/update)

PUT/accounts/{account\_id}/ai-search/tokens/{id}

##### [Delete a token](https://developers.cloudflare.com/api/resources/ai_search/subresources/tokens/methods/delete)

DELETE/accounts/{account\_id}/ai-search/tokens/{id}

##### ModelsExpand Collapse

<details>

<summary>

TokenListResponse object { id, cf\_api\_id, created\_at, 6 more }

</summary>

id: string

formatuuid

<a href="#">Link to this property</a>

cf\_api\_id: string

<a href="#">Link to this property</a>

created\_at: string

formatdate-time

<a href="#">Link to this property</a>

modified\_at: string

formatdate-time

<a href="#">Link to this property</a>

name: string

<a href="#">Link to this property</a>

created\_by: optional string

<a href="#">Link to this property</a>

enabled: optional boolean

<a href="#">Link to this property</a>

legacy: optional boolean

<a href="#">Link to this property</a>

modified\_by: optional string

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.tokens%20%3E%20(model)%20token_list_response%20%3E%20(schema)>)

<details>

<summary>

TokenCreateResponse object { id, cf\_api\_id, created\_at, 6 more }

</summary>

id: string

formatuuid

<a href="#">Link to this property</a>

cf\_api\_id: string

<a href="#">Link to this property</a>

created\_at: string

formatdate-time

<a href="#">Link to this property</a>

modified\_at: string

formatdate-time

<a href="#">Link to this property</a>

name: string

<a href="#">Link to this property</a>

created\_by: optional string

<a href="#">Link to this property</a>

enabled: optional boolean

<a href="#">Link to this property</a>

legacy: optional boolean

<a href="#">Link to this property</a>

modified\_by: optional string

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.tokens%20%3E%20(model)%20token_create_response%20%3E%20(schema)>)

<details>

<summary>

TokenReadResponse object { id, cf\_api\_id, created\_at, 6 more }

</summary>

id: string

formatuuid

<a href="#">Link to this property</a>

cf\_api\_id: string

<a href="#">Link to this property</a>

created\_at: string

formatdate-time

<a href="#">Link to this property</a>

modified\_at: string

formatdate-time

<a href="#">Link to this property</a>

name: string

<a href="#">Link to this property</a>

created\_by: optional string

<a href="#">Link to this property</a>

enabled: optional boolean

<a href="#">Link to this property</a>

legacy: optional boolean

<a href="#">Link to this property</a>

modified\_by: optional string

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.tokens%20%3E%20(model)%20token_read_response%20%3E%20(schema)>)

<details>

<summary>

TokenUpdateResponse object { id, cf\_api\_id, created\_at, 6 more }

</summary>

id: string

formatuuid

<a href="#">Link to this property</a>

cf\_api\_id: string

<a href="#">Link to this property</a>

created\_at: string

formatdate-time

<a href="#">Link to this property</a>

modified\_at: string

formatdate-time

<a href="#">Link to this property</a>

name: string

<a href="#">Link to this property</a>

created\_by: optional string

<a href="#">Link to this property</a>

enabled: optional boolean

<a href="#">Link to this property</a>

legacy: optional boolean

<a href="#">Link to this property</a>

modified\_by: optional string

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_search.tokens%20%3E%20(model)%20token_update_response%20%3E%20(schema)>)

TokenDeleteResponse = unknown

[Link to this property](#)%20ai_search.tokens%20%3E%20(model)%20token_delete_response%20%3E%20(schema)>)