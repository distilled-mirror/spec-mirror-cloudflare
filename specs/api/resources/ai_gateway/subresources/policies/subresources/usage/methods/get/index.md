---
agent:
  instructions: "Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown."
  endpoint: "https://developers.cloudflare.com/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://developers.cloudflare.com/ai-search/how-to/search-for-agents/"
title: Get policy usage
---

[Skip to content](#_top)

[API Reference](https://developers.cloudflare.com/api)

[AI Gateway](https://developers.cloudflare.com/api/resources/ai_gateway)

[Policies](https://developers.cloudflare.com/api/resources/ai_gateway/subresources/policies)

[Usage](https://developers.cloudflare.com/api/resources/ai_gateway/subresources/policies/subresources/usage)

Copy Markdown

Open in **Claude**Open in **ChatGPT**Open in **Cursor**

---

**Copy MarkdownView as Markdown**

# Get policy usage

GET/accounts/{account\_id}/ai-gateway/gateways/{gateway\_id}/policies/{id}/usage

Returns the spend and request count a policy matched in a time range, broken down by each value of the policy’s actor dimensions. Costs are in USD. Without `end`, the range ends now. Without `start`, it starts at the beginning of the last `period` that starts before `end` for a `named-interval` limit, `window` seconds before `end` for a `fixed` or `sliding` limit, or 7 days before `end` for any other policy, and never more than 90 days before `end`. The range can’t exceed 90 days.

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

The account ID.

[Link to this property](#)%20ai_gateway.policies.usage%20%3E%20(method)%20get%20%3E%20(params)%20default%20%3E%20(param)%20account_id%20%3E%20(schema)>)

gateway\_id: string

The gateway ID.

[Link to this property](#)%20ai_gateway.policies.usage%20%3E%20(method)%20get%20%3E%20(params)%20default%20%3E%20(param)%20gateway_id%20%3E%20(schema)>)

id: string

The policy ID.

[Link to this property](#)%20ai_gateway.policies.usage%20%3E%20(method)%20get%20%3E%20(params)%20default%20%3E%20(param)%20id%20%3E%20(schema)>)

##### Q uery ParametersExpand Collapse

end: optional string

The end of the range. Defaults to now.

formatdate-time

[Link to this property](#)%20ai_gateway.policies.usage%20%3E%20(method)%20get%20%3E%20(params)%20default%20%3E%20(param)%20end%20%3E%20(schema)>)

start: optional string

The start of the range. The operation describes the default.

formatdate-time

[Link to this property](#)%20ai_gateway.policies.usage%20%3E%20(method)%20get%20%3E%20(params)%20default%20%3E%20(param)%20start%20%3E%20(schema)>)

##### ReturnsExpand Collapse

<details>

<summary>

result: object { end, start, total\_cost, 2 more }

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

[Link to this property](#)%20ai_gateway.policies.usage%20%3E%20(method)%20get%20%3E%20(network%20schema)%20%3E%20(property)%20result>)

success: true

Whether the request succeeded.

[Link to this property](#)%20ai_gateway.policies.usage%20%3E%20(method)%20get%20%3E%20(network%20schema)%20%3E%20(property)%20success>)

### Get policy usage

HTTP

HTTPTypeScriptPythonGoTerraform

```
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/gateways/$GATEWAY_ID/policies/$ID/usage \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

200 example

```
{
  "result": {
    "end": "2019-12-27T18:11:19.117Z",
    "start": "2019-12-27T18:11:19.117Z",
    "total_cost": 0,
    "total_requests": 0,
    "usage_by_dimension": {
      "foo": [
        {
          "cost": 0,
          "requests": 0,
          "value": "value"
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
    "end": "2019-12-27T18:11:19.117Z",
    "start": "2019-12-27T18:11:19.117Z",
    "total_cost": 0,
    "total_requests": 0,
    "usage_by_dimension": {
      "foo": [
        {
          "cost": 0,
          "requests": 0,
          "value": "value"
        }
      ]
    }
  },
  "success": true
}
```