---
agent:
  instructions: "Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown."
  endpoint: "https://developers.cloudflare.com/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://developers.cloudflare.com/ai-search/how-to/search-for-agents/"
title: Create a Network Quality Test authorization token
---

[Skip to content](#_top)

[API Reference](https://developers.cloudflare.com/api)

[Network Quality](https://developers.cloudflare.com/api/resources/network_quality)

[Tokens](https://developers.cloudflare.com/api/resources/network_quality/subresources/tokens)

Copy Markdown

Open in **Claude**Open in **ChatGPT**Open in **Cursor**

---

**Copy MarkdownView as Markdown**

# Create a Network Quality Test authorization token

POST/accounts/{account\_id}/networkquality/token

Issues an authorization token for a Network Quality Test client.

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

`Network Quality Write`

##### P ath ParametersExpand Collapse

account\_id: string

Cloudflare account identifier.

[Link to this property](#)%20network_quality.tokens%20%3E%20(method)%20create%20%3E%20(params)%20default%20%3E%20(param)%20account_id%20%3E%20(schema)>)

##### Body ParametersJSONExpand Collapse

bytes: number

Customer-defined byte budget signed into the token for downstream enforcement and billing

exclusiveMinimum

maximum34359738368

minimum0

[Link to this property](#)%20network_quality.tokens%20%3E%20(method)%20create%20%3E%20(params)%200%20%3E%20(param)%20bytes%20%3E%20(schema)>)

eyeball\_id: string

[Link to this property](#)%20network_quality.tokens%20%3E%20(method)%20create%20%3E%20(params)%200%20%3E%20(param)%20eyeball_id%20%3E%20(schema)>)

source\_ips: optional array of string

[Link to this property](#)%20network_quality.tokens%20%3E%20(method)%20create%20%3E%20(params)%200%20%3E%20(param)%20source_ips%20%3E%20(schema)>)

##### ReturnsExpand Collapse

errors: array of string

[Link to this property](#)%20network_quality.tokens%20%3E%20(method)%20create%20%3E%20(network%20schema)%20%3E%20(property)%20errors>)

messages: array of string

[Link to this property](#)%20network_quality.tokens%20%3E%20(method)%20create%20%3E%20(network%20schema)%20%3E%20(property)%20messages>)

<details>

<summary>

result: object { token }

</summary>

token: string

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20network_quality.tokens%20%3E%20(method)%20create%20%3E%20(network%20schema)%20%3E%20(property)%20result>)

success: true

[Link to this property](#)%20network_quality.tokens%20%3E%20(method)%20create%20%3E%20(network%20schema)%20%3E%20(property)%20success>)

### Create a Network Quality Test authorization token

HTTP

HTTPTypeScriptPythonGoTerraform

```
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/networkquality/token \
    -H 'Content-Type: application/json' \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -d '{
          "bytes": 1,
          "eyeball_id": "eyeball-7f3a",
          "source_ips": [
            "203.0.113.42",
            "2001:db8::/32"
          ]
        }'
```

200 example

```
{
  "errors": [],
  "messages": [],
  "result": {
    "token": "eyJhbGciOiJFUzI1NiIsInR5cCI6ImNmc3BlZWQrand0Iiwia2lkIjoiMDAwMDAwMDAtMDAwMC00MDAwLTgwMDAtMDAwMDAwMDAwMDAwIn0.eyJzdWIiOiIwMDAwMDAwMC0wMDAwLTQwMDAtODAwMC0wMDAwMDAwMDAwMDAiLCJleWViYWxsX2lkIjoiZXllYmFsbC03ZjNhIiwic291cmNlX2lwcyI6WyIyMDMuMC4xMTMuNDIiLCIyMDAxOmRiODo6LzMyIl0sImlzcyI6InVybjpjbG91ZGZsYXJlOmNmc3BlZWQtYXBpOnN0YWdpbmciLCJhdWQiOiJ1cm46Y2xvdWRmbGFyZTpzcGVlZHRlc3Q6c3RhZ2luZyIsImp0aSI6IjAwMDAwMDAwLTAwMDAtNDAwMC04MDAwLTAwMDAwMDAwMDAwMCIsImlhdCI6MTc2NzIyNTYwMCwiZXhwIjoxNzY3MjI2MjAwLCJieXRlcyI6MTAwMDAwMDAwMH0.AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA"
  },
  "success": true
}
```

##### Returns Examples

200 example

```
{
  "errors": [],
  "messages": [],
  "result": {
    "token": "eyJhbGciOiJFUzI1NiIsInR5cCI6ImNmc3BlZWQrand0Iiwia2lkIjoiMDAwMDAwMDAtMDAwMC00MDAwLTgwMDAtMDAwMDAwMDAwMDAwIn0.eyJzdWIiOiIwMDAwMDAwMC0wMDAwLTQwMDAtODAwMC0wMDAwMDAwMDAwMDAiLCJleWViYWxsX2lkIjoiZXllYmFsbC03ZjNhIiwic291cmNlX2lwcyI6WyIyMDMuMC4xMTMuNDIiLCIyMDAxOmRiODo6LzMyIl0sImlzcyI6InVybjpjbG91ZGZsYXJlOmNmc3BlZWQtYXBpOnN0YWdpbmciLCJhdWQiOiJ1cm46Y2xvdWRmbGFyZTpzcGVlZHRlc3Q6c3RhZ2luZyIsImp0aSI6IjAwMDAwMDAwLTAwMDAtNDAwMC04MDAwLTAwMDAwMDAwMDAwMCIsImlhdCI6MTc2NzIyNTYwMCwiZXhwIjoxNzY3MjI2MjAwLCJieXRlcyI6MTAwMDAwMDAwMH0.AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA"
  },
  "success": true
}
```