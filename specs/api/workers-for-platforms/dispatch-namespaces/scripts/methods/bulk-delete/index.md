---
title: "Delete Workers for Platforms Scripts"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Delete Workers for Platforms Scripts

Path: API Reference › Workers For Platforms › Dispatch Namespaces › Scripts

`DELETE /accounts/{account_id}/workers/dispatch/namespaces/{dispatch_namespace}/scripts`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/dispatch/namespaces/{dispatch_namespace}/scripts`

Delete multiple scripts from a Workers for Platforms dispatch namespace based on optional tag filters.

Accepted token permissions (at least one required): `Workers Scripts Write`, `Workers Admin`, `Workers Namespace Admin`, `Workers Namespace Editor`.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`namespace-worker-delete-scripts.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `dispatch_namespace` (`namespace-worker-delete-scripts.path.dispatch_namespace`; string, required) — Name of the Workers for Platforms dispatch namespace.
  - pattern: `^.+$` · example: `"my-dispatch-namespace"`

## Query parameters

- `tags` (`namespace-worker-delete-scripts.query.tags`; string, required) — Filter scripts by tags before deletion. Format: comma-separated list of tag:allowed pairs where allowed is 'yes' or 'no'.
  - example: `"production:yes,staging:no"`
- `limit` (`namespace-worker-delete-scripts.query.limit`; integer, optional) — Limit the number of scripts to delete.
  - example: `1000`

## Code samples

### curl

```bash
curl -X DELETE https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/dispatch/namespaces/$DISPATCH_NAMESPACE/scripts \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    --url-query "tags=$TAGS"
```

## Responses

### 200

Delete scripts in namespace response.

#### Example

```json
{
  "deleted": [
    {
      "id": "f174e90a-fafe-4643-bbbc-4a0ed4fc8415"
    }
  ],
  "deleted_count": 100,
  "has_more": false
}
```

- `deleted` (`namespace-worker-delete-scripts.response.200.deleted`; array of object, optional)
  - `id` (`namespace-worker-delete-scripts.response.200.deleted.id`; string, optional) — API Resource UUID tag.
    - maxLength: `36` · example: `"f174e90a-fafe-4643-bbbc-4a0ed4fc8415"`
- `deleted_count` (`namespace-worker-delete-scripts.response.200.deleted_count`; integer, optional)
  - example: `100`
- `has_more` (`namespace-worker-delete-scripts.response.200.has_more`; boolean, optional)
  - example: `false`

### 4XX

Delete scripts in namespace response failure.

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

- `errors` (`namespace-worker-delete-scripts.response.4XX.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`namespace-worker-delete-scripts.response.4XX.messages`; array of object, required)
  - example: `[]`
- `result` (`namespace-worker-delete-scripts.response.4XX.result`; object, required, nullable)
  - one of `null`
- `success` (`namespace-worker-delete-scripts.response.4XX.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers-for-platforms/dispatch-namespaces/scripts/methods/bulk-delete/index.md
