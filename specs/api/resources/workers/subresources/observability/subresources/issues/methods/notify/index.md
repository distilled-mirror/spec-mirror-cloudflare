---
agent:
  instructions: "Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown."
  endpoint: "https://developers.cloudflare.com/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://developers.cloudflare.com/ai-search/how-to/search-for-agents/"
title: Notify about an issue
---

[Skip to content](#_top)

[API Reference](https://developers.cloudflare.com/api)

[Workers](https://developers.cloudflare.com/api/resources/workers)

[Observability](https://developers.cloudflare.com/api/resources/workers/subresources/observability)

[Issues](https://developers.cloudflare.com/api/resources/workers/subresources/observability/subresources/issues)

Copy Markdown

Open in **Claude**Open in **ChatGPT**Open in **Cursor**

---

**Copy MarkdownView as Markdown**

# Notify about an issue

POST/accounts/{account\_id}/workers/observability/issues/{issueId}/notification-runs

Send the issue to one ANS policy, or every matching Real-Time Issue policy when no policy ID is provided.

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

[Link to this property](#)%20workers.observability.issues%20%3E%20(method)%20notify%20%3E%20(params)%20default%20%3E%20(param)%20account_id%20%3E%20(schema)>)

issueId: string

minLength1

[Link to this property](#)%20workers.observability.issues%20%3E%20(method)%20notify%20%3E%20(params)%20default%20%3E%20(param)%20issueId%20%3E%20(schema)>)

##### Body ParametersJSONExpand Collapse

policyId: optional string

maxLength200

minLength1

[Link to this property](#)%20workers.observability.issues%20%3E%20(method)%20notify%20%3E%20(params)%200%20%3E%20(param)%20policyId%20%3E%20(schema)>)

##### ReturnsExpand Collapse

<details>

<summary>

errors: array of object { message }

</summary>

message: string

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20workers.observability.issues%20%3E%20(method)%20notify%20%3E%20(network%20schema)%20%3E%20(property)%20errors>)

<details>

<summary>

messages: array of object { message }

</summary>

message: "Successful request"

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20workers.observability.issues%20%3E%20(method)%20notify%20%3E%20(network%20schema)%20%3E%20(property)%20messages>)

<details>

<summary>

result: object { run }

</summary>

<details>

<summary>

run: object { id, created, inactivitySeconds, 13 more }

</summary>

id: string

<a href="#">Link to this property</a>

created: number

<a href="#">Link to this property</a>

inactivitySeconds: number

<a href="#">Link to this property</a>

<details>

<summary>

initiatedBy: "automatic" or "manual"

</summary>

One of the following:

"automatic"

<a href="#">Link to this property</a>

"manual"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

issueCount: number

<a href="#">Link to this property</a>

issueId: string

<a href="#">Link to this property</a>

lastError: string

<a href="#">Link to this property</a>

policyId: string

<a href="#">Link to this property</a>

<details>

<summary>

status: "pending" or "succeeded" or "failed"

</summary>

One of the following:

"pending"

<a href="#">Link to this property</a>

"succeeded"

<a href="#">Link to this property</a>

"failed"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

terminalAt: number

<a href="#">Link to this property</a>

threshold: number

<a href="#">Link to this property</a>

automationId: optional string

<a href="#">Link to this property</a>

automationName: optional string

<a href="#">Link to this property</a>

automationRevision: optional number

<a href="#">Link to this property</a>

<details>

<summary>

scope: optional "account" or "service"

</summary>

One of the following:

"account"

<a href="#">Link to this property</a>

"service"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

triggerType: optional "occurrence\_threshold" or "recurrence\_after\_inactivity"

</summary>

One of the following:

"occurrence\_threshold"

<a href="#">Link to this property</a>

"recurrence\_after\_inactivity"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20workers.observability.issues%20%3E%20(method)%20notify%20%3E%20(network%20schema)%20%3E%20(property)%20result>)

success: true

[Link to this property](#)%20workers.observability.issues%20%3E%20(method)%20notify%20%3E%20(network%20schema)%20%3E%20(property)%20success>)

### Notify about an issue

HTTP

HTTPTypeScriptPythonGoTerraform

```
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/observability/issues/$ISSUE_ID/notification-runs \
    -H 'Content-Type: application/json' \
    -H "X-Auth-Email: $CLOUDFLARE_EMAIL" \
    -H "X-Auth-Key: $CLOUDFLARE_API_KEY" \
    -d '{}'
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
      "message": "Successful request"
    }
  ],
  "result": {
    "run": {
      "id": "id",
      "created": 0,
      "inactivitySeconds": 0,
      "initiatedBy": "automatic",
      "issueCount": 0,
      "issueId": "issueId",
      "lastError": "lastError",
      "policyId": "policyId",
      "status": "pending",
      "terminalAt": 0,
      "threshold": 0,
      "automationId": "automationId",
      "automationName": "automationName",
      "automationRevision": 0,
      "scope": "account",
      "triggerType": "occurrence_threshold"
    }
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
      "message": "Successful request"
    }
  ],
  "result": {
    "run": {
      "id": "id",
      "created": 0,
      "inactivitySeconds": 0,
      "initiatedBy": "automatic",
      "issueCount": 0,
      "issueId": "issueId",
      "lastError": "lastError",
      "policyId": "policyId",
      "status": "pending",
      "terminalAt": 0,
      "threshold": 0,
      "automationId": "automationId",
      "automationName": "automationName",
      "automationRevision": 0,
      "scope": "account",
      "triggerType": "occurrence_threshold"
    }
  },
  "success": true
}
```