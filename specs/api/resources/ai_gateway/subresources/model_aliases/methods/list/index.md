---
agent:
  instructions: "Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown."
  endpoint: "https://developers.cloudflare.com/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://developers.cloudflare.com/ai-search/how-to/search-for-agents/"
title: List model aliases
---

[Skip to content](#_top)

[API Reference](https://developers.cloudflare.com/api)

[AI Gateway](https://developers.cloudflare.com/api/resources/ai_gateway)

[Model Aliases](https://developers.cloudflare.com/api/resources/ai_gateway/subresources/model_aliases)

Copy Markdown

Open in **Claude**Open in **ChatGPT**Open in **Cursor**

---

**Copy MarkdownView as Markdown**

# List model aliases

GET/accounts/{account\_id}/ai-gateway/gateways/{gateway\_id}/model\_aliases

Lists the model aliases configured on a gateway, sorted by name.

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

`AI Gateway Metadata Read` `AI Search Index Engine` `Auto Rag Write Run Engine` `AI Gateway Write` `AI Gateway Read`

##### P ath ParametersExpand Collapse

account\_id: string

[Link to this property](#)%20ai_gateway.model_aliases%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20account_id%20%3E%20(schema)>)

gateway\_id: string

[Link to this property](#)%20ai_gateway.model_aliases%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20gateway_id%20%3E%20(schema)>)

##### Q uery ParametersExpand Collapse

page: optional number

minimum1

[Link to this property](#)%20ai_gateway.model_aliases%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20page%20%3E%20(schema)>)

per\_page: optional number

maximum100

minimum1

[Link to this property](#)%20ai_gateway.model_aliases%20%3E%20(method)%20list%20%3E%20(params)%20default%20%3E%20(param)%20per_page%20%3E%20(schema)>)

##### ReturnsExpand Collapse

<details>

<summary>

result: array of object { id, created\_at, gateway\_id, 4 more }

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

[Link to this property](#)%20ai_gateway.model_aliases%20%3E%20(method)%20list%20%3E%20(network%20schema)%20%3E%20(property)%20result>)

<details>

<summary>

result\_info: object { count, page, per\_page, total\_count }

</summary>

count: number

<a href="#">Link to this property</a>

page: number

<a href="#">Link to this property</a>

per\_page: number

<a href="#">Link to this property</a>

total\_count: number

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_gateway.model_aliases%20%3E%20(method)%20list%20%3E%20(network%20schema)%20%3E%20(property)%20result_info>)

success: true

[Link to this property](#)%20ai_gateway.model_aliases%20%3E%20(method)%20list%20%3E%20(network%20schema)%20%3E%20(property)%20success>)

### List model aliases

HTTP

HTTPTypeScriptPythonGoTerraform

```
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/gateways/$GATEWAY_ID/model_aliases \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

200 example

```
{
  "result": [
    {
      "id": "id",
      "created_at": 0,
      "gateway_id": "gateway_id",
      "models": [
        {
          "model": "x",
          "providers": [
            "x"
          ]
        }
      ],
      "name": "x",
      "updated_at": 0,
      "routing": {
        "algorithm": "preferred",
        "mode": "cost"
      }
    }
  ],
  "result_info": {
    "count": 0,
    "page": 0,
    "per_page": 0,
    "total_count": 0
  },
  "success": true
}
```

##### Returns Examples

200 example

```
{
  "result": [
    {
      "id": "id",
      "created_at": 0,
      "gateway_id": "gateway_id",
      "models": [
        {
          "model": "x",
          "providers": [
            "x"
          ]
        }
      ],
      "name": "x",
      "updated_at": 0,
      "routing": {
        "algorithm": "preferred",
        "mode": "cost"
      }
    }
  ],
  "result_info": {
    "count": 0,
    "page": 0,
    "per_page": 0,
    "total_count": 0
  },
  "success": true
}
```