---
title: "Profile Preview Deployment"
version: "2027-04-01.air"
---

> Documentation Index
> Fetch the complete documentation index at: https://docs.cf-api-docs.workers.dev/api/llms.txt
> Use this file to discover all available pages before exploring further.

# Profile Preview Deployment

Path: API Reference › Workers › Previews › Deployments

`POST /accounts/{account_id}/workers/workers/{worker_id}/previews/{preview_id}/deployments/{deployment_id}/profile`

URL: `https://api.cloudflare.com/client/v4/accounts/{account_id}/workers/workers/{worker_id}/previews/{preview_id}/deployments/{deployment_id}/profile`

Captures a CPU or heap profile from a recently active isolate running the specified Preview deployment. This endpoint requires the Worker Preview profiling feature to be enabled for the account. If the deployment's bundle is identical to another deployed Worker version in the account, the profile may be captured from an isolate running that version.

## Authentication

Requires one of the following:

- `api_token`, http bearer, header `Authorization`
- `api_email`, apiKey, in header, header `X-Auth-Email` **and** `api_key`, apiKey, in header, header `X-Auth-Key`

## Path parameters

- `account_id` (`profileWorkerPreviewDeployment.path.account_id`; string, required) — Identifier.
  - maxLength: `32` · example: `"023e105f4ecef8ad9ca31a8372d0c353"`
- `worker_id` (`profileWorkerPreviewDeployment.path.worker_id`; string, required) — Identifies the Worker by ID or name.
- `preview_id` (`profileWorkerPreviewDeployment.path.preview_id`; string, required) — Identifier for the Preview, which can be ID, slug, or URL-encoded name.
- `deployment_id` (`profileWorkerPreviewDeployment.path.deployment_id`; string, required) — Identifier for the deployment, which can be a UUID, a UUID prefix (minimum length 8), or the literal "latest" to select the most recently created deployment.

## Request body

_Required._

- `duration_ms` (`profileWorkerPreviewDeployment.duration_ms`; integer, required) — Profile duration in milliseconds.
  - format: `int32` · maximum: `50000` · minimum: `1000`
- `actor_id` (`profileWorkerPreviewDeployment.actor_id`; string, optional) — Identifies the exact Durable Object actor to profile. Must be specified together with namespace_id. The actor must currently be active and running the requested version.
  - pattern: `^[0-9a-fA-F]{64}$`
- `namespace_id` (`profileWorkerPreviewDeployment.namespace_id`; string, optional) — Identifies the Durable Object namespace containing the actor to profile. Must be specified together with actor_id.
- `profile_type` (`profileWorkerPreviewDeployment.profile_type`; string, optional)
  - one of `"cpu"`, `"heap"` · default: `"cpu"`

## Example request

```json
{
  "actor_id": "string",
  "duration_ms": 1000,
  "namespace_id": "string",
  "profile_type": "cpu"
}
```

## Code samples

### cf CLI

```cf
cf workers previews deployments profile <deployment-id> \
    --worker <worker> \
    --preview-id <preview-id> \
    --duration-ms <duration-ms>
```

### curl

```bash
curl -X POST https://api.cloudflare.com/client/v4/accounts/$ACCOUNT_ID/workers/workers/$WORKER_ID/previews/$PREVIEW_ID/deployments/$DEPLOYMENT_ID/profile \
    -H "Authorization: Bearer $CLOUDFLARE_API_TOKEN" \
    -H 'Content-Type: application/json' \
    -d '{"duration_ms":0}'
```

## Responses

### 200

Compressed pprof profile data.

#### Example

```text
string
```

Headers:

- `Content-Disposition` (`profileWorkerPreviewDeployment.response.200.header.Content-Disposition`; string, optional)
- `Content-Encoding` (`profileWorkerPreviewDeployment.response.200.header.Content-Encoding`; string, optional)
  - one of `"gzip"`

#### Body (application/protobuf)

Type: `string`

- format: `binary`

### 400

Invalid profiling request or unsupported Worker.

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

- `errors` (`profileWorkerPreviewDeployment.response.400.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`profileWorkerPreviewDeployment.response.400.messages`; array of object, required)
  - example: `[]`
- `result` (`profileWorkerPreviewDeployment.response.400.result`; object, required, nullable)
  - one of `null`
- `success` (`profileWorkerPreviewDeployment.response.400.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 401

Authentication required or insufficient permissions.

#### Example

```json
{
  "errors": [
    {
      "code": 10023,
      "message": "string"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`profileWorkerPreviewDeployment.response.401.errors`; array of object, required)
  - `code` (`profileWorkerPreviewDeployment.response.401.errors.code`; integer, required) — Code indicating that the user is not authorized to perform this action.
    - one of `10023`
  - `message` (`profileWorkerPreviewDeployment.response.401.errors.message`; string, required) — Message explaining that the user lacks access to this feature.
- `messages` (`profileWorkerPreviewDeployment.response.401.messages`; array of object, required)
  - example: `[]`
- `result` (`profileWorkerPreviewDeployment.response.401.result`; object, required, nullable)
  - one of `null`
- `success` (`profileWorkerPreviewDeployment.response.401.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 403

Authentication required or insufficient permissions.

#### Example

```json
{
  "errors": [
    {
      "code": 10023,
      "message": "string"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`profileWorkerPreviewDeployment.response.403.errors`; array of object, required)
  - `code` (`profileWorkerPreviewDeployment.response.403.errors.code`; integer, required) — Code indicating that the user is not authorized to perform this action.
    - one of `10023`
  - `message` (`profileWorkerPreviewDeployment.response.403.errors.message`; string, required) — Message explaining that the user lacks access to this feature.
- `messages` (`profileWorkerPreviewDeployment.response.403.messages`; array of object, required)
  - example: `[]`
- `result` (`profileWorkerPreviewDeployment.response.403.result`; object, required, nullable)
  - one of `null`
- `success` (`profileWorkerPreviewDeployment.response.403.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 404

The Worker, Preview, deployment, a recent execution location, or a loaded isolate was not found.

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

- `errors` (`profileWorkerPreviewDeployment.response.404.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`profileWorkerPreviewDeployment.response.404.messages`; array of object, required)
  - example: `[]`
- `result` (`profileWorkerPreviewDeployment.response.404.result`; object, required, nullable)
  - one of `null`
- `success` (`profileWorkerPreviewDeployment.response.404.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 429

The profiling request rate limit was exceeded.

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

Headers:

- `Retry-After` (`profileWorkerPreviewDeployment.response.429.header.Retry-After`; integer, optional)
  - minimum: `0`
- `X-RateLimit-Limit` (`profileWorkerPreviewDeployment.response.429.header.X-RateLimit-Limit`; integer, optional)
  - minimum: `0`
- `X-RateLimit-Remaining` (`profileWorkerPreviewDeployment.response.429.header.X-RateLimit-Remaining`; integer, optional)
  - minimum: `0`
- `X-RateLimit-Reset` (`profileWorkerPreviewDeployment.response.429.header.X-RateLimit-Reset`; integer, optional)
  - minimum: `0`

Body:

- `errors` (`profileWorkerPreviewDeployment.response.429.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`profileWorkerPreviewDeployment.response.429.messages`; array of object, required)
  - example: `[]`
- `result` (`profileWorkerPreviewDeployment.response.429.result`; object, required, nullable)
  - one of `null`
- `success` (`profileWorkerPreviewDeployment.response.429.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 500

Internal Server Error - An unexpected server error occurred.

#### Example

```json
{
  "errors": [
    {
      "code": 10002,
      "message": "string"
    }
  ],
  "messages": [],
  "result": null,
  "success": false
}
```

- `errors` (`profileWorkerPreviewDeployment.response.500.errors`; array of object, required)
  - `code` (`profileWorkerPreviewDeployment.response.500.errors.code`; integer, required) — Code indicating that an unknown internal server error has occurred.
    - one of `10002`
  - `message` (`profileWorkerPreviewDeployment.response.500.errors.message`; string, required) — Message explaining that an unknown error occurred and providing guidance for reporting the issue.
- `messages` (`profileWorkerPreviewDeployment.response.500.messages`; array of object, required)
  - example: `[]`
- `result` (`profileWorkerPreviewDeployment.response.500.result`; object, required, nullable)
  - one of `null`
- `success` (`profileWorkerPreviewDeployment.response.500.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`

### 503

Worker profiling is temporarily unavailable.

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

- `errors` (`profileWorkerPreviewDeployment.response.503.errors`; array of object, required)
  - minLength: `1` · example: `[{"code":7003,"message":"No route for the URI"}]`
- `messages` (`profileWorkerPreviewDeployment.response.503.messages`; array of object, required)
  - example: `[]`
- `result` (`profileWorkerPreviewDeployment.response.503.result`; object, required, nullable)
  - one of `null`
- `success` (`profileWorkerPreviewDeployment.response.503.success`; boolean, required) — Whether the API call was successful.
  - one of `false` · example: `false`


Source: https://docs.cf-api-docs.workers.dev/api/workers/previews/deployments/methods/profile/index.md
