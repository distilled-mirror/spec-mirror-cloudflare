---
title: "Delete Preview Deployment"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Preview Deployment

Path: API Reference › Workers › Previews › Deployments

`DELETE /accounts/{account_id}/workers/workers/{worker_id}/previews/{preview_id}/deployments/{deployment_id}`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/workers/{worker_id}/previews/{preview_id}/deployments/{deployment_id}`

Delete a preview deployment.

Accepted token permissions (at least one required): `Workers Admin`, `Individual Workers Editor`, `Individual Workers Admin`, `Workers Scripts Write`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`workers.previews.deployments.delete.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `worker_id` (`workers.previews.deployments.delete.path.worker_id`; string, required) — Identifier for the Worker, which can be ID or name.
- `preview_id` (`workers.previews.deployments.delete.path.preview_id`; string, required) — Identifier for the Preview, which can be ID, slug, or URL-encoded name.
- `deployment_id` (`workers.previews.deployments.delete.path.deployment_id`; string, required) — Identifier for the deployment, which can be a UUID, a UUID prefix (minimum length 8), or the literal "latest" to operate on the most recently created deployment.

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/workers/$WORKER_ID/previews/$PREVIEW_ID/deployments/$DEPLOYMENT_ID \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN"
```

## Responses

### 200

Delete Preview Deployment success.

#### Example

```json
{
  "errors": [],
  "messages": [],
  "success": true
}
```

- `errors` (`workers.previews.deployments.delete.response.200.errors`; array of object, required)
  - example: `[]`
  - `code` (`workers.previews.deployments.delete.response.200.errors.code`; integer, required)
    - minimum: `1000`
  - `message` (`workers.previews.deployments.delete.response.200.errors.message`; string, required)
  - `documentation_url` (`workers.previews.deployments.delete.response.200.errors.documentation_url`; string, optional)
  - `source` (`workers.previews.deployments.delete.response.200.errors.source`; object, optional)
    - `pointer` (`workers.previews.deployments.delete.response.200.errors.source.pointer`; string, optional)
- `messages` (`workers.previews.deployments.delete.response.200.messages`; array of object, required)
  - example: `[]`
  - `code` (`workers.previews.deployments.delete.response.200.messages.code`; integer, required)
    - minimum: `1000`
  - `message` (`workers.previews.deployments.delete.response.200.messages.message`; string, required)
  - `documentation_url` (`workers.previews.deployments.delete.response.200.messages.documentation_url`; string, optional)
  - `source` (`workers.previews.deployments.delete.response.200.messages.source`; object, optional)
    - `pointer` (`workers.previews.deployments.delete.response.200.messages.source.pointer`; string, optional)
- `success` (`workers.previews.deployments.delete.response.200.success`; boolean, required) — Whether the API call was successful.
  - one of `true` · example: `true`

### 4XX

Delete Preview Deployment failure.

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

- `errors` (`workers.previews.deployments.delete.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`workers.previews.deployments.delete.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`workers.previews.deployments.delete.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`workers.previews.deployments.delete.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers/previews/deployments/methods/delete/index.md
