---
title: "Commit policy drafts"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Commit policy drafts

Path: API Reference › AI Gateway › Policy Drafts

`POST /accounts/{account_id}/ai-gateway/gateways/{gateway_id}/policy_drafts/commit`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/ai-gateway/gateways/{gateway_id}/policy_drafts/commit`

Makes drafts live, oldest first: the drafts in `ids`, or every draft on the gateway, including drafts saved in the dashboard, when `ids` is left out. A draft that fails stays a draft and is listed in `failed`; the rest still commit. Committed changes apply to requests within 15 minutes. Refuses, committing nothing, when the gateway would have more than 100 policies.

Accepted token permissions (at least one required): `AI Search Index Engine`, `Auto Rag Write Run Engine`, `AI Gateway Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`aig-config-commit-policy-drafts.path.account_id`; string, required) — The account ID.
  - example: `"3ebbcb006d4d46d7bb6a8c7f14676cb0"`
- `gateway_id` (`aig-config-commit-policy-drafts.path.gateway_id`; string, required) — The gateway ID.
  - example: `"my-gateway"`

## Request body

- `ids` (`aig-config-commit-policy-drafts.ids`; array of string, optional) — The drafts to commit. Leave out to commit every draft.

## Example request

```json
{
  "ids": [
    "string"
  ]
}
```

## Code samples

### cf CLI

```cf
cf ai-gateway policy-drafts commit <gateway-id>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/ai-gateway/gateways/$GATEWAY_ID/policy_drafts/commit \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{}'
```

## Responses

### 200

Returns the committed policies and the drafts that failed

#### Example

```json
{
  "result": {
    "committed": [
      {
        "action": {
          "type": "no-limit"
        },
        "actor": "string",
        "condition": "string",
        "created_at": "2019-08-24T14:15:22Z",
        "enabled": true,
        "id": "497f6eca-6276-4993-bfeb-53cbbbba6f08",
        "modified_at": "2019-08-24T14:15:22Z",
        "name": "string",
        "resource": {
          "models": [
            "string"
          ],
          "providers": [
            "string"
          ]
        }
      }
    ],
    "failed": [
      {
        "id": "string",
        "message": "string"
      }
    ]
  },
  "success": true
}
```

- `result` (`aig-config-commit-policy-drafts.response.200.result`; object, required)
  - `committed` (`aig-config-commit-policy-drafts.response.200.result.committed`; array of object, required) — The policies that went live.
    - `action` (`aig-config-commit-policy-drafts.response.200.result.committed.action`; one of, required) — What the policy does to matching requests.
      - one of the following:
        - `object`
          - `type` (`aig-config-commit-policy-drafts.response.200.result.committed.action.1.type`; string, required) — Allow matching requests with no limit.
            - one of `"no-limit"`
        - `object`
          - `type` (`aig-config-commit-policy-drafts.response.200.result.committed.action.2.type`; string, required) — Block matching requests.
            - one of `"block"`
          - `except` (`aig-config-commit-policy-drafts.response.200.result.committed.action.2.except`; boolean, optional) — When true, block requests that do not match `resource` instead.
        - `object`
          - `amount` (`aig-config-commit-policy-drafts.response.200.result.committed.action.3.amount`; number, required) — The spend limit in USD.
            - minimum: `0`
          - `technique` (`aig-config-commit-policy-drafts.response.200.result.committed.action.3.technique`; string, required) — How the limit resets: `sliding` covers the last `window` seconds, `fixed` resets every `window` seconds, and `named-interval` resets at the start of each `period`.
            - one of `"fixed"`, `"sliding"`, `"named-interval"`
          - `type` (`aig-config-commit-policy-drafts.response.200.result.committed.action.3.type`; string, required) — Limit spend over a time window or a calendar period.
            - one of `"limit"`
          - `alerts` (`aig-config-commit-policy-drafts.response.200.result.committed.action.3.alerts`; array of object, optional) — Up to 5 alerts. Only for `named-interval`.
            - `percentage` (`aig-config-commit-policy-drafts.response.200.result.committed.action.3.alerts.percentage`; integer, required) — The share of the limit, in whole percent, at which to alert.
              - maximum: `100` · minimum: `1`
          - `period` (`aig-config-commit-policy-drafts.response.200.result.committed.action.3.period`; string, optional) — A UTC calendar period. Required for `named-interval`, and only for it.
            - one of `"monthly"`, `"weekly"`, `"daily"`, `"hourly"`
          - `window` (`aig-config-commit-policy-drafts.response.200.result.committed.action.3.window`; integer, optional) — The window length in seconds. Required for `fixed` and `sliding`, and only for them.
            - minimum: `0`
    - `actor` (`aig-config-commit-policy-drafts.response.200.result.committed.actor`; string, required) — Who the policy applies to: a template whose `{…}` parts are CEL, such as `{cf.user.email}`. Each value gets its own spend limit.
    - `condition` (`aig-config-commit-policy-drafts.response.200.result.committed.condition`; string, required) — A CEL expression over `cf` and `metadata`; the policy applies when it is true.
    - `created_at` (`aig-config-commit-policy-drafts.response.200.result.committed.created_at`; string, required) — When the policy was created.
      - format: `date-time`
    - `enabled` (`aig-config-commit-policy-drafts.response.200.result.committed.enabled`; boolean, required) — Whether the policy applies to requests.
    - `id` (`aig-config-commit-policy-drafts.response.200.result.committed.id`; string, required) — The policy ID.
      - format: `uuid`
    - `modified_at` (`aig-config-commit-policy-drafts.response.200.result.committed.modified_at`; string, required) — When the policy was last changed.
      - format: `date-time`
    - `name` (`aig-config-commit-policy-drafts.response.200.result.committed.name`; string, required) — A label for the policy.
    - `resource` (`aig-config-commit-policy-drafts.response.200.result.committed.resource`; object, required) — The requests the policy applies to. Omit both fields to match every request.
      - `models` (`aig-config-commit-policy-drafts.response.200.result.committed.resource.models`; array of string, optional) — The models to match. Omit to match every model.
      - `providers` (`aig-config-commit-policy-drafts.response.200.result.committed.resource.providers`; array of string, optional) — The providers to match. Omit to match every provider. With `models`, list exactly one.
  - `failed` (`aig-config-commit-policy-drafts.response.200.result.failed`; array of object, required) — The drafts that failed, which are still drafts.
    - `id` (`aig-config-commit-policy-drafts.response.200.result.failed.id`; string, required) — The ID of the draft.
    - `message` (`aig-config-commit-policy-drafts.response.200.result.failed.message`; string, required) — Why it failed.
- `success` (`aig-config-commit-policy-drafts.response.200.success`; boolean, required) — Whether the request succeeded.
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

- `errors` (`aig-config-commit-policy-drafts.response.400.errors`; array of object, required)
  - `code` (`aig-config-commit-policy-drafts.response.400.errors.code`; number, required)
    - example: `7001`
  - `message` (`aig-config-commit-policy-drafts.response.400.errors.message`; string, required)
    - example: `"Input Validation Error"`
  - `path` (`aig-config-commit-policy-drafts.response.400.errors.path`; array of string, required)
- `success` (`aig-config-commit-policy-drafts.response.400.success`; boolean, required)

### 403

Maximum of 100 policies per gateway reached

#### Example

```json
{
  "errors": [
    {
      "code": 7025,
      "message": "Maximum of 100 policies per gateway reached"
    }
  ],
  "success": true
}
```

- `errors` (`aig-config-commit-policy-drafts.response.403.errors`; array of object, required)
  - `code` (`aig-config-commit-policy-drafts.response.403.errors.code`; number, required)
    - example: `7025`
  - `message` (`aig-config-commit-policy-drafts.response.403.errors.message`; string, required)
    - example: `"Maximum of 100 policies per gateway reached"`
- `success` (`aig-config-commit-policy-drafts.response.403.success`; boolean, required)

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

- `errors` (`aig-config-commit-policy-drafts.response.404.errors`; array of object, required)
  - `code` (`aig-config-commit-policy-drafts.response.404.errors.code`; number, required)
    - example: `7002`
  - `message` (`aig-config-commit-policy-drafts.response.404.errors.message`; string, required)
    - example: `"Not Found"`
- `success` (`aig-config-commit-policy-drafts.response.404.success`; boolean, required)


Source: https://docs.cf-api-docs.workers.dev/api/ai-gateway/policy-drafts/methods/commit/index.md
