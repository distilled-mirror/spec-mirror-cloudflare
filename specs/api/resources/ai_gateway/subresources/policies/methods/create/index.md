---
agent:
  instructions: "Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown."
  endpoint: "https://developers.cloudflare.com/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://developers.cloudflare.com/ai-search/how-to/search-for-agents/"
title: Create a policy
---

[Skip to content](#_top)

[API Reference](https://developers.cloudflare.com/api)

[AI Gateway](https://developers.cloudflare.com/api/resources/ai_gateway)

[Policies](https://developers.cloudflare.com/api/resources/ai_gateway/subresources/policies)

Copy Markdown

Open in **Claude**Open in **ChatGPT**Open in **Cursor**

---

**Copy MarkdownView as Markdown**

# Create a policy

POST/accounts/{account\_id}/ai-gateway/gateways/{gateway\_id}/policies

Creates a policy on a gateway. It applies to requests as soon as it’s created. A gateway can have up to 100 policies.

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

`AI Search Index Engine` `Auto Rag Write Run Engine` `AI Gateway Write`

##### P ath ParametersExpand Collapse

account\_id: string

The account ID.

[Link to this property](#)%20ai_gateway.policies%20%3E%20(method)%20create%20%3E%20(params)%20default%20%3E%20(param)%20account_id%20%3E%20(schema)>)

gateway\_id: string

The gateway ID.

[Link to this property](#)%20ai_gateway.policies%20%3E%20(method)%20create%20%3E%20(params)%20default%20%3E%20(param)%20gateway_id%20%3E%20(schema)>)

##### Body ParametersJSONExpand Collapse

<details>

<summary>

action: object { type } or object { type, except } or object { amount, technique, type, 3 more }

What the policy does to matching requests.

</summary>

One of the following:

<details>

<summary>

Type object { type }

</summary>

type: "no-limit"

Allow matching requests with no limit.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

object { type, except }

</summary>

type: "block"

Block matching requests.

<a href="#">Link to this property</a>

except: optional boolean

When true, block requests that do not match <code>resource</code> instead.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

object { amount, technique, type, 3 more }

</summary>

amount: number

The spend limit in USD.

exclusiveMinimum

minimum0

<a href="#">Link to this property</a>

<details>

<summary>

technique: "fixed" or "sliding" or "named-interval"

How the limit resets: <code>sliding</code> covers the last <code>window</code> seconds, <code>fixed</code> resets every <code>window</code> seconds, and <code>named-interval</code> resets at the start of each <code>period</code>.

</summary>

One of the following:

"fixed"

<a href="#">Link to this property</a>

"sliding"

<a href="#">Link to this property</a>

"named-interval"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

type: "limit"

Limit spend over a time window or a calendar period.

<a href="#">Link to this property</a>

<details>

<summary>

alerts: optional array of object { percentage }

Up to 5 alerts. Only for <code>named-interval</code>.

</summary>

percentage: number

The share of the limit, in whole percent, at which to alert.

maximum100

minimum1

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

period: optional "monthly" or "weekly" or "daily" or "hourly"

A UTC calendar period. Required for <code>named-interval</code>, and only for it.

</summary>

One of the following:

"monthly"

<a href="#">Link to this property</a>

"weekly"

<a href="#">Link to this property</a>

"daily"

<a href="#">Link to this property</a>

"hourly"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

window: optional number

The window length in seconds. Required for <code>fixed</code> and <code>sliding</code>, and only for them.

exclusiveMinimum

minimum0

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_gateway.policies%20%3E%20(method)%20create%20%3E%20(params)%200%20%3E%20(param)%20action%20%3E%20(schema)>)

actor: string

Who the policy applies to: a template whose `{…}` parts are CEL, such as `{cf.user.email}`. Each value gets its own spend limit.

[Link to this property](#)%20ai_gateway.policies%20%3E%20(method)%20create%20%3E%20(params)%200%20%3E%20(param)%20actor%20%3E%20(schema)>)

condition: string

A CEL expression over `cf` and `metadata`; the policy applies when it is true.

[Link to this property](#)%20ai_gateway.policies%20%3E%20(method)%20create%20%3E%20(params)%200%20%3E%20(param)%20condition%20%3E%20(schema)>)

name: string

A label for the policy.

[Link to this property](#)%20ai_gateway.policies%20%3E%20(method)%20create%20%3E%20(params)%200%20%3E%20(param)%20name%20%3E%20(schema)>)

<details>

<summary>

resource: object { models, providers }

The requests the policy applies to. Omit both fields to match every request.

</summary>

models: optional array of string

The models to match. Omit to match every model.

<a href="#">Link to this property</a>

providers: optional array of string

The providers to match. Omit to match every provider. With <code>models</code>, list exactly one.

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_gateway.policies%20%3E%20(method)%20create%20%3E%20(params)%200%20%3E%20(param)%20resource%20%3E%20(schema)>)

enabled: optional boolean

Whether the policy applies to requests. Defaults to true.

[Link to this property](#)%20ai_gateway.policies%20%3E%20(method)%20create%20%3E%20(params)%200%20%3E%20(param)%20enabled%20%3E%20(schema)>)

##### ReturnsExpand Collapse

<details>

<summary>

result: object { id, action, actor, 6 more }

The policy.

</summary>

id: string

The policy ID.

formatuuid

<a href="#">Link to this property</a>

<details>

<summary>

action: object { type } or object { type, except } or object { amount, technique, type, 3 more }

What the policy does to matching requests.

</summary>

One of the following:

<details>

<summary>

Type object { type }

</summary>

type: "no-limit"

Allow matching requests with no limit.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

object { type, except }

</summary>

type: "block"

Block matching requests.

<a href="#">Link to this property</a>

except: optional boolean

When true, block requests that do not match <code>resource</code> instead.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

object { amount, technique, type, 3 more }

</summary>

amount: number

The spend limit in USD.

exclusiveMinimum

minimum0

<a href="#">Link to this property</a>

<details>

<summary>

technique: "fixed" or "sliding" or "named-interval"

How the limit resets: <code>sliding</code> covers the last <code>window</code> seconds, <code>fixed</code> resets every <code>window</code> seconds, and <code>named-interval</code> resets at the start of each <code>period</code>.

</summary>

One of the following:

"fixed"

<a href="#">Link to this property</a>

"sliding"

<a href="#">Link to this property</a>

"named-interval"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

type: "limit"

Limit spend over a time window or a calendar period.

<a href="#">Link to this property</a>

<details>

<summary>

alerts: optional array of object { percentage }

Up to 5 alerts. Only for <code>named-interval</code>.

</summary>

percentage: number

The share of the limit, in whole percent, at which to alert.

maximum100

minimum1

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

<details>

<summary>

period: optional "monthly" or "weekly" or "daily" or "hourly"

A UTC calendar period. Required for <code>named-interval</code>, and only for it.

</summary>

One of the following:

"monthly"

<a href="#">Link to this property</a>

"weekly"

<a href="#">Link to this property</a>

"daily"

<a href="#">Link to this property</a>

"hourly"

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

window: optional number

The window length in seconds. Required for <code>fixed</code> and <code>sliding</code>, and only for them.

exclusiveMinimum

minimum0

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

actor: string

Who the policy applies to: a template whose <code>{…}</code> parts are CEL, such as <code>{cf.user.email}</code>. Each value gets its own spend limit.

<a href="#">Link to this property</a>

condition: string

A CEL expression over <code>cf</code> and <code>metadata</code>; the policy applies when it is true.

<a href="#">Link to this property</a>

created\_at: string

When the policy was created.

formatdate-time

<a href="#">Link to this property</a>

enabled: boolean

Whether the policy applies to requests.

<a href="#">Link to this property</a>

modified\_at: string

When the policy was last changed.

formatdate-time

<a href="#">Link to this property</a>

name: string

A label for the policy.

<a href="#">Link to this property</a>

<details>

<summary>

resource: object { models, providers }

The requests the policy applies to. Omit both fields to match every request.

</summary>

models: optional array of string

The models to match. Omit to match every model.

<a href="#">Link to this property</a>

providers: optional array of string

The providers to match. Omit to match every provider. With <code>models</code>, list exactly one.

<a href="#">Link to this property</a>

</details>

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_gateway.policies%20%3E%20(method)%20create%20%3E%20(network%20schema)%20%3E%20(property)%20result>)

success: true

Whether the request succeeded.

[Link to this property](#)%20ai_gateway.policies%20%3E%20(method)%20create%20%3E%20(network%20schema)%20%3E%20(property)%20success>)

### Create a policy

HTTP

HTTPTypeScriptPythonGoTerraform

```
curl https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/gateways/$GATEWAY_ID/policies \
    -H 'Content-Type: application/json' \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -d '{
          "action": {
            "type": "no-limit"
          },
          "actor": "actor",
          "condition": "condition",
          "name": "name",
          "resource": {}
        }'
```

200 example

```
{
  "result": {
    "id": "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    "action": {
      "type": "no-limit"
    },
    "actor": "actor",
    "condition": "condition",
    "created_at": "2019-12-27T18:11:19.117Z",
    "enabled": true,
    "modified_at": "2019-12-27T18:11:19.117Z",
    "name": "name",
    "resource": {
      "models": [
        "string"
      ],
      "providers": [
        "string"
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
    "id": "182bd5e5-6e1a-4fe4-a799-aa6d9a6ab26e",
    "action": {
      "type": "no-limit"
    },
    "actor": "actor",
    "condition": "condition",
    "created_at": "2019-12-27T18:11:19.117Z",
    "enabled": true,
    "modified_at": "2019-12-27T18:11:19.117Z",
    "name": "name",
    "resource": {
      "models": [
        "string"
      ],
      "providers": [
        "string"
      ]
    }
  },
  "success": true
}
```