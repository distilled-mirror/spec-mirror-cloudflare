---
title: "Trigger deploy hook"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Trigger deploy hook

Path: API Reference › Pages › Deploy Hooks

`POST /pages/webhooks/deploy_hooks/{deploy_hook_id}`

URL: `https://api.cloudflare.com/client/v4/pages/webhooks/deploy_hooks/{deploy_hook_id}`

Start a deployment of the deploy hook's branch at its latest commit.
This endpoint does not require authentication. The deploy hook ID in
the URL acts as a secret token.

## Path parameters

- `deploy_hook_id` (`pages-deploy-hook-trigger.path.deploy_hook_id`; string, required) — Identifier of the deploy hook, taken from its URL.
  - format: `uuid` · example: `"5d1afd45-8f14-4ebd-b9c2-557fb46f0a27"`

## Code samples

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/pages/webhooks/deploy_hooks/$DEPLOY_HOOK_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Deploy hook trigger response.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true,
  "result": {
    "id": "f64788e9-fccd-4d4a-a28a-cb84f88f6f10"
  }
}
```

- `errors` (`pages-deploy-hook-trigger.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`pages-deploy-hook-trigger.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`pages-deploy-hook-trigger.response.200.errors.message`; string, required)
  - `documentation_url` (`pages-deploy-hook-trigger.response.200.errors.documentation_url`; string, optional)
  - `source` (`pages-deploy-hook-trigger.response.200.errors.source`; object, optional)
    - `pointer` (`pages-deploy-hook-trigger.response.200.errors.source.pointer`; string, optional)
- `messages` (`pages-deploy-hook-trigger.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`pages-deploy-hook-trigger.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`pages-deploy-hook-trigger.response.200.messages.message`; string, required)
  - `documentation_url` (`pages-deploy-hook-trigger.response.200.messages.documentation_url`; string, optional)
  - `source` (`pages-deploy-hook-trigger.response.200.messages.source`; object, optional)
    - `pointer` (`pages-deploy-hook-trigger.response.200.messages.source.pointer`; string, optional)
- `success` (`pages-deploy-hook-trigger.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`
- `result` (`pages-deploy-hook-trigger.response.200.result`; object, required)
  - `id` (`pages-deploy-hook-trigger.response.200.result.id`; string, required) — Identifier of the deployment started by the deploy hook.
    - example: `"f64788e9-fccd-4d4a-a28a-cb84f88f6f10"`

### 304

A deployment already exists for the branch's latest commit.

### 4XX

Deploy hook trigger failure.

#### Example

```json
{
  "errors": [
    {
      "code": 7003,
      "message": "No route for the URI"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`pages-deploy-hook-trigger.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`pages-deploy-hook-trigger.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`pages-deploy-hook-trigger.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`pages-deploy-hook-trigger.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/pages/deploy-hooks/methods/trigger/index.md
