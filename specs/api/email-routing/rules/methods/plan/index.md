---
title: "Plan account routing rule changes"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Plan account routing rule changes

Path: API Reference › Email Routing › Rules

`POST /accounts/{account_id}/email/routing/rules/plan`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/email/routing/rules/plan`

Computes the Email Routing rule changes that would be needed to reconcile a Wrangler-managed desired ruleset. This endpoint is read-only and does not create, update, or delete rules.

Accepted token permissions (at least one required): `Email Routing Account Rules Read`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`email-routing-routing-rules-plan-account-routing-rules.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`

## Request body

_Required._

- `owner_worker_tag` (`email-routing-routing-rules-plan-account-routing-rules.owner_worker_tag`; string, required) — Public tag (script_tag) of the Worker that owns this rule. Required when `source` is `wrangler`.
  - maxLength: `32` · example: `"a7e6fb77503c41d8a7f3113c6918f10c"`
- `catch_all_rules` (`email-routing-routing-rules-plan-account-routing-rules.catch_all_rules`; array of object, optional) — Desired catch-all Email Routing rules managed by the deploying Worker.
  - `rule` (`email-routing-routing-rules-plan-account-routing-rules.catch_all_rules.rule`; object, required)
    - `actions` (`email-routing-routing-rules-plan-account-routing-rules.catch_all_rules.rule.actions`; array of object, required) — List actions for the catch-all routing rule.
      - `type` (`email-routing-routing-rules-plan-account-routing-rules.catch_all_rules.rule.actions.type`; string, required) — Type of action for catch-all rule.
        - one of `"drop"`, `"forward"`, `"worker"` · example: `"forward"`
      - `value` (`email-routing-routing-rules-plan-account-routing-rules.catch_all_rules.rule.actions.value`; array of string, optional) — List of values for the action. Currently limited to a single value.
        - maxLength: `90`
    - `matchers` (`email-routing-routing-rules-plan-account-routing-rules.catch_all_rules.rule.matchers`; array of object, required) — List of matchers for the catch-all routing rule.
      - `type` (`email-routing-routing-rules-plan-account-routing-rules.catch_all_rules.rule.matchers.type`; string, required) — Type of matcher. Default is 'all'.
        - one of `"all"` · example: `"all"`
    - `enabled` (`email-routing-routing-rules-plan-account-routing-rules.catch_all_rules.rule.enabled`; boolean, optional) — Routing rule status.
      - one of `true`, `false` · default: `true` · example: `true`
  - `target` (`email-routing-routing-rules-plan-account-routing-rules.catch_all_rules.target`; string, required) — Catch-all target to plan for, using the `*@domain` shape.
    - example: `"*@example.com"`
- `rules` (`email-routing-routing-rules-plan-account-routing-rules.rules`; array of object, optional) — Desired normal Email Routing rules managed by the deploying Worker.
  - `actions` (`email-routing-routing-rules-plan-account-routing-rules.rules.actions`; array of object, required) — List actions patterns.
    - `type` (`email-routing-routing-rules-plan-account-routing-rules.rules.actions.type`; string, required) — Type of supported action.
      - one of `"drop"`, `"forward"`, `"worker"` · example: `"forward"`
    - `value` (`email-routing-routing-rules-plan-account-routing-rules.rules.actions.value`; array of string, optional) — List of values for the action. Currently limited to a single value.
      - maxLength: `90`
  - `matchers` (`email-routing-routing-rules-plan-account-routing-rules.rules.matchers`; array of object, required) — Matching patterns to forward to your actions. Creating or updating a rule requires exactly one matcher.
    - `type` (`email-routing-routing-rules-plan-account-routing-rules.rules.matchers.type`; string, required) — Type of matcher.
      - one of `"all"`, `"literal"` · example: `"literal"`
    - `field` (`email-routing-routing-rules-plan-account-routing-rules.rules.matchers.field`; string, optional) — Field for type matcher. Required for `literal` matchers, and must be `to`.
      - one of `"to"` · example: `"to"`
    - `value` (`email-routing-routing-rules-plan-account-routing-rules.rules.matchers.value`; string, optional) — Value for matcher.
      - maxLength: `90` · example: `"test@example.com"`
  - `enabled` (`email-routing-routing-rules-plan-account-routing-rules.rules.enabled`; boolean, optional) — Routing rule status.
    - one of `true`, `false` · default: `true` · example: `true`

## Example request

```json
{
  "catch_all_rules": [
    {
      "rule": {
        "actions": [
          {
            "type": "worker",
            "value": [
              "my-worker"
            ]
          }
        ],
        "matchers": [
          {
            "type": "all"
          }
        ]
      },
      "target": "*@example.com"
    }
  ],
  "owner_worker_tag": "a7e6fb77503c41d8a7f3113c6918f10c",
  "rules": [
    {
      "actions": [
        {
          "type": "worker",
          "value": [
            "my-worker"
          ]
        }
      ],
      "matchers": [
        {
          "field": "to",
          "type": "literal",
          "value": "support@example.com"
        }
      ]
    },
    {
      "actions": [
        {
          "type": "worker",
          "value": [
            "my-worker"
          ]
        }
      ],
      "matchers": [
        {
          "field": "to",
          "type": "literal",
          "value": "info@example.com"
        }
      ]
    },
    {
      "actions": [
        {
          "type": "worker",
          "value": [
            "my-worker"
          ]
        }
      ],
      "matchers": [
        {
          "field": "to",
          "type": "literal",
          "value": "billing@example.com"
        }
      ]
    }
  ]
}
```

## Code samples

### cf CLI

```cf
cf email-routing rules plan \
    --owner-worker-tag <owner-worker-tag>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/email/routing/rules/plan \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"catch_all_rules":[{"rule":{"actions":[{"type":"worker","value":["my-worker"]}],"matchers":[{"type":"all"}]},"target":"*@example.com"}],"owner_worker_tag":"a7e6fb77503c41d8a7f3113c6918f10c","rules":[{"actions":[{"type":"worker","value":["my-worker"]}],"matchers":[{"field":"to","type":"literal","value":"support@example.com"}]},{"actions":[{"type":"worker","value":["my-worker"]}],"matchers":[{"field":"to","type":"literal","value":"info@example.com"}]},{"actions":[{"type":"worker","value":["my-worker"]}],"matchers":[{"field":"to","type":"literal","value":"billing@example.com"}]}]}'
```

## Responses

### 200

Account routing rules plan response

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "zones": [
      {
        "changes": [
          {
            "target": "support@example.com",
            "type": "added"
          },
          {
            "remote": {
              "actions": [
                {
                  "type": "worker",
                  "value": [
                    "my-worker"
                  ]
                }
              ],
              "enabled": false,
              "id": "f1e2d3c4b5a6978869708192a3b4c5d6",
              "matchers": [
                {
                  "field": "to",
                  "type": "literal",
                  "value": "info@example.com"
                }
              ],
              "source": "wrangler"
            },
            "target": "info@example.com",
            "type": "updated"
          },
          {
            "remote": {
              "actions": [
                {
                  "type": "worker",
                  "value": [
                    "my-worker"
                  ]
                }
              ],
              "enabled": true,
              "id": "0a1b2c3d4e5f60718293a4b5c6d7e8f9",
              "matchers": [
                {
                  "field": "to",
                  "type": "literal",
                  "value": "old@example.com"
                }
              ],
              "source": "wrangler"
            },
            "target": "old@example.com",
            "type": "deleted"
          },
          {
            "remote": {
              "actions": [
                {
                  "type": "forward",
                  "value": [
                    "billing-team@example.net"
                  ]
                }
              ],
              "enabled": true,
              "id": "9f8e7d6c5b4a39281706f5e4d3c2b1a0",
              "matchers": [
                {
                  "field": "to",
                  "type": "literal",
                  "value": "billing@example.com"
                }
              ],
              "source": "api"
            },
            "target": "billing@example.com",
            "type": "conflict"
          },
          {
            "remote": {
              "actions": [
                {
                  "type": "worker",
                  "value": [
                    "other-worker"
                  ]
                }
              ],
              "enabled": true,
              "id": "3c4d5e6f70819203a4b5c6d7e8f90a1b",
              "matchers": [
                {
                  "type": "all"
                }
              ],
              "owner_worker_name": "other-worker",
              "source": "wrangler"
            },
            "target": "*@example.com",
            "type": "conflict"
          }
        ],
        "zone_id": "023e105f4ecef8ad9ca31a8372d0c353",
        "zone_name": "example.com"
      }
    ]
  }
}
```

- `errors` (`email-routing-routing-rules-plan-account-routing-rules.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`email-routing-routing-rules-plan-account-routing-rules.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`email-routing-routing-rules-plan-account-routing-rules.response.200.errors.message`; string, required)
  - `documentation_url` (`email-routing-routing-rules-plan-account-routing-rules.response.200.errors.documentation_url`; string, optional)
  - `source` (`email-routing-routing-rules-plan-account-routing-rules.response.200.errors.source`; object, optional)
    - `pointer` (`email-routing-routing-rules-plan-account-routing-rules.response.200.errors.source.pointer`; string, optional)
- `messages` (`email-routing-routing-rules-plan-account-routing-rules.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`email-routing-routing-rules-plan-account-routing-rules.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`email-routing-routing-rules-plan-account-routing-rules.response.200.messages.message`; string, required)
  - `documentation_url` (`email-routing-routing-rules-plan-account-routing-rules.response.200.messages.documentation_url`; string, optional)
  - `source` (`email-routing-routing-rules-plan-account-routing-rules.response.200.messages.source`; object, optional)
    - `pointer` (`email-routing-routing-rules-plan-account-routing-rules.response.200.messages.source.pointer`; string, optional)
- `success` (`email-routing-routing-rules-plan-account-routing-rules.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`email-routing-routing-rules-plan-account-routing-rules.response.200.result`; object, optional)
  - example: `{"zones":[{"changes":[{"target":"support@example.com","type":"added"},{"remote":{"actions":[{"type":"worker","value":["my-worker"]}],"enabled":false,"id":"f1e2d3c4b5a6978869708192a3b4c5d6","matchers":[{"field":"to","type":"literal","value":"info@example.com"}],"source":"wrangler"},"target":"info@example.com","type":"updated"},{"remote":{"actions":[{"type":"worker","value":["my-worker"]}],"enabled":true,"id":"0a1b2c3d4e5f60718293a4b5c6d7e8f9","matchers":[{"field":"to","type":"literal","value":"old@example.com"}],"source":"wrangler"},"target":"old@example.com","type":"deleted"},{"remote":{"actions":[{"type":"forward","value":["billing-team@example.net"]}],"enabled":true,"id":"9f8e7d6c5b4a39281706f5e4d3c2b1a0","matchers":[{"field":"to","type":"literal","value":"billing@example.com"}],"source":"api"},"target":"billing@example.com","type":"conflict"},{"remote":{"actions":[{"type":"worker","value":["other-worker"]}],"enabled":true,"id":"3c4d5e6f70819203a4b5c6d7e8f90a1b","matchers":[{"type":"all"}],"owner_worker_name":"other-worker","source":"wrangler"},"target":"*@example.com","type":"conflict"}],"zone_id":"023e105f4ecef8ad9ca31a8372d0c353","zone_name":"example.com"}]}`
  - `zones` (`email-routing-routing-rules-plan-account-routing-rules.response.200.result.zones`; array of object, optional) — Per-zone diff between the desired rules and the account's current Email Routing rules.
    - `changes` (`email-routing-routing-rules-plan-account-routing-rules.response.200.result.zones.changes`; array of object, optional) — Rule changes planned for this zone.
      - `remote` (`email-routing-routing-rules-plan-account-routing-rules.response.200.result.zones.changes.remote`; object, optional)
        - `actions` (`email-routing-routing-rules-plan-account-routing-rules.response.200.result.zones.changes.remote.actions`; array of object, optional) — List actions patterns.
          - `type` (`email-routing-routing-rules-plan-account-routing-rules.response.200.result.zones.changes.remote.actions.type`; string, required) — Type of supported action.
            - one of `"drop"`, `"forward"`, `"worker"` · example: `"forward"`
          - `value` (`email-routing-routing-rules-plan-account-routing-rules.response.200.result.zones.changes.remote.actions.value`; array of string, optional) — List of values for the action. Currently limited to a single value.
            - maxLength: `90`
        - `enabled` (`email-routing-routing-rules-plan-account-routing-rules.response.200.result.zones.changes.remote.enabled`; boolean, optional) — Routing rule status.
          - one of `true`, `false` · default: `true` · example: `true`
        - `id` (`email-routing-routing-rules-plan-account-routing-rules.response.200.result.zones.changes.remote.id`; string, optional) — Routing rule identifier.
          - maxLength: `32` · example: `"a7e6fb77503c41d8a7f3113c6918f10c"`
        - `matchers` (`email-routing-routing-rules-plan-account-routing-rules.response.200.result.zones.changes.remote.matchers`; array of object, optional) — Matching patterns to forward to your actions. Creating or updating a rule requires exactly one matcher.
          - `type` (`email-routing-routing-rules-plan-account-routing-rules.response.200.result.zones.changes.remote.matchers.type`; string, required) — Type of matcher.
            - one of `"all"`, `"literal"` · example: `"literal"`
          - `field` (`email-routing-routing-rules-plan-account-routing-rules.response.200.result.zones.changes.remote.matchers.field`; string, optional) — Field for type matcher. Required for `literal` matchers, and must be `to`.
            - one of `"to"` · example: `"to"`
          - `value` (`email-routing-routing-rules-plan-account-routing-rules.response.200.result.zones.changes.remote.matchers.value`; string, optional) — Value for matcher.
            - maxLength: `90` · example: `"test@example.com"`
        - `owner_worker_name` (`email-routing-routing-rules-plan-account-routing-rules.response.200.result.zones.changes.remote.owner_worker_name`; string, optional) — Name of the Wrangler-owned Worker that owns the remote rule, when available for display.
          - example: `"email-processor"`
        - `source` (`email-routing-routing-rules-plan-account-routing-rules.response.200.result.zones.changes.remote.source`; string, optional) — Who manages the rule. `api` covers dashboard, generic API, and Terraform; `wrangler` means the rule is managed by a Worker's wrangler.jsonc. Defaults to `api` when omitted on write.
          - one of `"api"`, `"wrangler"` · default: `"api"` · example: `"api"`
      - `target` (`email-routing-routing-rules-plan-account-routing-rules.response.200.result.zones.changes.target`; string, optional) — Canonical recipient address or catch-all target.
        - example: `"support@example.com"`
      - `type` (`email-routing-routing-rules-plan-account-routing-rules.response.200.result.zones.changes.type`; string, optional) — Planned change type.
        - one of `"added"`, `"updated"`, `"deleted"`, `"conflict"` · example: `"added"`
    - `zone_id` (`email-routing-routing-rules-plan-account-routing-rules.response.200.result.zones.zone_id`; string, optional) — Identifier.
      - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
    - `zone_name` (`email-routing-routing-rules-plan-account-routing-rules.response.200.result.zones.zone_name`; string, optional) — Zone name.
      - example: `"example.com"`

### 400

Error 2062: Unknown Email Routing domain. A desired address or catch-all target does not resolve to an Email Routing-enabled domain in this account.

### 403

Authentication error or missing account rule list permission.

### 422

Invalid plan input, such as malformed matchers/actions, duplicate targets, or an owner_worker_tag that does not resolve to a known Worker script.


Source: https://docs.cf-api-docs.workers.dev/api/email-routing/rules/methods/plan/index.md
