---
title: "Simulate a request"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Simulate a request

Path: API Reference › AI Gateway › Policies

`POST /accounts/{account_id}/ai-gateway/gateways/{gateway_id}/policies/simulate`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/policies/simulate`

Shows what the gateway's policies would decide for a test request, without sending it or recording spend. Pass `draft_ids` to apply drafts over the live policies first: the result is what committing those drafts would decide.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `AI Gateway Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`aig-config-simulate-policies.path.account_id`; string, required) — The account ID.
  - example: `"3ebbcb006d4d46d7bb6a8c7f14676cb0"`
- `gateway_id` (`aig-config-simulate-policies.path.gateway_id`; string, required) — The gateway ID.
  - example: `"my-gateway"`

## Request body

- `identity` (`aig-config-simulate-policies.identity`; object, required) — Who sends the test request. Leave out what a real request would not carry.
  - `cf` (`aig-config-simulate-policies.identity.cf`; object, optional) — Identity that Cloudflare sets, read as `cf`.
    - `common_name` (`aig-config-simulate-policies.identity.cf.common_name`; string, optional) — The common name of an Access service token, read as `cf.common_name`.
    - `country` (`aig-config-simulate-policies.identity.cf.country`; string, optional) — The two-letter country code of the request, read as `cf.country`.
    - `custom` (`aig-config-simulate-policies.identity.cf.custom`; map of one of, optional) — Custom claims of the Access JWT, read as `cf.custom`. Values are strings, numbers, booleans or lists of strings.
    - `script_name` (`aig-config-simulate-policies.identity.cf.script_name`; string, optional) — The Worker that called the AI binding, read as `cf.script_name`. Set only for requests from a Worker.
    - `user` (`aig-config-simulate-policies.identity.cf.user`; object, optional) — The Cloudflare Access user, read as `cf.user`.
      - `id` (`aig-config-simulate-policies.identity.cf.user.id`; string, required) — The Access user ID, the `sub` claim of the Access JWT.
      - `email` (`aig-config-simulate-policies.identity.cf.user.email`; string, optional) — The user's email. Empty for a service token, and by default.
        - default: `""`
      - `groups` (`aig-config-simulate-policies.identity.cf.user.groups`; array of string, optional) — The user's identity provider groups. The gateway lists both each group's name and its ID, so pass the ones your policies name.
        - default: `[]`
  - `metadata` (`aig-config-simulate-policies.identity.metadata`; map of one of, optional) — The `cf-aig-metadata` header of the request, read as `metadata`. Values are strings, numbers or booleans. As at the gateway, keys that start with `cf.` are ignored, and only the first 10 keys count.
- `model` (`aig-config-simulate-policies.model`; string, required) — The model the test request asks for, as a caller sends it, such as `openai/gpt-5.5`, or `gpt-5.5` with the provider `openai`. Simulate resolves it to its full ID as the gateway does, and policies match that ID. An alias such as `dynamic/support` or `cloudflare/auto` is matched as an alias only. Policies on the models behind the alias are not evaluated, so the result can differ from the gateway for an alias. A Workers AI model whose `@cf/` name does not resolve to its catalog ID, such as `@cf/black-forest-labs/flux-1-schnell-v2` for `black-forest-labs/flux-schnell`, matches policies on only the name you send here; the gateway matches both.
- `provider` (`aig-config-simulate-policies.provider`; string, required) — The provider the test request goes to, such as `openai`.
- `draft_ids` (`aig-config-simulate-policies.draft_ids`; array of string, optional) — Drafts to apply over the live policies, as committing them would. Leave out to test only the live policies.
- `spent` (`aig-config-simulate-policies.spent`; map of number, optional) — Spend so far in USD, keyed by policy name, for each spend cap's budget. Budgets left out have spent nothing. Give policies unique names to set their spend apart.

## Example request

```json
{
  "draft_ids": [
    "string"
  ],
  "identity": {
    "cf": {
      "common_name": "string",
      "country": "string",
      "custom": {
        "property1": "string",
        "property2": "string"
      },
      "script_name": "string",
      "user": {
        "email": "",
        "groups": [],
        "id": "string"
      }
    },
    "metadata": {
      "property1": "string",
      "property2": "string"
    }
  },
  "model": "string",
  "provider": "string",
  "spent": {
    "property1": 0,
    "property2": 0
  }
}
```

## Code samples

### cf CLI

```cf
cf ai-gateway policies simulate <gateway-id> \
    --model <model> \
    --provider <provider>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/gateways/$GATEWAY_ID/policies/simulate \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"identity":{},"model":"<model>","provider":"<provider>"}'
```

## Responses

### 200

The decision for the test request

#### Example

```json
{
  "result": {
    "allowed": true,
    "budgets": [
      {
        "actor": "string",
        "exceeded": true,
        "limit": 0,
        "policy_name": "string",
        "spent": 0
      }
    ],
    "reason": "blocked"
  },
  "success": true
}
```

- `result` (`aig-config-simulate-policies.response.200.result`; object, required) — The decision for the test request.
  - `allowed` (`aig-config-simulate-policies.response.200.result.allowed`; boolean, required) — Whether the gateway would let the request through.
  - `budgets` (`aig-config-simulate-policies.response.200.result.budgets`; array of object, required) — Each budget the request draws on. The request must be under the cap in all of them.
    - `actor` (`aig-config-simulate-policies.response.200.result.budgets.actor`; string, required) — Who the spend belongs to: each field of the actor with its value, such as `metadata.team:"eng"`.
    - `exceeded` (`aig-config-simulate-policies.response.200.result.budgets.exceeded`; boolean, required) — Whether this budget refuses the request.
    - `limit` (`aig-config-simulate-policies.response.200.result.budgets.limit`; number, required) — The spend cap, in USD.
    - `policy_name` (`aig-config-simulate-policies.response.200.result.budgets.policy_name`; string, required) — The policy whose spend cap the budget uses.
    - `spent` (`aig-config-simulate-policies.response.200.result.budgets.spent`; number, required) — The spend this test assumes, in USD.
  - `reason` (`aig-config-simulate-policies.response.200.result.reason`; string, optional) — Why the request would be refused, when it would be. `blocked` is a block policy that matches, a block policy whose condition needs identity the request lacks, or no policy matching the request.
    - one of `"blocked"`, `"limit_exceeded"`
- `success` (`aig-config-simulate-policies.response.200.success`; boolean, required) — Whether the request succeeded.
  - one of `true`

### 400

Input Validation Error

#### Example

```json
{
  "errors": [
    {
      "code": 7001,
      "message": "Input Validation Error",
      "path": [
        "body"
      ]
    }
  ],
  "success": true
}
```

- `errors` (`aig-config-simulate-policies.response.400.errors`; array of object, required)
  - `code` (`aig-config-simulate-policies.response.400.errors.code`; number, required)
    - example: `7001`
  - `message` (`aig-config-simulate-policies.response.400.errors.message`; string, required)
    - example: `"Input Validation Error"`
  - `path` (`aig-config-simulate-policies.response.400.errors.path`; array of string, required)
- `success` (`aig-config-simulate-policies.response.400.success`; boolean, required)

### 404

Not Found

#### Example

```json
{
  "errors": [
    {
      "code": 7002,
      "message": "Not Found"
    }
  ],
  "success": true
}
```

- `errors` (`aig-config-simulate-policies.response.404.errors`; array of object, required)
  - `code` (`aig-config-simulate-policies.response.404.errors.code`; number, required)
    - example: `7002`
  - `message` (`aig-config-simulate-policies.response.404.errors.message`; string, required)
    - example: `"Not Found"`
- `success` (`aig-config-simulate-policies.response.404.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/policies/methods/simulate/index.md
