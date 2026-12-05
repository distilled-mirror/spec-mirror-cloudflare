---
agent:
  instructions: "Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown."
  endpoint: "https://developers.cloudflare.com/.well-known/search?q={query}"
  method: "GET"
  documentation: "https://developers.cloudflare.com/ai-search/how-to/search-for-agents/"
title: Policies
---

[Skip to content](#_top)

[API Reference](https://developers.cloudflare.com/api)

[AI Gateway](https://developers.cloudflare.com/api/resources/ai_gateway)

Copy Markdown

Open in **Claude**Open in **ChatGPT**Open in **Cursor**

---

**Copy MarkdownView as Markdown**

# Policies

##### [List policies](https://developers.cloudflare.com/api/resources/ai_gateway/subresources/policies/methods/list)

GET/accounts/{account\_id}/ai-gateway/gateways/{gateway\_id}/policies

##### [Get a policy](https://developers.cloudflare.com/api/resources/ai_gateway/subresources/policies/methods/get)

GET/accounts/{account\_id}/ai-gateway/gateways/{gateway\_id}/policies/{id}

##### [Create a policy](https://developers.cloudflare.com/api/resources/ai_gateway/subresources/policies/methods/create)

POST/accounts/{account\_id}/ai-gateway/gateways/{gateway\_id}/policies

##### [Edit a policy](https://developers.cloudflare.com/api/resources/ai_gateway/subresources/policies/methods/edit)

PATCH/accounts/{account\_id}/ai-gateway/gateways/{gateway\_id}/policies/{id}

##### [Delete a policy](https://developers.cloudflare.com/api/resources/ai_gateway/subresources/policies/methods/delete)

DELETE/accounts/{account\_id}/ai-gateway/gateways/{gateway\_id}/policies/{id}

##### ModelsExpand Collapse

<details>

<summary>

PolicyListResponse object { id, action, actor, 6 more }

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

[Link to this property](#)%20ai_gateway.policies%20%3E%20(model)%20policy_list_response%20%3E%20(schema)>)

<details>

<summary>

PolicyGetResponse object { id, action, actor, 6 more }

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

[Link to this property](#)%20ai_gateway.policies%20%3E%20(model)%20policy_get_response%20%3E%20(schema)>)

<details>

<summary>

PolicyCreateResponse object { id, action, actor, 6 more }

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

[Link to this property](#)%20ai_gateway.policies%20%3E%20(model)%20policy_create_response%20%3E%20(schema)>)

<details>

<summary>

PolicyEditResponse object { id, action, actor, 6 more }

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

[Link to this property](#)%20ai_gateway.policies%20%3E%20(model)%20policy_edit_response%20%3E%20(schema)>)

<details>

<summary>

PolicyDeleteResponse object { id }

The deleted policy.

</summary>

id: string

The ID of the deleted policy.

<a href="#">Link to this property</a>

</details>

[Link to this property](#)%20ai_gateway.policies%20%3E%20(model)%20policy_delete_response%20%3E%20(schema)>)

#### PoliciesUsage

##### [Get policy usage](https://developers.cloudflare.com/api/resources/ai_gateway/subresources/policies/subresources/usage/methods/get)

GET/accounts/{account\_id}/ai-gateway/gateways/{gateway\_id}/policies/{id}/usage

##### ModelsExpand Collapse

<details>

<summary>

UsageGetResponse object { end, start, total\_cost, 2 more }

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

[Link to this property](#)%20ai_gateway.policies.usage%20%3E%20(model)%20usage_get_response%20%3E%20(schema)>)