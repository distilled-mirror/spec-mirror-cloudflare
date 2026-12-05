---
agent:
  instructions: "Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown."
  endpoint: "https://developers.cloudflare.com/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://developers.cloudflare.com/ai-search/how-to/search-for-agents/"
title: Create Destination
---

[Skip to content](#_top)

[API Reference](https://developers.cloudflare.com/api)

[Workers](https://developers.cloudflare.com/api/resources/workers)

[Observability](https://developers.cloudflare.com/api/resources/workers/subresources/observability)

[Destinations](https://developers.cloudflare.com/api/resources/workers/subresources/observability/subresources/destinations)

Copy Markdown

Open in **Claude**Open in **ChatGPT**Open in **Cursor**

---

**Copy MarkdownView as Markdown**

# Create Destination

POST/accounts/{account\_id}/workers/observability/destinations

Create a new Workers Observability Telemetry Destination.

##### Security

<details>

<summary>API Email + API Key</summary>



The previous authorization scheme for interacting with the Cloudflare API, used in conjunction with a Global API key.

**Example:**<code>X-Auth-Email: user@example.com</code>

The previous authorization scheme for interacting with the Cloudflare API. When possible, use API tokens instead of Global API keys.

**Example:**<code>X-Auth-Key: 144c9defac04969c7bfad8efaa8ea194</code>

</details>

<details>

<summary>API Token</summary>



The preferred authorization scheme for interacting with the Cloudflare API. <a href="https://developers.cloudflare.com/fundamentals/api/get-started/create-token/">Create a token</a>.

**Example:**<code>Authorization: Bearer Sn3lZJTBX6kkg7OdcBUAxOO963GEIyGQqnFTOFYY</code>

</details>

<details>

<summary>User Service Key</summary>



Used when interacting with the Origin CA certificates API. <a href="https://developers.cloudflare.com/fundamentals/api/get-started/ca-keys/#viewchange-your-origin-ca-keys">View/change your key</a>.

**Example:**<code>X-Auth-User-Service-Key: v1.0-144c9defac04969c7bfad8ef-631a41d003a32d25fe878081ef365c49503f7fada600da935e2851a1c7326084b85cbf6429c4b859de8475731dc92a9c329631e6d59e6c73da7b198497172b4cefe071d90d0f5d2719</code>

</details>

##### Accepted Permissions (at least one required)

`Observability Write` `Workers Observability Write`

##### P ath ParametersExpand Collapse

account\_id: string

Identifier.

maxLength32

[Link to this property](#)%20workers.observability.destinations%20%3E%20(method)%20create%20%3E%20(params)%20default%20%3E%20(param)%20account_id%20%3E%20(schema)>)

##### Body ParametersJSONExpand Collapse

<details>

<summary>

configuration: object { headers, logpushDataset, type, url }

</summary>

headers: map\[string]

<a href="#">Link to this property</a>

<details>

<summary>

logpushDataset: "opentelemetry-traces" or "opentelemetry-logs" or "opentelemetry-metrics"

</summary>

One of the following:

"opentelemetry-traces"

<a href="#">Link to this property</a>

"opentelemetry-logs"

<a href="#">Link to this property</a>

"opentelemetry-metrics"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

type: "logpush"

<a href="#">Link to this property</a>

url: string

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20workers.observability.destinations%20%3E%20(method)%20create%20%3E%20(params)%200%20%3E%20(param)%20configuration%20%3E%20(schema)>)

enabled: boolean

[Link to this property](#)%20workers.observability.destinations%20%3E%20(method)%20create%20%3E%20(params)%200%20%3E%20(param)%20enabled%20%3E%20(schema)>)

name: string

[Link to this property](#)%20workers.observability.destinations%20%3E%20(method)%20create%20%3E%20(params)%200%20%3E%20(param)%20name%20%3E%20(schema)>)

skipPreflightCheck: optional boolean

[Link to this property](#)%20workers.observability.destinations%20%3E%20(method)%20create%20%3E%20(params)%200%20%3E%20(param)%20skipPreflightCheck%20%3E%20(schema)>)

##### ReturnsExpand Collapse

<details>

<summary>

errors: array of object { message }

</summary>

message: string

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20workers.observability.destinations%20%3E%20(method)%20create%20%3E%20(network%20schema)%20%3E%20(property)%20errors>)

<details>

<summary>

messages: array of object { message }

</summary>

message: "Resource created"

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20workers.observability.destinations%20%3E%20(method)%20create%20%3E%20(network%20schema)%20%3E%20(property)%20messages>)

<details>

<summary>

result: object { configuration, enabled, name, 2 more }

</summary>

<details>

<summary>

configuration: object { headers, jobStatus, logpushDataset, 2 more }

</summary>

headers: map\[string]

<a href="#">Link to this property</a>

<details>

<summary>

jobStatus: object { error\_message, last\_complete, last\_error }

</summary>

error\_message: string

<a href="#">Link to this property</a>

last\_complete: string

<a href="#">Link to this property</a>

last\_error: string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

logpushDataset: "opentelemetry-traces" or "opentelemetry-logs" or "opentelemetry-metrics"

</summary>

One of the following:

"opentelemetry-traces"

<a href="#">Link to this property</a>

"opentelemetry-logs"

<a href="#">Link to this property</a>

"opentelemetry-metrics"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

type: "logpush"

<a href="#">Link to this property</a>

url: string

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

enabled: boolean

<a href="#">Link to this property</a>

name: string

<a href="#">Link to this property</a>

scripts: array of string

<a href="#">Link to this property</a>

slug: string

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20workers.observability.destinations%20%3E%20(method)%20create%20%3E%20(network%20schema)%20%3E%20(property)%20result>)

success: true

[Link to this property](#)%20workers.observability.destinations%20%3E%20(method)%20create%20%3E%20(network%20schema)%20%3E%20(property)%20success>)

### Create Destination

HTTP

HTTPTypeScriptPythonGoTerraform

```
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/observability/destinations \
    -H 'Content-Type: application/json' \
    -H "X-Auth-Email: $CLOUDFLARE_EMAIL" \
    -H "X-Auth-Key: $CLOUDFLARE_API_KEY" \
    -d '{
          "configuration": {
            "headers": {
              "foo": "string"
            },
            "logpushDataset": "opentelemetry-traces",
            "type": "logpush",
            "url": "url"
          },
          "enabled": true,
          "name": "name"
        }'
```

200 example

```
{
  "errors": [
    {
      "message": "message"
    }
  ],
  "messages": [
    {
      "message": "Resource created"
    }
  ],
  "result": {
    "configuration": {
      "headers": {
        "foo": "string"
      },
      "jobStatus": {
        "error_message": "error_message",
        "last_complete": "last_complete",
        "last_error": "last_error"
      },
      "logpushDataset": "opentelemetry-traces",
      "type": "logpush",
      "url": "url"
    },
    "enabled": true,
    "name": "name",
    "scripts": [
      "string"
    ],
    "slug": "slug"
  },
  "success": true
}
```

##### Returns Examples

200 example

```
{
  "errors": [
    {
      "message": "message"
    }
  ],
  "messages": [
    {
      "message": "Resource created"
    }
  ],
  "result": {
    "configuration": {
      "headers": {
        "foo": "string"
      },
      "jobStatus": {
        "error_message": "error_message",
        "last_complete": "last_complete",
        "last_error": "last_error"
      },
      "logpushDataset": "opentelemetry-traces",
      "type": "logpush",
      "url": "url"
    },
    "enabled": true,
    "name": "name",
    "scripts": [
      "string"
    ],
    "slug": "slug"
  },
  "success": true
}
```