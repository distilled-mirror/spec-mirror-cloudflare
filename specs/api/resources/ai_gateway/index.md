##### [List gateways](/api/resources/ai_gateway/methods/list)

GET/accounts/{account_id}/ai-gateway/gateways

##### [Get a gateway](/api/resources/ai_gateway/methods/get)

GET/accounts/{account_id}/ai-gateway/gateways/{id}

##### [Create a gateway](/api/resources/ai_gateway/methods/create)

POST/accounts/{account_id}/ai-gateway/gateways

##### [Update a gateway](/api/resources/ai_gateway/methods/update)

PUT/accounts/{account_id}/ai-gateway/gateways/{id}

##### [Delete a gateway](/api/resources/ai_gateway/methods/delete)

DELETE/accounts/{account_id}/ai-gateway/gateways/{id}

##### Models

<details>

<summary>

AIGatewayListResponse object { id, cache_invalidate_on_update, cache_ttl, 29 more }

</summary>

id: string

Unique identifier of the AI Gateway within the account.

maxLength64

minLength1

[Link to this property](#)

cache_invalidate_on_update: boolean

[Link to this property](#)

cache_ttl: number

minimum0

[Link to this property](#)

collect_logs: boolean

[Link to this property](#)

created_at: string

formatdate-time

[Link to this property](#)

internal_id: string

Identifier of the AI Gateway that never changes and is never reused, even after the gateway is deleted. Accepted in place of the gateway ID in any gateway path.

formatuuid

[Link to this property](#)

modified_at: string

formatdate-time

[Link to this property](#)

rate_limiting_interval: number

minimum0

[Link to this property](#)

rate_limiting_limit: number

minimum0

[Link to this property](#)

authentication: optional boolean

Require authentication for gateway access. New gateways must have authentication enabled. Once enabled, authentication cannot be disabled.

[Link to this property](#)

byok_only: optional boolean

Requires customer-provided provider credentials and prevents fallback to Unified Billing.

[Link to this property](#)

<details>

<summary>

dlp: optional object { action, enabled, profiles } or object { enabled, policies }

</summary>

One of the following:

<details>

<summary>

object { action, enabled, profiles }

</summary>

<details>

<summary>

action: "BLOCK" or "FLAG"

</summary>

One of the following:

"BLOCK"

[Link to this property](#)

"FLAG"

[Link to this property](#)

</details>

[Link to this property](#)

enabled: boolean

[Link to this property](#)

profiles: array of string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { enabled, policies }

</summary>

enabled: boolean

[Link to this property](#)

<details>

<summary>

policies: array of object { id, action, check, 2 more }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

action: "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

check: array of "REQUEST" or "RESPONSE"

</summary>

One of the following:

"REQUEST"

[Link to this property](#)

"RESPONSE"

[Link to this property](#)

</details>

[Link to this property](#)

enabled: boolean

[Link to this property](#)

profiles: array of string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

fedramp_level: optional "fedramp-medium" or "fedramp-high"

FedRAMP compliance level: fedramp-medium or fedramp-high.

</summary>

One of the following:

"fedramp-medium"

[Link to this property](#)

"fedramp-high"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

fedramp_mode: optional "prefer" or "require"

FedRAMP enforcement mode. “prefer” prioritizes compliant connectors but allows fallback. “require” strictly filters.

</summary>

One of the following:

"prefer"

[Link to this property](#)

"require"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

guardrails: optional object { prompt, response }

</summary>

<details>

<summary>

prompt: object { P1, S1, S10, 12 more }

</summary>

<details>

<summary>

P1: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S1: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S10: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S11: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S12: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S13: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S14: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S2: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S3: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S4: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S5: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S6: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S7: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S8: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S9: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

response: object { P1, S1, S10, 12 more }

</summary>

<details>

<summary>

P1: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S1: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S10: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S11: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S12: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S13: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S14: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S2: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S3: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S4: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S5: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S6: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S7: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S8: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S9: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

is_default: optional boolean

[Link to this property](#)

log_classification: optional boolean

[Link to this property](#)

log_management: optional number

maximum10000000

minimum10000

[Link to this property](#)

<details>

<summary>

log_management_strategy: optional "STOP_INSERTING" or "DELETE_OLDEST"

</summary>

One of the following:

"STOP_INSERTING"

[Link to this property](#)

"DELETE_OLDEST"

[Link to this property](#)

</details>

[Link to this property](#)

logpush: optional boolean

[Link to this property](#)

logpush_public_key: optional string

maxLength1024

minLength16

[Link to this property](#)

multiprovider_enabled: optional boolean

Lets requests to a model use every provider that serves it. When off, a model uses only the providers it launched with, so a provider added later receives none of its traffic. A request that names providers (the cf-aig-allowed-providers header or routing.allowedProviders) can still use any of them. Model aliases (custom/) are not restricted.

[Link to this property](#)

<details>

<summary>

otel: optional array of object { headers, url, authorization, content_type }

</summary>

headers: map[string]

[Link to this property](#)

url: string

formaturi

maxLength2048

[Link to this property](#)

authorization: optional string

maxLength256

[Link to this property](#)

<details>

<summary>

content_type: optional "json" or "protobuf"

</summary>

One of the following:

"json"

[Link to this property](#)

"protobuf"

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

rate_limiting_technique: optional "fixed" or "sliding"

</summary>

One of the following:

"fixed"

[Link to this property](#)

"sliding"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

retry_backoff: optional "constant" or "linear" or "exponential"

Backoff strategy for retry delays

</summary>

One of the following:

"constant"

[Link to this property](#)

"linear"

[Link to this property](#)

"exponential"

[Link to this property](#)

</details>

[Link to this property](#)

retry_delay: optional number

Delay between retry attempts in milliseconds (0-60000)

maximum60000

minimum0

[Link to this property](#)

retry_max_attempts: optional number

Maximum number of retry attempts for failed requests (1-5)

maximum5

minimum1

[Link to this property](#)

<details>

<summary>

spend_limits: optional object { enabled, rules }

</summary>

enabled: optional boolean

[Link to this property](#)

<details>

<summary>

rules: optional array of object { limit, limitType, window, 6 more }

</summary>

limit: number

exclusiveMinimum

minimum0

[Link to this property](#)

limitType: "cost"

[Link to this property](#)

window: number

exclusiveMinimum

minimum0

[Link to this property](#)

id: optional string

minLength1

[Link to this property](#)

enabled: optional boolean

[Link to this property](#)

<details>

<summary>

metadata: optional map[object { mode } or object { mode, values } ]

</summary>

One of the following:

<details>

<summary>

Mode object { mode }

</summary>

mode: "partition"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { mode, values }

</summary>

mode: "filter"

[Link to this property](#)

values: array of string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

model: optional object { mode, values }

</summary>

mode: "filter"

[Link to this property](#)

values: array of string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

provider: optional object { mode, values }

</summary>

mode: "filter"

[Link to this property](#)

values: array of string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

technique: optional "fixed" or "sliding"

</summary>

One of the following:

"fixed"

[Link to this property](#)

"sliding"

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

store_id: optional string

Secrets Store used by this gateway. Omit on update to keep the current store. Cannot be cleared while stored keys or secret references depend on it.

[Link to this property](#)

<details>

<summary>

stripe: optional object { authorization, usage_events }

</summary>

authorization: string

[Link to this property](#)

<details>

<summary>

usage_events: array of object { payload }

</summary>

payload: string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

workers_ai_billing_mode: optional "postpaid" or "unified"

Controls how Workers AI inference calls routed through this gateway are billed. ‘postpaid’ bills the account directly through Workers AI; ‘unified’ deducts credits via AI Gateway using neuron-based pricing and delegates billing to AI Gateway.

</summary>

One of the following:

"postpaid"

[Link to this property](#)

"unified"

[Link to this property](#)

</details>

[Link to this property](#)

zdr: optional boolean

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

AIGatewayGetResponse object { id, cache_invalidate_on_update, cache_ttl, 29 more }

</summary>

id: string

Unique identifier of the AI Gateway within the account.

maxLength64

minLength1

[Link to this property](#)

cache_invalidate_on_update: boolean

[Link to this property](#)

cache_ttl: number

minimum0

[Link to this property](#)

collect_logs: boolean

[Link to this property](#)

created_at: string

formatdate-time

[Link to this property](#)

internal_id: string

Identifier of the AI Gateway that never changes and is never reused, even after the gateway is deleted. Accepted in place of the gateway ID in any gateway path.

formatuuid

[Link to this property](#)

modified_at: string

formatdate-time

[Link to this property](#)

rate_limiting_interval: number

minimum0

[Link to this property](#)

rate_limiting_limit: number

minimum0

[Link to this property](#)

authentication: optional boolean

Require authentication for gateway access. New gateways must have authentication enabled. Once enabled, authentication cannot be disabled.

[Link to this property](#)

byok_only: optional boolean

Requires customer-provided provider credentials and prevents fallback to Unified Billing.

[Link to this property](#)

<details>

<summary>

dlp: optional object { action, enabled, profiles } or object { enabled, policies }

</summary>

One of the following:

<details>

<summary>

object { action, enabled, profiles }

</summary>

<details>

<summary>

action: "BLOCK" or "FLAG"

</summary>

One of the following:

"BLOCK"

[Link to this property](#)

"FLAG"

[Link to this property](#)

</details>

[Link to this property](#)

enabled: boolean

[Link to this property](#)

profiles: array of string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { enabled, policies }

</summary>

enabled: boolean

[Link to this property](#)

<details>

<summary>

policies: array of object { id, action, check, 2 more }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

action: "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

check: array of "REQUEST" or "RESPONSE"

</summary>

One of the following:

"REQUEST"

[Link to this property](#)

"RESPONSE"

[Link to this property](#)

</details>

[Link to this property](#)

enabled: boolean

[Link to this property](#)

profiles: array of string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

fedramp_level: optional "fedramp-medium" or "fedramp-high"

FedRAMP compliance level: fedramp-medium or fedramp-high.

</summary>

One of the following:

"fedramp-medium"

[Link to this property](#)

"fedramp-high"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

fedramp_mode: optional "prefer" or "require"

FedRAMP enforcement mode. “prefer” prioritizes compliant connectors but allows fallback. “require” strictly filters.

</summary>

One of the following:

"prefer"

[Link to this property](#)

"require"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

guardrails: optional object { prompt, response }

</summary>

<details>

<summary>

prompt: object { P1, S1, S10, 12 more }

</summary>

<details>

<summary>

P1: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S1: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S10: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S11: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S12: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S13: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S14: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S2: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S3: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S4: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S5: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S6: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S7: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S8: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S9: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

response: object { P1, S1, S10, 12 more }

</summary>

<details>

<summary>

P1: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S1: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S10: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S11: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S12: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S13: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S14: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S2: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S3: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S4: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S5: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S6: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S7: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S8: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S9: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

is_default: optional boolean

[Link to this property](#)

log_classification: optional boolean

[Link to this property](#)

log_management: optional number

maximum10000000

minimum10000

[Link to this property](#)

<details>

<summary>

log_management_strategy: optional "STOP_INSERTING" or "DELETE_OLDEST"

</summary>

One of the following:

"STOP_INSERTING"

[Link to this property](#)

"DELETE_OLDEST"

[Link to this property](#)

</details>

[Link to this property](#)

logpush: optional boolean

[Link to this property](#)

logpush_public_key: optional string

maxLength1024

minLength16

[Link to this property](#)

multiprovider_enabled: optional boolean

Lets requests to a model use every provider that serves it. When off, a model uses only the providers it launched with, so a provider added later receives none of its traffic. A request that names providers (the cf-aig-allowed-providers header or routing.allowedProviders) can still use any of them. Model aliases (custom/) are not restricted.

[Link to this property](#)

<details>

<summary>

otel: optional array of object { headers, url, authorization, content_type }

</summary>

headers: map[string]

[Link to this property](#)

url: string

formaturi

maxLength2048

[Link to this property](#)

authorization: optional string

maxLength256

[Link to this property](#)

<details>

<summary>

content_type: optional "json" or "protobuf"

</summary>

One of the following:

"json"

[Link to this property](#)

"protobuf"

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

rate_limiting_technique: optional "fixed" or "sliding"

</summary>

One of the following:

"fixed"

[Link to this property](#)

"sliding"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

retry_backoff: optional "constant" or "linear" or "exponential"

Backoff strategy for retry delays

</summary>

One of the following:

"constant"

[Link to this property](#)

"linear"

[Link to this property](#)

"exponential"

[Link to this property](#)

</details>

[Link to this property](#)

retry_delay: optional number

Delay between retry attempts in milliseconds (0-60000)

maximum60000

minimum0

[Link to this property](#)

retry_max_attempts: optional number

Maximum number of retry attempts for failed requests (1-5)

maximum5

minimum1

[Link to this property](#)

<details>

<summary>

spend_limits: optional object { enabled, rules }

</summary>

enabled: optional boolean

[Link to this property](#)

<details>

<summary>

rules: optional array of object { limit, limitType, window, 6 more }

</summary>

limit: number

exclusiveMinimum

minimum0

[Link to this property](#)

limitType: "cost"

[Link to this property](#)

window: number

exclusiveMinimum

minimum0

[Link to this property](#)

id: optional string

minLength1

[Link to this property](#)

enabled: optional boolean

[Link to this property](#)

<details>

<summary>

metadata: optional map[object { mode } or object { mode, values } ]

</summary>

One of the following:

<details>

<summary>

Mode object { mode }

</summary>

mode: "partition"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { mode, values }

</summary>

mode: "filter"

[Link to this property](#)

values: array of string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

model: optional object { mode, values }

</summary>

mode: "filter"

[Link to this property](#)

values: array of string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

provider: optional object { mode, values }

</summary>

mode: "filter"

[Link to this property](#)

values: array of string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

technique: optional "fixed" or "sliding"

</summary>

One of the following:

"fixed"

[Link to this property](#)

"sliding"

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

store_id: optional string

Secrets Store used by this gateway. Omit on update to keep the current store. Cannot be cleared while stored keys or secret references depend on it.

[Link to this property](#)

<details>

<summary>

stripe: optional object { authorization, usage_events }

</summary>

authorization: string

[Link to this property](#)

<details>

<summary>

usage_events: array of object { payload }

</summary>

payload: string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

workers_ai_billing_mode: optional "postpaid" or "unified"

Controls how Workers AI inference calls routed through this gateway are billed. ‘postpaid’ bills the account directly through Workers AI; ‘unified’ deducts credits via AI Gateway using neuron-based pricing and delegates billing to AI Gateway.

</summary>

One of the following:

"postpaid"

[Link to this property](#)

"unified"

[Link to this property](#)

</details>

[Link to this property](#)

zdr: optional boolean

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

AIGatewayCreateResponse object { id, cache_invalidate_on_update, cache_ttl, 29 more }

</summary>

id: string

Unique identifier of the AI Gateway within the account.

maxLength64

minLength1

[Link to this property](#)

cache_invalidate_on_update: boolean

[Link to this property](#)

cache_ttl: number

minimum0

[Link to this property](#)

collect_logs: boolean

[Link to this property](#)

created_at: string

formatdate-time

[Link to this property](#)

internal_id: string

Identifier of the AI Gateway that never changes and is never reused, even after the gateway is deleted. Accepted in place of the gateway ID in any gateway path.

formatuuid

[Link to this property](#)

modified_at: string

formatdate-time

[Link to this property](#)

rate_limiting_interval: number

minimum0

[Link to this property](#)

rate_limiting_limit: number

minimum0

[Link to this property](#)

authentication: optional boolean

Require authentication for gateway access. New gateways must have authentication enabled. Once enabled, authentication cannot be disabled.

[Link to this property](#)

byok_only: optional boolean

Requires customer-provided provider credentials and prevents fallback to Unified Billing.

[Link to this property](#)

<details>

<summary>

dlp: optional object { action, enabled, profiles } or object { enabled, policies }

</summary>

One of the following:

<details>

<summary>

object { action, enabled, profiles }

</summary>

<details>

<summary>

action: "BLOCK" or "FLAG"

</summary>

One of the following:

"BLOCK"

[Link to this property](#)

"FLAG"

[Link to this property](#)

</details>

[Link to this property](#)

enabled: boolean

[Link to this property](#)

profiles: array of string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { enabled, policies }

</summary>

enabled: boolean

[Link to this property](#)

<details>

<summary>

policies: array of object { id, action, check, 2 more }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

action: "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

check: array of "REQUEST" or "RESPONSE"

</summary>

One of the following:

"REQUEST"

[Link to this property](#)

"RESPONSE"

[Link to this property](#)

</details>

[Link to this property](#)

enabled: boolean

[Link to this property](#)

profiles: array of string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

fedramp_level: optional "fedramp-medium" or "fedramp-high"

FedRAMP compliance level: fedramp-medium or fedramp-high.

</summary>

One of the following:

"fedramp-medium"

[Link to this property](#)

"fedramp-high"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

fedramp_mode: optional "prefer" or "require"

FedRAMP enforcement mode. “prefer” prioritizes compliant connectors but allows fallback. “require” strictly filters.

</summary>

One of the following:

"prefer"

[Link to this property](#)

"require"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

guardrails: optional object { prompt, response }

</summary>

<details>

<summary>

prompt: object { P1, S1, S10, 12 more }

</summary>

<details>

<summary>

P1: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S1: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S10: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S11: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S12: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S13: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S14: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S2: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S3: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S4: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S5: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S6: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S7: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S8: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S9: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

response: object { P1, S1, S10, 12 more }

</summary>

<details>

<summary>

P1: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S1: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S10: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S11: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S12: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S13: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S14: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S2: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S3: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S4: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S5: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S6: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S7: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S8: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S9: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

is_default: optional boolean

[Link to this property](#)

log_classification: optional boolean

[Link to this property](#)

log_management: optional number

maximum10000000

minimum10000

[Link to this property](#)

<details>

<summary>

log_management_strategy: optional "STOP_INSERTING" or "DELETE_OLDEST"

</summary>

One of the following:

"STOP_INSERTING"

[Link to this property](#)

"DELETE_OLDEST"

[Link to this property](#)

</details>

[Link to this property](#)

logpush: optional boolean

[Link to this property](#)

logpush_public_key: optional string

maxLength1024

minLength16

[Link to this property](#)

multiprovider_enabled: optional boolean

Lets requests to a model use every provider that serves it. When off, a model uses only the providers it launched with, so a provider added later receives none of its traffic. A request that names providers (the cf-aig-allowed-providers header or routing.allowedProviders) can still use any of them. Model aliases (custom/) are not restricted.

[Link to this property](#)

<details>

<summary>

otel: optional array of object { headers, url, authorization, content_type }

</summary>

headers: map[string]

[Link to this property](#)

url: string

formaturi

maxLength2048

[Link to this property](#)

authorization: optional string

maxLength256

[Link to this property](#)

<details>

<summary>

content_type: optional "json" or "protobuf"

</summary>

One of the following:

"json"

[Link to this property](#)

"protobuf"

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

rate_limiting_technique: optional "fixed" or "sliding"

</summary>

One of the following:

"fixed"

[Link to this property](#)

"sliding"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

retry_backoff: optional "constant" or "linear" or "exponential"

Backoff strategy for retry delays

</summary>

One of the following:

"constant"

[Link to this property](#)

"linear"

[Link to this property](#)

"exponential"

[Link to this property](#)

</details>

[Link to this property](#)

retry_delay: optional number

Delay between retry attempts in milliseconds (0-60000)

maximum60000

minimum0

[Link to this property](#)

retry_max_attempts: optional number

Maximum number of retry attempts for failed requests (1-5)

maximum5

minimum1

[Link to this property](#)

<details>

<summary>

spend_limits: optional object { enabled, rules }

</summary>

enabled: optional boolean

[Link to this property](#)

<details>

<summary>

rules: optional array of object { limit, limitType, window, 6 more }

</summary>

limit: number

exclusiveMinimum

minimum0

[Link to this property](#)

limitType: "cost"

[Link to this property](#)

window: number

exclusiveMinimum

minimum0

[Link to this property](#)

id: optional string

minLength1

[Link to this property](#)

enabled: optional boolean

[Link to this property](#)

<details>

<summary>

metadata: optional map[object { mode } or object { mode, values } ]

</summary>

One of the following:

<details>

<summary>

Mode object { mode }

</summary>

mode: "partition"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { mode, values }

</summary>

mode: "filter"

[Link to this property](#)

values: array of string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

model: optional object { mode, values }

</summary>

mode: "filter"

[Link to this property](#)

values: array of string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

provider: optional object { mode, values }

</summary>

mode: "filter"

[Link to this property](#)

values: array of string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

technique: optional "fixed" or "sliding"

</summary>

One of the following:

"fixed"

[Link to this property](#)

"sliding"

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

store_id: optional string

Secrets Store used by this gateway. Omit on update to keep the current store. Cannot be cleared while stored keys or secret references depend on it.

[Link to this property](#)

<details>

<summary>

stripe: optional object { authorization, usage_events }

</summary>

authorization: string

[Link to this property](#)

<details>

<summary>

usage_events: array of object { payload }

</summary>

payload: string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

workers_ai_billing_mode: optional "postpaid" or "unified"

Controls how Workers AI inference calls routed through this gateway are billed. ‘postpaid’ bills the account directly through Workers AI; ‘unified’ deducts credits via AI Gateway using neuron-based pricing and delegates billing to AI Gateway.

</summary>

One of the following:

"postpaid"

[Link to this property](#)

"unified"

[Link to this property](#)

</details>

[Link to this property](#)

zdr: optional boolean

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

AIGatewayUpdateResponse object { id, cache_invalidate_on_update, cache_ttl, 29 more }

</summary>

id: string

Unique identifier of the AI Gateway within the account.

maxLength64

minLength1

[Link to this property](#)

cache_invalidate_on_update: boolean

[Link to this property](#)

cache_ttl: number

minimum0

[Link to this property](#)

collect_logs: boolean

[Link to this property](#)

created_at: string

formatdate-time

[Link to this property](#)

internal_id: string

Identifier of the AI Gateway that never changes and is never reused, even after the gateway is deleted. Accepted in place of the gateway ID in any gateway path.

formatuuid

[Link to this property](#)

modified_at: string

formatdate-time

[Link to this property](#)

rate_limiting_interval: number

minimum0

[Link to this property](#)

rate_limiting_limit: number

minimum0

[Link to this property](#)

authentication: optional boolean

Require authentication for gateway access. New gateways must have authentication enabled. Once enabled, authentication cannot be disabled.

[Link to this property](#)

byok_only: optional boolean

Requires customer-provided provider credentials and prevents fallback to Unified Billing.

[Link to this property](#)

<details>

<summary>

dlp: optional object { action, enabled, profiles } or object { enabled, policies }

</summary>

One of the following:

<details>

<summary>

object { action, enabled, profiles }

</summary>

<details>

<summary>

action: "BLOCK" or "FLAG"

</summary>

One of the following:

"BLOCK"

[Link to this property](#)

"FLAG"

[Link to this property](#)

</details>

[Link to this property](#)

enabled: boolean

[Link to this property](#)

profiles: array of string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { enabled, policies }

</summary>

enabled: boolean

[Link to this property](#)

<details>

<summary>

policies: array of object { id, action, check, 2 more }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

action: "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

check: array of "REQUEST" or "RESPONSE"

</summary>

One of the following:

"REQUEST"

[Link to this property](#)

"RESPONSE"

[Link to this property](#)

</details>

[Link to this property](#)

enabled: boolean

[Link to this property](#)

profiles: array of string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

fedramp_level: optional "fedramp-medium" or "fedramp-high"

FedRAMP compliance level: fedramp-medium or fedramp-high.

</summary>

One of the following:

"fedramp-medium"

[Link to this property](#)

"fedramp-high"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

fedramp_mode: optional "prefer" or "require"

FedRAMP enforcement mode. “prefer” prioritizes compliant connectors but allows fallback. “require” strictly filters.

</summary>

One of the following:

"prefer"

[Link to this property](#)

"require"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

guardrails: optional object { prompt, response }

</summary>

<details>

<summary>

prompt: object { P1, S1, S10, 12 more }

</summary>

<details>

<summary>

P1: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S1: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S10: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S11: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S12: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S13: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S14: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S2: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S3: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S4: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S5: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S6: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S7: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S8: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S9: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

response: object { P1, S1, S10, 12 more }

</summary>

<details>

<summary>

P1: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S1: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S10: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S11: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S12: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S13: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S14: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S2: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S3: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S4: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S5: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S6: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S7: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S8: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S9: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

is_default: optional boolean

[Link to this property](#)

log_classification: optional boolean

[Link to this property](#)

log_management: optional number

maximum10000000

minimum10000

[Link to this property](#)

<details>

<summary>

log_management_strategy: optional "STOP_INSERTING" or "DELETE_OLDEST"

</summary>

One of the following:

"STOP_INSERTING"

[Link to this property](#)

"DELETE_OLDEST"

[Link to this property](#)

</details>

[Link to this property](#)

logpush: optional boolean

[Link to this property](#)

logpush_public_key: optional string

maxLength1024

minLength16

[Link to this property](#)

multiprovider_enabled: optional boolean

Lets requests to a model use every provider that serves it. When off, a model uses only the providers it launched with, so a provider added later receives none of its traffic. A request that names providers (the cf-aig-allowed-providers header or routing.allowedProviders) can still use any of them. Model aliases (custom/) are not restricted.

[Link to this property](#)

<details>

<summary>

otel: optional array of object { headers, url, authorization, content_type }

</summary>

headers: map[string]

[Link to this property](#)

url: string

formaturi

maxLength2048

[Link to this property](#)

authorization: optional string

maxLength256

[Link to this property](#)

<details>

<summary>

content_type: optional "json" or "protobuf"

</summary>

One of the following:

"json"

[Link to this property](#)

"protobuf"

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

rate_limiting_technique: optional "fixed" or "sliding"

</summary>

One of the following:

"fixed"

[Link to this property](#)

"sliding"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

retry_backoff: optional "constant" or "linear" or "exponential"

Backoff strategy for retry delays

</summary>

One of the following:

"constant"

[Link to this property](#)

"linear"

[Link to this property](#)

"exponential"

[Link to this property](#)

</details>

[Link to this property](#)

retry_delay: optional number

Delay between retry attempts in milliseconds (0-60000)

maximum60000

minimum0

[Link to this property](#)

retry_max_attempts: optional number

Maximum number of retry attempts for failed requests (1-5)

maximum5

minimum1

[Link to this property](#)

<details>

<summary>

spend_limits: optional object { enabled, rules }

</summary>

enabled: optional boolean

[Link to this property](#)

<details>

<summary>

rules: optional array of object { limit, limitType, window, 6 more }

</summary>

limit: number

exclusiveMinimum

minimum0

[Link to this property](#)

limitType: "cost"

[Link to this property](#)

window: number

exclusiveMinimum

minimum0

[Link to this property](#)

id: optional string

minLength1

[Link to this property](#)

enabled: optional boolean

[Link to this property](#)

<details>

<summary>

metadata: optional map[object { mode } or object { mode, values } ]

</summary>

One of the following:

<details>

<summary>

Mode object { mode }

</summary>

mode: "partition"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { mode, values }

</summary>

mode: "filter"

[Link to this property](#)

values: array of string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

model: optional object { mode, values }

</summary>

mode: "filter"

[Link to this property](#)

values: array of string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

provider: optional object { mode, values }

</summary>

mode: "filter"

[Link to this property](#)

values: array of string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

technique: optional "fixed" or "sliding"

</summary>

One of the following:

"fixed"

[Link to this property](#)

"sliding"

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

store_id: optional string

Secrets Store used by this gateway. Omit on update to keep the current store. Cannot be cleared while stored keys or secret references depend on it.

[Link to this property](#)

<details>

<summary>

stripe: optional object { authorization, usage_events }

</summary>

authorization: string

[Link to this property](#)

<details>

<summary>

usage_events: array of object { payload }

</summary>

payload: string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

workers_ai_billing_mode: optional "postpaid" or "unified"

Controls how Workers AI inference calls routed through this gateway are billed. ‘postpaid’ bills the account directly through Workers AI; ‘unified’ deducts credits via AI Gateway using neuron-based pricing and delegates billing to AI Gateway.

</summary>

One of the following:

"postpaid"

[Link to this property](#)

"unified"

[Link to this property](#)

</details>

[Link to this property](#)

zdr: optional boolean

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

AIGatewayDeleteResponse object { id, cache_invalidate_on_update, cache_ttl, 29 more }

</summary>

id: string

Unique identifier of the AI Gateway within the account.

maxLength64

minLength1

[Link to this property](#)

cache_invalidate_on_update: boolean

[Link to this property](#)

cache_ttl: number

minimum0

[Link to this property](#)

collect_logs: boolean

[Link to this property](#)

created_at: string

formatdate-time

[Link to this property](#)

internal_id: string

Identifier of the AI Gateway that never changes and is never reused, even after the gateway is deleted. Accepted in place of the gateway ID in any gateway path.

formatuuid

[Link to this property](#)

modified_at: string

formatdate-time

[Link to this property](#)

rate_limiting_interval: number

minimum0

[Link to this property](#)

rate_limiting_limit: number

minimum0

[Link to this property](#)

authentication: optional boolean

Require authentication for gateway access. New gateways must have authentication enabled. Once enabled, authentication cannot be disabled.

[Link to this property](#)

byok_only: optional boolean

Requires customer-provided provider credentials and prevents fallback to Unified Billing.

[Link to this property](#)

<details>

<summary>

dlp: optional object { action, enabled, profiles } or object { enabled, policies }

</summary>

One of the following:

<details>

<summary>

object { action, enabled, profiles }

</summary>

<details>

<summary>

action: "BLOCK" or "FLAG"

</summary>

One of the following:

"BLOCK"

[Link to this property](#)

"FLAG"

[Link to this property](#)

</details>

[Link to this property](#)

enabled: boolean

[Link to this property](#)

profiles: array of string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { enabled, policies }

</summary>

enabled: boolean

[Link to this property](#)

<details>

<summary>

policies: array of object { id, action, check, 2 more }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

action: "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

check: array of "REQUEST" or "RESPONSE"

</summary>

One of the following:

"REQUEST"

[Link to this property](#)

"RESPONSE"

[Link to this property](#)

</details>

[Link to this property](#)

enabled: boolean

[Link to this property](#)

profiles: array of string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

fedramp_level: optional "fedramp-medium" or "fedramp-high"

FedRAMP compliance level: fedramp-medium or fedramp-high.

</summary>

One of the following:

"fedramp-medium"

[Link to this property](#)

"fedramp-high"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

fedramp_mode: optional "prefer" or "require"

FedRAMP enforcement mode. “prefer” prioritizes compliant connectors but allows fallback. “require” strictly filters.

</summary>

One of the following:

"prefer"

[Link to this property](#)

"require"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

guardrails: optional object { prompt, response }

</summary>

<details>

<summary>

prompt: object { P1, S1, S10, 12 more }

</summary>

<details>

<summary>

P1: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S1: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S10: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S11: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S12: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S13: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S14: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S2: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S3: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S4: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S5: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S6: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S7: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S8: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S9: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

response: object { P1, S1, S10, 12 more }

</summary>

<details>

<summary>

P1: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S1: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S10: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S11: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S12: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S13: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S14: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S2: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S3: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S4: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S5: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S6: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S7: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S8: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

S9: optional "FLAG" or "BLOCK"

</summary>

One of the following:

"FLAG"

[Link to this property](#)

"BLOCK"

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

is_default: optional boolean

[Link to this property](#)

log_classification: optional boolean

[Link to this property](#)

log_management: optional number

maximum10000000

minimum10000

[Link to this property](#)

<details>

<summary>

log_management_strategy: optional "STOP_INSERTING" or "DELETE_OLDEST"

</summary>

One of the following:

"STOP_INSERTING"

[Link to this property](#)

"DELETE_OLDEST"

[Link to this property](#)

</details>

[Link to this property](#)

logpush: optional boolean

[Link to this property](#)

logpush_public_key: optional string

maxLength1024

minLength16

[Link to this property](#)

multiprovider_enabled: optional boolean

Lets requests to a model use every provider that serves it. When off, a model uses only the providers it launched with, so a provider added later receives none of its traffic. A request that names providers (the cf-aig-allowed-providers header or routing.allowedProviders) can still use any of them. Model aliases (custom/) are not restricted.

[Link to this property](#)

<details>

<summary>

otel: optional array of object { headers, url, authorization, content_type }

</summary>

headers: map[string]

[Link to this property](#)

url: string

formaturi

maxLength2048

[Link to this property](#)

authorization: optional string

maxLength256

[Link to this property](#)

<details>

<summary>

content_type: optional "json" or "protobuf"

</summary>

One of the following:

"json"

[Link to this property](#)

"protobuf"

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

rate_limiting_technique: optional "fixed" or "sliding"

</summary>

One of the following:

"fixed"

[Link to this property](#)

"sliding"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

retry_backoff: optional "constant" or "linear" or "exponential"

Backoff strategy for retry delays

</summary>

One of the following:

"constant"

[Link to this property](#)

"linear"

[Link to this property](#)

"exponential"

[Link to this property](#)

</details>

[Link to this property](#)

retry_delay: optional number

Delay between retry attempts in milliseconds (0-60000)

maximum60000

minimum0

[Link to this property](#)

retry_max_attempts: optional number

Maximum number of retry attempts for failed requests (1-5)

maximum5

minimum1

[Link to this property](#)

<details>

<summary>

spend_limits: optional object { enabled, rules }

</summary>

enabled: optional boolean

[Link to this property](#)

<details>

<summary>

rules: optional array of object { limit, limitType, window, 6 more }

</summary>

limit: number

exclusiveMinimum

minimum0

[Link to this property](#)

limitType: "cost"

[Link to this property](#)

window: number

exclusiveMinimum

minimum0

[Link to this property](#)

id: optional string

minLength1

[Link to this property](#)

enabled: optional boolean

[Link to this property](#)

<details>

<summary>

metadata: optional map[object { mode } or object { mode, values } ]

</summary>

One of the following:

<details>

<summary>

Mode object { mode }

</summary>

mode: "partition"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { mode, values }

</summary>

mode: "filter"

[Link to this property](#)

values: array of string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

model: optional object { mode, values }

</summary>

mode: "filter"

[Link to this property](#)

values: array of string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

provider: optional object { mode, values }

</summary>

mode: "filter"

[Link to this property](#)

values: array of string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

technique: optional "fixed" or "sliding"

</summary>

One of the following:

"fixed"

[Link to this property](#)

"sliding"

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

store_id: optional string

Secrets Store used by this gateway. Omit on update to keep the current store. Cannot be cleared while stored keys or secret references depend on it.

[Link to this property](#)

<details>

<summary>

stripe: optional object { authorization, usage_events }

</summary>

authorization: string

[Link to this property](#)

<details>

<summary>

usage_events: array of object { payload }

</summary>

payload: string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

workers_ai_billing_mode: optional "postpaid" or "unified"

Controls how Workers AI inference calls routed through this gateway are billed. ‘postpaid’ bills the account directly through Workers AI; ‘unified’ deducts credits via AI Gateway using neuron-based pricing and delegates billing to AI Gateway.

</summary>

One of the following:

"postpaid"

[Link to this property](#)

"unified"

[Link to this property](#)

</details>

[Link to this property](#)

zdr: optional boolean

[Link to this property](#)

</details>

[Link to this property](#)

##### [List evaluator types (deprecated)](/api/resources/ai_gateway/subresources/evaluation_types/methods/list)

GET/accounts/{account_id}/ai-gateway/evaluation-types

##### Models

<details>

<summary>

EvaluationTypeListResponse object { id, created_at, description, 5 more }

</summary>

id: string

[Link to this property](#)

created_at: string

formatdate-time

[Link to this property](#)

description: string

[Link to this property](#)

enable: boolean

[Link to this property](#)

mandatory: boolean

[Link to this property](#)

modified_at: string

formatdate-time

[Link to this property](#)

name: string

[Link to this property](#)

type: string

[Link to this property](#)

</details>

[Link to this property](#)

##### [List custom providers](/api/resources/ai_gateway/subresources/custom_providers/methods/list)

GET/accounts/{account_id}/ai-gateway/custom-providers

##### [Get a custom provider](/api/resources/ai_gateway/subresources/custom_providers/methods/get)

GET/accounts/{account_id}/ai-gateway/custom-providers/{id}

##### [Create a custom provider](/api/resources/ai_gateway/subresources/custom_providers/methods/create)

POST/accounts/{account_id}/ai-gateway/custom-providers

##### [Delete a custom provider](/api/resources/ai_gateway/subresources/custom_providers/methods/delete)

DELETE/accounts/{account_id}/ai-gateway/custom-providers/{id}

##### Models

<details>

<summary>

CustomProviderListResponse object { id, base_url, created_at, 12 more }

</summary>

id: string

formatuuid

[Link to this property](#)

base_url: string

formaturi

[Link to this property](#)

created_at: string

formatdate-time

[Link to this property](#)

modified_at: string

formatdate-time

[Link to this property](#)

name: string

[Link to this property](#)

slug: string

[Link to this property](#)

beta: optional boolean

[Link to this property](#)

curl_example: optional string

[Link to this property](#)

description: optional string

[Link to this property](#)

enable: optional boolean

[Link to this property](#)

headers: optional string

JSON object of extra HTTP headers that AI Gateway sends to the provider. Values can contain credentials.

maxLength8192

[Link to this property](#)

js_example: optional string

[Link to this property](#)

link: optional string

[Link to this property](#)

logo: optional string

[Link to this property](#)

position: optional number

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

CustomProviderGetResponse object { id, base_url, created_at, 12 more }

</summary>

id: string

formatuuid

[Link to this property](#)

base_url: string

formaturi

[Link to this property](#)

created_at: string

formatdate-time

[Link to this property](#)

modified_at: string

formatdate-time

[Link to this property](#)

name: string

[Link to this property](#)

slug: string

[Link to this property](#)

beta: optional boolean

[Link to this property](#)

curl_example: optional string

[Link to this property](#)

description: optional string

[Link to this property](#)

enable: optional boolean

[Link to this property](#)

headers: optional string

JSON object of extra HTTP headers that AI Gateway sends to the provider. Values can contain credentials.

maxLength8192

[Link to this property](#)

js_example: optional string

[Link to this property](#)

link: optional string

[Link to this property](#)

logo: optional string

[Link to this property](#)

position: optional number

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

CustomProviderCreateResponse object { id, base_url, created_at, 12 more }

</summary>

id: string

formatuuid

[Link to this property](#)

base_url: string

formaturi

[Link to this property](#)

created_at: string

formatdate-time

[Link to this property](#)

modified_at: string

formatdate-time

[Link to this property](#)

name: string

[Link to this property](#)

slug: string

[Link to this property](#)

beta: optional boolean

[Link to this property](#)

curl_example: optional string

[Link to this property](#)

description: optional string

[Link to this property](#)

enable: optional boolean

[Link to this property](#)

headers: optional string

JSON object of extra HTTP headers that AI Gateway sends to the provider. Values can contain credentials.

maxLength8192

[Link to this property](#)

js_example: optional string

[Link to this property](#)

link: optional string

[Link to this property](#)

logo: optional string

[Link to this property](#)

position: optional number

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

CustomProviderDeleteResponse object { id, base_url, created_at, 12 more }

</summary>

id: string

formatuuid

[Link to this property](#)

base_url: string

formaturi

[Link to this property](#)

created_at: string

formatdate-time

[Link to this property](#)

modified_at: string

formatdate-time

[Link to this property](#)

name: string

[Link to this property](#)

slug: string

[Link to this property](#)

beta: optional boolean

[Link to this property](#)

curl_example: optional string

[Link to this property](#)

description: optional string

[Link to this property](#)

enable: optional boolean

[Link to this property](#)

headers: optional string

JSON object of extra HTTP headers that AI Gateway sends to the provider. Values can contain credentials.

maxLength8192

[Link to this property](#)

js_example: optional string

[Link to this property](#)

link: optional string

[Link to this property](#)

logo: optional string

[Link to this property](#)

position: optional number

[Link to this property](#)

</details>

[Link to this property](#)

##### [List Gateway Logs](/api/resources/ai_gateway/subresources/logs/methods/list)

GET/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/logs

##### [Get Gateway Log Detail](/api/resources/ai_gateway/subresources/logs/methods/get)

GET/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/logs/{id}

##### [Patch Gateway Log](/api/resources/ai_gateway/subresources/logs/methods/edit)

PATCH/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/logs/{id}

##### [Delete Gateway Logs](/api/resources/ai_gateway/subresources/logs/methods/delete)

DELETE/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/logs

##### [Get Gateway Log Request](/api/resources/ai_gateway/subresources/logs/methods/request)

GET/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/logs/{id}/request

##### [Get Gateway Log Response](/api/resources/ai_gateway/subresources/logs/methods/response)

GET/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/logs/{id}/response

##### Models

<details>

<summary>

LogListResponse object { id, cached, created_at, 17 more }

</summary>

id: string

[Link to this property](#)

cached: boolean

[Link to this property](#)

created_at: string

formatdate-time

[Link to this property](#)

duration: number

[Link to this property](#)

model: string

[Link to this property](#)

path: string

[Link to this property](#)

provider: string

[Link to this property](#)

success: boolean

[Link to this property](#)

tokens_in: number

[Link to this property](#)

tokens_out: number

[Link to this property](#)

collect_log_payload: optional boolean

Whether the request and response bodies were eligible to be stored. False when the request sent `cf-aig-collect-log-payload: false`, logging was off, or the gateway does not store bodies for the request. Null for logs written before this field existed.

[Link to this property](#)

cost: optional number

[Link to this property](#)

custom_cost: optional boolean

[Link to this property](#)

metadata: optional string

[Link to this property](#)

model_type: optional string

[Link to this property](#)

request_content_type: optional string

[Link to this property](#)

request_type: optional string

[Link to this property](#)

response_content_type: optional string

[Link to this property](#)

status_code: optional number

[Link to this property](#)

step: optional number

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

LogGetResponse object { id, cached, created_at, 23 more }

</summary>

id: string

[Link to this property](#)

cached: boolean

[Link to this property](#)

created_at: string

formatdate-time

[Link to this property](#)

duration: number

[Link to this property](#)

model: string

[Link to this property](#)

path: string

[Link to this property](#)

provider: string

[Link to this property](#)

success: boolean

[Link to this property](#)

tokens_in: number

[Link to this property](#)

tokens_out: number

[Link to this property](#)

collect_log_payload: optional boolean

Whether the request and response bodies were eligible to be stored. False when the request sent `cf-aig-collect-log-payload: false`, logging was off, or the gateway does not store bodies for the request. Null for logs written before this field existed.

[Link to this property](#)

cost: optional number

[Link to this property](#)

custom_cost: optional boolean

[Link to this property](#)

metadata: optional string

[Link to this property](#)

model_type: optional string

[Link to this property](#)

request_content_type: optional string

[Link to this property](#)

request_head: optional string

[Link to this property](#)

request_head_complete: optional boolean

[Link to this property](#)

request_size: optional number

[Link to this property](#)

request_type: optional string

[Link to this property](#)

response_content_type: optional string

[Link to this property](#)

response_head: optional string

[Link to this property](#)

response_head_complete: optional boolean

[Link to this property](#)

response_size: optional number

[Link to this property](#)

status_code: optional number

[Link to this property](#)

step: optional number

[Link to this property](#)

</details>

[Link to this property](#)

LogEditResponse = unknown

[Link to this property](#)

<details>

<summary>

LogDeleteResponse object { success }

</summary>

success: boolean

[Link to this property](#)

</details>

[Link to this property](#)

LogRequestResponse = unknown

[Link to this property](#)

LogResponseResponse = unknown

[Link to this property](#)

##### [List datasets (deprecated)](/api/resources/ai_gateway/subresources/datasets/methods/list)

GET/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/datasets

##### [Get a dataset (deprecated)](/api/resources/ai_gateway/subresources/datasets/methods/get)

GET/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/datasets/{id}

##### [Create a dataset (deprecated)](/api/resources/ai_gateway/subresources/datasets/methods/create)

POST/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/datasets

##### [Update a dataset (deprecated)](/api/resources/ai_gateway/subresources/datasets/methods/update)

PUT/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/datasets/{id}

##### [Delete a dataset (deprecated)](/api/resources/ai_gateway/subresources/datasets/methods/delete)

DELETE/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/datasets/{id}

##### Models

<details>

<summary>

DatasetListResponse object { id, created_at, enable, 4 more }

</summary>

id: string

[Link to this property](#)

created_at: string

formatdate-time

[Link to this property](#)

enable: boolean

[Link to this property](#)

<details>

<summary>

filters: array of object { key, operator, value }

</summary>

<details>

<summary>

key: "created_at" or "request_content_type" or "response_content_type" or 10 more

</summary>

One of the following:

"created_at"

[Link to this property](#)

"request_content_type"

[Link to this property](#)

"response_content_type"

[Link to this property](#)

"success"

[Link to this property](#)

"cached"

[Link to this property](#)

"provider"

[Link to this property](#)

"model"

[Link to this property](#)

"cost"

[Link to this property](#)

"tokens"

[Link to this property](#)

"tokens_in"

[Link to this property](#)

"tokens_out"

[Link to this property](#)

"duration"

[Link to this property](#)

"feedback"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

operator: "eq" or "contains" or "lt" or "gt"

</summary>

One of the following:

"eq"

[Link to this property](#)

"contains"

[Link to this property](#)

"lt"

[Link to this property](#)

"gt"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

value: array of string or number or boolean

</summary>

One of the following:

string

[Link to this property](#)

number

[Link to this property](#)

boolean

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

gateway_id: string

Unique identifier of the AI Gateway within the account.

maxLength64

minLength1

[Link to this property](#)

modified_at: string

formatdate-time

[Link to this property](#)

name: string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

DatasetGetResponse object { id, created_at, enable, 4 more }

</summary>

id: string

[Link to this property](#)

created_at: string

formatdate-time

[Link to this property](#)

enable: boolean

[Link to this property](#)

<details>

<summary>

filters: array of object { key, operator, value }

</summary>

<details>

<summary>

key: "created_at" or "request_content_type" or "response_content_type" or 10 more

</summary>

One of the following:

"created_at"

[Link to this property](#)

"request_content_type"

[Link to this property](#)

"response_content_type"

[Link to this property](#)

"success"

[Link to this property](#)

"cached"

[Link to this property](#)

"provider"

[Link to this property](#)

"model"

[Link to this property](#)

"cost"

[Link to this property](#)

"tokens"

[Link to this property](#)

"tokens_in"

[Link to this property](#)

"tokens_out"

[Link to this property](#)

"duration"

[Link to this property](#)

"feedback"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

operator: "eq" or "contains" or "lt" or "gt"

</summary>

One of the following:

"eq"

[Link to this property](#)

"contains"

[Link to this property](#)

"lt"

[Link to this property](#)

"gt"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

value: array of string or number or boolean

</summary>

One of the following:

string

[Link to this property](#)

number

[Link to this property](#)

boolean

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

gateway_id: string

Unique identifier of the AI Gateway within the account.

maxLength64

minLength1

[Link to this property](#)

modified_at: string

formatdate-time

[Link to this property](#)

name: string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

DatasetCreateResponse object { id, created_at, enable, 4 more }

</summary>

id: string

[Link to this property](#)

created_at: string

formatdate-time

[Link to this property](#)

enable: boolean

[Link to this property](#)

<details>

<summary>

filters: array of object { key, operator, value }

</summary>

<details>

<summary>

key: "created_at" or "request_content_type" or "response_content_type" or 10 more

</summary>

One of the following:

"created_at"

[Link to this property](#)

"request_content_type"

[Link to this property](#)

"response_content_type"

[Link to this property](#)

"success"

[Link to this property](#)

"cached"

[Link to this property](#)

"provider"

[Link to this property](#)

"model"

[Link to this property](#)

"cost"

[Link to this property](#)

"tokens"

[Link to this property](#)

"tokens_in"

[Link to this property](#)

"tokens_out"

[Link to this property](#)

"duration"

[Link to this property](#)

"feedback"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

operator: "eq" or "contains" or "lt" or "gt"

</summary>

One of the following:

"eq"

[Link to this property](#)

"contains"

[Link to this property](#)

"lt"

[Link to this property](#)

"gt"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

value: array of string or number or boolean

</summary>

One of the following:

string

[Link to this property](#)

number

[Link to this property](#)

boolean

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

gateway_id: string

Unique identifier of the AI Gateway within the account.

maxLength64

minLength1

[Link to this property](#)

modified_at: string

formatdate-time

[Link to this property](#)

name: string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

DatasetUpdateResponse object { id, created_at, enable, 4 more }

</summary>

id: string

[Link to this property](#)

created_at: string

formatdate-time

[Link to this property](#)

enable: boolean

[Link to this property](#)

<details>

<summary>

filters: array of object { key, operator, value }

</summary>

<details>

<summary>

key: "created_at" or "request_content_type" or "response_content_type" or 10 more

</summary>

One of the following:

"created_at"

[Link to this property](#)

"request_content_type"

[Link to this property](#)

"response_content_type"

[Link to this property](#)

"success"

[Link to this property](#)

"cached"

[Link to this property](#)

"provider"

[Link to this property](#)

"model"

[Link to this property](#)

"cost"

[Link to this property](#)

"tokens"

[Link to this property](#)

"tokens_in"

[Link to this property](#)

"tokens_out"

[Link to this property](#)

"duration"

[Link to this property](#)

"feedback"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

operator: "eq" or "contains" or "lt" or "gt"

</summary>

One of the following:

"eq"

[Link to this property](#)

"contains"

[Link to this property](#)

"lt"

[Link to this property](#)

"gt"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

value: array of string or number or boolean

</summary>

One of the following:

string

[Link to this property](#)

number

[Link to this property](#)

boolean

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

gateway_id: string

Unique identifier of the AI Gateway within the account.

maxLength64

minLength1

[Link to this property](#)

modified_at: string

formatdate-time

[Link to this property](#)

name: string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

DatasetDeleteResponse object { id, created_at, enable, 4 more }

</summary>

id: string

[Link to this property](#)

created_at: string

formatdate-time

[Link to this property](#)

enable: boolean

[Link to this property](#)

<details>

<summary>

filters: array of object { key, operator, value }

</summary>

<details>

<summary>

key: "created_at" or "request_content_type" or "response_content_type" or 10 more

</summary>

One of the following:

"created_at"

[Link to this property](#)

"request_content_type"

[Link to this property](#)

"response_content_type"

[Link to this property](#)

"success"

[Link to this property](#)

"cached"

[Link to this property](#)

"provider"

[Link to this property](#)

"model"

[Link to this property](#)

"cost"

[Link to this property](#)

"tokens"

[Link to this property](#)

"tokens_in"

[Link to this property](#)

"tokens_out"

[Link to this property](#)

"duration"

[Link to this property](#)

"feedback"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

operator: "eq" or "contains" or "lt" or "gt"

</summary>

One of the following:

"eq"

[Link to this property](#)

"contains"

[Link to this property](#)

"lt"

[Link to this property](#)

"gt"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

value: array of string or number or boolean

</summary>

One of the following:

string

[Link to this property](#)

number

[Link to this property](#)

boolean

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

gateway_id: string

Unique identifier of the AI Gateway within the account.

maxLength64

minLength1

[Link to this property](#)

modified_at: string

formatdate-time

[Link to this property](#)

name: string

[Link to this property](#)

</details>

[Link to this property](#)

##### [List evaluations (deprecated)](/api/resources/ai_gateway/subresources/evaluations/methods/list)

GET/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/evaluations

##### [Get an evaluation (deprecated)](/api/resources/ai_gateway/subresources/evaluations/methods/get)

GET/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/evaluations/{id}

##### [Create an evaluation (deprecated)](/api/resources/ai_gateway/subresources/evaluations/methods/create)

POST/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/evaluations

##### [Delete an evaluation (deprecated)](/api/resources/ai_gateway/subresources/evaluations/methods/delete)

DELETE/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/evaluations/{id}

##### Models

<details>

<summary>

EvaluationListResponse object { id, created_at, datasets, 6 more }

</summary>

id: string

[Link to this property](#)

created_at: string

formatdate-time

[Link to this property](#)

<details>

<summary>

datasets: array of object { id, account_id, account_tag, 6 more }

</summary>

id: string

[Link to this property](#)

account_id: string

[Link to this property](#)

account_tag: string

[Link to this property](#)

created_at: string

formatdate-time

[Link to this property](#)

enable: boolean

[Link to this property](#)

<details>

<summary>

filters: array of object { key, operator, value }

</summary>

<details>

<summary>

key: "created_at" or "request_content_type" or "response_content_type" or 10 more

</summary>

One of the following:

"created_at"

[Link to this property](#)

"request_content_type"

[Link to this property](#)

"response_content_type"

[Link to this property](#)

"success"

[Link to this property](#)

"cached"

[Link to this property](#)

"provider"

[Link to this property](#)

"model"

[Link to this property](#)

"cost"

[Link to this property](#)

"tokens"

[Link to this property](#)

"tokens_in"

[Link to this property](#)

"tokens_out"

[Link to this property](#)

"duration"

[Link to this property](#)

"feedback"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

operator: "eq" or "contains" or "lt" or "gt"

</summary>

One of the following:

"eq"

[Link to this property](#)

"contains"

[Link to this property](#)

"lt"

[Link to this property](#)

"gt"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

value: array of string or number or boolean

</summary>

One of the following:

string

[Link to this property](#)

number

[Link to this property](#)

boolean

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

gateway_id: string

Unique identifier of the AI Gateway within the account.

maxLength64

minLength1

[Link to this property](#)

modified_at: string

formatdate-time

[Link to this property](#)

name: string

[Link to this property](#)

</details>

[Link to this property](#)

gateway_id: string

Unique identifier of the AI Gateway within the account.

maxLength64

minLength1

[Link to this property](#)

modified_at: string

formatdate-time

[Link to this property](#)

name: string

[Link to this property](#)

processed: boolean

[Link to this property](#)

<details>

<summary>

results: array of object { id, created_at, evaluation_id, 6 more }

</summary>

id: string

[Link to this property](#)

created_at: string

formatdate-time

[Link to this property](#)

evaluation_id: string

[Link to this property](#)

evaluation_type_id: string

[Link to this property](#)

modified_at: string

formatdate-time

[Link to this property](#)

result: string

[Link to this property](#)

status: number

[Link to this property](#)

status_description: string

[Link to this property](#)

total_logs: number

[Link to this property](#)

</details>

[Link to this property](#)

total_logs: number

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

EvaluationGetResponse object { id, created_at, datasets, 6 more }

</summary>

id: string

[Link to this property](#)

created_at: string

formatdate-time

[Link to this property](#)

<details>

<summary>

datasets: array of object { id, account_id, account_tag, 6 more }

</summary>

id: string

[Link to this property](#)

account_id: string

[Link to this property](#)

account_tag: string

[Link to this property](#)

created_at: string

formatdate-time

[Link to this property](#)

enable: boolean

[Link to this property](#)

<details>

<summary>

filters: array of object { key, operator, value }

</summary>

<details>

<summary>

key: "created_at" or "request_content_type" or "response_content_type" or 10 more

</summary>

One of the following:

"created_at"

[Link to this property](#)

"request_content_type"

[Link to this property](#)

"response_content_type"

[Link to this property](#)

"success"

[Link to this property](#)

"cached"

[Link to this property](#)

"provider"

[Link to this property](#)

"model"

[Link to this property](#)

"cost"

[Link to this property](#)

"tokens"

[Link to this property](#)

"tokens_in"

[Link to this property](#)

"tokens_out"

[Link to this property](#)

"duration"

[Link to this property](#)

"feedback"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

operator: "eq" or "contains" or "lt" or "gt"

</summary>

One of the following:

"eq"

[Link to this property](#)

"contains"

[Link to this property](#)

"lt"

[Link to this property](#)

"gt"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

value: array of string or number or boolean

</summary>

One of the following:

string

[Link to this property](#)

number

[Link to this property](#)

boolean

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

gateway_id: string

Unique identifier of the AI Gateway within the account.

maxLength64

minLength1

[Link to this property](#)

modified_at: string

formatdate-time

[Link to this property](#)

name: string

[Link to this property](#)

</details>

[Link to this property](#)

gateway_id: string

Unique identifier of the AI Gateway within the account.

maxLength64

minLength1

[Link to this property](#)

modified_at: string

formatdate-time

[Link to this property](#)

name: string

[Link to this property](#)

processed: boolean

[Link to this property](#)

<details>

<summary>

results: array of object { id, created_at, evaluation_id, 6 more }

</summary>

id: string

[Link to this property](#)

created_at: string

formatdate-time

[Link to this property](#)

evaluation_id: string

[Link to this property](#)

evaluation_type_id: string

[Link to this property](#)

modified_at: string

formatdate-time

[Link to this property](#)

result: string

[Link to this property](#)

status: number

[Link to this property](#)

status_description: string

[Link to this property](#)

total_logs: number

[Link to this property](#)

</details>

[Link to this property](#)

total_logs: number

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

EvaluationCreateResponse object { id, created_at, datasets, 6 more }

</summary>

id: string

[Link to this property](#)

created_at: string

formatdate-time

[Link to this property](#)

<details>

<summary>

datasets: array of object { id, account_id, account_tag, 6 more }

</summary>

id: string

[Link to this property](#)

account_id: string

[Link to this property](#)

account_tag: string

[Link to this property](#)

created_at: string

formatdate-time

[Link to this property](#)

enable: boolean

[Link to this property](#)

<details>

<summary>

filters: array of object { key, operator, value }

</summary>

<details>

<summary>

key: "created_at" or "request_content_type" or "response_content_type" or 10 more

</summary>

One of the following:

"created_at"

[Link to this property](#)

"request_content_type"

[Link to this property](#)

"response_content_type"

[Link to this property](#)

"success"

[Link to this property](#)

"cached"

[Link to this property](#)

"provider"

[Link to this property](#)

"model"

[Link to this property](#)

"cost"

[Link to this property](#)

"tokens"

[Link to this property](#)

"tokens_in"

[Link to this property](#)

"tokens_out"

[Link to this property](#)

"duration"

[Link to this property](#)

"feedback"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

operator: "eq" or "contains" or "lt" or "gt"

</summary>

One of the following:

"eq"

[Link to this property](#)

"contains"

[Link to this property](#)

"lt"

[Link to this property](#)

"gt"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

value: array of string or number or boolean

</summary>

One of the following:

string

[Link to this property](#)

number

[Link to this property](#)

boolean

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

gateway_id: string

Unique identifier of the AI Gateway within the account.

maxLength64

minLength1

[Link to this property](#)

modified_at: string

formatdate-time

[Link to this property](#)

name: string

[Link to this property](#)

</details>

[Link to this property](#)

gateway_id: string

Unique identifier of the AI Gateway within the account.

maxLength64

minLength1

[Link to this property](#)

modified_at: string

formatdate-time

[Link to this property](#)

name: string

[Link to this property](#)

processed: boolean

[Link to this property](#)

<details>

<summary>

results: array of object { id, created_at, evaluation_id, 6 more }

</summary>

id: string

[Link to this property](#)

created_at: string

formatdate-time

[Link to this property](#)

evaluation_id: string

[Link to this property](#)

evaluation_type_id: string

[Link to this property](#)

modified_at: string

formatdate-time

[Link to this property](#)

result: string

[Link to this property](#)

status: number

[Link to this property](#)

status_description: string

[Link to this property](#)

total_logs: number

[Link to this property](#)

</details>

[Link to this property](#)

total_logs: number

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

EvaluationDeleteResponse object { id, created_at, datasets, 6 more }

</summary>

id: string

[Link to this property](#)

created_at: string

formatdate-time

[Link to this property](#)

<details>

<summary>

datasets: array of object { id, account_id, account_tag, 6 more }

</summary>

id: string

[Link to this property](#)

account_id: string

[Link to this property](#)

account_tag: string

[Link to this property](#)

created_at: string

formatdate-time

[Link to this property](#)

enable: boolean

[Link to this property](#)

<details>

<summary>

filters: array of object { key, operator, value }

</summary>

<details>

<summary>

key: "created_at" or "request_content_type" or "response_content_type" or 10 more

</summary>

One of the following:

"created_at"

[Link to this property](#)

"request_content_type"

[Link to this property](#)

"response_content_type"

[Link to this property](#)

"success"

[Link to this property](#)

"cached"

[Link to this property](#)

"provider"

[Link to this property](#)

"model"

[Link to this property](#)

"cost"

[Link to this property](#)

"tokens"

[Link to this property](#)

"tokens_in"

[Link to this property](#)

"tokens_out"

[Link to this property](#)

"duration"

[Link to this property](#)

"feedback"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

operator: "eq" or "contains" or "lt" or "gt"

</summary>

One of the following:

"eq"

[Link to this property](#)

"contains"

[Link to this property](#)

"lt"

[Link to this property](#)

"gt"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

value: array of string or number or boolean

</summary>

One of the following:

string

[Link to this property](#)

number

[Link to this property](#)

boolean

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

gateway_id: string

Unique identifier of the AI Gateway within the account.

maxLength64

minLength1

[Link to this property](#)

modified_at: string

formatdate-time

[Link to this property](#)

name: string

[Link to this property](#)

</details>

[Link to this property](#)

gateway_id: string

Unique identifier of the AI Gateway within the account.

maxLength64

minLength1

[Link to this property](#)

modified_at: string

formatdate-time

[Link to this property](#)

name: string

[Link to this property](#)

processed: boolean

[Link to this property](#)

<details>

<summary>

results: array of object { id, created_at, evaluation_id, 6 more }

</summary>

id: string

[Link to this property](#)

created_at: string

formatdate-time

[Link to this property](#)

evaluation_id: string

[Link to this property](#)

evaluation_type_id: string

[Link to this property](#)

modified_at: string

formatdate-time

[Link to this property](#)

result: string

[Link to this property](#)

status: number

[Link to this property](#)

status_description: string

[Link to this property](#)

total_logs: number

[Link to this property](#)

</details>

[Link to this property](#)

total_logs: number

[Link to this property](#)

</details>

[Link to this property](#)

##### [List dynamic routes](/api/resources/ai_gateway/subresources/dynamic_routing/methods/list)

GET/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/routes

##### [Get a dynamic route](/api/resources/ai_gateway/subresources/dynamic_routing/methods/get)

GET/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/routes/{id}

##### [Create a dynamic route](/api/resources/ai_gateway/subresources/dynamic_routing/methods/create)

POST/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/routes

##### [Rename a dynamic route](/api/resources/ai_gateway/subresources/dynamic_routing/methods/update)

PATCH/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/routes/{id}

##### [Delete a dynamic route](/api/resources/ai_gateway/subresources/dynamic_routing/methods/delete)

DELETE/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/routes/{id}

##### [List dynamic route deployments](/api/resources/ai_gateway/subresources/dynamic_routing/methods/list_deployments)

GET/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/routes/{id}/deployments

##### [Deploy a dynamic route version](/api/resources/ai_gateway/subresources/dynamic_routing/methods/create_deployment)

POST/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/routes/{id}/deployments

##### [List dynamic route versions](/api/resources/ai_gateway/subresources/dynamic_routing/methods/list_versions)

GET/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/routes/{id}/versions

##### [Create a dynamic route version](/api/resources/ai_gateway/subresources/dynamic_routing/methods/create_version)

POST/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/routes/{id}/versions

##### [Get a dynamic route version](/api/resources/ai_gateway/subresources/dynamic_routing/methods/get_version)

GET/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/routes/{id}/versions/{version_id}

##### Models

<details>

<summary>

DynamicRoutingListResponse object { data, success }

</summary>

<details>

<summary>

data: object { order_by, order_by_direction, page, 2 more }

</summary>

order_by: string

[Link to this property](#)

order_by_direction: string

[Link to this property](#)

page: number

[Link to this property](#)

per_page: number

[Link to this property](#)

<details>

<summary>

routes: array of object { id, account_tag, created_at, 6 more }

</summary>

id: string

[Link to this property](#)

account_tag: string

[Link to this property](#)

created_at: string

formatdate-time

[Link to this property](#)

<details>

<summary>

deployment: object { created_at, deployment_id, version_id }

</summary>

created_at: string

[Link to this property](#)

deployment_id: string

[Link to this property](#)

version_id: string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

elements: array of object { id, outputs, type } or object { id, outputs, properties, type } or object { id, outputs, type } or 3 more

</summary>

One of the following:

<details>

<summary>

object { id, outputs, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: object { next }

</summary>

<details>

<summary>

next: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

type: "start"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { id, outputs, properties, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: object { false, true }

</summary>

<details>

<summary>

false: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

true: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

properties: object { conditions }

</summary>

conditions: optional unknown

[Link to this property](#)

</details>

[Link to this property](#)

type: "conditional"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { id, outputs, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: map[object { elementId } ]

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

type: "percentage"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { id, outputs, properties, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: object { fallback, success }

</summary>

<details>

<summary>

fallback: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

success: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

properties: object { key, limit, limitType, window }

</summary>

key: string

[Link to this property](#)

limit: number

[Link to this property](#)

<details>

<summary>

limitType: "count" or "cost"

</summary>

One of the following:

"count"

[Link to this property](#)

"cost"

[Link to this property](#)

</details>

[Link to this property](#)

window: number

[Link to this property](#)

</details>

[Link to this property](#)

type: "rate"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { id, outputs, properties, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: object { fallback, success }

</summary>

<details>

<summary>

fallback: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

success: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

properties: object { model, provider, retries, timeout }

</summary>

model: string

[Link to this property](#)

provider: string

[Link to this property](#)

retries: number

[Link to this property](#)

timeout: number

[Link to this property](#)

</details>

[Link to this property](#)

type: "model"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { id, outputs, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: map[object { elementId } ]

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

type: "end"

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

gateway_id: string

[Link to this property](#)

modified_at: string

formatdate-time

[Link to this property](#)

name: string

minLength1

[Link to this property](#)

<details>

<summary>

version: object { active, created_at, data, 2 more }

</summary>

<details>

<summary>

active: "true" or "false"

</summary>

One of the following:

"true"

[Link to this property](#)

"false"

[Link to this property](#)

</details>

[Link to this property](#)

created_at: string

[Link to this property](#)

data: string

[Link to this property](#)

version_id: string

[Link to this property](#)

is_valid: optional boolean

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

success: boolean

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

DynamicRoutingGetResponse object { id, created_at, deployment, 5 more }

</summary>

id: string

[Link to this property](#)

created_at: string

formatdate-time

[Link to this property](#)

<details>

<summary>

deployment: object { created_at, deployment_id, version_id }

</summary>

created_at: string

[Link to this property](#)

deployment_id: string

[Link to this property](#)

version_id: string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

elements: array of object { id, outputs, type } or object { id, outputs, properties, type } or object { id, outputs, type } or 3 more

</summary>

One of the following:

<details>

<summary>

object { id, outputs, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: object { next }

</summary>

<details>

<summary>

next: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

type: "start"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { id, outputs, properties, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: object { false, true }

</summary>

<details>

<summary>

false: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

true: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

properties: object { conditions }

</summary>

conditions: optional unknown

[Link to this property](#)

</details>

[Link to this property](#)

type: "conditional"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { id, outputs, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: map[object { elementId } ]

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

type: "percentage"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { id, outputs, properties, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: object { fallback, success }

</summary>

<details>

<summary>

fallback: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

success: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

properties: object { key, limit, limitType, window }

</summary>

key: string

[Link to this property](#)

limit: number

[Link to this property](#)

<details>

<summary>

limitType: "count" or "cost"

</summary>

One of the following:

"count"

[Link to this property](#)

"cost"

[Link to this property](#)

</details>

[Link to this property](#)

window: number

[Link to this property](#)

</details>

[Link to this property](#)

type: "rate"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { id, outputs, properties, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: object { fallback, success }

</summary>

<details>

<summary>

fallback: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

success: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

properties: object { model, provider, retries, timeout }

</summary>

model: string

[Link to this property](#)

provider: string

[Link to this property](#)

retries: number

[Link to this property](#)

timeout: number

[Link to this property](#)

</details>

[Link to this property](#)

type: "model"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { id, outputs, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: map[object { elementId } ]

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

type: "end"

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

gateway_id: string

[Link to this property](#)

modified_at: string

formatdate-time

[Link to this property](#)

name: string

minLength1

[Link to this property](#)

<details>

<summary>

version: object { active, created_at, data, 2 more }

</summary>

<details>

<summary>

active: "true" or "false"

</summary>

One of the following:

"true"

[Link to this property](#)

"false"

[Link to this property](#)

</details>

[Link to this property](#)

created_at: string

[Link to this property](#)

data: string

[Link to this property](#)

version_id: string

[Link to this property](#)

is_valid: optional boolean

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

DynamicRoutingCreateResponse object { id, created_at, deployment, 5 more }

</summary>

id: string

[Link to this property](#)

created_at: string

formatdate-time

[Link to this property](#)

<details>

<summary>

deployment: object { created_at, deployment_id, version_id }

</summary>

created_at: string

[Link to this property](#)

deployment_id: string

[Link to this property](#)

version_id: string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

elements: array of object { id, outputs, type } or object { id, outputs, properties, type } or object { id, outputs, type } or 3 more

</summary>

One of the following:

<details>

<summary>

object { id, outputs, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: object { next }

</summary>

<details>

<summary>

next: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

type: "start"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { id, outputs, properties, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: object { false, true }

</summary>

<details>

<summary>

false: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

true: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

properties: object { conditions }

</summary>

conditions: optional unknown

[Link to this property](#)

</details>

[Link to this property](#)

type: "conditional"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { id, outputs, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: map[object { elementId } ]

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

type: "percentage"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { id, outputs, properties, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: object { fallback, success }

</summary>

<details>

<summary>

fallback: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

success: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

properties: object { key, limit, limitType, window }

</summary>

key: string

[Link to this property](#)

limit: number

[Link to this property](#)

<details>

<summary>

limitType: "count" or "cost"

</summary>

One of the following:

"count"

[Link to this property](#)

"cost"

[Link to this property](#)

</details>

[Link to this property](#)

window: number

[Link to this property](#)

</details>

[Link to this property](#)

type: "rate"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { id, outputs, properties, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: object { fallback, success }

</summary>

<details>

<summary>

fallback: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

success: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

properties: object { model, provider, retries, timeout }

</summary>

model: string

[Link to this property](#)

provider: string

[Link to this property](#)

retries: number

[Link to this property](#)

timeout: number

[Link to this property](#)

</details>

[Link to this property](#)

type: "model"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { id, outputs, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: map[object { elementId } ]

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

type: "end"

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

gateway_id: string

[Link to this property](#)

modified_at: string

formatdate-time

[Link to this property](#)

name: string

minLength1

[Link to this property](#)

<details>

<summary>

version: object { active, created_at, data, 2 more }

</summary>

<details>

<summary>

active: "true" or "false"

</summary>

One of the following:

"true"

[Link to this property](#)

"false"

[Link to this property](#)

</details>

[Link to this property](#)

created_at: string

[Link to this property](#)

data: string

[Link to this property](#)

version_id: string

[Link to this property](#)

is_valid: optional boolean

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

DynamicRoutingUpdateResponse object { route, success }

</summary>

<details>

<summary>

route: object { id, account_tag, created_at, 6 more }

</summary>

id: string

[Link to this property](#)

account_tag: string

[Link to this property](#)

created_at: string

formatdate-time

[Link to this property](#)

<details>

<summary>

deployment: object { created_at, deployment_id, version_id }

</summary>

created_at: string

[Link to this property](#)

deployment_id: string

[Link to this property](#)

version_id: string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

elements: array of object { id, outputs, type } or object { id, outputs, properties, type } or object { id, outputs, type } or 3 more

</summary>

One of the following:

<details>

<summary>

object { id, outputs, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: object { next }

</summary>

<details>

<summary>

next: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

type: "start"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { id, outputs, properties, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: object { false, true }

</summary>

<details>

<summary>

false: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

true: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

properties: object { conditions }

</summary>

conditions: optional unknown

[Link to this property](#)

</details>

[Link to this property](#)

type: "conditional"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { id, outputs, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: map[object { elementId } ]

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

type: "percentage"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { id, outputs, properties, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: object { fallback, success }

</summary>

<details>

<summary>

fallback: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

success: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

properties: object { key, limit, limitType, window }

</summary>

key: string

[Link to this property](#)

limit: number

[Link to this property](#)

<details>

<summary>

limitType: "count" or "cost"

</summary>

One of the following:

"count"

[Link to this property](#)

"cost"

[Link to this property](#)

</details>

[Link to this property](#)

window: number

[Link to this property](#)

</details>

[Link to this property](#)

type: "rate"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { id, outputs, properties, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: object { fallback, success }

</summary>

<details>

<summary>

fallback: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

success: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

properties: object { model, provider, retries, timeout }

</summary>

model: string

[Link to this property](#)

provider: string

[Link to this property](#)

retries: number

[Link to this property](#)

timeout: number

[Link to this property](#)

</details>

[Link to this property](#)

type: "model"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { id, outputs, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: map[object { elementId } ]

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

type: "end"

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

gateway_id: string

[Link to this property](#)

modified_at: string

formatdate-time

[Link to this property](#)

name: string

minLength1

[Link to this property](#)

<details>

<summary>

version: object { active, created_at, data, 2 more }

</summary>

<details>

<summary>

active: "true" or "false"

</summary>

One of the following:

"true"

[Link to this property](#)

"false"

[Link to this property](#)

</details>

[Link to this property](#)

created_at: string

[Link to this property](#)

data: string

[Link to this property](#)

version_id: string

[Link to this property](#)

is_valid: optional boolean

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

success: boolean

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

DynamicRoutingDeleteResponse object { id, created_at, elements, 3 more }

</summary>

id: string

[Link to this property](#)

created_at: string

formatdate-time

[Link to this property](#)

<details>

<summary>

elements: array of object { id, outputs, type } or object { id, outputs, properties, type } or object { id, outputs, type } or 3 more

</summary>

One of the following:

<details>

<summary>

object { id, outputs, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: object { next }

</summary>

<details>

<summary>

next: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

type: "start"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { id, outputs, properties, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: object { false, true }

</summary>

<details>

<summary>

false: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

true: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

properties: object { conditions }

</summary>

conditions: optional unknown

[Link to this property](#)

</details>

[Link to this property](#)

type: "conditional"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { id, outputs, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: map[object { elementId } ]

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

type: "percentage"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { id, outputs, properties, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: object { fallback, success }

</summary>

<details>

<summary>

fallback: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

success: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

properties: object { key, limit, limitType, window }

</summary>

key: string

[Link to this property](#)

limit: number

[Link to this property](#)

<details>

<summary>

limitType: "count" or "cost"

</summary>

One of the following:

"count"

[Link to this property](#)

"cost"

[Link to this property](#)

</details>

[Link to this property](#)

window: number

[Link to this property](#)

</details>

[Link to this property](#)

type: "rate"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { id, outputs, properties, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: object { fallback, success }

</summary>

<details>

<summary>

fallback: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

success: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

properties: object { model, provider, retries, timeout }

</summary>

model: string

[Link to this property](#)

provider: string

[Link to this property](#)

retries: number

[Link to this property](#)

timeout: number

[Link to this property](#)

</details>

[Link to this property](#)

type: "model"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { id, outputs, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: map[object { elementId } ]

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

type: "end"

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

gateway_id: string

[Link to this property](#)

modified_at: string

formatdate-time

[Link to this property](#)

name: string

minLength1

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

DynamicRoutingListDeploymentsResponse object { data, success }

</summary>

<details>

<summary>

data: object { deployments, order_by, order_by_direction, 2 more }

</summary>

<details>

<summary>

deployments: array of object { created_at, deployment_id, version_id }

</summary>

created_at: string

[Link to this property](#)

deployment_id: string

[Link to this property](#)

version_id: string

[Link to this property](#)

</details>

[Link to this property](#)

order_by: string

[Link to this property](#)

order_by_direction: string

[Link to this property](#)

page: number

[Link to this property](#)

per_page: number

[Link to this property](#)

</details>

[Link to this property](#)

success: boolean

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

DynamicRoutingCreateDeploymentResponse object { id, created_at, elements, 3 more }

</summary>

id: string

[Link to this property](#)

created_at: string

formatdate-time

[Link to this property](#)

<details>

<summary>

elements: array of object { id, outputs, type } or object { id, outputs, properties, type } or object { id, outputs, type } or 3 more

</summary>

One of the following:

<details>

<summary>

object { id, outputs, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: object { next }

</summary>

<details>

<summary>

next: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

type: "start"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { id, outputs, properties, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: object { false, true }

</summary>

<details>

<summary>

false: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

true: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

properties: object { conditions }

</summary>

conditions: optional unknown

[Link to this property](#)

</details>

[Link to this property](#)

type: "conditional"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { id, outputs, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: map[object { elementId } ]

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

type: "percentage"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { id, outputs, properties, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: object { fallback, success }

</summary>

<details>

<summary>

fallback: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

success: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

properties: object { key, limit, limitType, window }

</summary>

key: string

[Link to this property](#)

limit: number

[Link to this property](#)

<details>

<summary>

limitType: "count" or "cost"

</summary>

One of the following:

"count"

[Link to this property](#)

"cost"

[Link to this property](#)

</details>

[Link to this property](#)

window: number

[Link to this property](#)

</details>

[Link to this property](#)

type: "rate"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { id, outputs, properties, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: object { fallback, success }

</summary>

<details>

<summary>

fallback: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

success: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

properties: object { model, provider, retries, timeout }

</summary>

model: string

[Link to this property](#)

provider: string

[Link to this property](#)

retries: number

[Link to this property](#)

timeout: number

[Link to this property](#)

</details>

[Link to this property](#)

type: "model"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { id, outputs, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: map[object { elementId } ]

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

type: "end"

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

gateway_id: string

[Link to this property](#)

modified_at: string

formatdate-time

[Link to this property](#)

name: string

minLength1

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

DynamicRoutingListVersionsResponse object { data, success }

</summary>

<details>

<summary>

data: object { order_by, order_by_direction, page, 2 more }

</summary>

order_by: string

[Link to this property](#)

order_by_direction: string

[Link to this property](#)

page: number

[Link to this property](#)

per_page: number

[Link to this property](#)

<details>

<summary>

versions: array of object { active, created_at, data, 2 more }

</summary>

<details>

<summary>

active: "true" or "false"

</summary>

One of the following:

"true"

[Link to this property](#)

"false"

[Link to this property](#)

</details>

[Link to this property](#)

created_at: string

[Link to this property](#)

data: string

[Link to this property](#)

version_id: string

[Link to this property](#)

is_valid: optional boolean

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

success: boolean

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

DynamicRoutingCreateVersionResponse object { id, created_at, elements, 3 more }

</summary>

id: string

[Link to this property](#)

created_at: string

formatdate-time

[Link to this property](#)

<details>

<summary>

elements: array of object { id, outputs, type } or object { id, outputs, properties, type } or object { id, outputs, type } or 3 more

</summary>

One of the following:

<details>

<summary>

object { id, outputs, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: object { next }

</summary>

<details>

<summary>

next: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

type: "start"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { id, outputs, properties, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: object { false, true }

</summary>

<details>

<summary>

false: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

true: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

properties: object { conditions }

</summary>

conditions: optional unknown

[Link to this property](#)

</details>

[Link to this property](#)

type: "conditional"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { id, outputs, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: map[object { elementId } ]

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

type: "percentage"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { id, outputs, properties, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: object { fallback, success }

</summary>

<details>

<summary>

fallback: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

success: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

properties: object { key, limit, limitType, window }

</summary>

key: string

[Link to this property](#)

limit: number

[Link to this property](#)

<details>

<summary>

limitType: "count" or "cost"

</summary>

One of the following:

"count"

[Link to this property](#)

"cost"

[Link to this property](#)

</details>

[Link to this property](#)

window: number

[Link to this property](#)

</details>

[Link to this property](#)

type: "rate"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { id, outputs, properties, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: object { fallback, success }

</summary>

<details>

<summary>

fallback: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

success: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

properties: object { model, provider, retries, timeout }

</summary>

model: string

[Link to this property](#)

provider: string

[Link to this property](#)

retries: number

[Link to this property](#)

timeout: number

[Link to this property](#)

</details>

[Link to this property](#)

type: "model"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { id, outputs, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: map[object { elementId } ]

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

type: "end"

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

gateway_id: string

[Link to this property](#)

modified_at: string

formatdate-time

[Link to this property](#)

name: string

minLength1

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

DynamicRoutingGetVersionResponse object { id, active, created_at, 7 more }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

active: "true" or "false"

</summary>

One of the following:

"true"

[Link to this property](#)

"false"

[Link to this property](#)

</details>

[Link to this property](#)

created_at: string

[Link to this property](#)

data: string

[Link to this property](#)

<details>

<summary>

elements: array of object { id, outputs, type } or object { id, outputs, properties, type } or object { id, outputs, type } or 3 more

</summary>

One of the following:

<details>

<summary>

object { id, outputs, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: object { next }

</summary>

<details>

<summary>

next: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

type: "start"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { id, outputs, properties, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: object { false, true }

</summary>

<details>

<summary>

false: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

true: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

properties: object { conditions }

</summary>

conditions: optional unknown

[Link to this property](#)

</details>

[Link to this property](#)

type: "conditional"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { id, outputs, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: map[object { elementId } ]

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

type: "percentage"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { id, outputs, properties, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: object { fallback, success }

</summary>

<details>

<summary>

fallback: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

success: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

properties: object { key, limit, limitType, window }

</summary>

key: string

[Link to this property](#)

limit: number

[Link to this property](#)

<details>

<summary>

limitType: "count" or "cost"

</summary>

One of the following:

"count"

[Link to this property](#)

"cost"

[Link to this property](#)

</details>

[Link to this property](#)

window: number

[Link to this property](#)

</details>

[Link to this property](#)

type: "rate"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { id, outputs, properties, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: object { fallback, success }

</summary>

<details>

<summary>

fallback: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

success: object { elementId }

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

properties: object { model, provider, retries, timeout }

</summary>

model: string

[Link to this property](#)

provider: string

[Link to this property](#)

retries: number

[Link to this property](#)

timeout: number

[Link to this property](#)

</details>

[Link to this property](#)

type: "model"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { id, outputs, type }

</summary>

id: string

[Link to this property](#)

<details>

<summary>

outputs: map[object { elementId } ]

</summary>

elementId: string

[Link to this property](#)

</details>

[Link to this property](#)

type: "end"

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

gateway_id: string

[Link to this property](#)

modified_at: string

formatdate-time

[Link to this property](#)

name: string

minLength1

[Link to this property](#)

version_id: string

[Link to this property](#)

is_valid: optional boolean

[Link to this property](#)

</details>

[Link to this property](#)

##### [List provider keys](/api/resources/ai_gateway/subresources/provider_configs/methods/list)

GET/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/provider_configs

##### [Store a provider key](/api/resources/ai_gateway/subresources/provider_configs/methods/create)

POST/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/provider_configs

##### Models

<details>

<summary>

ProviderConfigListResponse object { id, alias, default_config, 8 more }

</summary>

id: string

[Link to this property](#)

alias: string

[Link to this property](#)

default_config: boolean

[Link to this property](#)

gateway_id: string

Unique identifier of the AI Gateway within the account.

maxLength64

minLength1

[Link to this property](#)

modified_at: string

formatdate-time

[Link to this property](#)

provider_slug: string

[Link to this property](#)

secret_id: string

[Link to this property](#)

secret_preview: string

[Link to this property](#)

last_used_at: optional string

UTC date (YYYY-MM-DD) the gateway last selected this key to authenticate a request to the provider, whether or not the request succeeded. Updated at most once a day. Null if the gateway has not used the key since this field was introduced.

formatdate

[Link to this property](#)

rate_limit: optional number

[Link to this property](#)

rate_limit_period: optional number

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

ProviderConfigCreateResponse object { id, alias, default_config, 8 more }

</summary>

id: string

[Link to this property](#)

alias: string

[Link to this property](#)

default_config: boolean

[Link to this property](#)

gateway_id: string

Unique identifier of the AI Gateway within the account.

maxLength64

minLength1

[Link to this property](#)

modified_at: string

formatdate-time

[Link to this property](#)

provider_slug: string

[Link to this property](#)

secret_id: string

[Link to this property](#)

secret_preview: string

[Link to this property](#)

last_used_at: optional string

UTC date (YYYY-MM-DD) the gateway last selected this key to authenticate a request to the provider, whether or not the request succeeded. Updated at most once a day. Null if the gateway has not used the key since this field was introduced.

formatdate

[Link to this property](#)

rate_limit: optional number

[Link to this property](#)

rate_limit_period: optional number

[Link to this property](#)

</details>

[Link to this property](#)

##### [List policies](/api/resources/ai_gateway/subresources/policies/methods/list)

GET/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/policies

##### [Get a policy](/api/resources/ai_gateway/subresources/policies/methods/get)

GET/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/policies/{id}

##### [Create a policy](/api/resources/ai_gateway/subresources/policies/methods/create)

POST/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/policies

##### [Edit a policy](/api/resources/ai_gateway/subresources/policies/methods/edit)

PATCH/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/policies/{id}

##### [Delete a policy](/api/resources/ai_gateway/subresources/policies/methods/delete)

DELETE/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/policies/{id}

##### Models

<details>

<summary>

PolicyListResponse object { id, action, actor, 6 more }

</summary>

id: string

The policy ID.

formatuuid

[Link to this property](#)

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

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { type, except }

</summary>

type: "block"

Block matching requests.

[Link to this property](#)

except: optional boolean

When true, block requests that do not match `resource` instead.

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { amount, technique, type, 3 more }

</summary>

amount: number

The spend limit in USD.

exclusiveMinimum

minimum0

[Link to this property](#)

<details>

<summary>

technique: "fixed" or "sliding" or "named-interval"

How the limit resets: `sliding` covers the last `window` seconds, `fixed` resets every `window` seconds, and `named-interval` resets at the start of each `period`.

</summary>

One of the following:

"fixed"

[Link to this property](#)

"sliding"

[Link to this property](#)

"named-interval"

[Link to this property](#)

</details>

[Link to this property](#)

type: "limit"

Limit spend over a time window or a calendar period.

[Link to this property](#)

<details>

<summary>

alerts: optional array of object { percentage }

Up to 5 alerts. Only for `named-interval`.

</summary>

percentage: number

The share of the limit, in whole percent, at which to alert.

maximum100

minimum1

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

period: optional "monthly" or "weekly" or "daily" or "hourly"

A UTC calendar period. Required for `named-interval`, and only for it.

</summary>

One of the following:

"monthly"

[Link to this property](#)

"weekly"

[Link to this property](#)

"daily"

[Link to this property](#)

"hourly"

[Link to this property](#)

</details>

[Link to this property](#)

window: optional number

The window length in seconds. Required for `fixed` and `sliding`, and only for them.

exclusiveMinimum

minimum0

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

actor: string

Who the policy applies to: a template whose `{…}` parts are CEL, such as `{cf.user.email}`. Each value gets its own spend limit.

[Link to this property](#)

condition: string

A CEL expression over `cf` and `metadata`; the policy applies when it is true.

[Link to this property](#)

created_at: string

When the policy was created.

formatdate-time

[Link to this property](#)

enabled: boolean

Whether the policy applies to requests.

[Link to this property](#)

modified_at: string

When the policy was last changed.

formatdate-time

[Link to this property](#)

name: string

A label for the policy.

[Link to this property](#)

<details>

<summary>

resource: object { models, providers }

The requests the policy applies to. Omit both fields to match every request.

</summary>

models: optional array of string

The models to match. Omit to match every model.

[Link to this property](#)

providers: optional array of string

The providers to match. Omit to match every provider. With `models`, list exactly one.

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

PolicyGetResponse object { id, action, actor, 6 more }

The policy.

</summary>

id: string

The policy ID.

formatuuid

[Link to this property](#)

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

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { type, except }

</summary>

type: "block"

Block matching requests.

[Link to this property](#)

except: optional boolean

When true, block requests that do not match `resource` instead.

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { amount, technique, type, 3 more }

</summary>

amount: number

The spend limit in USD.

exclusiveMinimum

minimum0

[Link to this property](#)

<details>

<summary>

technique: "fixed" or "sliding" or "named-interval"

How the limit resets: `sliding` covers the last `window` seconds, `fixed` resets every `window` seconds, and `named-interval` resets at the start of each `period`.

</summary>

One of the following:

"fixed"

[Link to this property](#)

"sliding"

[Link to this property](#)

"named-interval"

[Link to this property](#)

</details>

[Link to this property](#)

type: "limit"

Limit spend over a time window or a calendar period.

[Link to this property](#)

<details>

<summary>

alerts: optional array of object { percentage }

Up to 5 alerts. Only for `named-interval`.

</summary>

percentage: number

The share of the limit, in whole percent, at which to alert.

maximum100

minimum1

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

period: optional "monthly" or "weekly" or "daily" or "hourly"

A UTC calendar period. Required for `named-interval`, and only for it.

</summary>

One of the following:

"monthly"

[Link to this property](#)

"weekly"

[Link to this property](#)

"daily"

[Link to this property](#)

"hourly"

[Link to this property](#)

</details>

[Link to this property](#)

window: optional number

The window length in seconds. Required for `fixed` and `sliding`, and only for them.

exclusiveMinimum

minimum0

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

actor: string

Who the policy applies to: a template whose `{…}` parts are CEL, such as `{cf.user.email}`. Each value gets its own spend limit.

[Link to this property](#)

condition: string

A CEL expression over `cf` and `metadata`; the policy applies when it is true.

[Link to this property](#)

created_at: string

When the policy was created.

formatdate-time

[Link to this property](#)

enabled: boolean

Whether the policy applies to requests.

[Link to this property](#)

modified_at: string

When the policy was last changed.

formatdate-time

[Link to this property](#)

name: string

A label for the policy.

[Link to this property](#)

<details>

<summary>

resource: object { models, providers }

The requests the policy applies to. Omit both fields to match every request.

</summary>

models: optional array of string

The models to match. Omit to match every model.

[Link to this property](#)

providers: optional array of string

The providers to match. Omit to match every provider. With `models`, list exactly one.

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

PolicyCreateResponse object { id, action, actor, 6 more }

The policy.

</summary>

id: string

The policy ID.

formatuuid

[Link to this property](#)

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

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { type, except }

</summary>

type: "block"

Block matching requests.

[Link to this property](#)

except: optional boolean

When true, block requests that do not match `resource` instead.

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { amount, technique, type, 3 more }

</summary>

amount: number

The spend limit in USD.

exclusiveMinimum

minimum0

[Link to this property](#)

<details>

<summary>

technique: "fixed" or "sliding" or "named-interval"

How the limit resets: `sliding` covers the last `window` seconds, `fixed` resets every `window` seconds, and `named-interval` resets at the start of each `period`.

</summary>

One of the following:

"fixed"

[Link to this property](#)

"sliding"

[Link to this property](#)

"named-interval"

[Link to this property](#)

</details>

[Link to this property](#)

type: "limit"

Limit spend over a time window or a calendar period.

[Link to this property](#)

<details>

<summary>

alerts: optional array of object { percentage }

Up to 5 alerts. Only for `named-interval`.

</summary>

percentage: number

The share of the limit, in whole percent, at which to alert.

maximum100

minimum1

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

period: optional "monthly" or "weekly" or "daily" or "hourly"

A UTC calendar period. Required for `named-interval`, and only for it.

</summary>

One of the following:

"monthly"

[Link to this property](#)

"weekly"

[Link to this property](#)

"daily"

[Link to this property](#)

"hourly"

[Link to this property](#)

</details>

[Link to this property](#)

window: optional number

The window length in seconds. Required for `fixed` and `sliding`, and only for them.

exclusiveMinimum

minimum0

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

actor: string

Who the policy applies to: a template whose `{…}` parts are CEL, such as `{cf.user.email}`. Each value gets its own spend limit.

[Link to this property](#)

condition: string

A CEL expression over `cf` and `metadata`; the policy applies when it is true.

[Link to this property](#)

created_at: string

When the policy was created.

formatdate-time

[Link to this property](#)

enabled: boolean

Whether the policy applies to requests.

[Link to this property](#)

modified_at: string

When the policy was last changed.

formatdate-time

[Link to this property](#)

name: string

A label for the policy.

[Link to this property](#)

<details>

<summary>

resource: object { models, providers }

The requests the policy applies to. Omit both fields to match every request.

</summary>

models: optional array of string

The models to match. Omit to match every model.

[Link to this property](#)

providers: optional array of string

The providers to match. Omit to match every provider. With `models`, list exactly one.

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

PolicyEditResponse object { id, action, actor, 6 more }

The policy.

</summary>

id: string

The policy ID.

formatuuid

[Link to this property](#)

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

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { type, except }

</summary>

type: "block"

Block matching requests.

[Link to this property](#)

except: optional boolean

When true, block requests that do not match `resource` instead.

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { amount, technique, type, 3 more }

</summary>

amount: number

The spend limit in USD.

exclusiveMinimum

minimum0

[Link to this property](#)

<details>

<summary>

technique: "fixed" or "sliding" or "named-interval"

How the limit resets: `sliding` covers the last `window` seconds, `fixed` resets every `window` seconds, and `named-interval` resets at the start of each `period`.

</summary>

One of the following:

"fixed"

[Link to this property](#)

"sliding"

[Link to this property](#)

"named-interval"

[Link to this property](#)

</details>

[Link to this property](#)

type: "limit"

Limit spend over a time window or a calendar period.

[Link to this property](#)

<details>

<summary>

alerts: optional array of object { percentage }

Up to 5 alerts. Only for `named-interval`.

</summary>

percentage: number

The share of the limit, in whole percent, at which to alert.

maximum100

minimum1

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

period: optional "monthly" or "weekly" or "daily" or "hourly"

A UTC calendar period. Required for `named-interval`, and only for it.

</summary>

One of the following:

"monthly"

[Link to this property](#)

"weekly"

[Link to this property](#)

"daily"

[Link to this property](#)

"hourly"

[Link to this property](#)

</details>

[Link to this property](#)

window: optional number

The window length in seconds. Required for `fixed` and `sliding`, and only for them.

exclusiveMinimum

minimum0

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

actor: string

Who the policy applies to: a template whose `{…}` parts are CEL, such as `{cf.user.email}`. Each value gets its own spend limit.

[Link to this property](#)

condition: string

A CEL expression over `cf` and `metadata`; the policy applies when it is true.

[Link to this property](#)

created_at: string

When the policy was created.

formatdate-time

[Link to this property](#)

enabled: boolean

Whether the policy applies to requests.

[Link to this property](#)

modified_at: string

When the policy was last changed.

formatdate-time

[Link to this property](#)

name: string

A label for the policy.

[Link to this property](#)

<details>

<summary>

resource: object { models, providers }

The requests the policy applies to. Omit both fields to match every request.

</summary>

models: optional array of string

The models to match. Omit to match every model.

[Link to this property](#)

providers: optional array of string

The providers to match. Omit to match every provider. With `models`, list exactly one.

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

PolicyDeleteResponse object { id }

The deleted policy.

</summary>

id: string

The ID of the deleted policy.

[Link to this property](#)

</details>

[Link to this property](#)

##### [Get policy usage](/api/resources/ai_gateway/subresources/policies/subresources/usage/methods/get)

GET/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/policies/{id}/usage

##### Models

<details>

<summary>

UsageGetResponse object { end, start, total_cost, 2 more }

The policy’s usage.

</summary>

end: string

The end of the range used.

formatdate-time

[Link to this property](#)

start: string

The start of the range used.

formatdate-time

[Link to this property](#)

total_cost: number

The total spend in USD.

[Link to this property](#)

total_requests: number

The total requests matched.

[Link to this property](#)

<details>

<summary>

usage_by_dimension: map[array of object { cost, requests, value } ]

Usage per value, keyed by each dimension in the policy’s actor.

</summary>

cost: number

The spend in USD for this value.

[Link to this property](#)

requests: number

The requests matched for this value.

[Link to this property](#)

value: string

A value of the actor’s dimension.

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

##### [List model aliases](/api/resources/ai_gateway/subresources/model_aliases/methods/list)

GET/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/model_aliases

##### [Get a model alias](/api/resources/ai_gateway/subresources/model_aliases/methods/get)

GET/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/model_aliases/{id}

##### [Create a model alias](/api/resources/ai_gateway/subresources/model_aliases/methods/create)

POST/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/model_aliases

##### [Update a model alias](/api/resources/ai_gateway/subresources/model_aliases/methods/update)

PUT/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/model_aliases/{id}

##### [Delete a model alias](/api/resources/ai_gateway/subresources/model_aliases/methods/delete)

DELETE/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/model_aliases/{id}

##### Models

<details>

<summary>

ModelAliasListResponse object { id, created_at, gateway_id, 4 more }

</summary>

id: string

[Link to this property](#)

created_at: number

[Link to this property](#)

gateway_id: string

[Link to this property](#)

<details>

<summary>

models: array of object { model, providers }

</summary>

model: string

maxLength256

minLength1

[Link to this property](#)

providers: optional array of string

[Link to this property](#)

</details>

[Link to this property](#)

name: string

maxLength64

minLength1

[Link to this property](#)

updated_at: number

[Link to this property](#)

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

[Link to this property](#)

"smart"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

mode: optional "cost" or "best"

</summary>

One of the following:

"cost"

[Link to this property](#)

"best"

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

ModelAliasGetResponse object { id, created_at, gateway_id, 4 more }

</summary>

id: string

[Link to this property](#)

created_at: number

[Link to this property](#)

gateway_id: string

[Link to this property](#)

<details>

<summary>

models: array of object { model, providers }

</summary>

model: string

maxLength256

minLength1

[Link to this property](#)

providers: optional array of string

[Link to this property](#)

</details>

[Link to this property](#)

name: string

maxLength64

minLength1

[Link to this property](#)

updated_at: number

[Link to this property](#)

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

[Link to this property](#)

"smart"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

mode: optional "cost" or "best"

</summary>

One of the following:

"cost"

[Link to this property](#)

"best"

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

ModelAliasCreateResponse object { id, created_at, gateway_id, 4 more }

</summary>

id: string

[Link to this property](#)

created_at: number

[Link to this property](#)

gateway_id: string

[Link to this property](#)

<details>

<summary>

models: array of object { model, providers }

</summary>

model: string

maxLength256

minLength1

[Link to this property](#)

providers: optional array of string

[Link to this property](#)

</details>

[Link to this property](#)

name: string

maxLength64

minLength1

[Link to this property](#)

updated_at: number

[Link to this property](#)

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

[Link to this property](#)

"smart"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

mode: optional "cost" or "best"

</summary>

One of the following:

"cost"

[Link to this property](#)

"best"

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

ModelAliasUpdateResponse object { id, created_at, gateway_id, 4 more }

</summary>

id: string

[Link to this property](#)

created_at: number

[Link to this property](#)

gateway_id: string

[Link to this property](#)

<details>

<summary>

models: array of object { model, providers }

</summary>

model: string

maxLength256

minLength1

[Link to this property](#)

providers: optional array of string

[Link to this property](#)

</details>

[Link to this property](#)

name: string

maxLength64

minLength1

[Link to this property](#)

updated_at: number

[Link to this property](#)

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

[Link to this property](#)

"smart"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

mode: optional "cost" or "best"

</summary>

One of the following:

"cost"

[Link to this property](#)

"best"

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

ModelAliasDeleteResponse object { id, created_at, gateway_id, 4 more }

</summary>

id: string

[Link to this property](#)

created_at: number

[Link to this property](#)

gateway_id: string

[Link to this property](#)

<details>

<summary>

models: array of object { model, providers }

</summary>

model: string

maxLength256

minLength1

[Link to this property](#)

providers: optional array of string

[Link to this property](#)

</details>

[Link to this property](#)

name: string

maxLength64

minLength1

[Link to this property](#)

updated_at: number

[Link to this property](#)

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

[Link to this property](#)

"smart"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

mode: optional "cost" or "best"

</summary>

One of the following:

"cost"

[Link to this property](#)

"best"

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

##### [Get Gateway URL](/api/resources/ai_gateway/subresources/urls/methods/get)

GET/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/url/{provider}

##### Models

URLGetResponse = string

[Link to this property](#)

##### [Get credit balance](/api/resources/ai_gateway/subresources/billing/methods/credit_balance)

GET/accounts/{account_id}/ai-gateway/billing/credit-balance

##### [Get usage history](/api/resources/ai_gateway/subresources/billing/methods/usage_history)

GET/accounts/{account_id}/ai-gateway/billing/usage-history

##### [Get invoice history](/api/resources/ai_gateway/subresources/billing/methods/invoice_history)

GET/accounts/{account_id}/ai-gateway/billing/invoice-history

##### [Get invoice preview](/api/resources/ai_gateway/subresources/billing/methods/invoice_preview)

GET/accounts/{account_id}/ai-gateway/billing/invoice-preview

##### Models

<details>

<summary>

BillingCreditBalanceResponse object { balance, has_default_payment_method, payment_method, 2 more }

</summary>

balance: number

Credit balance in US cents. Can be fractional, because usage is deducted in fractions of a cent, and is negative when usage overdraws it.

[Link to this property](#)

has_default_payment_method: boolean

Whether AI Gateway billing has a default payment method for the account.

[Link to this property](#)

<details>

<summary>

payment_method: object { brand, last4 }

The default payment method’s card. Null when there is no default, it isn’t a card, or it couldn’t be read.

</summary>

brand: optional string

Card brand, such as `visa`.

[Link to this property](#)

last4: optional string

Last 4 digits of the card.

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

topup_config: object { amount, threshold, disabledReason, 2 more }

Auto top-up configuration, as GET /topup/config returns it.

</summary>

amount: number

Amount in cents that each auto top-up adds. 0 when auto top-up is off.

[Link to this property](#)

threshold: number

Balance threshold in cents that triggers an auto top-up. 0 when auto top-up is off.

[Link to this property](#)

disabledReason: optional string

Why auto top-up was stopped. Present only once it stopped.

[Link to this property](#)

error: optional string

Message from the failure that stopped auto top-up. Present only once it stopped.

[Link to this property](#)

lastFailedAt: optional number

When auto top-up was stopped, as a Unix timestamp in milliseconds. Present only once it stopped.

[Link to this property](#)

</details>

[Link to this property](#)

first_topup_success: optional boolean

Whether the account completed its first top-up. Auto top-up can be set up only after it.

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

BillingUsageHistoryResponse object { history }

</summary>

<details>

<summary>

history: array of object { id, aggregated_value, end_time, start_time }

Usage cost per window of `value_grouping_window`.

</summary>

id: string

Usage summary identifier.

[Link to this property](#)

aggregated_value: number

AI Gateway usage cost in the window, in US dollars.

[Link to this property](#)

end_time: number

End of the window (exclusive), as a Unix timestamp in seconds.

[Link to this property](#)

start_time: number

Start of the window, as a Unix timestamp in seconds.

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

BillingInvoiceHistoryResponse object { invoices, pagination }

</summary>

<details>

<summary>

invoices: array of object { amount_due, amount_paid, amount_remaining, 11 more }

Top-up invoices matching `type`, up to 100.

</summary>

amount_due: number

Amount due, in US cents.

[Link to this property](#)

amount_paid: number

Amount paid, in US cents.

[Link to this property](#)

amount_remaining: number

Amount still owed, in US cents.

[Link to this property](#)

currency: string

Lowercase ISO 4217 currency code.

[Link to this property](#)

id: optional string

Invoice number, as printed on the invoice, rather than an identifier. Null until the invoice is finalized.

[Link to this property](#)

attempt_count: optional number

Number of payment attempts.

[Link to this property](#)

attempted: optional boolean

Whether payment was attempted.

[Link to this property](#)

auto_advance: optional boolean

Whether the invoice is finalized and collected without an explicit action. False for top-up invoices, which are charged when the top-up is made.

[Link to this property](#)

created: optional number

When the invoice was created, as a Unix timestamp in seconds.

[Link to this property](#)

created_by: optional string

What created the invoice. Always `AI_GATEWAY`.

[Link to this property](#)

description: optional string

Invoice description.

[Link to this property](#)

invoice_origin: optional string

How the top-up was made: `auto` or `manual`.

[Link to this property](#)

invoice_pdf: optional string

URL of the invoice PDF. Null until the invoice is finalized.

[Link to this property](#)

status: optional string

Invoice status: `draft`, `open`, `paid`, `uncollectible`, or `void`.

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

pagination: object { has_more, page, per_page, total_count }

Pagination details. Results come in a single page.

</summary>

has_more: boolean

Whether more invoices match than returned.

[Link to this property](#)

page: number

Page number. Always 1.

[Link to this property](#)

per_page: number

Page size.

[Link to this property](#)

total_count: number

Number of matching invoices.

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

BillingInvoicePreviewResponse object { id, amount_due, amount_paid, 6 more }

</summary>

id: string

Invoice number, as printed on the invoice, rather than an identifier. Empty until the invoice is finalized.

[Link to this property](#)

amount_due: number

Amount due, in US cents.

[Link to this property](#)

amount_paid: number

Amount paid, in US cents.

[Link to this property](#)

amount_remaining: number

Amount still owed, in US cents.

[Link to this property](#)

currency: string

Lowercase ISO 4217 currency code.

[Link to this property](#)

<details>

<summary>

invoice_lines: array of object { amount, currency, description, 4 more }

Invoice line items.

</summary>

amount: number

Line item amount, in US cents.

[Link to this property](#)

currency: string

Lowercase ISO 4217 currency code.

[Link to this property](#)

description: string

Line item description.

[Link to this property](#)

<details>

<summary>

period: object { end, start }

Period the line item covers.

</summary>

end: number

End of the period, as a Unix timestamp in seconds.

[Link to this property](#)

start: number

Start of the period, as a Unix timestamp in seconds.

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

pricing: object { unit_amount_decimal }

Line item pricing.

</summary>

unit_amount_decimal: string

Unit price in US cents, as a decimal string.

[Link to this property](#)

</details>

[Link to this property](#)

quantity: number

Quantity billed.

[Link to this property](#)

<details>

<summary>

pretax_credit_amounts: optional array of object { amount, type, credit_balance_transaction, discount }

Credits applied to the line item before tax.

</summary>

amount: number

Credit applied, in US cents.

[Link to this property](#)

type: string

Credit type: `credit_balance_transaction` or `discount`.

[Link to this property](#)

credit_balance_transaction: optional string

Credit balance transaction identifier, when `type` is `credit_balance_transaction`.

[Link to this property](#)

discount: optional string

Discount identifier, when `type` is `discount`.

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

period_end: number

End of the billing period, as a Unix timestamp in seconds.

[Link to this property](#)

period_start: number

Start of the billing period, as a Unix timestamp in seconds.

[Link to this property](#)

<details>

<summary>

status: "draft" or "open" or "paid" or 2 more

Invoice status.

</summary>

One of the following:

"draft"

[Link to this property](#)

"open"

[Link to this property](#)

"paid"

[Link to this property](#)

"uncollectible"

[Link to this property](#)

"void"

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

##### [Create a top-up](/api/resources/ai_gateway/subresources/billing/subresources/topup/methods/create)

POST/accounts/{account_id}/ai-gateway/billing/topup

##### [Check top-up status](/api/resources/ai_gateway/subresources/billing/subresources/topup/methods/status)

POST/accounts/{account_id}/ai-gateway/billing/topup/status

##### [Check top-up eligibility (deprecated)](/api/resources/ai_gateway/subresources/billing/subresources/topup/methods/eligibility)

POST/accounts/{account_id}/ai-gateway/billing/topup/eligibility

##### [Get top-up eligibility](/api/resources/ai_gateway/subresources/billing/subresources/topup/methods/get_eligibility)

GET/accounts/{account_id}/ai-gateway/billing/topup/eligibility

##### [Get account top-up limits (deprecated)](/api/resources/ai_gateway/subresources/billing/subresources/topup/methods/limits)

GET/accounts/{account_id}/ai-gateway/billing/topup/limits

##### Models

<details>

<summary>

TopupCreateResponse object { client_secret, onboarding, payment_intent_id, 2 more }

</summary>

client_secret: string

Client secret used to complete payment authentication.

[Link to this property](#)

onboarding: boolean

Whether the user was already onboarded.

[Link to this property](#)

payment_intent_id: string

Top-up payment identifier.

[Link to this property](#)

brand: optional string

Card brand (visa, mastercard, etc.).

[Link to this property](#)

last4: optional string

Last 4 digits of card.

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

TopupStatusResponse object { payment_intent_id, status }

</summary>

payment_intent_id: string

Top-up identifier from the request.

[Link to this property](#)

<details>

<summary>

status: "completed" or "pending"

`completed` once the top-up payment is processed and its credits are added to the balance, `pending` until then.

</summary>

One of the following:

"completed"

[Link to this property](#)

"pending"

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

TopupEligibilityResponse object { account_payment_method_state, aig_customer_state, aig_default_payment_method_state, 5 more }

</summary>

<details>

<summary>

account_payment_method_state: "NONE" or "UNSUPPORTED_ONLY" or "SUPPORTED_PRESENT" or "UNKNOWN"

Account-level payment-method state derived from the provided list.

</summary>

One of the following:

"NONE"

[Link to this property](#)

"UNSUPPORTED_ONLY"

[Link to this property](#)

"SUPPORTED_PRESENT"

[Link to this property](#)

"UNKNOWN"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

aig_customer_state: "RESOLVED" or "RESOLUTION_FAILED"

AI Gateway billing profile resolution outcome.

</summary>

One of the following:

"RESOLVED"

[Link to this property](#)

"RESOLUTION_FAILED"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

aig_default_payment_method_state: "PRESENT" or "MISSING"

Whether AI Gateway billing has a default payment method.

</summary>

One of the following:

"PRESENT"

[Link to this property](#)

"MISSING"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

display_payment_method: object { last4, brand }

Card to reference in the UI, e.g. “use card ending 1234”.

</summary>

last4: string

Last 4 digits of the card.

[Link to this property](#)

brand: optional string

Card brand, when known.

[Link to this property](#)

</details>

[Link to this property](#)

eligible: boolean

True only when reason === ELIGIBLE.

[Link to this property](#)

<details>

<summary>

reason: "ELIGIBLE" or "NO_ACCOUNT_PAYMENT_METHOD" or "UNSUPPORTED_ACCOUNT_PAYMENT_METHOD" or 6 more

Canonical eligibility outcome for display and support triage.

</summary>

One of the following:

"ELIGIBLE"

[Link to this property](#)

"NO_ACCOUNT_PAYMENT_METHOD"

[Link to this property](#)

"UNSUPPORTED_ACCOUNT_PAYMENT_METHOD"

[Link to this property](#)

"ACCOUNT_PAYMENT_METHOD_NOT_DEFAULT"

[Link to this property](#)

"ACCOUNT_PAYMENT_METHOD_NOT_LINKED_TO_AIG"

[Link to this property](#)

"CONTRACT_BILLING_NOT_SELF_SERVE"

[Link to this property](#)

"AIG_CUSTOMER_RESOLUTION_FAILED"

[Link to this property](#)

"PENDING_3DS_AUTHENTICATION"

[Link to this property](#)

"PAYMENT_AUTHENTICATION_FAILED"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

recommended_action: "NONE" or "ADD_SUPPORTED_PAYMENT_METHOD" or "USE_EXISTING_CARD" or 4 more

Machine-readable next step.

</summary>

One of the following:

"NONE"

[Link to this property](#)

"ADD_SUPPORTED_PAYMENT_METHOD"

[Link to this property](#)

"USE_EXISTING_CARD"

[Link to this property](#)

"SET_CARD_AS_DEFAULT"

[Link to this property](#)

"CONTACT_SUPPORT"

[Link to this property](#)

"RESUME_AUTHENTICATION"

[Link to this property](#)

"RETRY"

[Link to this property](#)

</details>

[Link to this property](#)

recoverable: boolean

Whether the customer can resolve this themselves (vs contact support).

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

TopupGetEligibilityResponse object { auto_topup, contract_version, evaluated_at, 4 more }

</summary>

<details>

<summary>

auto_topup: object { can_configure, config, limits, 3 more }

Auto top-up state.

</summary>

can_configure: boolean

Whether auto top-up can be set up or changed now.

[Link to this property](#)

<details>

<summary>

config: object { amount_cents, threshold_cents }

Configured threshold and amount. Null unless `state` is `active` or `needs_confirmation`.

</summary>

amount_cents: number

Amount in cents that each auto top-up adds.

[Link to this property](#)

threshold_cents: number

Balance threshold in cents that triggers an auto top-up.

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

limits: object { amount_max_cents, amount_min_cents, threshold_min_cents }

Allowed auto top-up values.

</summary>

amount_max_cents: number

Maximum auto top-up amount in cents.

[Link to this property](#)

amount_min_cents: number

Minimum auto top-up amount in cents.

[Link to this property](#)

threshold_min_cents: number

Minimum threshold in cents.

[Link to this property](#)

</details>

[Link to this property](#)

payment_method_id: string

Payment method auto top-up charges or, once stopped, the one it stopped on. Null when there is none to name.

[Link to this property](#)

<details>

<summary>

state: "first_topup_required" or "not_configured" or "active" or 2 more

`first_topup_required`: auto top-up can be set up after the first manual top-up. `not_configured`: auto top-up is off. `active`: auto top-up is on. `needs_confirmation`: auto top-up is on, but its card has to be confirmed or replaced. `stopped`: auto top-up was turned off; `stopped_reason` says why, when known.

</summary>

One of the following:

"first_topup_required"

[Link to this property](#)

"not_configured"

[Link to this property](#)

"active"

[Link to this property](#)

"needs_confirmation"

[Link to this property](#)

"stopped"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

stopped_reason: optional "payment_method_removed" or "payment_method_changed" or "expired_card" or 4 more

Why auto top-up stopped. Present only when `state` is `stopped` and the reason is known.

</summary>

One of the following:

"payment_method_removed"

[Link to this property](#)

"payment_method_changed"

[Link to this property](#)

"expired_card"

[Link to this property](#)

"payment_method_not_supported"

[Link to this property](#)

"prepaid_card_not_supported"

[Link to this property](#)

"payment_declined"

[Link to this property](#)

"amount_out_of_range"

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

contract_version: 2

Response contract version. Always `2`.

[Link to this property](#)

evaluated_at: string

When eligibility was evaluated, as an ISO 8601 timestamp.

formatdate-time

[Link to this property](#)

<details>

<summary>

manual_topup: object { available, default_payment_method_id, limits }

Manual top-up availability.

</summary>

available: boolean

Whether a manual top-up can be made now. True only when `status` is `ready`.

[Link to this property](#)

default_payment_method_id: string

Payment method to preselect: the default when it can pay, otherwise the first that can. Null when none can.

[Link to this property](#)

<details>

<summary>

limits: object { currency, max_cents, min_cents }

Allowed manual top-up amounts.

</summary>

currency: "USD"

Currency of the amounts. Always `USD`.

[Link to this property](#)

max_cents: number

Maximum top-up amount in cents.

[Link to this property](#)

min_cents: number

Minimum top-up amount in cents.

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

payment_methods: array of object { id, is_default, type, 6 more }

The account’s payment methods, and whether each can pay for a top-up.

</summary>

id: string

Payment method identifier.

[Link to this property](#)

is_default: boolean

Whether this is the account’s default payment method.

[Link to this property](#)

<details>

<summary>

type: "card" or "apple_pay" or "google_pay" or 3 more

Payment method type. A card saved in a wallet has the wallet type and its card details. `link` is a card saved with Link, which has card details, or a Link payment that no card funds, which has none.

</summary>

One of the following:

"card"

[Link to this property](#)

"apple_pay"

[Link to this property](#)

"google_pay"

[Link to this property](#)

"link"

[Link to this property](#)

"paypal"

[Link to this property](#)

"other"

[Link to this property](#)

</details>

[Link to this property](#)

usable: boolean

Whether this payment method can pay for a top-up.

[Link to this property](#)

brand: optional string

Card brand. Present for cards, including cards saved in a wallet.

[Link to this property](#)

exp_month: optional number

Expiration month, 1 to 12. Present for cards, including cards saved in a wallet.

[Link to this property](#)

exp_year: optional number

Four-digit expiration year. Present for cards, including cards saved in a wallet.

[Link to this property](#)

last4: optional string

Last 4 digits. Present for cards, including cards saved in a wallet.

[Link to this property](#)

<details>

<summary>

unusable_reason: optional "payment_method_not_supported" or "expired_card" or "prepaid_card_not_supported" or "card_not_3ds_capable"

Why this payment method can’t pay for a top-up. Present only when `usable` is false.

</summary>

One of the following:

"payment_method_not_supported"

[Link to this property](#)

"expired_card"

[Link to this property](#)

"prepaid_card_not_supported"

[Link to this property](#)

"card_not_3ds_capable"

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

reason: "NONE" or "CONTRACT_BILLING" or "ACCOUNT_RESTRICTED" or 3 more

What prevents a manual top-up, or `NONE`. `CONTRACT_BILLING`: the account is billed by contract. `ACCOUNT_RESTRICTED`: the account is restricted. `ELIGIBILITY_UNAVAILABLE`: eligibility could not be determined. `NO_ELIGIBLE_PAYMENT_METHOD`: no payment method can pay for a top-up. `DAILY_LIMIT_REACHED`: the account reached its daily top-up limit.

</summary>

One of the following:

"NONE"

[Link to this property](#)

"CONTRACT_BILLING"

[Link to this property](#)

"ACCOUNT_RESTRICTED"

[Link to this property](#)

"ELIGIBILITY_UNAVAILABLE"

[Link to this property](#)

"NO_ELIGIBLE_PAYMENT_METHOD"

[Link to this property](#)

"DAILY_LIMIT_REACHED"

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

status: "ready" or "blocked" or "unavailable"

`ready` when a manual top-up is available, `blocked` when `reason` prevents one, or `unavailable` when eligibility could not be determined and the request can be retried.

</summary>

One of the following:

"ready"

[Link to this property](#)

"blocked"

[Link to this property](#)

"unavailable"

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

TopupLimitsResponse object { currency, max_cents, min_cents }

</summary>

currency: string

ISO 4217 currency code.

[Link to this property](#)

max_cents: number

Maximum allowed top-up amount in cents.

[Link to this property](#)

min_cents: number

Minimum allowed top-up amount in cents.

[Link to this property](#)

</details>

[Link to this property](#)

##### [Get auto top-up configuration (deprecated)](/api/resources/ai_gateway/subresources/billing/subresources/topup/subresources/config/methods/get)

GET/accounts/{account_id}/ai-gateway/billing/topup/config

##### [Set auto top-up configuration](/api/resources/ai_gateway/subresources/billing/subresources/topup/subresources/config/methods/create)

POST/accounts/{account_id}/ai-gateway/billing/topup/config

##### [Delete auto top-up configuration](/api/resources/ai_gateway/subresources/billing/subresources/topup/subresources/config/methods/delete)

DELETE/accounts/{account_id}/ai-gateway/billing/topup/config

##### Models

<details>

<summary>

ConfigGetResponse object { amount, threshold, disabledReason, 2 more }

</summary>

amount: number

Amount in cents that each auto top-up adds. 0 when auto top-up is off.

[Link to this property](#)

threshold: number

Balance threshold in cents that triggers an auto top-up. 0 when auto top-up is off.

[Link to this property](#)

disabledReason: optional string

Why auto top-up was stopped. Present only once it stopped.

[Link to this property](#)

error: optional string

Message from the failure that stopped auto top-up. Present only once it stopped.

[Link to this property](#)

lastFailedAt: optional number

When auto top-up was stopped, as a Unix timestamp in milliseconds. Present only once it stopped.

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

ConfigCreateResponse = object { amount, threshold } or object { amount, status, threshold } or object { amount, client_secret, setup_intent_id, 2 more }

</summary>

One of the following:

<details>

<summary>

object { amount, threshold }

</summary>

amount: number

Auto top-up amount in cents from the request.

[Link to this property](#)

threshold: number

Balance threshold in cents from the request.

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { amount, status, threshold }

</summary>

amount: number

Auto top-up amount in cents from the request.

[Link to this property](#)

status: "configured"

Auto top-up is saved.

[Link to this property](#)

threshold: number

Balance threshold in cents from the request.

[Link to this property](#)

</details>

[Link to this property](#)

<details>

<summary>

object { amount, client_secret, setup_intent_id, 2 more }

</summary>

amount: number

Auto top-up amount in cents from the request.

[Link to this property](#)

client_secret: string

Client secret used to complete card authentication.

[Link to this property](#)

setup_intent_id: string

Card setup identifier to send back as `setup_intent_id` once authenticated.

[Link to this property](#)

status: "requires_action"

The card must be authenticated with `client_secret` before auto top-up is saved. Then send the request again with `setup_intent_id`.

[Link to this property](#)

threshold: number

Balance threshold in cents from the request.

[Link to this property](#)

</details>

[Link to this property](#)

</details>

[Link to this property](#)

ConfigDeleteResponse = unknown

[Link to this property](#)

##### [Get spending limit (deprecated)](/api/resources/ai_gateway/subresources/billing/subresources/spending_limit/methods/get)

GET/accounts/{account_id}/ai-gateway/billing/spending-limit

##### [Set spending limit (deprecated)](/api/resources/ai_gateway/subresources/billing/subresources/spending_limit/methods/create)

POST/accounts/{account_id}/ai-gateway/billing/spending-limit

##### [Delete spending limit (deprecated)](/api/resources/ai_gateway/subresources/billing/subresources/spending_limit/methods/delete)

DELETE/accounts/{account_id}/ai-gateway/billing/spending-limit

##### Models

<details>

<summary>

SpendingLimitGetResponse object { config, enabled }

</summary>

<details>

<summary>

config: object { amount, duration, strategy }

Spending limit configuration.

</summary>

amount: number

Spending limit amount in cents.

[Link to this property](#)

duration: string

Window the limit applies to: `daily`, `weekly`, or `monthly`.

[Link to this property](#)

strategy: string

Window type: `fixed` or `sliding`.

[Link to this property](#)

</details>

[Link to this property](#)

enabled: boolean

Whether a spending limit is enforced for the account.

[Link to this property](#)

</details>

[Link to this property](#)

SpendingLimitCreateResponse = unknown

[Link to this property](#)

SpendingLimitDeleteResponse = unknown

[Link to this property](#)
